# Instance proxy (`/api/instances/*`)

*Since v3.25.0 ([noetl/gateway#71](https://github.com/noetl/gateway/pull/71), which replaced [#66](https://github.com/noetl/gateway/pull/66)). Build plan item 9, [noetl/ai-meta#544](https://github.com/noetl/ai-meta/issues/544).*

The instance proxy lets a NoETL **instance** outside the cluster (a laptop, an edge box, another cluster) register, discover and hand off work with the control plane through the gateway, with `noetl instance … --server https://<gateway>`. It passes eight instance routes through to noetl-server at the identical path.

**Off unless `GATEWAY_INSTANCE_PROXY` is `on`, `true` or `1`** (trimmed, case-insensitive). Unset, empty, `off`, `false` or `0`: nothing is mounted. Any other value is a **startup error**. It is not mounted in scoped-app mode; `GATEWAY_INSTANCE_PROXY=on` there logs a warning and is ignored. The flag and limits are still parsed at startup in scoped-app mode, so a bad value still stops startup.

Code: [`src/instance_proxy.rs`](https://github.com/noetl/gateway/blob/main/src/instance_proxy.rs).

## Routes

**POST only**, exactly these eight paths:

| Route | Forwarded to |
|---|---|
| `POST /api/instances/register` | `{NOETL_BASE_URL}/api/instances/register` |
| `POST /api/instances/deregister` | same path on the server |
| `POST /api/instances/discover` | same path on the server |
| `POST /api/instances/enroll` | same path on the server |
| `POST /api/instances/inbox` | same path on the server |
| `POST /api/instances/tasks/submit` | same path on the server |
| `POST /api/instances/tasks/result` | same path on the server |
| `POST /api/instances/tasks/status` | same path on the server |

- Another method on one of these paths gets **405** (a CORS preflight `OPTIONS` is answered by the gateway's CORS layer instead).
- Any other path under `/api/instances/` (trailing slash, encoded separators, `..`) is not matched and is not mounted, so it gets 404.
- The operator routes (`/api/runtime/instances*`: listing instances, minting enrollment tokens, revoking) are **never** exposed here; they stay behind the server's internal-token gate.
- The query string is **not** forwarded.
- Upstream is always the configured NoETL base URL (`noetl.base_url`, overridden by `NOETL_BASE_URL`); no shard routing.

## No gateway auth, by design

These callers are instances, not users. Each body is an **ML-DSA-87 signed envelope** that the server verifies (signature, trust or enrollment, audience, clock skew, one-time nonce). The routes sit outside the gateway's auth middleware, and the gateway forwards **no credentials**: only `content-type` reaches the server. Every other request header (including `authorization`, cookies and `x-*`) is dropped. If the request has no `content-type`, the gateway sends `application/json`.

## Limits and order of checks

Order: per-IP rate check → in-flight permits → read the body → reserve a total slot → forward → relay. A step that refuses answers without charging the later steps. Every permit and reservation is released on every exit path, including a client disconnect.

| Limit | Env var | Default | When refused |
|---|---|---|---|
| Requests per client IP (or IPv6 /64) per rolling hour | `GATEWAY_INSTANCE_IP_PER_HOUR` | 3600 | 429 `rate_limited` + `Retry-After` |
| All requests per rolling hour (charged only for accepted requests, below) | `GATEWAY_INSTANCE_TOTAL_PER_HOUR` | 60000 | 429 `rate_limited` + `Retry-After` |
| Requests handled at once, all keys | `GATEWAY_INSTANCE_MAX_INFLIGHT` | 128 | 429 `rate_limited` + `Retry-After: 1`, nothing charged |
| Requests handled at once per key | `GATEWAY_INSTANCE_IP_MAX_INFLIGHT` | 4 | 429 `rate_limited` + `Retry-After: 1`, nothing charged |

All four must be positive integers; `0` or a non-numeric value is a startup error, and so are a `GATEWAY_INSTANCE_MAX_INFLIGHT` above the semaphore maximum and a `GATEWAY_INSTANCE_IP_MAX_INFLIGHT` above 2³²−1. An empty value means the default. These are checked only when `GATEWAY_INSTANCE_PROXY` is on; with it on, a `GATEWAY_CLIENT_IP_HEADER` that is not a valid header name is also a startup error.

For scale: one instance that heartbeats and long-polls uses about 400 requests an hour.

- **Per-IP.** Charged up front for every request that also gets its in-flight permits. IPv4 is keyed by the full address (IPv4-mapped IPv6 counts as IPv4); IPv6 by its /64 prefix, so rotating inside one /64 buys no fresh buckets. The counter uses 61 one-minute sub-windows, so a hit counts for between 60 and 61 minutes: no key is admitted more than its limit in any 60 minutes. `Retry-After` is the time until the oldest counted minute leaves that span.
- **Per-IP table.** At most 20 000 keys. Idle keys are swept at most once per 30 s. When the table is still full, a new key is **not** refused: a tenth of the keys is evicted, lowest count first, then least recently seen. Keys with a request in flight are never evicted. An evicted key only loses its own (low) count, and the total limit still backstops it.
- **Total.** Reserved atomically once the body has arrived, right before forwarding, so a slow body never holds a total slot. It is **charged only when the server answered with a status below 400 and that answer is relayed**; any other outcome (4xx, 5xx, 3xx, unreachable, oversized or failed upstream responses, or a cancelled request) releases it. So junk or rejected traffic cannot use up the shared total; its own per-IP limit bounds it.
- **Limiter clock** is monotonic (seconds since the proxy started), so wall-clock steps cannot stretch windows.

## Request and response limits

| Limit | Value | Answer |
|---|---|---|
| Request body size | 2 MiB (counted as the body streams in, with or without `content-length`) | 413 `payload_too_large` |
| Request body deadline | the whole body within 5 s | 408 `request_timeout` |
| Other body read failure | — | 400 `bad_request_body` |
| Upstream timeout | 35 s (above the server's 25 s inbox long-poll) | 502 `upstream_unreachable` (or `upstream_read_failed` if it expires while the response body is read) |
| Upstream response size | 4 MiB | 502 `upstream_too_large` |
| Upstream read failure | — | 502 `upstream_read_failed` |

Any body failure (408, 413, 400) charges the source **10 extra per-IP hits** (never past its limit), so a slow-loris source burns its own quota within a few dozen attempts.

The proxy's own errors (429, 408, 413, 400, 502 and the 5xx body replacement) are JSON `{"error":"<code>"}` with `cache-control: no-store`.

## Upstream answers

| Upstream | Relayed as |
|---|---|
| 2xx or 4xx | Status and body unchanged; only `content-type` of the upstream headers is kept |
| 5xx | Same 5xx status, body replaced by `{"error":"upstream_error"}`. The upstream body is not read; only status and route are logged |
| 3xx | 502 `upstream_redirect` (redirects are never followed, `location` is not relayed) |
| Unreachable / timeout before the response arrives | 502 `upstream_unreachable` |
| Response could not be built from the upstream answer | 502 `bad_upstream_response` |

Relayed responses also get `cache-control: no-store` and `x-content-type-options: nosniff`.

## Deployment notes

- **Best-effort, per pod.** All limits are in process and every pod counts on its own, so N replicas allow up to N× each limit. A distributed attacker with many source IPs (or /64s) can use up per-pod caps. A public deployment **must** also have edge protection in front (CDN/WAF/load-balancer rate limiting and connection limits).
- **Client IP.** The per-IP key comes from `GATEWAY_CLIENT_IP_HEADER` (last list entry, as for [guest sessions](guest-sessions)), but only if that value parses as an IP address; anything else falls back to the socket peer. With the header set, the gateway must only be reachable through a trusted proxy that sets or overwrites it, otherwise a client picks its own bucket. With it unset, every caller behind a proxy shares the proxy's socket-peer bucket, and a startup warning says so. In prod `GATEWAY_CLIENT_IP_HEADER=cf-connecting-ip` is already set, and Cloudflare always sets that header (see [Guest sessions](guest-sessions#prod-2026-10-20)).
- **Memory.** Each in-flight request buffers at most a 2 MiB request plus a 4 MiB response, and buffer growth by doubling can double the capacity held, so budget up to **12 MiB per in-flight request**: `GATEWAY_INSTANCE_MAX_INFLIGHT` × 12 MiB (about 1.5 GiB at the default 128); one key at most 4 × 12 MiB = 48 MiB. Size the global cap from the pod's memory limit (budget ÷ 12 MiB, e.g. 512 MiB → 42).
- **Timeouts.** 5 s to receive the body, 35 s for the upstream call. A proxy or load balancer in front of the gateway must allow at least the 35 s (the inbox long-poll is 25 s) plus the body read.

## Configuration

| Var | Default | What |
|---|---|---|
| `GATEWAY_INSTANCE_PROXY` | unset (off) | `on` / `true` / `1` mount the eight routes; unset, empty, `off` / `false` / `0` leave them off; any other value is a startup error (trimmed, case-insensitive). Not mounted in scoped-app mode (values still validated at startup). |
| `GATEWAY_INSTANCE_IP_PER_HOUR` | `3600` | Per client IP (IPv6: per /64) per rolling hour. |
| `GATEWAY_INSTANCE_TOTAL_PER_HOUR` | `60000` | All accepted requests per rolling hour, per pod. |
| `GATEWAY_INSTANCE_MAX_INFLIGHT` | `128` | Requests handled at once, all keys. |
| `GATEWAY_INSTANCE_IP_MAX_INFLIGHT` | `4` | Requests handled at once per key. |
| `GATEWAY_CLIENT_IP_HEADER` | unset | Trusted client-IP header for the per-IP key (shared with guest sessions). |

## Related

- [Configuration](configuration) · [Deployment specification](deployment-specification) · [Guest sessions](guest-sessions)
