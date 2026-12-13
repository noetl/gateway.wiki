# SSE events

> **NATS is fully removed from the gateway (2026-08-01).**
> There is no NATS client, callback listener or KV. Both stores are on the
> **EHDB KV** face and the lifecycle feed is the **EHDB SSE** face:
>
> - `NOETL_KV_ADDR` — the events writer's KV face (`:9107`). Backs the session
>   cache **and** the request store.
> - `NOETL_EVENT_FEED_ADDR` — the events writer's SSE face (`:9105`).
>
> **Both are required.** An empty value is a **startup error**, not a fallback —
> there is nothing left to fall back to, and a gateway that starts without them
> serves an SPA that silently receives nothing. The request store routes *every*
> SSE message.
>
> The `NatsConfig` block was **renamed `KvConfig`**: its bucket names and TTLs
> were always EHDB KV settings, not NATS ones. Env overrides moved with it
> (`NATS_SESSION_BUCKET` → `NOETL_KV_SESSION_BUCKET`, etc.); defaults are
> unchanged. The `noetl.callbacks.>` subject is gone — callbacks deliver over
> `POST /api/internal/callback`
> ([noetl/ai-meta#213](https://github.com/noetl/ai-meta/issues/213)).
>
> Recovery path: the DR IaC in
> [`playbooks/211-t3-events-migration/nats-dr/`](https://github.com/noetl/ai-meta/tree/main/playbooks/211-t3-events-migration/nats-dr).
> See [noetl/ai-meta#212](https://github.com/noetl/ai-meta/issues/212) and
> [#220](https://github.com/noetl/ai-meta/issues/220).
>
> **Scope: the internal bus.** NoETL's own command bus, event bus and KV store
> no longer speak NATS. This says nothing about the **`nats` tool kind**, which
> is a supported user-facing integration for business-logic data and messaging
> against the *user's own* broker — one of several such kinds alongside
> `postgres`, `duckdb`, `http` and the object stores. It runs in the worker from
> the separate `noetl-tools` crate and was untouched by this removal. EHDB is
> internal transient infrastructure and is never exposed as a user store.


The gateway exposes a Server-Sent Events channel at
`GET /events`. Authenticated clients use it as a push surface
for execution lifecycle, callback results, and live data
subscriptions.

Source: [`src/sse.rs`](https://github.com/noetl/gateway/blob/main/src/sse.rs),
[`src/connection_hub.rs`](https://github.com/noetl/gateway/blob/main/src/connection_hub.rs).

## Opening the channel

```
GET /events?session_token=<gateway_session_token>&client_id=<optional_existing_client_id>
```

- `session_token` is required. The gateway validates it
  against the session cache (and falls back to the database
  for cache misses). Invalid or expired sessions are rejected
  with 401.
- `client_id` is optional. Pass an existing one to reattach to
  a previous client identity after a reconnect; omit to get a
  fresh one. The gateway returns the chosen `client_id` in
  the init frame so the client can store it for the
  reconnect path.

Response is an SSE stream with `Content-Type:
text/event-stream`. Standard EventSource semantics apply.

## Frame catalog

| Frame name | Direction | Payload sketch | Sent when |
|---|---|---|---|
| `message` (init) | server → client | `{ result: { clientId } }` | Once, immediately after connection. |
| `ping` | server → client | `{ heartbeat: true, t: <unix_ms> }` | Periodic. Defaults from `GATEWAY_HEARTBEAT_INTERVAL_SECS`. |
| `playbook/result` | server → client | `{ requestId, executionId, status, data, error? }` | A playbook posted a final callback to `/api/internal/callback`. |
| `playbook/progress` | server → client | `{ requestId, executionId, step?, message? }` | A playbook posted to `/api/internal/progress`. |
| `playbook/state` | server → client | `{ execution_id, event_type, step_name?, status?, at }` | The NATS bridge observed an execution lifecycle event matching `FORWARDED_EVENT_TYPES`. **Added in v2.11.0.** |

Clients filter frames by SSE event name on the `EventSource`
instance:

```typescript
const es = new EventSource(`${gateway}/events?session_token=${token}`);
es.addEventListener('message',         ev => /* init / heartbeat */);
es.addEventListener('playbook/result', ev => handlePlaybookResult(JSON.parse(ev.data)));
es.addEventListener('playbook/state',  ev => handlePlaybookState(JSON.parse(ev.data)));
```

## Forwarded event types

The `playbook/state` frame only fires for execution lifecycle events
whose `event_type` appears in the `FORWARDED_EVENT_TYPES` allowlist
([`src/playbook_state.rs`](https://github.com/noetl/gateway/blob/main/src/playbook_state.rs)).

Current allowlist (as of **v2.12.0**):

| Event type | Emitted by | Meaning |
|---|---|---|
| `step.exit` | NoETL worker | A playbook step completed (success or failure). |
| `playbook.completed` | NoETL server | A playbook execution finished successfully. |
| `playbook.failed` | NoETL server | A playbook execution ended in failure. |
| `calendar.event.touched` | `itinerary-planner.yaml` | The orchestrator wrote a calendar event. **Added in v2.12.0.** |

`calendar.event.touched` is a domain event emitted by the travel
itinerary-planner orchestrator inside the NoETL event log (one per
calendar event written). The gateway NATS bridge picks it up and
forwards it as a `playbook/state` frame to the originating SSE client.

The travel SPA's `calendarSubscription.ts` listens for this event to
refresh the `CalendarView` widget without waiting for the coarser
`playbook.completed` signal. `playbook.completed` is kept as a fallback
for turns that do not write calendar events.

## Frame schemas

### `message` (init)

```json
{
  "jsonrpc": "2.0",
  "id": "<request_id_or_null>",
  "result": { "clientId": "<assigned_client_id>" }
}
```

The init frame is the first event a client receives. The
`clientId` is what GraphQL `executePlaybook` mutations pass as
their callback-routing identifier. Store it for the lifetime
of the SSE connection; pass it back in the URL on reconnect.

### `ping`

```json
{ "heartbeat": true, "t": 1779600000000 }
```

Keeps intermediaries (Cloudflare Tunnel, browsers) from
dropping the idle connection. Interval is configurable via
`GATEWAY_HEARTBEAT_INTERVAL_SECS` (default 30s, see
[Configuration](configuration)).

### `playbook/result`

Emitted when a playbook the client started via
`executePlaybook` (and any callback path that routes through
`/api/internal/callback*`) has produced a result.

```json
{
  "requestId": "<uuid>",
  "executionId": "<noetl_execution_id>",
  "status": "ok | error",
  "data": { /* playbook-specific result shape */ },
  "error": null
}
```

Note: the playbook itself must post to
`/api/internal/callback{,async}` for this frame to fire. The
itinerary-planner playbook in the travel SPA does not; the
auth0_login playbook does.

### `playbook/progress`

```json
{
  "requestId": "<uuid>",
  "executionId": "<noetl_execution_id>",
  "step": "<step_name>",
  "message": "<human readable progress note>"
}
```

Emitted when a playbook posts to `/api/internal/progress`. Not
all playbooks emit these. The travel SPA currently does not
consume them (worth doing in a future round to surface "what
the playbook is currently doing" in the UI).

### `playbook/state` (v2.11.0)

```json
{
  "execution_id": "<noetl_execution_id>",
  "event_type": "step.exit | playbook.completed | playbook.failed",
  "step_name": "<step name, if applicable>",
  "status": "<status from the event log>",
  "at": "2026-05-24T18:42:00.123Z"
}
```

This frame is the **push channel for execution lifecycle**.
The gateway subscribes to NATS subjects under
`playbooks.executions.<execution_id>.*` (prefix from
`NATS_UPDATES_SUBJECT_PREFIX`) and forwards relevant frames to
the originating client.

A SPA awaiting completion of an execution it started can use
`playbook/state` instead of polling
`/api/executions/{id}` repeatedly. The travel SPA migrated to
this in [travel#50](https://github.com/noetl/travel/pull/50).

## Reconnection

EventSource transparently reconnects on transient errors.
When a client reconnects:

1. The client reuses its stored `client_id` in the
   reconnect URL.
2. The gateway re-registers the connection under the same
   `client_id`.
3. `RequestStore::get_by_client` returns the in-flight
   requests for this client, and the gateway re-attaches the
   callback routing.

## Tests

Gateway SSE behavior is covered in
[`src/sse.rs`](https://github.com/noetl/gateway/blob/main/src/sse.rs)'s
unit tests and exercised end-to-end against a mock SSE client
in the v2.11.0 PR. SPA-side coverage lives in
[`src/api/noetlClient.test.ts`](https://github.com/noetl/travel/blob/main/src/api/noetlClient.test.ts).

## Changes in v3.26.0

[#75](https://github.com/noetl/gateway/pull/75) added the separate
[per-execution stream](execution-events)
`GET /events/executions/{execution_id}` and changed `/events` as follows.
The `/events` frame payloads are unchanged.

- **Numeric `execution_id` from the feed.** The server's feed emits
  `execution_id` as a JSON integer. The gateway's message builder only read
  strings, so every real feed event was dropped and feed-driven
  `playbook/state` on `/events` never fired. `execution_id` / `executionId`
  now accept an integer or a non-blank string (the generic `id` fallback stays
  string-only), and the step name is also read from `node_name`. The legacy
  frame still carries only `execution_id`, `event_type`, `step_name`,
  `status`, `at`. Side effect: `/events` clients can now receive a second
  terminal frame for an execution (from the feed, in addition to the
  callback's synthetic one).
- **Feed delivery off the feed loop.** Legacy delivery runs in its own task
  behind a bounded queue (256 messages) that holds only the compact client
  message, and only while this pod has `/events` clients. When the queue is
  full, non-terminal messages are dropped; terminal
  (`playbook.completed` / `playbook.failed`) messages are held (latest per
  execution, up to 4096 executions). The delivery task delivers the held
  terminals directly, without going through the queue, after each queued
  message and whenever it is woken (on a held terminal, or at least every
  second), so a held terminal can be delivered while the queue is still full
  and can arrive ahead of older non-terminal messages still in the queue.
- **`client_id` bound to its session.** A requested `client_id` is reused only
  if it is not held by a live connection of another session, and has no
  unexpired carried-over messages from another session. Otherwise the gateway
  assigns a fresh `client_id`, which the init frame returns in
  `result.clientId`; clients should always store the `clientId` from init.
  Callbacks, progress and feed events for a pending request go only to a
  connection of the session that made the request (a request record with no
  stored session, from before sessions were recorded, skips this check), and
  the init frame's `pendingRequests` lists only that session's requests.
- **Ordered delivery and carry-over on reconnect.** Each connection has a
  bounded channel (256 messages). Init is sent first; messages carried over
  from the same session's previous connection with the same `client_id`, then
  anything sent since, follow in order. When a connection ends, its
  undelivered *undroppable* messages (terminal `playbook/state`,
  `playbook/result`, responses) are kept for up to 10 minutes (at most 1024
  client ids) and delivered after init when the same session reconnects with
  the same `client_id`. Droppable messages (`ping`, `playbook/progress`,
  non-terminal `playbook/state`) are not carried over. A newer connection with
  the same `client_id` (same session) ends the older one and takes over its
  undelivered messages.
- **Slow clients.** When the 256-message channel is full, undroppable
  messages are held per connection, and still reported delivered, while the
  connection's undelivered messages (queued plus held) number fewer than
  256 + 16. The next undroppable message is still kept, in order, but is
  reported not delivered (a callback keeps its request), and the connection
  is told to end so the client reconnects and receives the carried-over
  messages. The connection is not ended while its backlog is carried-over
  messages from its previous connection that it is still reading. Up to 16
  such extra messages are kept past the accepted ones; beyond that, an
  undroppable message is not kept and is lost for that client. The channel
  and held queues are bounded by message count, not bytes.
- **Callback ordering.** A callback's synthetic terminal `playbook/state` and
  its `playbook/result` are delivered as one ordered pair to one connection of
  the requesting session; the callback counts as delivered only if both were,
  otherwise it answers 202 and keeps the request for a retry or reconnect.
- **Connection caps.** At most 16 concurrent `/events` connections per session
  token and 4096 per pod. Over a cap, `/events` answers HTTP `429` with
  `Retry-After: 5` and `{"error": "too many /events connections for this
  session (max 16)"}` (or `... this pod (max 4096)`) before opening a stream.
  A browser `EventSource` treats a non-200 response as a fatal failure and
  does **not** reconnect, so clients should handle the error and retry
  themselves (or fall back to polling).

## Related

- [Architecture](architecture) — how the SSE channel fits the
  module map.
- [Execution events](execution-events) — the per-execution stream
  `GET /events/executions/{execution_id}` (v3.26.0).
- [Subscriptions](subscriptions) — the Firestore subscription
  subsystem (removed in v2.12.0; historical reference).
- Consumer reference:
  [travel wiki / gateway integration](https://github.com/noetl/travel/wiki/gateway-integration).
