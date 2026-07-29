# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Prerequisites

- Rust 2024 edition toolchain (README notes ≥ 1.85; `Cargo.toml` sets `rust-version = "1.97"`)
- Linux (tested)
- Optional: NVIDIA GPU + NVML / `nvidia-smi` for real telemetry
- `pkg-config` for some native deps

## Build & run

```bash
cd thalamic-relay
cargo build --release
cargo run --bin thalamic-relay
cargo run --bin thalamic-relay -- --force-software-only --step-interval-ms 50
```

## First interfaces

| Interface | Default |
|-----------|---------|
| UDP IPC | `127.0.0.1:9898` |
| Prometheus | `http://127.0.0.1:9000/metrics` |
| Lockfile | `/tmp/thalamic_relay.lock` |

## Example env + flags

```bash
THALAMIC_UDP_ADDR=0.0.0.0:12345 THALAMIC_METRICS_IP=0.0.0.0 \
  cargo run --bin thalamic-relay -- --force-software-only --step-interval-ms 50
```

## Next

- [CLI and Configuration](CLI-and-Configuration)
- [UDP IPC](UDP-IPC)
- [Safety](Safety)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e09cd4a` (main)*
*Devin DeepWiki: commit `e09cd4a` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/thalamic-relay?branch=main)*

