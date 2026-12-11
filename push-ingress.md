# Push ingress (`POST /ingress/{listener}`)

> Added in **v3.3.0** — Phase 3 of the subscription/listener RFC
> ([noetl/ai-meta#90](https://github.com/noetl/ai-meta/issues/90)).

The gateway terminates untrusted inbound **push** traffic — generic
webhooks and Google **Pub/Sub push** deliveries — at
`POST /ingress/{listener}`. It is a **verify-and-forward gatekeeper**:
it authenticates each delivery, and *only after verification passes*
applies the subscription's header directives and forwards **one
`POST /api/execute` per delivery** to the server on the subscription's
dedicated pool. The gateway never reads domain data or holds a DB
connection on the ingress path
([Data Access Boundary](https://github.com/noetl/ops/wiki)).

This is the push activation mode (Mode C) of a
[`kind: Subscription`](https://github.com/noetl/server/wiki) — the pull
mode (Mode B) is the worker's continuous runtime.

## Flow (RFC §6, auth-gated directive trust §7.5)

```
POST /ingress/{listener}            (no session auth — a source, not a user)
  1. fetch ingress config (cached)  — verify scheme + Wallet secret + dispatch + directives
  2. verify the delivery            — HMAC / bearer / Stripe signature / Pub-Sub OIDC
       fail → 401/403, noetl_ingress_rejected_total, NO forward, NO directives
  3. ON SUCCESS ONLY: parse + resolve header directives (allowlist, RFC §7)
  4. forward POST {server}/api/execute  — one execution per delivery, dedicated pool
       stripe_signature + verify.dedup_event_id (v3.24.0): event-id dedupe in the shared EHDB KV —
       already done → no execute, 202 (duplicate: true); in flight → 503 Retry-After
  5. emit subscription.message.directives_applied (audit, RFC §7.6)
  6. return 202 so the source acks
```

The ordering is the security property: a request that fails
verification is rejected **before any directive is parsed**, so an
unauthenticated caller can never drive routing (redirect / pool /
priority). In the code this is the `verify_then_plan` invariant — a
failed verification yields no dispatch plan at all
([`src/ingress/mod.rs`](https://github.com/noetl/gateway/blob/main/src/ingress/mod.rs)).

## Verify schemes (RFC §6)

A push `kind: Subscription` declares its verify scheme + the Wallet
**alias** of its secret in the catalog `spec.ingress.verify` block. The
gateway resolves the config (including the decrypted secret for
HMAC/bearer/Stripe) from the server's `GET /api/internal/ingress/{listener}`
endpoint — never from a gateway env var.

| `verify.type` | Check the gateway performs | Secret source |
|---|---|---|
| `hmac_sha256` | Recompute `HMAC-SHA256(secret, raw_body)`, constant-time compare against the `header` value (optional `sha256=` prefix). | Wallet alias |
| `bearer` | Constant-time compare the `Authorization: Bearer` token against the expected token. | Wallet alias |
| `stripe_signature` | Stripe webhooks (since v3.23.0): parse `t=<unix>,v1=<hex>[,v1=…]` from the signature header (default `stripe-signature`), recompute `HMAC-SHA256(secret, "{t}.{raw_body}")`, constant-time compare against every `v1`, reject when `\|now - t\|` exceeds `tolerance_secs` (default 300). See [below](#stripe_signature-v3230). | Wallet alias |
| `pubsub_oidc` | Validate the Google-signed OIDC JWT: RS256 vs Google JWKS, `aud == audience`, `email == service_account`, `email_verified`, not expired. | Config (JWKS public) |
| `none` | Rejected at catalog registration — push ingress always verifies. | — |

The verifiers live in
[`src/ingress/verify.rs`](https://github.com/noetl/gateway/blob/main/src/ingress/verify.rs).
Negative paths are unit-tested: bad signature, expired token, wrong
audience, wrong service-account, unknown `kid`, tampered body.

### `stripe_signature` (v3.23.0)

Added in [noetl/gateway#69](https://github.com/noetl/gateway/pull/69) for
Stripe webhooks. The server half (config endpoint + catalog validation) is
[noetl/server#601](https://github.com/noetl/server/pull/601), "accept
stripe_signature push verify type". The server resolves the Wallet alias for
`stripe_signature` the same way as for `hmac_sha256` and passes
`tolerance_secs` through.

- **Header.** `t=<unix>,v1=<hex>[,v1=…]`, read from `verify.header`
  (default `stripe-signature`). `v0` and unknown keys are ignored.
- **Signed payload.** `"{t}.{raw_body}"`: the timestamp string as sent, a dot,
  then the raw body bytes. HMAC-SHA256 is keyed with the **full** endpoint
  secret (`whsec_…`, prefix included).
- **Compare.** Constant-time against **every** `v1`, with no short-circuit.
  It passes if any one matches, because Stripe sends several during secret
  rotation.
- **Timestamp window.** `|now - t| > tolerance_secs` → `stale_timestamp`.
  `tolerance_secs` is a new optional `VerifyConfig` field, default **300**
  (`STRIPE_DEFAULT_TOLERANCE_SECS`). There is no nonce/replay store, so a
  captured valid delivery can be replayed within the window.
- **Secret.** Taken from the Wallet alias, which the server resolves and
  delivers as `VerifyConfig.secret`. Missing or empty → `misconfigured`.

| Rejection `reason` | Status |
|---|---|
| `missing_signature`: header absent | 401 |
| `malformed_signature`: no `t`, non-integer `t`, or no `v1` | 401 |
| `stale_timestamp`: outside `tolerance_secs` | 401 |
| `bad_signature`: no `v1` matches | 401 |
| `misconfigured`: no resolved secret | 403 |

The PR uses the example alias `stripe_webhook_test`. Creating it in the Wallet
is an owner action; the PR does not create it.

### Secret redaction in config errors and logs (v3.23.1)

Since v3.23.1 ([noetl/gateway#72](https://github.com/noetl/gateway/pull/72)) the ingress config the gateway fetches from `GET /api/internal/ingress/{listener}` can no longer leak the resolved verify secret into error messages:

- A non-2xx config response (other than 404, which means no such subscription) now reports only the status and the body length: `ingress config fetch failed: server returned <status> (body: <n> bytes, redacted)`. Before, the error included the response body.
- A config that fails to parse reports serde's error category and line/column, the status and the body length, not serde's message or the body: `parse ingress config: invalid ingress config JSON (<category> error at line <l> column <c>; status <status>, body: <n> bytes, redacted)`. serde_json's own message can echo string values.
- `VerifyConfig` has a hand-written `Debug` that prints `secret` as `Some("<redacted>")` (or `None` when unset), so a config printed with `{:?}` never shows the secret. Since v3.24.0 the `Debug` output also shows `dedup_event_id` and `dedup_window_secs`.

### Stripe event-ID dedupe (v3.24.0)

Since v3.24.0 ([noetl/gateway#73](https://github.com/noetl/gateway/pull/73)), a `stripe_signature` subscription can opt in to deduplicating deliveries by the Stripe **event id** (the top-level `id`, `evt_…`, of the event body). Without it, a Stripe retry of an event the gateway already forwarded starts a second execution.

| `verify` field | Default | Meaning |
|---|---|---|
| `dedup_event_id` | `false` | `true` turns dedupe on. Only used when `verify.type` is `stripe_signature`. |
| `dedup_window_secs` | 259200 (72 h, Stripe's 3-day retry horizon) | How long a processed event is remembered. The effective window is `max(dedup_window_secs, tolerance_secs)` (`tolerance_secs` default 300), capped at 604800 (7 days) and floored at 1 s (a 0 TTL means "never expires" to EHDB). |

```yaml
    verify:
      type: stripe_signature
      secret: "stripe_webhook_test"
      tolerance_secs: 300
      dedup_event_id: true                 # optional, default false
      dedup_window_secs: 259200            # optional, default 259200
```

**How it works.** Dedupe runs only **after** verification succeeds, so a forged delivery never touches the store. The markers live in the shared EHDB KV store (the same `NOETL_KV_ADDR` as the session cache, on its own connection), bucket `ingress_dedupe`, key `{listener}:{event_id}`:

1. **Look up** the key. `done:<execution_id>` → duplicate. `pending:<uuid>` (or the legacy `pending`) → another delivery is mid-dispatch. An unknown marker value is treated as absent: the delivery goes on to claim (step 2) rather than being dropped.
2. **Claim:** write `pending:<uuid>` with a 60 s TTL (longer than the 30 s `/api/execute` client timeout), then **read it back**. Its own token → this delivery owns the claim. Another value → a rival won: a `done:` there is a duplicate, anything else is in flight; either way this delivery does not execute.
3. **Execute** `POST /api/execute`. On success, write `done:<execution_id>` with the window as TTL. On failure, delete the claim **only if a fresh read still shows this delivery's own token**, then answer 502 so Stripe's retry dispatches again: a failed dispatch is never remembered as done.

| Outcome | Response |
|---|---|
| New event, execution started | 202 `{"status":"accepted","execution_id":…}` (as before) |
| Already processed | 202 `{"status":"duplicate","duplicate":true,"execution_id":…}` (the recorded id, or `null`); no execution, no `directives_applied` audit |
| Same event mid-dispatch elsewhere | 503 `{"status":"in_progress","reason":"in_progress",…}` with `Retry-After: 5` |
| Execution failed | 502 `dispatch_error` (as before); the claim is released if this delivery still holds it; if the release fails, retries get 503 until the marker expires (at most 60 s) |

- **Fail open.** Every KV operation has a 2 s timeout. A KV error or timeout on the lookup, the claim or the read-back logs a warning, increments `noetl_ingress_dedupe_failopen_total` and dispatches anyway, without the dedupe guarantee. A KV outage never loses an event; a duplicate may slip through while it lasts. A failed `done` write only warns (a retry may dispatch again).
- **Invalid event id.** A verified delivery whose body has no valid top-level `id` (`evt_` prefix followed by at least one character, at most 255 chars, `[A-Za-z0-9_]`) is dispatched without dedupe, with a warning that carries no body content.
- **Not exactly-once.** EHDB KV has no put-if-absent, so the claim is check-then-act. Two deliveries of the same event landing within about one KV round trip of each other can both execute; a crash between a successful execute and the `done` write lets the next retry execute again once the pending marker expires. The failure mode is a duplicate execution, never a lost event, so playbooks must still be idempotent on the event id.
- **Metrics:** `noetl_ingress_duplicate_total{subscription}`, `noetl_ingress_in_progress_total{subscription}`, `noetl_ingress_dedupe_failopen_total{subscription}`.

**Prerequisites outside the gateway:**

- **noetl/server** must pass `dedup_event_id` and `dedup_window_secs` through in its ingress config response and accept them in catalog validation (as [server#601](https://github.com/noetl/server/pull/601) did for `tolerance_secs`). If the server does not send `dedup_event_id`, it defaults to `false` and behaviour is unchanged. **Until this lands, dedupe stays off.** Checked 2026-12-11: server `main` (b2fec1b) does not pass these keys yet.
- **noetl/worker** must add `"ingress_dedupe"` to `KV_BUCKETS` in `src/event_bus.rs` (today `["sessions", "requests"]`). Without it, expired markers are honoured as missing on read but never physically reclaimed, so the bucket grows by one entry per distinct Stripe event. Checked 2026-12-11: not added yet.
- Optional follow-up in noetl/ehdb: a put-if-absent (or compare-and-swap) operation on the EHDB KV face would make the claim atomic.

### Signature header is scrubbed from the forwarded envelope

Since v3.23.0 the forwarded envelope drops the scheme's **default** signature
header, not only an explicitly configured `verify.header`
(`verify::signature_header`: `x-signature` for `hmac_sha256`,
`stripe-signature` for `stripe_signature`, `authorization` for `bearer` /
`pubsub_oidc`). Before, only an explicitly configured `verify.header` was
stripped, so a subscription that relied on the default header leaked its
signature into the workload / event log.

### Live OIDC validation against Google's real JWKS

The `pubsub_oidc` positive signature path is validated **live against
Google's real signing keys** (noetl/ai-meta#91) — not just the
self-minted RSA key the unit tests use. The `#[ignore]`d
`oidc_live_google_token_against_real_jwks` test fetches the live JWKS
(`https://www.googleapis.com/oauth2/v3/certs`) via the gateway's own
`fetch_google_jwks` and validates a genuinely Google-signed OIDC token:
valid (correct aud + SA) → verified; wrong audience →
`oidc_wrong_audience`; wrong SA → `oidc_wrong_sa`; tampered signature →
`oidc_bad_signature`. The token is minted out-of-band by impersonating a
Google service account with a custom audience + `--include-email`, so it
carries the exact claims a Pub/Sub push subscription sends. Reproduce
with `noetl/e2e scripts/live_validate_oidc_verify.sh`. A full HTTP run
(gateway → kind server, real token to `/ingress/{listener}`) confirmed
one execution dispatched on a valid token and zero on the tampered /
wrong-aud / missing-token deliveries.

## Header directives (auth-gated)

After verification the gateway runs the same allowlist-based directive
engine the worker's pull runtime uses (RFC §7), vendored serde-only into
[`src/ingress/directives.rs`](https://github.com/noetl/gateway/blob/main/src/ingress/directives.rs)
so the edge stays free of the worker's heavy tool dependencies. Only
keys in the subscription's `spec.headers.directives` allowlist act as
instructions; a value allowlist (`allowed:` / `map:`) constrains the
target. Directives can redirect the target playbook
(`dispatch.playbook`), route to a different pool
(`dispatch.execution_pool` / `priority`), supply an `idempotency_key`,
hint `content_type`, and carry a W3C trace context into the execution.

For a **webhook** source the directive channel is the HTTP headers (auth
headers are stripped before forwarding); for a **Pub/Sub push** source
the gateway unwraps the `message` envelope and the directive channel is
the message **attributes** (RFC §7.1).

## Catalog shape

```yaml
apiVersion: noetl.io/v1
kind: Subscription
metadata: { name: stripe-webhook, path: subscriptions/stripe-webhook }
spec:
  source: webhook
  mode: push
  ingress:
    gateway_path: /ingress/stripe          # trailing segment = the {listener}
    verify:
      type: hmac_sha256
      header: "Stripe-Signature"
      secret: "stripe_webhook_secret"       # Wallet alias — NOT an env var
  dispatch:
    playbook: domain/handle_stripe_event
    payload_from: message.body
    execution_pool: subscription
  headers:
    directives:
      - header: x-noetl-route
        controls: dispatch.playbook
        allowed: [domain/handle_stripe_event, domain/handle_fraud]
```

The same subscription with the `stripe_signature` scheme (`header` may be
omitted; it defaults to `stripe-signature`):

```yaml
    verify:
      type: stripe_signature
      secret: "stripe_webhook_test"         # Wallet alias holding the whsec_… secret
      tolerance_secs: 300                   # optional, default 300
```

## Configuration

| Env var | Purpose |
|---|---|
| `NOETL_INTERNAL_API_TOKEN` | Service-account bearer the gateway presents to `GET /api/internal/ingress/{listener}`. Must match the server's value. **Unset → `/ingress/{listener}` returns 503.** |
| `NOETL_BASE_URL` | The server the gateway forwards `POST /api/execute` to. |

## Observability

The gateway's first `/metrics` surface ships with this feature:

- `noetl_ingress_received_total{subscription}` — deliveries received.
- `noetl_ingress_rejected_total{subscription,reason}` — rejected at
  verification (no execution). `reason` is low-cardinality
  (`bad_signature`, `oidc_expired`, `oidc_wrong_audience`, …).
- `noetl_ingress_dispatched_total{subscription}` — verified deliveries
  forwarded as one execution.
- `noetl_ingress_duplicate_total{subscription}` — verified deliveries recognised
  as an already-processed Stripe event (dedupe, v3.24.0); acked 202, no new execution.
- `noetl_ingress_in_progress_total{subscription}` — verified deliveries answered
  503 + `Retry-After` because the same Stripe event is mid-dispatch (v3.24.0).
- `noetl_ingress_dedupe_failopen_total{subscription}` — deliveries dispatched
  without dedupe because the dedupe KV errored or timed out (v3.24.0).

Each forward carries the `execution_id` and (best-effort) emits the
`subscription.message.directives_applied` audit event.

## Related

- [Architecture](architecture) — the gatekeeper charter.
- [Configuration](configuration) · [Deployment](deployment)
- [noetl/server wiki](https://github.com/noetl/server/wiki) — the
  `kind: Subscription` catalog type + the
  `/api/internal/ingress/{listener}` config endpoint.
- [Subscription/Listener RFC](https://github.com/noetl/ai-meta/wiki/Umbrella-Subscription-Listener)
