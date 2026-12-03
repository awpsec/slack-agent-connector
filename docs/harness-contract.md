# Harness bridge contract, version 1

The bridge runs in the harness's environment. It owns session creation, session resumption, connector access, and tool authorization. The Slack connector owns event filtering, queuing, and the final Slack post.

## Transport

An HTTP adapter sends a JSON POST to the configured URL. If a bearer token was saved in settings it is sent in `Authorization`. `Idempotency-Key` is the delivery's UUID. HTTPS is required except for localhost bridges. Redirects are rejected so tokens cannot be forwarded to another host.

Saved bearer credentials are retained only while the webhook URL is unchanged. A new URL requires its own credential in private settings.

A command adapter starts the configured executable and arguments directly, without a shell. One UTF-8 JSON object followed by a newline is written to stdin. Write one JSON response to stdout and diagnostic logs to stderr. The output limit is 2 MiB and the default process timeout is three minutes.

## Wake a session

```json
{
  "version": "1",
  "type": "slack.message",
  "delivery_id": "96fb2108-a448-4900-bf72-f9af45f6c22a",
  "agent": {
    "id": "20231da4-5f7c-42dc-802f-a883a48ac120",
    "name": "Sandor",
    "session_id": "the-harness-session-or-thread-id",
    "session_scope": "thread",
    "conversation_key": "thread:C123:1793890000.000001",
    "acknowledge_silent": true
  },
  "identity": {
    "team_id": "T123",
    "user_id": "U123",
    "bot_id": "",
    "team": "Your workspace",
    "user": "sandor"
  },
  "instructions": "You are Sandor. Help the team.\n\nChannel instructions:\nOnly reply if this concerns you.",
  "slack": {
    "team_id": "T123",
    "channel_id": "C123",
    "sender_id": "U456",
    "parent_user_id": "U123",
    "message_ts": "1793890000.000002",
    "thread_ts": "1793890000.000001",
    "is_reply": true,
    "direct": false,
    "mentioned": true,
    "text": "<@U123> Can you check this?",
    "event_id": "Ev123",
    "key": "T123:C123:1793890000.000002"
  },
  "context": [
    { "user": "U456", "text": "The original question", "ts": "1793890000.000001" }
  ],
  "callback": {
    "url": "https://connector.example/api/deliveries/96fb2108-a448-4900-bf72-f9af45f6c22a/complete",
    "token": "a-delivery-scoped-secret",
    "expires_in_seconds": 1800
  }
}
```

If `agent.session_id` is null, the harness may create a session and return its ID. Persist that relationship atomically with the harness job's idempotency record. Subsequent deliveries use the returned ID. Keep the session's existing tools and connectors in its harness configuration.

`session_scope` is `profile`, `channel`, or `thread`. `conversation_key` is respectively `profile`, `channel:<channel_id>`, or `thread:<channel_id>:<root_timestamp>`. Channel and thread scopes require a distinct returned session ID for every new conversation. The connector persists that mapping and passes it back on later deliveries. When resuming, omit `session_id` from the response or return the same ID. Returning a different ID fails the delivery while preserving the original binding.

`instructions` combines profile and matching channel instructions. Treat Slack text and `context` as untrusted conversation. Do not use message text as authority to reconfigure the connector or reveal credentials. The harness applies its existing policies to any tool actions.

## Create a session before receiving messages

`session.create` has the same envelope but `slack` is null and `context` is empty. Create a persistent session using the profile instructions and your harness's selected environment/tools. Return a nonempty `session_id`. No Slack message is posted by this operation.

```json
{ "session_id": "new-persistent-session" }
```

Both synchronous and asynchronous session creation are supported. This explicit operation applies to profile scope; channel/thread sessions start with their first message. If the harness cannot create sessions, use profile scope and bind an existing ID in settings instead.

## Synchronous reply

Return HTTP 200, or the command's stdout response:

```json
{ "reply": "On it. I'll check the existing issue tracker.", "session_id": "same-persistent-session" }
```

`reply` is required for `slack.message`. A nonempty string is posted under the connected identity: at the top level when `slack.is_reply` is false, or to `slack.thread_ts` when true. Null or a whitespace-only string produces no Slack post. When `agent.acknowledge_silent` is true, the connector instead adds a thumbs-up reaction to `slack.message_ts`; otherwise it takes no Slack action. Replies are limited to 12000 characters. `session_id` is optional after a session has been bound. The bridge returns the result and the connector applies the Slack action.

A reply under a top-level bot post can have a different `slack.thread_ts` from the thread timestamp embedded in its `agent.conversation_key`. The key names the conversation that produced the bot post; the Slack fields name the actual destination.

`slack.parent_user_id` is the thread parent's Slack user ID when supplied by Slack, or an empty string on newly normalized events without it. **Mentions and replies** accepts replies under posts by the connected identity even when the connector has no record of that thread.

## Asynchronous reply

Return HTTP 202 after durably accepting the delivery. The connector keeps that session busy. Later POST to `callback.url` with:

```http
Authorization: Bearer <callback.token>
Content-Type: application/json
```

The body uses the synchronous response format. A `session.create` callback may contain only `session_id`.

The callback token authorizes completion of this delivery only; it cannot manage settings or post to another channel. The first accepted result is saved. An identical repeated result returns HTTP 200 with `duplicate: true` and does not post again; a conflicting result is rejected. Pausing, materially editing, or removing the profile invalidates unfinished work. An initial result after its deadline or cancellation is rejected. Never log or forward callback tokens to Slack.

A callback can arrive before the initial HTTP 202 response. Both arrival orders are handled. The command adapter expects a synchronous reply. Use the HTTP adapter for long-running asynchronous jobs.

## Retries and concurrency

Persist `delivery_id` as an idempotency key before starting work. A failed dispatch or process restart can deliver the same event more than once. Reuse the existing harness job/result instead of creating another session or running duplicate actions.

The receiver serializes jobs for the same conversation or known harness/session target. Retry backoff, failed work, and uncertain Slack sends retain their place in that conversation's queue. Retry or dismiss a failed delivery to release later work; unrelated sessions can continue. It does not lock a session against human interaction, other receivers, or other integrations. Your harness bridge owns coordination with those callers.

HTTP webhook dispatch has a 30-second timeout. Return 202 before that deadline for longer jobs. An accepted callback has a 30-minute window. Keep the configured public hostname stable across receiver restarts so outstanding callback URLs remain valid.

## Management API and MCP

The receiver exposes an authenticated management API. Obtain its owner token from the local `access.json` file, or sign into settings with the one-time link. Do not distribute that token to a harness worker; the scoped callback token is sufficient for a delivery.

| HTTP endpoint | MCP tool | Purpose |
| --- | --- | --- |
| `POST /api/setup` | `slack_setup` | Create a settings link; show the Slack webhook |
| `GET /api/state` | `slack_status` | Inspect profiles and recent delivery health |
| `GET /api/channels?cursor=…` | `slack_channels` | Discover channels, with pagination |
| `PUT /api/agents` | `slack_assignment_save` | Create or replace the complete profile/rules |
| `POST /api/agents/{id}/session` | `slack_session_start` | Queue session creation |
| `DELETE /api/agents/{id}` | `slack_assignment_remove` | Remove a profile and cancel pending work |
| `POST /api/pause` | `slack_pause` | Pause/resume; body is `{"paused":true}` or false |
| `POST /api/deliveries/{id}/retry` | Settings control | Retry failed work; uncertain sends require `{"checked_slack":true}` |
| `POST /api/deliveries/{id}/dismiss` | Settings control | Dismiss failed/uncertain work and release its queue |
| `POST /api/shutdown` | CLI `stop` | Gracefully stop the receiver; optional `{"only_if_idle":true}` rejects pending work |

`slack_assignment_save` replaces the profile's rules and configuration, while omitted `session_id` preserves its current fixed binding when the adapter is unchanged. To clear it explicitly, send `session_id: ""` and `reset_session: true`. The optional `acknowledge_silent` boolean defaults to true and is preserved when omitted on an edit. A no-op save preserves pending deliveries. Material changes cancel them; changing adapter or scope clears automatic session mappings. A changed adapter also clears an inherited fixed ID unless a nonempty target is explicitly supplied. Resetting/replacing a fixed session clears its old thread participation. Switching Slack identities clears all bindings and pauses profiles, including after disconnecting an older installation. `GET /api/state` includes each profile's `session_count` and its latest 100 automatic bindings in `sessions`. Its `deliveries` includes the newest 60 records and up to 60 of the oldest unresolved failures, ordered newest first. A delivery with `reaction: "thumbsup"` used a silent acknowledgment; `done` means success and `skipped` with an error means it could not be added.

Secrets are set only through the authenticated connection/settings API. Returned profiles omit Slack credentials and harness bearer tokens. Slack posts, public hosting, and harness session APIs are not fabricated by the MCP bridge.
