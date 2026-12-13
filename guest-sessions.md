# Guest sessions

*Since v3.16.0 ([noetl/gateway#59](https://github.com/noetl/gateway/pull/59); spec noetl/ai-meta `specs/active/2026-10-19-gateway-guest-sessions`, umbrella noetl/ai-meta#484).*

Opt-in: signed-out visitors of a public site run an operator-chosen list of playbooks through the normal `executePlaybook` → SSE / polling flow, without an Auth0 login. Off unless `GATEWAY_GUEST_PLAYBOOKS` and a signing key are set; a gateway without them behaves exactly as before (`POST /api/auth/guest` is not mounted). Scoped-app mode never mounts it.

Code: [`src/guest.rs`](https://github.com/noetl/gateway/blob/main/src/guest.rs) (token, limits, mint route), the guest branch in [`src/auth/middleware.rs`](https://github.com/noetl/gateway/blob/main/src/auth/middleware.rs) and [`src/sse.rs`](https://github.com/noetl/gateway/blob/main/src/sse.rs), guest rules in [`src/authorization.rs`](https://github.com/noetl/gateway/blob/main/src/authorization.rs). In-repo reference: [`docs/guest-sessions.md`](https://github.com/noetl/gateway/blob/main/docs/guest-sessions.md).

## Flow

```
browser ──POST /api/auth/guest──────────────▶ gateway   (per-IP mint limit; 429 + Retry-After)
        ◀─{status:"guest", session_token:"ng1.…", guest_id, expires_at}
browser ──GET /events?session_token=ng1.…───▶ gateway   (token verified locally)
browser ──POST /graphql executePlaybook─────▶ gateway   (guest list only; identity guard; run limits)
                                               └─▶ noetl-server /api/execute
playbook ─POST /api/internal/callback/async─▶ gateway ──SSE playbook/result──▶ browser
browser ──GET /noetl/executions/{id}────────▶ gateway   (only executions this guest started)
```

## The token

`ng1.<base64url {gid, exp}>.<base64url HMAC-SHA256>` over `ng1.<payload>` with the gateway's key. Nothing is stored: the middleware and `/events` verify it locally and never touch the session cache or the NoETL auth API. Revoking every guest = rotating the key.

## What a guest may do

A guest is a `UserContext { user_id: 0, email: "", auth0_sub: None, roles: [], guest: Some({id, ip}) }`:

| | Guest |
|---|---|
| Admin | Never, even under `GATEWAY_AUTH_BYPASS` or with an `admin` role. |
| `executePlaybook` | Only `GATEWAY_GUEST_PLAYBOOKS`, kind `playbook`. Not the regular-user list. |
| Identity | None. `bind_identity` refuses a non-null `uid`/`user_uid`; send `null` (an empty string counts as a claim). |
| Proxy | `GET executions/{id}` and `POST executions/{id}/cancel` for its own executions (`ExecutionOwner.guest_id`); everything else 403/404. |
| [Execution stream](execution-events) (v3.26.0) | `GET /events/executions/{execution_id}` for its own executions (`ExecutionOwner.guest_id`); another guest's or user's execution, or an unknown one, is 404. |
| `rerunExecution`, `proxyRequest` | Refused (admin only). |

## Limits

In memory, per pod, per rolling hour. Over a limit `executePlaybook` fails with `extensions {code: "RATE_LIMITED", retryAfter}`; the mint route returns `429` + `Retry-After`. Refused calls don't count.

| Var | Default |
|---|---|
| `GATEWAY_GUEST_RUNS_PER_HOUR` (per guest) | 20 |
| `GATEWAY_GUEST_IP_RUNS_PER_HOUR` | 60 |
| `GATEWAY_GUEST_IP_SESSIONS_PER_HOUR` (mints) | 20 |
| `GATEWAY_GUEST_TOTAL_RUNS_PER_HOUR` | 600 |

### Per-playbook guest limits (v3.18.0)

`GATEWAY_GUEST_PLAYBOOK_LIMITS=path=per_guest/per_ip/total,...` gives a listed guest playbook its own three hourly limits. A guest run of that playbook counts only against those (keys `run:{playbook}:g:{guest}`, `run:{playbook}:ip:{ip}`, `run:{playbook}:all`), never against the shared `GATEWAY_GUEST_RUNS_PER_HOUR` / `GATEWAY_GUEST_IP_RUNS_PER_HOUR` / `GATEWAY_GUEST_TOTAL_RUNS_PER_HOUR` buckets. So a cheap status poll can't use up the budget of the playbook a visitor actually talks to, and vice versa ([#62](https://github.com/noetl/gateway/pull/62)).

- Each path must be in `GATEWAY_GUEST_PLAYBOOKS`, and listed at most once. A malformed entry, an unlisted path or a duplicate refuses to start.
- Unset: behaviour is unchanged (the shared buckets).
- Applies wherever a guest run is admitted: GraphQL `executePlaybook`, MCP `tools/call` ([MCP proxy](mcp-proxy); since v3.22.1) and agents `send` ([agents proxy](agents-proxy); since v3.22.0). At v3.18.0 only `executePlaybook` admitted guest runs.
- Same scope as the shared limits: in memory, per pod, per rolling hour.
- Refusal is the same as for the shared limits: `executePlaybook` fails with `extensions {code: "RATE_LIMITED", retryAfter}`; MCP `tools/call` returns HTTP 429 with `Retry-After` and JSON-RPC error `-32000` with `data.retryAfter`; agents `send` returns 429 with `Retry-After`.

The client IP is `GATEWAY_CLIENT_IP_HEADER` (from a list, the **last** entry: the one the trusted proxy appended) or the TCP peer. Per-IP limits are only as reliable as that header: if the load balancer accepts traffic that bypasses the proxy, a client can send it. The per-guest and total caps hold regardless. N replicas allow up to N× each limit.

## Prod (2026-10-20)

`GATEWAY_GUEST_PLAYBOOKS=shastaranch/concierge/turn`, `GATEWAY_CLIENT_IP_HEADER=cf-connecting-ip`, key from Secret Manager `gateway-guest-token-key` via a Secrets Store CSI volume (`GATEWAY_GUEST_TOKEN_KEY_FILE=/var/secrets/guest/key`). Manifests: [noetl/ops#340](https://github.com/noetl/ops/pull/340).

**Per-IP limits are reliable in prod** (since 2026-10-20, noetl/ai-meta#487, [noetl/ops#341](https://github.com/noetl/ops/pull/341)). The only public path to the gateway is the Cloudflare Tunnel (`cloudflare/noetl-gke-gateway-tunnel` → `gateway.gateway.svc.cluster.local:80`), so `cf-connecting-ip` is always set by Cloudflare. The gateway Service is `ClusterIP`. The old public LoadBalancer (`34.132.30.16`), where a client could bypass Cloudflare and forge the header, has been removed. Inside the cluster, NetworkPolicy `gateway/gateway-ingress` (since 2026-10-20, noetl/ai-meta#488, [noetl/ops#342](https://github.com/noetl/ops/pull/342)) lets only these namespaces reach the gateway pods:
- `cloudflare` (the tunnel)
- `noetl` (worker callbacks, server)
- `gke-gmp-system` (metrics)
- `gateway`

Pods anywhere else can't connect, so they can't forge `cf-connecting-ip` either. A new in-cluster caller needs a rule in `ci/manifests/gateway/networkpolicy.yaml`.

## Validation

`cargo test --all-targets`: unit tests in `guest.rs` / `authorization.rs` and end-to-end `guest_routes_tests.rs` (real middleware, GraphQL, proxy, mock NoETL). Kind: 16/16 smoke checks (mint, SSE, execute, result over SSE, own/foreign poll and cancel, denied routes, identity, tamper, both limits; off → 404) — see noetl/ai-meta#484.
