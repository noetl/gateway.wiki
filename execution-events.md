# Execution events (`GET /events/executions/{execution_id}`)

*Since v3.26.0 ([#75](https://github.com/noetl/gateway/pull/75), for [noetl/gui#15](https://github.com/noetl/gui/issues/15)).*

A live, **ownership-checked** Server-Sent Events stream of **one** execution's
lifecycle, **with step results**. The session-wide [`GET /events`](sse-events)
channel routes by a caller-chosen `client_id`, and its `playbook/state` frames
carry no `result`. Its lifecycle frames only reach browsers whose run was
started through GraphQL `executePlaybook` or `rerunExecution` with a
`clientId`, which records the pending request that routes them. This route is
scoped to a single execution and authorized on the execution itself, so it can
carry `result`. For admin sessions it also works for runs started another way,
such as the GUI run dialog's REST `POST /noetl/execute` (see the note under
[Client example](#client-example-gui-run-dialog-noetlgui15)).

Source: [`src/execution_stream.rs`](https://github.com/noetl/gateway/blob/main/src/execution_stream.rs).
Mounted only in **standard** mode (not in scoped-app mode). The route is
mounted outside the auth middleware (a browser `EventSource` cannot set
headers); authentication and the ownership check run inside the handler.

## Request

```
GET /events/executions/{execution_id}
GET /events/executions/{execution_id}?session_token=<gateway_session_token>
GET /events/executions/{execution_id}?after=<event_id>
```

`execution_id` must be a positive decimal integer (at most `i64::MAX`);
anything else is `400`.

### Session token

The sources are tried in this order:

- A non-empty, non-blank `?session_token=` wins. An empty or blank query token
  is ignored, and the headers and cookie are tried next.
- Otherwise the first header source that is *present* is used, even if its
  value is empty (a header value that is not valid ASCII is skipped): `Authorization: Bearer …` (only when the header starts with
  `Bearer `), else `X-Session-Token`, else the `session_token` cookie. A
  present but empty header token does **not** fall through to the next
  source; it ends as `401 missing authentication token`.


The token is resolved exactly as `auth_middleware` does (shared
`resolve_user`): a guest token in guest mode is verified locally, `GATEWAY_AUTH_BYPASS`
accepts any other token, otherwise the session cache, then the auth backend.
The query form exists for browser `EventSource`, which cannot send headers.

### Access

- **Admin** sessions may stream any execution.
- **Regular users and guest sessions** may stream only an execution that the
  same user (or the same guest session) started, as recorded in the
  `ExecutionOwners` store when the gateway started it on their behalf
  (GraphQL `executePlaybook` / rerun, MCP `tools/call`, agents `send`).
  Guest ownership is matched by guest id.
- With `GATEWAY_AUTH_BYPASS` on, every non-guest session counts as admin.
- Owner records expire after `NOETL_KV_EXECUTION_OWNER_TTL_SECS` (default
  86400 s, 24 h); after that a non-admin owner gets `404`, like the owner-only
  proxy routes.

## Errors

Every refusal from the handler is a plain JSON response `{"error": "<message>"}`, sent
**before** any stream starts (an `EventSource` does not retry a non-200
response). Refusals and streams carry `Cache-Control: no-store` and
`Referrer-Policy: no-referrer`.

| Status | When | `error` |
|---|---|---|
| 400 | `execution_id` is not a positive decimal integer, the path parameter cannot be extracted (for example invalid percent-encoding), or the query string is malformed. A missing or extra path segment does not match the route and gets the router's plain 404 | `invalid execution id` / `invalid query` |
| 401 | no session token, or an invalid/expired one | `missing authentication token` / `invalid or expired session` |
| 404 | for a **non-admin** caller, the execution is not owned by the caller, or unknown (deliberately indistinguishable). Admins skip the ownership check, so an admin gets a stream (200) for any valid id, even one that does not exist | `execution not found` |
| 429 | too many concurrent streams for this session (8) or this pod (1024); carries `Retry-After: 5` | `too many execution streams` |
| 503 | the session cannot be verified (session backend failed), or ownership cannot be verified (no owner store, lookup failed, or a malformed owner record); details are logged, not returned | `session cannot be verified` / `execution ownership cannot be verified` |

## Stream

A successful response is `text/event-stream`, with `X-Accel-Buffering: no`.
Frames are JSON-RPC 2.0 notifications in `data`.

| SSE `event` | SSE `id` | Sent when |
|---|---|---|
| `playbook/state` | the event's `event_id`, when known | For each forwarded lifecycle event of this execution: `step.exit`, `playbook.completed`, `playbook.failed`, `playbook.cancelled` (the underscore spellings `playbook_completed` etc. are normalized to the dotted form). Other event types, including `calendar.event.touched`, are not sent here. |
| `stream/end` | none | The stream is finished: after a terminal frame (`reason: "terminal"`) or at the 30-minute lifetime cap (`reason: "expired"`). The gateway closes the stream after it; the client must `close()` its `EventSource`, or the browser reconnects. |
| `ping` | none | Heartbeat, every `GATEWAY_HEARTBEAT_INTERVAL_SECS` (code default 30 s). |

### `playbook/state`

```
id: 12
event: playbook/state
data: {"jsonrpc":"2.0","method":"playbook/state","params":{"execution_id":"900","event_id":"12","event_type":"playbook.completed","step_name":null,"status":"completed","at":"2026-12-12T10:00:00Z","result":{"data":"final"},"result_truncated":false,"error":null}}
```

| `params` field | Meaning |
|---|---|
| `execution_id` | String (the server emits it as a JSON integer; numeric and string ids give the same frame). |
| `event_id` | String, or `null` when the event has none. Also sent as the SSE `id` (an id containing CR, LF or NUL is dropped entirely: `params.event_id` is `null` and the frame has no SSE `id`). |
| `event_type` | `step.exit`, `playbook.completed`, `playbook.failed` or `playbook.cancelled`. |
| `step_name` | Step name (`step_name`, `node_name`, …), or `null`. |
| `status` | The event's `status`; if absent: `completed` / `failed` / `cancelled` for the terminal types, `running` for `step.exit`. |
| `at` | `at`, `timestamp`, `created_at` or `createdAt`; if absent, the gateway's current time. |
| `result` | The event's `result` for **`step.exit` and `playbook.completed` only**; `null` for `playbook.failed` and `playbook.cancelled`, and `null` when absent. |
| `result_truncated` | `true` when a `step.exit` or `playbook.completed` `result` was larger than 64 KiB serialized: `result` is then `null` (dropped whole, never cut). Always `false` for `playbook.failed` and `playbook.cancelled`. |
| `error` | Error text (a string, or an object's `message` string), cut to 2 KiB on a character boundary; `null` when absent or blank. |

`event_id`, `step_name`, `status` and `at` are each capped at 256 bytes.
The event's `context`, `meta` and `worker_id` are **never** forwarded: the
frame is built from an allowlist of fields.

### `stream/end`

```json
{"jsonrpc":"2.0","method":"stream/end","params":{"execution_id":"900","reason":"terminal"}}
```

- `terminal`: sent after a terminal `playbook/state`, or after the cached
  snapshot when the resume point already names the cached terminal frame
  (a cached `step.exit` with a different id is still sent first).
- `expired`: the stream reached its 30-minute lifetime
  (`MAX_STREAM_LIFETIME`). Frames still queued for the stream at that point
  are discarded. Reconnect (with `Last-Event-ID`) or fall back to polling.

### `ping`

```json
{"jsonrpc":"2.0","method":"ping","params":{}}
```

## Replay and resume

- On connect, the pod sends its cached **latest `step.exit`** and **terminal**
  frame for the execution first (in that order), then live frames. This closes
  the race where the run finishes before the client connects: a client that
  connects after the end still gets the terminal frame, then `stream/end`.
- The cache is per pod and in memory: up to 512 executions, 10 minutes, and
  32 MiB of serialized frames (oldest executions evicted first).
- `Last-Event-ID` (sent automatically by `EventSource` on reconnect) or
  `?after=<event_id>` sets a resume point; the header wins. It only seeds
  de-duplication: a frame **with that `event_id`** is not sent again. The header
  is chosen before the blank check (a header that is not valid ASCII is
  ignored and `?after=` is used), so a present but blank `Last-Event-ID`
  means no resume point, even if `?after=` is given. If the
  resume point names the cached terminal frame, that frame is skipped but
  `stream/end` (`reason: "terminal"`) is still sent, and a cached
  `step.exit` with a different id is still replayed. Each stream also
  remembers the last 128 delivered ids to avoid repeats within the stream.
  Frames without an `event_id` are always delivered.
- If this pod has no cache entry for the execution (none cached in the last
  10 minutes, measured from when this pod last cached one of its events, or
  evicted), there is nothing to replay, but the client is still subscribed:
  later frames for a still-running execution are delivered live. Only if the
  execution has already finished does the stream then send only `ping` until
  the 30-minute cap, followed by `stream/end` (`reason: "expired"`). Clients
  should fetch
  the execution's state once (for example `GET /noetl/executions/{id}`) when
  they connect.

## Limits

All limits are compile-time constants (not configurable) and **per pod**.

| Limit | Value |
|---|---|
| Concurrent streams per session, per pod | 8 |
| Concurrent streams per pod | 1024 |
| Stream lifetime | 30 min |
| Frames queued per subscriber | 16 |
| Queued bytes across all subscribers, per pod | 64 MiB |
| `result` | 64 KiB serialized |
| `error` | 2 KiB |
| `event_id` / `step_name` / `status` / `at` | 256 bytes each |
| Replay cache | 512 executions, 10 min, 32 MiB |

When a subscriber's queue is full, or the pod's queued-bytes budget is
reached, **non-terminal** frames are dropped for that subscriber. A
**terminal** frame that does not fit detaches the subscriber: its stream
delivers the frames already queued, then that terminal frame and
`stream/end` (`reason: "terminal"`), unless the 30-minute lifetime expires
first, in which case it ends with `stream/end` (`reason: "expired"`).

## Multiple pods

Every pod reads the whole EHDB lifecycle feed, so a client may connect to any
pod, and a reconnect may land on a different pod; each pod keeps its own
replay cache, fed by the same events. Stream limits and caches are per pod and
not shared.

## Query-string token

`?session_token=` puts the session token in the URL, which can end up in
access logs of proxies and load balancers in front of the gateway. The
response sets `Referrer-Policy: no-referrer` and `Cache-Control: no-store`,
which limits leaking through `Referer` and caches, but not URL logging.
Non-browser clients can use `Authorization: Bearer`, `X-Session-Token` or the
`session_token` cookie instead.

## Client example (GUI run dialog, noetl/gui#15)

```typescript
// After POST /noetl/execute returned { execution_id }.
const es = new EventSource(
  `${gateway}/events/executions/${encodeURIComponent(executionId)}?session_token=${encodeURIComponent(token)}`,
);

es.addEventListener('playbook/state', ev => {
  const p = JSON.parse(ev.data).params;
  // p.event_type: step.exit | playbook.completed | playbook.failed | playbook.cancelled
  // p.result is set for step.exit and playbook.completed (null if p.result_truncated)
  renderState(p);
});

es.addEventListener('stream/end', ev => {
  const { reason } = JSON.parse(ev.data).params;
  es.close();                       // otherwise the browser reconnects
  if (reason === 'expired') pollExecution(executionId);
});

es.onerror = () => {
  // A refusal (400/401/404/429/503) is not retried by EventSource: readyState is CLOSED.
  if (es.readyState === EventSource.CLOSED) { es.close(); pollExecution(executionId); }
};
```

Keep polling as the fallback (older gateways, refusals, direct mode). The GUI's
[`noetl/gui` v1.16.0](https://github.com/noetl/gui/releases/tag/v1.16.0)
(PR #61) follows run results over this stream and re-fetches the execution (through the gateway's `GET /noetl/executions/{id}`)
on each `playbook/state` frame.

Note for non-admin clients: a run started through the proxied REST
`POST /noetl/execute` is not recorded in `ExecutionOwners` (only GraphQL
`executePlaybook`/rerun, MCP `tools/call` and agents `send` record owners),
and non-admin sessions cannot call `POST /noetl/execute` through the proxy
(403). Admin sessions can stream any execution, which is how the GUI run
dialog uses this route.

## Runtime contract

`GET /api/runtime/contract` lists
`GET /events/executions/{execution_id}?session_token=...` under
`routes.public` and describes this route in an `execution_stream` block
(standard mode only); `contract_version` is `2026-12-12` since v3.26.0. See
[`GET /api/runtime/contract`](runtime-contract).

## Related

- [SSE events](sse-events) — the session-wide `GET /events` channel and its v3.26.0 changes.
- [`GET /api/runtime/contract`](runtime-contract)
