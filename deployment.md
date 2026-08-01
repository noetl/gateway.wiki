# Deployment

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


How `noetl-gateway` is built, packaged, and deployed.

The production target is GKE behind a Cloudflare Tunnel at
`https://gateway.mestumre.dev`. The gateway is one component
of the NoETL Helm release; the full GKE install lives at
[ops wiki / GKE Helm install](https://github.com/noetl/ops/wiki/automation-gcp-gke).

## Build

### Cargo

```bash
cargo build --release
```

The release binary lands at `target/release/noetl-gateway`.

### Container image

A multi-stage `Dockerfile` is at the repo root.  Build stage
runs `cargo build --release` against alpine+rust; runtime stage
copies the resulting binary onto an alpine base with
`libgcc + libxslt + ca-certificates + openssl`.  Image size
is around 100 MB.

```bash
docker build -t noetl-gateway:<tag> .
docker push <registry>/noetl-gateway:<tag>
```

The image is the primary distribution channel for the gateway.
GKE deployments pin to a tag; rolling forward is a tag bump.

> **History note**: pre-v2.12.0 the runtime image also bundled
> a Python virtualenv (`/opt/firestore-sidecar`) for the
> Firestore listener referenced under
> [Subscriptions](subscriptions).  The Firestore subsystem was
> removed in v2.12.0 ([noetl/gateway#18](https://github.com/noetl/gateway/pull/18)
> + [#19](https://github.com/noetl/gateway/pull/19)); the
> resulting image is ~30 MB lighter and build time dropped from
> ~17 min to ~5 min.

### Crate

```bash
cargo publish
```

Releases the `noetl-gateway` crate to crates.io. Useful for
downstream consumers embedding the gateway or running it under
their own supervision.

## Kubernetes manifests

Reference manifests live in
[`k8s/`](https://github.com/noetl/gateway/tree/main/k8s) in
the gateway repo. Two concerns:

1. **Deployment** — the gateway container.  Single container
   per pod (no sidecar since v2.12.0).
2. **Service** — typically `ClusterIP`; an Ingress or
   Cloudflare Tunnel forwards external traffic.

These manifests are reference snapshots; the actual production
deployment for `noetl/ops`-managed clusters is templated by
the Helm chart at
[`noetl/ops/automation/helm/gateway/`](https://github.com/noetl/ops/tree/main/automation/helm/gateway).
The gateway's `k8s/` manifests document the contract; the
Helm chart implements it for the GKE profile.

## Health checks

The gateway exposes `/health` for liveness/readiness probes.
Default GKE probe config:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8090
  initialDelaySeconds: 30
  periodSeconds: 10
readinessProbe:
  httpGet:
    path: /health
    port: 8090
  initialDelaySeconds: 5
  periodSeconds: 5
```

The `/health` endpoint returns 200 when the gateway has:
- a valid Postgres connection,
- a valid NATS connection.

## Cloudflare Tunnel

External traffic for `gateway.mestumre.dev` enters via a
Cloudflare Tunnel pod in the cluster's `cloudflare`
namespace, which forwards to the in-cluster `gateway` service.
The tunnel configuration sits in `noetl/ops` alongside the
Helm chart; the gateway itself does not need TLS — TLS
terminates at Cloudflare.

If you bring up your own gateway without Cloudflare, you can
front the gateway with a Kubernetes Ingress + cert-manager
(the same cert-manager the Helm chart already provisions).

## Rolling forward

```bash
# 1. Bump version in Cargo.toml
# 2. Build + push the container
docker build -t <registry>/noetl-gateway:<new-tag> .
docker push <registry>/noetl-gateway:<new-tag>

# 3. Helm upgrade (from the ops repo)
helm upgrade --install noetl ./automation/helm/noetl \
  --namespace noetl \
  --reuse-values \
  --set gateway.image.tag=<new-tag>

# 4. Verify
kubectl rollout status deployment/gateway -n gateway
kubectl exec -n gateway deploy/gateway -- curl -s http://localhost:8090/health
```

The Helm chart handles the rolling update. Verify SSE clients
reconnect cleanly after the new pod takes traffic.

## Rolling back

```bash
helm history noetl -n noetl
helm rollback noetl <previous-revision> -n noetl
```

Atomic; restores the previous gateway image tag along with the
rest of the chart.

## Local development

```bash
cp env.example .env
# edit .env for your local NoETL + NATS + Postgres
cargo run
```

For a one-shot local NoETL stack, follow the
[kind install path](https://github.com/noetl/ops/blob/main/automation/development/noetl.yaml)
in the ops repo.

## Tests

```bash
cargo test
```

Runs the unit and integration tests.

## Related

- [Architecture](architecture) — what the gateway runtime is.
- [Configuration](configuration) — env vars referenced by the
  manifests.
- [Subscriptions](subscriptions) — historical reference for
  the removed Firestore subscription endpoint (v2.11.0 →
  v2.12.0).
- [ops wiki / GKE Helm install](https://github.com/noetl/ops/wiki/automation-gcp-gke)
  — the cluster the gateway runs on.
