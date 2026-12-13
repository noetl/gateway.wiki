# `GET /api/runtime/contract`

*Refreshed in v3.25.1 ([#74](https://github.com/noetl/gateway/pull/74), closes [#5](https://github.com/noetl/gateway/issues/5)); extended in v3.26.0 ([#75](https://github.com/noetl/gateway/pull/75)).*

A public (no session needed), machine-readable description of what **this**
gateway process serves, and how a client authenticates and is authorized.
It is consumed by, for example, `noetl context init --from-gateway <url>`.
Served in every mode, including scoped-app mode.

Since v3.25.1 the body is built by
[`src/runtime_contract.rs`](https://github.com/noetl/gateway/blob/main/src/runtime_contract.rs)
from a description of the running configuration (`Surfaces`), filled in
`main.rs` from the same flags that decide which routers are merged. Route
lists therefore list only routes that are really mounted, and opt-in surfaces
appear only when they are on. Before v3.25.1 the body was a fixed JSON literal
in `main.rs` (`contract_version` `2026-04-26` from v2.10.0 to v3.25.0; `2026-03-27` in v2.9.0) that did not mention logout,
`/metrics`, `/sharding/preview` or any opt-in surface.

The contract carries no secrets: only which surfaces are on, and the optional,
already public `auth0` client metadata.

## Compatibility

Every key that existed before (`gateway_version`, `contract_version`,
`summary`, `routes.public`, `routes.protected`, `proxy_contract`,
`cli_operation_mapping`, `execution_contract`, `agent_contract`, and the
optional `auth0` block) and the value shapes of each are unchanged; new
information is additive only. `contract_version`:

| Gateway | `contract_version` |
|---|---|
| v2.10.0 – v3.25.0 | `2026-04-26` |
| v2.9.0 | `2026-03-27` |
| v3.25.1 | `2026-12-11` |
| v3.26.0 | `2026-12-12` |

## Top-level fields

| Field | Meaning |
|---|---|
| `gateway_version` | The crate version of the running binary. |
| `contract_version` | Date string, bumped when the body gains or changes fields. |
| `mode` | `standard`, or `scoped_app` when `GATEWAY_SCOPED_APPS_FILE` is configured. *New in v3.25.1.* |
| `summary` | One-line description of the gateway's role. |
| `surfaces` | Which surfaces are mounted (below). *New in v3.25.1.* |
| `routes.public` | Routes mounted without gateway session auth. `/events` and `/events/executions/{execution_id}` are listed here because they authenticate inside the handler. |
| `routes.protected` | Routes behind `auth_middleware`. |
| `routes.unconfigured` | Mounted but answering 503 until configured: `POST /ingress/{listener}` when `NOETL_INTERNAL_API_TOKEN` is unset. Omitted when empty. *New in v3.25.1.* |
| `proxy_contract` | `/noetl/` → `/api/` proxy: methods, authentication, forwarded headers, plus `mounted` and (standard mode) `authorization`. |
| `cli_operation_mapping` | CLI operation → gateway path under `/noetl/*`. |
| `direct_api_contract` | `served_by_gateway: false` plus a note: the direct NoETL API paths used by the CLI in direct API mode. *New in v3.25.1.* |
| `direct_api_operation_mapping` | CLI operation → NoETL server path under `/api/*`, mirroring `cli_operation_mapping`. *New in v3.25.1.* |
| `execution_contract` | `start` / `status` / `detail` / `events` / `cancel` method and path under `/noetl/*`. |
| `agent_contract` | Agent-as-playbook discovery, invocation and state paths. |
| `execution_stream` | Description of [`GET /events/executions/{execution_id}`](execution-events). Standard mode only. *New in v3.26.0.* |
| `auth0` | Optional Auth0 client metadata, when configured. |

### `surfaces`

`noetl_proxy`, `graphql`, `sse` (booleans, true in standard mode),
`push_ingress` (`enabled` when `NOETL_INTERNAL_API_TOKEN` is set,
`unconfigured` otherwise, `not_mounted` in scoped-app mode),
`guest_sessions`, `auth_providers`, `mcp_proxy`, `agents_proxy`,
`public_dsl`, `instance_proxy`, `scoped_apps` (booleans).

## Routes in standard mode

Always listed as public:

```
GET /health
GET /api/runtime/contract
POST /api/auth/login
POST /api/auth/validate
POST /api/auth/check-access
POST /api/internal/callback
POST /api/internal/callback/async
POST /api/internal/progress
GET /events?session_token=...
GET /events/executions/{execution_id}?session_token=...    (v3.26.0)
POST /api/auth/logout
GET /sharding/preview
GET /metrics
```

Added only when the surface is on:

| Surface | Routes |
|---|---|
| Guest sessions (`GATEWAY_GUEST_PLAYBOOKS`) | `POST /api/auth/guest` (public) |
| Auth providers (`GATEWAY_AUTH_PROVIDERS`) | `POST /api/auth/providers/{provider}/{action}` (public) |
| Push ingress (`NOETL_INTERNAL_API_TOKEN` set) | `POST /ingress/{listener}` (public; listed under `routes.unconfigured` when unset) |
| Public DSL (`GATEWAY_PUBLIC_DSL`) | `GET /noetl/api/dsl/{version,schema,tools}`, `POST /noetl/api/dsl/validate` (public) |
| Instance proxy (`GATEWAY_INSTANCE_PROXY`) | `POST /api/instances/{register,deregister,discover,enroll,inbox,tasks/submit,tasks/result,tasks/status}` (public) |
| MCP proxy (`GATEWAY_MCP_PROXY`) | `POST /noetl/mcp`, `POST /noetl/mcp/{*server}` (protected) |
| Agents proxy (`GATEWAY_AGENTS_PROXY`) | `GET /noetl/agents`, `GET /noetl/agents/cards/{*path}`, `POST /noetl/agents/send`, `GET /noetl/agents/tasks/{id}` (protected) |

Always listed as protected: `ANY /noetl/{*path}`, `POST /graphql`,
`GET /graphql`.

## Scoped-app mode

`mode` is `scoped_app`. Public: `GET /health`,
`GET /api/runtime/contract`, `POST /api/auth/login`,
`POST /api/auth/validate`, `POST /api/auth/check-access`,
`POST /api/auth/logout`, `POST /api/internal/callback`, `GET /metrics`.
Protected: `POST /api/scoped/{action}`, `POST /api/scoped/{action}/result`.
Every other surface flag is ignored, because `main` mounts none of those
surfaces in this mode; `proxy_contract.mounted` is `false`, and there is no
`execution_stream` block.

## Authentication and authorization

`proxy_contract.authentication` lists `required: true`,
`accepted_headers` (`Authorization: Bearer <session_token>`,
`x-session-token: <session_token>`), and, since v3.25.1,
`accepted_cookies: ["session_token"]`, with `middleware: "auth_middleware"`.
When `GATEWAY_AUTH_BYPASS` is on (standard mode only), it also carries
`auth_bypass: true` and an `auth_bypass_note`; `proxy_contract.authorization`
and the `execution_stream` block then each carry an `auth_bypass` string too.

`proxy_contract.authorization` (standard mode, new in v3.25.1) describes the
`/noetl/*` policy: admins have full proxy access; regular users and guest
sessions are deny-by-default (`403 {"error":"not authorized"}`) except
`GET /noetl/executions/{id}` and `POST /noetl/executions/{id}/cancel` for an
execution the same user (or the same guest session) started (otherwise `404`, `503` when ownership
cannot be verified). `non_admin_cli_operations` gives the outcome per CLI
operation, and `graphql` notes that non-admin sessions may start only
allowlisted playbooks through `executePlaybook`. `opt_in_routes` describes
`/noetl/mcp` and `/noetl/agents/*` when mounted. With the public DSL on,
`proxy_contract.public_exceptions` lists the four unauthenticated DSL routes.

When the public DSL is on, its routes are mounted in front of the generic
proxy; the contract lists them as public.

## `execution_stream` (v3.26.0)

Route, transport, accepted token sources and their precedence, admin/owner
authorization, the 400/401/404/429/503 errors, response headers, the
`playbook/state` / `stream/end` / `ping` events, replay and resume rules, and
the limits (taken from the `execution_stream` constants). See
[Execution events](execution-events).

## Drift-guard tests

Unit tests in `src/runtime_contract.rs` keep the contract in step with the
code:

- `existing_keys_and_values_are_unchanged` — the pre-refresh keys and values consumers read survive.
- `contract_version_is_bumped` — pins the current version.
- `default_standard_mode_lists_every_mounted_route`, `opt_in_flags_add_only_their_own_routes`, `push_ingress_is_listed_only_when_configured`, `everything_on_has_no_duplicates_and_every_surface_flag_set`, `scoped_app_mode_lists_only_the_scoped_surface`.
- `authentication_lists_the_session_cookie_and_keeps_the_headers`, `authorization_documents_the_admin_and_deny_by_default_roles`, `authorization_claims_match_the_real_policy` (checks the documented outcomes against `crate::authorization`), `direct_api_mapping_mirrors_the_cli_mapping`, `the_public_dsl_exception_appears_only_when_enabled`, `dev_auth_bypass_is_reported_only_when_on_and_never_in_scoped_mode`.
- `every_mounted_route_literal_is_advertised_and_vice_versa`, `each_mode_merges_exactly_the_routers_the_contract_describes`, `advertised_methods_match_the_mounted_methods` — read the router assembly in `main.rs` / `scoped_apps.rs` source. A route literal added, renamed or removed in those
  two files without updating the contract fails the test, and so does a change
  to the set of routers each mode merges. Routes built inside other modules
  (the contract's own route, the public DSL and instance proxy routes) are
  checked by HTTP probes instead, and the method check verifies that each
  advertised method is mounted, not that every mounted method is advertised.
- `the_route_serves_the_contract_without_auth`, `advertised_opt_in_routes_exist_on_the_real_routers`, `auth0_block_is_passed_through_only_when_present`.
- v3.26.0: `the_execution_stream_is_documented_in_standard_mode_only`.

## Related

- [Execution events](execution-events)
- [Deployment specification](deployment-specification)
