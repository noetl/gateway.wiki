# Public DSL routes (`/noetl/api/dsl/*`)

*Since v3.20.0 ([noetl/gateway#64](https://github.com/noetl/gateway/pull/64); ai-meta RFC dsl-knowledge-base, ADR `2026-11-07-dsl-kb-live-upstream-gated`, step 3).*

A public, read-only route that lets noetl.ai reach the server's DSL knowledge base. **Off by default:** nothing is mounted unless `GATEWAY_PUBLIC_DSL` is on, so a gateway without it behaves exactly as before (`/noetl/api/dsl/*` stays behind the authenticated proxy). Scoped-app mode never mounts it.

Code: [`src/dsl_public.rs`](https://github.com/noetl/gateway/blob/main/src/dsl_public.rs) (mounted in [`src/main.rs`](https://github.com/noetl/gateway/blob/main/src/main.rs)).

## Routes

Exactly four paths. Any other `/noetl/...` path, including `/noetl/api/dsl/<other>`, stays on the authenticated proxy.

| Gateway | Server |
|---|---|
| `GET /noetl/api/dsl/version` | `/api/dsl/version` |
| `GET /noetl/api/dsl/schema` | `/api/dsl/schema` |
| `GET /noetl/api/dsl/tools` | `/api/dsl/tools` |
| `POST /noetl/api/dsl/validate` | `/api/dsl/validate` |

The server routes are stateless: they describe the grammar and parse a document. `validate` never registers or runs anything.

## No auth, no credentials forwarded

Only `accept`, `if-none-match` and (for POST) `content-type` reach the server. Cookies, `authorization` and `x-*` headers are dropped. From the reply, the status, body, `content-type`, `etag` and `cache-control` come back.

## Limits and errors

| Condition | Answer |
|---|---|
| Over the per-IP or total hourly limit | `429` `rate_limited`, with `Retry-After` |
| POST body over 256 KiB | `413` `payload_too_large`; never sent to the server |
| Server unreachable | `502` `upstream_unreachable` |

Rate limits are per client IP and in total, per hour, held in memory per gateway process (pod), so N replicas allow up to N× each limit. They use the same sliding-window limiter as [guest sessions](guest-sessions) and the same trusted client-IP header (`GATEWAY_CLIENT_IP_HEADER`).

## Configuration

| Var | Default | What |
|---|---|---|
| `GATEWAY_PUBLIC_DSL` | unset (off) | `on` / `true` / `1` enables (trimmed, case-insensitive). Unset, empty, `off`, `false`, `0` = off. **Any other value is a startup error.** |
| `GATEWAY_PUBLIC_DSL_IP_PER_HOUR` | `1200` | Requests per client IP per hour. Read only when `GATEWAY_PUBLIC_DSL` is enabled (ignored when off); blank = default. When enabled, a nonblank non-integer is a startup error. |
| `GATEWAY_PUBLIC_DSL_TOTAL_PER_HOUR` | `12000` | All requests per hour. Read only when `GATEWAY_PUBLIC_DSL` is enabled (ignored when off); blank = default. When enabled, a nonblank non-integer is a startup error. |
| `GATEWAY_CLIENT_IP_HEADER` | unset | Shared with guest sessions: trusted client-IP header; unset = TCP peer. |

## Related

- [Configuration](configuration) · [Guest sessions](guest-sessions)
