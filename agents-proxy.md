# Agents proxy (`/noetl/agents/*`)

*Since v3.22.0 ([noetl/gateway#67](https://github.com/noetl/gateway/pull/67)). Interop RFC build plan item 7, [noetl/ai-meta#539](https://github.com/noetl/ai-meta/issues/539).*

`/noetl/agents/*` puts the gateway in front of noetl-server's agent endpoint (`/api/agents`), on the same pattern as the [MCP proxy](mcp-proxy) and `executePlaybook`: a regular user reaches only the agents whose playbook they may start.

**Off unless `GATEWAY_AGENTS_PROXY=true`** (exact string). Unset, `/noetl/agents/*` stays on the generic proxy: admins forwarded, authenticated non-admins 403 (no/invalid token: 401 from the auth middleware). When on, the routes are mounted beside the generic catch-all inside the same auth middleware. Scoped-app mode never mounts them.

Code: [`src/agents_proxy.rs`](https://github.com/noetl/gateway/blob/main/src/agents_proxy.rs).

## Routes

| Route | Regular user / guest | Admin |
|---|---|---|
| `GET /noetl/agents` | Cards filtered by `Policy::may_execute`; `not_served` removed | Everything |
| `GET /noetl/agents/cards/{*path}` | 404 unless they may start `path` | Forwarded |
| `POST /noetl/agents/send` | 404 unless they may start `agent`; a guest also passes the guest run limits (429); `input` identity-bound to the session; `callback_url` refused (403) | Identity-bound; callbacks allowed |
| `GET /noetl/agents/tasks/{id}` | Only a task they started (`ExecutionOwners`). Malformed id (anything other than 1–20 ASCII digits; the error text says "positive integer", but `0` is accepted): 400. Valid id they did not start: 404. Ownership cannot be verified (no owner store, or the lookup failed): 503 | Malformed id: 400; otherwise forwarded |

- A refused agent answers exactly like a missing one (404 `no such agent`), so the listing cannot be probed.
- The task id is the server's execution id. The gateway records the caller as its owner when the send is accepted, which is also what lets the same user read it through `GET /noetl/executions/{id}`.
- `send` requires `agent` (the playbook path); missing → 400.
- A guest send counts against the same per-guest / per-IP / total limits as `executePlaybook` (`ProxyState` carries the guest sessions, `with_guests`).

## Callbacks are admin-only

A callback makes the server POST a result to a URL, and which origins are acceptable is an operator decision (`NOETL_AGENT_CALLBACK_ORIGINS` on the server). A regular user polls `GET /noetl/agents/tasks/{task_id}`.

## Related

- [MCP proxy](mcp-proxy) · [Guest sessions](guest-sessions) · [Configuration](configuration)
