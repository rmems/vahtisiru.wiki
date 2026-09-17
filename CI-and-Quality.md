# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Workflow: `.github/workflows/ci.yml` — three jobs, no external quality
vendors (no Qodana, no DeepSource).

## Jobs

| Job | Purpose |
|-----|---------|
| **Build & Test** | Install declared MSRV, verify `rustc` matches `package.rust-version`, `cargo fmt --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo test --all-features`, `cargo build --release` |
| **Exact MSRV** | Install the exact pinned toolchain and run the test suite on it |
| **crates.io qualification** | Read package metadata, verify `rust-toolchain.toml` channel matches `package.rust-version`, `cargo package --locked`, reject path dependencies in the packaged manifest, smoke-test the packaged source outside the repo, `cargo publish --dry-run --locked` |

## MSRV policy (single-sourced)

- `package.rust-version = "1.98.1"` in `Cargo.toml` is the single source of
  truth. CI reads it dynamically; `rust-toolchain.toml` pins channel
  `1.98.1`.
- Rust **edition 2024** and toolchain **1.98.1** are separate facts: the
  edition is the language generation, `rust-version` is the minimum
  supported compiler. Wiki/release notes must not conflate them.

## Local gate (matches CI)

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
cargo build --release
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features
cargo package --locked
cargo publish --dry-run --locked
```

The crates.io qualification job proves the crate *packages* cleanly, but
real `cargo publish` is a manual maintainer step and the crate is **not on
crates.io** (verified 2026-09-16).


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
