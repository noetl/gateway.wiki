# Continuous Integration

`.github/workflows/test.yml` is the gateway's pre-merge gate, running on
`pull_request` and on pushes to `main`.

| step | command |
| :-- | :-- |
| build | `cargo build --all-targets --locked` |
| test | `cargo test --all-targets --locked` |
| clippy | `cargo clippy --all-targets --locked -- -D warnings` |

`--all-targets` is deliberate: plain `cargo build` / `cargo test` skip integration
tests and `cfg(test)`-only code, so the `noetl-gateway` binary can be broken while
the library compiles clean.

## clippy gates, with no allow-list

As of [noetl/ai-meta#378](https://github.com/noetl/ai-meta/issues/378) clippy runs
with `-D warnings` and **no `-A` exceptions** — any new lint fails the build.

It previously ran as `cargo clippy … || true`: the step was visible in every PR log
and could never fail. Four pre-existing lints had to be cleared before the flip,
since a bare flip would have started red for reasons no PR caused:

| site | lint | fix |
| :-- | :-- | :-- |
| `src/config/gateway_config.rs:180` | `derivable_impls` | manual `impl Default` → `#[derive(Default)]` |
| `src/config/postgresql_env.rs:31` | `let_and_return` | return the parse expression directly |
| `src/graphql/schema.rs:128`, `:208` | `map_clone` | `.map(\|s\| s.clone())` → `.cloned()` |

### The `GatewayConfig::default()` change, and why it is safe

Worth recording because it touches config loading. The manual `impl Default for
GatewayConfig` set every field to that field's own `Default`, so `#[derive(Default)]`
is equivalent. `GatewayConfig` also carries `#[serde(default)]`, which means **serde
fills missing TOML fields from `Default::default()`** — the derive calls each field's
`Default` exactly as the manual impl did, so parsing behaviour is unchanged.

That is covered, not just argued: `test_default_config` asserts three nested values
*through* `GatewayConfig::default()` (`server.port == 8090`, `noetl.base_url`,
`auth_playbooks.login`), and `test_toml_parsing` exercises the `#[serde(default)]`
fill. If someone replaces the derive with something non-equivalent, those fail.

**If you add an `-A`, put the reason on the same line.** An unexplained `-A` reads as
configuration rather than debt, and nothing revisits it.

## The toolchain is pinned here

`rust-toolchain.toml` pins `channel = "1.91.1"`. The workflow installs
`dtolnay/rust-toolchain@stable`, but **the pin wins** when cargo runs, so clippy's
lint set is stable: it moves only when someone edits that file.

This matters because `noetl/tools`, `noetl/server` and `noetl/worker` have **no**
pin, and their gates can go red from a Rust release alone. The gateway's cannot. Keep
the pin.

## Related

- [Home](Home)
- [Deployment Specification](deployment-specification)
- [ai-meta: Continuous Integration](https://github.com/noetl/ai-meta/wiki/Continuous-Integration) — fleet-wide view
