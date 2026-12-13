# Configuration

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


Environment variables and runtime configuration for
`noetl-gateway`. The
[`env.example`](https://github.com/noetl/gateway/blob/main/env.example)
file in the repo is the authoritative reference; this page
groups variables by concern and explains each one.

## Application

| Var | Default | What |
|---|---|---|
| `ROUTER_PORT` | `8090` | TCP port the gateway listens on. |
| `APP_BIND` | (axum default) | Bind address. Override to `0.0.0.0` to expose externally; leave unset for default. |
| `APP_WORKERS` | (tokio default) | Worker thread count. Leave unset unless tuning. |
| `LOG_FORMAT` | `text` | `text` or `json`. Use `json` in production for log aggregation. |
| `LOG_LEVEL` | `debug` | `debug` / `info` / `warn` / `error`. Use `info` or `warn` in production. |

## NoETL connection

| Var | Default | What |
|---|---|---|
| `NOETL_BASE_URL` | `http://localhost:8082` | noetl-server HTTP base. The gateway proxies authenticated `/noetl/*` requests here and dispatches playbook executions via `/api/execute`. **When the [shard map](#noetl-shard-map-phase-f-r3a) is empty (the default), every request goes here** — current single-replica behavior, unchanged. |
| `NOETL_TIMEOUT_SECS` | `120` | Request timeout for outbound calls to noetl-server. |
| `AUTH_PLAYBOOK_TIMEOUT_SECS` | `60` | How long the gateway waits for the auth0_login playbook callback before returning a timeout error. Tuned up from 12 during the 2026-05-24 incident. |

### NoETL shard map (Phase F R3a)

The `noetl.shards` config field is the gateway-side counterpart of [noetl-server's `ShardConfig`](https://github.com/noetl/server/wiki/sharding-design) (server v2.11.0+).  When populated, the gateway routes requests carrying an `execution_id` in the path (`/noetl/executions/{id}/...`, `/noetl/vars/{id}/...`) to the matching shard's `base_url` using `hash(execution_id) % N` consistent with the server-side `shard_for()`.  Empty by default — no behavior change from pre-R3a single-replica deployments.

Configured as a TOML array in the gateway config file (not yet exposed as an env var; see [Phase F sharding design](https://github.com/noetl/server/wiki/sharding-design)):

```toml
[[noetl.shards]]
shard_index = 0
base_url = "http://noetl-server-0.noetl.svc.cluster.local:8082"

[[noetl.shards]]
shard_index = 1
base_url = "http://noetl-server-1.noetl.svc.cluster.local:8082"
```

Constraints (enforced at startup; gateway panics on a bad shard map rather than silently mis-route):

- Indices MUST be contiguous from `0` to `N-1`.
- No duplicates.
- No holes.

**Routes covered** (path-param `execution_id`, R3a):

- `GET /noetl/executions/{id}` and `/noetl/executions/{id}/...` (status, cancel, finalize, events/stream)
- `GET / POST / DELETE /noetl/vars/{execution_id}` and `/noetl/vars/{execution_id}/...`

**Routes covered** (body-param `execution_id`, R3a-2):

- `POST /noetl/events` — gateway parses the JSON body, extracts the top-level `execution_id` field, routes to the matching shard.  Accepts both string (the noetl-server wire shape) and number encodings.
- `POST /noetl/events/batch` — same body shape; same extraction path.

**Routes NOT covered** (fall back to `NOETL_BASE_URL`):

- `POST /noetl/execute` — server mints the `execution_id`; pre-routing is impossible.  The gateway forwards to the default upstream; the server's response carries the freshly-minted `execution_id` for subsequent requests.
- `GET /noetl/commands/{event_id}` — `event_id` is not an `execution_id`; needs a DB lookup.  **R3b** or later.
- `POST /noetl/catalog/*`, `/noetl/credentials/*`, `/noetl/keychain/*`, `/noetl/worker/pool/*` — cluster-wide tables per the [sharding-design](https://github.com/noetl/server/wiki/sharding-design); any shard's replica answers, so the default upstream is correct.

**Hash function**: `twox_hash::XxHash64` with fixed seed `0`, applied to the little-endian byte encoding of the `i64` `execution_id`.  **Wire contract**: gateway's `src/sharding.rs::shard_for` MUST produce the same output as `noetl-server`'s `src/sharding.rs::shard_for` for every input.  Both implementations pin the same `(eid, N) → shard` expected values in their unit tests.  Extracting a shared `noetl-sharding` crate to the noetl/cli workspace is a deferred follow-up (R3.5 / Phase G).

### Diagnostic endpoint (Phase F R3b-2)

Added in noetl-gateway v3.2.0 ([noetl/gateway#25](https://github.com/noetl/gateway/issues/25)).  Twin of noetl-server's `GET /api/runtime/shard-info` (R3b-1).  Public, deterministic, no auth gate.

```
GET /sharding/preview?execution_id=<i64>&shard_count=<u32>
```

Computes locally via the gateway's own `shard_for()` — **NOT a proxy passthrough**.  The point of the R3b drift-guard is that both sides compute independently so the integration test (R3b-3, ops repo) can verify they agree.

Response shape (mirrors the server's R3b-1 shape with `source: "noetl-gateway"`):

```json
{
  "execution_id": 320816801799737344,
  "shard_count": 4,
  "shard_index": 2,
  "source": "noetl-gateway",
  "hash_function": "twox_hash::XxHash64",
  "seed": 0
}
```

Validation:

- `execution_id` parses as `i64`; non-numeric → 400.
- `shard_count` is required, range `1..=1024`; 0 or > 1024 → 400.

**Wire contract**: the `shard_index` field MUST equal the noetl-server twin's response for every input.  The R3b-3 integration test in noetl/ops POSTs to both and asserts equality across a battery of `(execution_id, N)` pairs.

The endpoint sits OUTSIDE the `/noetl/*` proxy catchall and OUTSIDE the auth middleware — it's a local-compute diagnostic, intentionally cheap and reachable from internal-network probes.

## EHDB KV + events feed

| Variable | Default | Notes |
| :-- | :-- | :-- |
| `NOETL_KV_ADDR` | — | **Required.** The events writer's KV face (e.g. `noetl-cmdbus-writer-0.noetl.svc.cluster.local:9107`). Backs the session cache and the request store. Empty → **startup error**. |
| `NOETL_EVENT_FEED_ADDR` | — | **Required.** The events writer's SSE face (`…:9105`), the execution-lifecycle source. Empty → **startup error**. |
| `NOETL_KV_SESSION_BUCKET` | `sessions` | Logical bucket for the session cache (was `NATS_SESSION_BUCKET`). |
| `NOETL_KV_SESSION_TTL_SECS` | `300` | Session cache TTL (was `NATS_SESSION_CACHE_TTL_SECS`). |
| `NOETL_KV_REQUEST_BUCKET` | `requests` | Logical bucket for the request store (was `NATS_REQUEST_BUCKET`). |
| `NOETL_KV_REQUEST_TTL_SECS` | `1800` | Request TTL (was `NATS_REQUEST_TTL_SECS`). |
| `NOETL_KV_EXECUTION_OWNER_BUCKET` | `execution_owners` | Logical bucket recording which user (by `user_id`) or guest session (by guest id) started each execution; used by the owner-only proxy routes and the [execution stream](execution-events). |
| `NOETL_KV_EXECUTION_OWNER_TTL_SECS` | `86400` | How long an execution-owner record lives. |
| `NOETL_KV_CALLBACK_ID_PREFIX` | `noetl.callbacks` | The in-process callback registry's id namespace. No longer a subject — nothing subscribes. |

The two stores fail **differently on purpose**. The request store's `put`
propagates its error and its address is probed at startup, because a lost
request is a lost SSE route. The session cache only warns on a failed write —
it falls through to the authoritative Postgres lookup — but `invalidate`
propagates, because a stale cached session outliving its logout is a security
problem, not a performance one.


## Database (gateway's own state)

The gateway holds session state in its own Postgres database
(separate concern from noetl-server's event log). Fields:

| Var | Default | What |
|---|---|---|
| `POSTGRES_HOST` | `localhost` | |
| `POSTGRES_PORT` | `54321` | |
| `POSTGRES_USER` | `demo` | |
| `POSTGRES_PASSWORD` | `demo` | Override in production via k8s Secret. |
| `POSTGRES_DATABASE` | `demo_noetl` | |
| `DATABASE_URL` | derived | Used by `sqlx` migrations; set explicitly only when running migrations or running the build with `sqlx::query!` macros. |
| `SQLGEN_MODEL_OUTPUT_FOLDER` | `./src/models/` | Dev-tooling path; not used at runtime. |
| `SQLGEN_MODEL_FOLDER` | `./src/models/` | Dev-tooling path; not used at runtime. |
| `SQLGEN_MIGRATION_OUTPUT` | `./migrations` | Dev-tooling path; not used at runtime. |

The gateway database is the gateway's runtime. Per the
[secrets-and-credentials rule](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md),
its credentials live with the gateway pod, not in the NoETL
keychain.

## Auth0 (for the auth0_login playbook the gateway dispatches)

The gateway itself does not embed Auth0 client secrets — the
verification happens inside the noetl-server-dispatched
playbook. The gateway only needs the public Auth0 tenant
identifiers to verify the JWT issuer and audience claims
match. These are passed to it via the auth middleware config;
exact env names depend on the auth subcrate version. Check
[`src/auth/`](https://github.com/noetl/gateway/tree/main/src/auth)
in your deployed version.

## Synchronous auth fast-path

Both are **set to `true` on the gateway in shastaratech prod** and were
undocumented here until 2026-08-05.

| Var | Default | What |
|---|---|---|
| `NOETL_AUTH_SYNC` | `false` | Validates the session and performs login **in-process** instead of dispatching a playbook through the drive. This is the [noetl/ai-meta#168](https://github.com/noetl/ai-meta/issues/168) fast-path that took login from ~7.9s to ~0.4s. |
| `NOETL_AUTHZ_SYNC` | `false` | The same treatment for the authorization check. |

> ⚠ **Both accept only the exact strings `"true"` or `"1"`.** The parse is
> `map(|v| v == "true" || v == "1").unwrap_or(false)` — no trimming, no case
> folding. So `"TRUE"`, `"True"`, `" true"`, `"yes"` and `"on"` all evaluate to
> **false**, silently, and login quietly reverts to the slow drive-dispatched
> path. This differs from the worker, where the same conceptual flags accept
> `1`/`true`/`yes`/`on` case-insensitively — so a value copied between
> components can change meaning.

For contrast, `NOETL_EVENT_FEED_ADDR` and `NOETL_KV_ADDR` (above) **refuse to
start** with an explicit message when empty. The gateway is the one NoETL
component that fails loudly on missing bus configuration; the server and worker
equivalents fall back to a quiet default. Worth knowing which kind of silence
you are dealing with when a flag "has no effect".

## Guest sessions (v3.16.0+)

Off unless `GATEWAY_GUEST_PLAYBOOKS` is set. See [Guest sessions](guest-sessions).

| Var | Default | What |
|---|---|---|
| `GATEWAY_GUEST_PLAYBOOKS` | unset | CSV of catalog paths a guest may execute. Unset/blank = off. |
| `GATEWAY_GUEST_TOKEN_KEY` | — | HMAC key, ≥ 32 bytes. Required with playbooks (startup error otherwise). |
| `GATEWAY_GUEST_TOKEN_KEY_FILE` | — | Instead: a file holding the key (mounted secret). Both set = error. |
| `GATEWAY_GUEST_TTL_SECS` | `3600` | Guest session lifetime (min 60). |
| `GATEWAY_GUEST_RUNS_PER_HOUR` | `20` | Executions per guest. |
| `GATEWAY_GUEST_IP_RUNS_PER_HOUR` | `60` | Guest executions per client IP. |
| `GATEWAY_GUEST_IP_SESSIONS_PER_HOUR` | `20` | Guest mints per client IP. |
| `GATEWAY_GUEST_TOTAL_RUNS_PER_HOUR` | `600` | All guest executions (per pod). |
| `GATEWAY_GUEST_PLAYBOOK_LIMITS` | unset | v3.18.0 ([#62](https://github.com/noetl/gateway/pull/62)). `path=per_guest/per_ip/total,...`: a listed guest playbook counts only against its own three hourly limits, not the shared guest buckets. Each path must be in `GATEWAY_GUEST_PLAYBOOKS`, at most once; bad entries refuse to start. See [Guest sessions](guest-sessions#per-playbook-guest-limits-v3180). |
| `GATEWAY_CLIENT_IP_HEADER` | unset | Trusted client-IP header (last list entry); unset = TCP peer. |

## Opt-in surfaces (v3.20.0+)

All four are off by default; a gateway without them behaves as before. None
is mounted in scoped-app mode. Note the two different flag parsers.

| Var | Default | What |
|---|---|---|
| `GATEWAY_PUBLIC_DSL` | unset (off) | Mounts the unauthenticated, read-only [public DSL routes](public-dsl) (v3.20.0). `on` / `true` / `1` enable (trimmed, case-insensitive); unset, empty, `off` / `false` / `0` disable; **any other value is a startup error.** |
| `GATEWAY_PUBLIC_DSL_IP_PER_HOUR` | `1200` | Public DSL requests per client IP per hour, per gateway process (pod) (uses `GATEWAY_CLIENT_IP_HEADER`). |
| `GATEWAY_PUBLIC_DSL_TOTAL_PER_HOUR` | `12000` | All public DSL requests per hour, per gateway process (pod). |
| `GATEWAY_MCP_PROXY` | unset (off) | Mounts the [MCP proxy](mcp-proxy) on `/noetl/mcp` (v3.21.0). Enabled **only by the exact string `true`**. Unset: generic proxy (admins forwarded, authenticated non-admins 403; no/invalid token: 401 from the auth middleware). |
| `GATEWAY_AGENTS_PROXY` | unset (off) | Mounts the [agents proxy](agents-proxy) on `/noetl/agents/*` (v3.22.0). Enabled **only by the exact string `true`**. Unset: generic proxy (admins forwarded, authenticated non-admins 403; no/invalid token: 401 from the auth middleware). |
| `GATEWAY_INSTANCE_PROXY` | unset (off) | Mounts the [instance proxy](instance-proxy) on eight `POST /api/instances/*` routes (v3.25.0). `on` / `true` / `1` enable; unset, empty, `off` / `false` / `0` disable; any other value is a startup error (trimmed, case-insensitive). |
| `GATEWAY_INSTANCE_IP_PER_HOUR` | `3600` | Instance requests per client IP (IPv6: per /64) per rolling hour, per pod. `0` or non-numeric: startup error; empty: default. |
| `GATEWAY_INSTANCE_TOTAL_PER_HOUR` | `60000` | Accepted instance requests per rolling hour, per pod. `0` or non-numeric: startup error; empty: default. |
| `GATEWAY_INSTANCE_MAX_INFLIGHT` | `128` | Instance requests handled at once, all keys. Budget up to 12 MiB each. `0`, non-numeric or too large: startup error; empty: default. |
| `GATEWAY_INSTANCE_IP_MAX_INFLIGHT` | `4` | Instance requests handled at once per key. `0`, non-numeric or above 2³²−1: startup error; empty: default. |

The limits are parsed only when `GATEWAY_INSTANCE_PROXY` is on. With it on, a `GATEWAY_CLIENT_IP_HEADER` that is not a valid header name is also a startup error.

## Per-playbook limits for signed-in users (v3.19.0)

Off unless `GATEWAY_USER_PLAYBOOK_LIMITS` is set ([#63](https://github.com/noetl/gateway/pull/63)). Code: [`src/user_limits.rs`](https://github.com/noetl/gateway/blob/main/src/user_limits.rs); in-repo reference: [`docs/user-playbook-limits.md`](https://github.com/noetl/gateway/blob/main/docs/user-playbook-limits.md).

| Var | Default | What |
|---|---|---|
| `GATEWAY_USER_PLAYBOOK_LIMITS` | unset (off) | `path=per_user/total,...`: how often one signed-in user, and all signed-in users together, may start each listed playbook per rolling hour, per gateway pod. Each path at most once; a malformed entry or a duplicate refuses to start. |

- Checked in GraphQL `executePlaybook`, after authorization and after the guest limit check. A refusal is the guests' GraphQL error `Too many requests; try again later` with `extensions {code: "RATE_LIMITED", retryAfter}` (seconds); the start never reaches NoETL.
- Signed-in, non-admin users only. Guests keep the guest limits; **admins are never limited**. Unlisted playbooks are not limited here.
- Not applied on the [MCP proxy](mcp-proxy) or [agents proxy](agents-proxy) routes, which call only the guest run limits.
- In memory per gateway pod, so N replicas allow up to N× each limit.

Example:

```
GATEWAY_USER_PLAYBOOK_LIMITS=shastaranch/chats/inbox=40/1200,shastaranch/chats/mine=20/400,shastaranch/contact/submit=10/200
```

## SSE

| Var | Default | What |
|---|---|---|
| `GATEWAY_HEARTBEAT_INTERVAL_SECS` | `30` | How often `ping` frames are sent over `/events` and the [per-execution stream](execution-events). The code default is 30 s (`TransportConfig::default`). Separately, `/events` sends an SSE comment keep-alive (`: ping`) every 15 s, hard-coded. |
| `GATEWAY_CONNECTION_TIMEOUT_SECS` | `300` | Idle timeout for an SSE connection. |

The per-execution stream [`GET /events/executions/{execution_id}`](execution-events) (v3.26.0) sends `ping` on the same `GATEWAY_HEARTBEAT_INTERVAL_SECS` interval. Its other limits (8 streams per session and 1024 per pod, 30 min lifetime, 64 KiB `result`, 2 KiB `error`, 64 MiB queued bytes per pod) and the `/events` connection caps (16 per session, 4096 per pod) are compile-time constants, not configuration. Ownership of an execution is kept for `NOETL_KV_EXECUTION_OWNER_TTL_SECS` (default 86400).

## Production overrides (typical)

A minimal set of overrides for a GKE deployment:

```env
LOG_FORMAT=json
LOG_LEVEL=info
ROUTER_PORT=8080
NOETL_BASE_URL=http://noetl.noetl.svc.cluster.local:8082
POSTGRES_HOST=pgbouncer.postgres.svc.cluster.local
POSTGRES_PORT=5432
POSTGRES_DATABASE=gateway
GATEWAY_HEARTBEAT_INTERVAL_SECS=15
AUTH_PLAYBOOK_TIMEOUT_SECS=60
```

Note: `GATEWAY_FIRESTORE_*` env vars were removed in **v2.12.0**.
The gateway no longer carries a Firestore subscription subsystem.
See [Subscriptions](subscriptions) for the historical reference.

Postgres password comes from a k8s Secret
mounted as env, not from the ConfigMap.

## What does not go in env

For pushback discipline (per
[secrets-and-credentials rule](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)):

- Third-party API tokens that playbooks need (OpenAI,
  Anthropic, Duffel, Amadeus, etc.) — these live in the
  NoETL keychain.
- Tenant database DSNs that playbooks use — keychain.
- OAuth client secrets used by playbook steps — keychain.

The gateway's env only carries the gateway's own runtime
credentials (Postgres) and the public Auth0 tenant
identifiers.

## Related

- [Deployment](deployment) — GKE / Helm wiring of these vars.
- [SSE events](sse-events) — the heartbeat env in context, and the
  `FORWARDED_EVENT_TYPES` allowlist (including `calendar.event.touched`).
- [Subscriptions](subscriptions) — the `GATEWAY_FIRESTORE_*` env group
  (removed in v2.12.0; historical reference).
