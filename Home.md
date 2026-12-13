# NoETL Gateway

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


`noetl-gateway` is the Rust API gateway that sits between
clients (browsers, CLIs, partner integrations) and the NoETL
runtime (noetl-server + worker pool + NATS + Postgres). It is
the gatekeeper: it authenticates callers, fans out SSE pushes,
proxies playbook invocations, and routes subscription events.
It does not execute tools, run MCP servers, or touch domain
databases itself.

## What the gateway owns

| Concern | Where in this repo |
|---|---|
| Authentication (Auth0 → gateway session) | [`src/auth/`](https://github.com/noetl/gateway/tree/main/src/auth) |
| [Guest sessions](guest-sessions) `POST /api/auth/guest` (opt-in, signed-out visitors, allowlisted playbooks, rate limits) | [`src/guest.rs`](https://github.com/noetl/gateway/blob/main/src/guest.rs) |
| GraphQL `executePlaybook` | [`src/graphql/`](https://github.com/noetl/gateway/tree/main/src/graphql) |
| SSE channel at `GET /events` | [`src/sse.rs`](https://github.com/noetl/gateway/blob/main/src/sse.rs), [`src/connection_hub.rs`](https://github.com/noetl/gateway/blob/main/src/connection_hub.rs) |
| [Per-execution SSE stream](execution-events) `GET /events/executions/{execution_id}` (v3.26.0, ownership-checked, with step results) | [`src/execution_stream.rs`](https://github.com/noetl/gateway/blob/main/src/execution_stream.rs) |
| [Runtime contract](runtime-contract) `GET /api/runtime/contract` (public; refreshed in v3.25.1) | [`src/runtime_contract.rs`](https://github.com/noetl/gateway/blob/main/src/runtime_contract.rs) |
| `/api/internal/callback*` callback receiver | [`src/callbacks.rs`](https://github.com/noetl/gateway/blob/main/src/callbacks.rs) |
| [Push ingress](push-ingress) `POST /ingress/{listener}` (webhook / Pub-Sub push: verify → forward) | [`src/ingress/`](https://github.com/noetl/gateway/tree/main/src/ingress) |
| `playbook/state` NATS bridge + `FORWARDED_EVENT_TYPES` allowlist | [`src/playbook_state.rs`](https://github.com/noetl/gateway/blob/main/src/playbook_state.rs) |
| `RequestStore` (NATS K/V) for in-flight requests | [`src/request_store.rs`](https://github.com/noetl/gateway/blob/main/src/request_store.rs) |
| [Public DSL routes](public-dsl) `/noetl/api/dsl/*` (opt-in, unauthenticated, read-only) | [`src/dsl_public.rs`](https://github.com/noetl/gateway/blob/main/src/dsl_public.rs) |
| [MCP proxy](mcp-proxy) `/noetl/mcp` (opt-in, per-user MCP authorization) | [`src/mcp_proxy.rs`](https://github.com/noetl/gateway/blob/main/src/mcp_proxy.rs) |
| [Agents proxy](agents-proxy) `/noetl/agents/*` (opt-in, per-user agent authorization) | [`src/agents_proxy.rs`](https://github.com/noetl/gateway/blob/main/src/agents_proxy.rs) |
| [Instance proxy](instance-proxy) `POST /api/instances/{register,deregister,discover,enroll,inbox,tasks/{submit,result,status}}` (opt-in, no gateway auth, signed envelopes verified by the server) | [`src/instance_proxy.rs`](https://github.com/noetl/gateway/blob/main/src/instance_proxy.rs) |
| Proxy to noetl-server (`/noetl/*`) | [`src/proxy.rs`](https://github.com/noetl/gateway/blob/main/src/proxy.rs) |
| Session cache | [`src/session_cache.rs`](https://github.com/noetl/gateway/blob/main/src/session_cache.rs) |

## What the gateway does not own

For pushback discipline:

- **Domain data.** The gateway never opens a connection to a
  business database on behalf of a client. Tenant data flows
  through playbooks; the gateway routes the request and
  forwards the result.
- **Tool execution.** Tools (`python`, `postgres`, `nats`,
  `agent`, `http`) run on the worker pool. The gateway
  dispatches; it does not execute.
- **MCP server hosting.** MCP servers are playbooks in the
  NoETL catalog. The gateway routes requests; the worker pool
  runs the playbook.
- **Long-lived agent processes.** No persistent per-tenant
  agent infra. See the
  [Ephemeral Blueprints](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)
  architecture doc.

## Pages

| Page | What |
|---|---|
| [Architecture](architecture) | Module map, request flow, where the gateway fits in the NoETL stack. |
| [SSE events](sse-events) | The `GET /events` channel, all SSE frame families and their schemas, and the v3.26.0 `/events` changes. |
| [Execution events](execution-events) | The ownership-checked `GET /events/executions/{execution_id}` stream (v3.26.0): auth, errors, frames, replay, limits, client example. |
| [Runtime contract](runtime-contract) | `GET /api/runtime/contract`: fields, modes, route lists and drift-guard tests (v3.25.1, v3.26.0). |
| [Guest sessions](guest-sessions) | Opt-in anonymous sessions for allowlisted public playbooks: token, rules, rate limits, prod config. |
| [Public DSL routes](public-dsl) | Opt-in (`GATEWAY_PUBLIC_DSL`), unauthenticated, rate-limited read-only DSL knowledge-base routes under `/noetl/api/dsl/*`. |
| [MCP proxy](mcp-proxy) | Opt-in (`GATEWAY_MCP_PROXY`) `/noetl/mcp` with per-user `tools/list` filtering, `tools/call` authorization and guest run limits. |
| [Agents proxy](agents-proxy) | Opt-in (`GATEWAY_AGENTS_PROXY`) `/noetl/agents/*` with per-user cards, send authorization and owner-only tasks. |
| [Instance proxy](instance-proxy) | Opt-in (`GATEWAY_INSTANCE_PROXY`) passthrough of eight `POST /api/instances/*` routes for NoETL instances outside the cluster, with per-IP/total and in-flight limits. |
| [Subscriptions](subscriptions) | Firestore subscription subsystem (removed in v2.12.0). Historical reference. |
| [Configuration](configuration) | Environment variables, secrets, defaults. |
| [Deployment](deployment) | Docker image, GKE manifests, Helm chart wiring. |
| [Continuous Integration](continuous-integration) | The PR gate: build/test `--all-targets`, clippy gating with no allow-list, and why the toolchain pin matters. |

## Cross-references

- Architecture principle:
  [Ephemeral Blueprints + Compute-Data Boundary](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)
- NoETL runtime: [noetl wiki](https://github.com/noetl/noetl/wiki)
- Helm chart and GKE install:
  [ops wiki](https://github.com/noetl/ops/wiki)
- Reference SPA consuming this gateway:
  [travel wiki](https://github.com/noetl/travel/wiki)

## Releases

Latest: **[v3.26.0](https://github.com/noetl/gateway/releases/tag/v3.26.0)**
(2026-12-12, 10:13 PM PT) — new ownership-checked per-execution SSE stream
`GET /events/executions/{execution_id}` with step results, for the GUI run
dialog's result panel ([#75](https://github.com/noetl/gateway/pull/75),
[noetl/gui#15](https://github.com/noetl/gui/issues/15)). Also: the EHDB feed's
numeric `execution_id` is now parsed, so feed-driven `playbook/state` on
`/events` is delivered; a `/events` `client_id` is bound to its session;
undelivered terminal/result messages are carried over on reconnect; `/events` connections are
capped (429 + `Retry-After`); `contract_version` `2026-12-12`. See
[Execution events](execution-events) and
[SSE events](sse-events#changes-in-v3260).

Earlier: **[v3.25.1](https://github.com/noetl/gateway/releases/tag/v3.25.1)**
(2026-12-11, 10:49 PM PT) — `GET /api/runtime/contract` refreshed to match the
mounted routes, methods and auth modes (mode, surfaces, unconfigured routes,
session cookie, `/noetl/*` authorization, direct API mapping; `contract_version`
`2026-12-11`), with drift-guard tests
([#74](https://github.com/noetl/gateway/pull/74),
[#5](https://github.com/noetl/gateway/issues/5)). See
[Runtime contract](runtime-contract).

Earlier: **[v3.25.0](https://github.com/noetl/gateway/releases/tag/v3.25.0)**
(2026-12-10, 10:38 AM PT) — public passthrough of eight `POST /api/instances/*`
routes for NoETL instances outside the cluster, behind `GATEWAY_INSTANCE_PROXY`
(off by default), with per-IP and total hourly limits, in-flight caps, a 2 MiB /
5 s body limit and upstream response limits
([#71](https://github.com/noetl/gateway/pull/71), replacing
[#66](https://github.com/noetl/gateway/pull/66)). See [Instance proxy](instance-proxy).

Earlier: **[v3.24.0](https://github.com/noetl/gateway/releases/tag/v3.24.0)**
(2026-12-10, 10:33 AM PT) — opt-in Stripe event-ID dedupe for
`stripe_signature` (`dedup_event_id`, `dedup_window_secs`), kept in the shared
EHDB KV bucket `ingress_dedupe`
([#73](https://github.com/noetl/gateway/pull/73)). It stays off until noetl/server
passes `dedup_event_id` (and optionally `dedup_window_secs`) through;
separately, noetl/worker must add `ingress_dedupe` to `KV_BUCKETS`, or expired
markers are never reclaimed. See [Push ingress](push-ingress#stripe-event-id-dedupe-v3240).

Earlier: **[v3.23.1](https://github.com/noetl/gateway/releases/tag/v3.23.1)**
(2026-12-10, 10:26 AM PT) — ingress config errors no longer include the server's
response body, and `VerifyConfig`'s `Debug` prints the secret as `<redacted>`
([#72](https://github.com/noetl/gateway/pull/72)). See
[Push ingress](push-ingress#secret-redaction-in-config-errors-and-logs-v3231).

Earlier: **[v3.23.0](https://github.com/noetl/gateway/releases/tag/v3.23.0)**
(2026-12-05, 12:01 PM PT) — push-ingress verify type `stripe_signature` for
Stripe webhooks: `t=…,v1=…` header, HMAC-SHA256 over `"{t}.{raw_body}"`,
every `v1` checked, `tolerance_secs` window (default 300). The forwarded
envelope now also scrubs the scheme's default signature header
([#69](https://github.com/noetl/gateway/pull/69); server half
[server#601](https://github.com/noetl/server/pull/601)). See
[Push ingress](push-ingress#stripe_signature-v3230).

Earlier: **[v3.22.2](https://github.com/noetl/gateway/releases/tag/v3.22.2)**
(2026-11-30, 10:17 AM PT) — `UserInfo.user_id` and the session pipeline
(`UserContext`, cached/validated session, ownership, rate-limit admission)
are `i64`, matching [server#607](https://github.com/noetl/server/pull/607) /
server v3.165.4 ([#70](https://github.com/noetl/gateway/pull/70),
[server#546](https://github.com/noetl/server/issues/546)). `user_id` in REST
auth JSON may be a number or a stringified number. It is not a GraphQL field;
if it is added later, GraphQL `Int` is 32-bit and would be the wrong type.
**Released, not deployed** with the server fix; prod server is still v3.165.2.

Earlier in this series:

- **[v3.22.1](https://github.com/noetl/gateway/releases/tag/v3.22.1)** (2026-11-11) — a guest MCP `tools/call` counts against the guest run limits ([#68](https://github.com/noetl/gateway/pull/68)). See [MCP proxy](mcp-proxy).
- **[v3.22.0](https://github.com/noetl/gateway/releases/tag/v3.22.0)** (2026-11-11) — `/noetl/agents` with per-user cards, send authorization and owner-only tasks, behind `GATEWAY_AGENTS_PROXY` ([#67](https://github.com/noetl/gateway/pull/67)). See [Agents proxy](agents-proxy).
- **[v3.21.0](https://github.com/noetl/gateway/releases/tag/v3.21.0)** (2026-11-09) — `/noetl/mcp` with per-user `tools/list` and `tools/call` authorization, behind `GATEWAY_MCP_PROXY` ([#65](https://github.com/noetl/gateway/pull/65)).
- **[v3.20.0](https://github.com/noetl/gateway/releases/tag/v3.20.0)** (2026-11-08) — public read-only DSL KB routes behind `GATEWAY_PUBLIC_DSL`, off by default ([#64](https://github.com/noetl/gateway/pull/64)). See [Public DSL routes](public-dsl).
- **[v3.19.0](https://github.com/noetl/gateway/releases/tag/v3.19.0)** (2026-10-27) — per-playbook rate limits for signed-in, non-admin users via `GATEWAY_USER_PLAYBOOK_LIMITS` ([#63](https://github.com/noetl/gateway/pull/63)). See [Configuration](configuration#per-playbook-limits-for-signed-in-users-v3190).
- **[v3.18.0](https://github.com/noetl/gateway/releases/tag/v3.18.0)** (2026-10-26) — per-playbook guest rate limits via `GATEWAY_GUEST_PLAYBOOK_LIMITS` ([#62](https://github.com/noetl/gateway/pull/62)). See [Guest sessions](guest-sessions#per-playbook-guest-limits-v3180).

See [CHANGELOG.md](https://github.com/noetl/gateway/blob/main/CHANGELOG.md)
for the full history.

Historical: **v2.12.0** (2026-05-28) — Add `calendar.event.touched` to
the `FORWARDED_EVENT_TYPES` SSE allowlist; remove the
`firestore_subscriptions` subsystem (route + Python sidecar). See
[SSE events](sse-events) and [Subscriptions](subscriptions).

**v2.11.0** (2026-05-24) — SSE `playbook/state` lifecycle frames and
Firestore subscription endpoint (since removed).
