# MCP proxy (`/noetl/mcp`)

*Since v3.21.0 ([noetl/gateway#65](https://github.com/noetl/gateway/pull/65)); guest run limits since v3.22.1 ([#68](https://github.com/noetl/gateway/pull/68)). Interop RFC Phase 5, [noetl/ai-meta#539](https://github.com/noetl/ai-meta/issues/539). Sits in front of [noetl/server#564](https://github.com/noetl/server/pull/564) (`/api/mcp`).*

`POST /noetl/mcp` and `POST /noetl/mcp/{*server}` put the gateway in front of noetl-server's playbook MCP endpoint (`/api/mcp`). The generic proxy forwards `/noetl/mcp` for admins and refuses it for everyone else, because it cannot see inside a JSON-RPC body. This route can, so a **regular user** can use MCP under the same policy as `executePlaybook`. Admins keep full access.

**Off unless `GATEWAY_MCP_PROXY=true`** (exact string; `TRUE`, `1`, `on` leave it off). Unset, `/noetl/mcp` behaves as before through the generic proxy: admins forwarded, authenticated non-admins 403 (no/invalid token: 401 from the auth middleware). When on, the routes are mounted beside the generic `/noetl/{*path}` catch-all, inside the same auth middleware; the more specific routes take precedence. Scoped-app mode never mounts them.

Code: [`src/mcp_proxy.rs`](https://github.com/noetl/gateway/blob/main/src/mcp_proxy.rs).

## Per-message policy

| Message | Regular user / guest | Admin |
|---|---|---|
| `tools/list` | Drops any tool whose playbook (`_meta["noetl/playbook"]`) fails `Policy::may_execute`. An **untagged** playbook tool is dropped too (fail closed). `noetl.*` helper tools stay visible; they are owner-checked when called. `noetl/not_served` author diagnostics are removed. | Forwarded unchanged |
| `tools/call` (playbook tool) | Resolved to its playbook with an upstream `tools/list`. If `may_execute` fails, answers JSON-RPC `-32602` `unknown tool`, the same as a missing tool, and nothing is started. A **guest** also passes the guest run limits (below). | Forwarded |
| `tools/call` (both of the above) | `uid` / `user_uid` in `arguments` are bound to the session's subject (`identity::bind_identity`, as for every gateway-started execution). The started execution (`_meta["noetl/execution_id"]`) is recorded as the caller's (`ExecutionOwners`). | Same binding and recording |
| `noetl.execution.status` / `.result` / `.cancel` | Owner only, matching `GET /noetl/executions/{id}`. Another user's execution reads as `-32602` `execution not found` and is never forwarded. | Forwarded |
| `initialize`, `ping`, notifications, unparseable bodies, other | Forwarded unchanged; none of these starts or reads an execution. | Forwarded |

A refused call looks like an unknown tool, so ids and names can't be probed (the same reasoning as the existing 404-for-not-owner).

## Guest `tools/call` (v3.22.1)

Before [#68](https://github.com/noetl/gateway/pull/68), a [guest session](guest-sessions) could start an allowlisted playbook through `tools/call` without passing the per-guest / per-IP / total run limits that `executePlaybook` and `/noetl/agents/send` enforce. Now a guest's `tools/call` goes through `GuestSessions::admit_run` on the tool's resolved playbook:

- Over the limit: **HTTP 429** with `Retry-After`, JSON-RPC error `-32000` with `data.retryAfter`, and **no execution starts**.
- Signed-in users and admins are unchanged. `tools/list` and the `noetl.execution.*` helpers start nothing and are not counted.

## Other answers

| Condition | Answer |
|---|---|
| No or invalid token | 401 from the auth middleware (`Missing authentication token` / `Invalid or expired session`); the request never reaches the proxy |
| Request reached the handler without a `UserContext` (defensive branch) | 403 `not authorized` |
| Body over 1 MiB | 413 |
| Upstream request failed | 502 `upstream MCP request failed` |

## Design notes (from the PR)

- **One extra upstream round-trip per regular-user `tools/call`** (the resolving `tools/list`). The tool→playbook mapping lives on the server and the gateway caches nothing, so a playbook that just lost its exposure stops being callable at once.
- **Sharding:** MCP requests go to the default upstream (`noetl_base_url`). A helper call's execution id is in the JSON-RPC body, not the path, so shard routing does not apply.

## Related

- [Agents proxy](agents-proxy) — same policy for `/noetl/agents/*`.
- [Guest sessions](guest-sessions) · [Configuration](configuration)
