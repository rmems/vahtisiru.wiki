# CI and Quality

![Banner](images/banner.jpg)

Workflows under `.github/workflows/`.

## `ci.yml` — every main/PR run

| Job | Purpose |
|-----|---------|
| **Build & Test** | Install declared MSRV, verify `rustc` matches `package.rust-version`, `cargo fmt --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo test --all-features`, `cargo build --release` |
| **Exact MSRV** | Exact pinned toolchain test suite |
| **crates.io qualification** | Metadata + `rust-toolchain.toml` match, `cargo package --locked`, reject path deps in packed manifest, smoke-test packed source outside the repo, `cargo publish --dry-run --locked` |

## `gpu-hardware-smoke.yml` — trusted GPU lane

- **Manual** `workflow_dispatch` only (not for public PRs)
- Runs on self-hosted `[self-hosted, linux, x64, gpu, nvidia]`
- Read-only NVML identity, telemetry, and power-limit validation (`--gpu-hardware-smoke`)
- Does **not** change the GPU power limit
- See [`docs/gpu-hardware-validation.md`](https://github.com/rmems/vahtisiru/blob/main/docs/gpu-hardware-validation.md)

## `linear-release.yml` — Linear release reporting

- Triggers on `release` / `workflow_dispatch` for the **v0.2.0** tag path
- Syncs commits/issues to Linear via `linear/linear-release-action`
- Completes the Linear release on GitHub release events

## MSRV policy (single-sourced)

- `package.rust-version = "1.98.1"` is authoritative; `rust-toolchain.toml` pins channel `1.98.1`
- Rust **edition 2024** and toolchain **1.98.1** are separate facts

## Local gate (matches CI)

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
cargo test -p vahtisiru-telemetry-csv
cargo build --release
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features
cargo package --locked
cargo publish --dry-run --locked
```

Real `cargo publish` is a manual maintainer step. First intended crates.io
version is **0.2.0** (prepared, not yet published as of tip `479f57d`).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
