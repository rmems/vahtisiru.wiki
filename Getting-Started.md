# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Prerequisites

- Rust toolchain **1.98.1** (the declared MSRV; `rust-toolchain.toml` pins channel `1.98.1`, and `Cargo.toml` sets `package.rust-version = "1.98.1"` — note: the crate is edition 2024, a separate fact from the toolchain version)
- Linux (tested)
- Optional: NVIDIA GPU + NVML / `nvidia-smi` for real telemetry and the power-limit brake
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
| Sensory publish (UDP datagrams) | `127.0.0.1:9900` (`--ipc-endpoint`) |
| Prometheus | `http://127.0.0.1:9000/metrics` |
| Lockfile | `/tmp/thalamic_relay.lock` |

> There is no control/query IPC: the relay publishes `IpcMessage::Stimuli`
> and does not listen. The old `127.0.0.1:9898` control surface is retired.

## Example env + flags

```bash
THALAMIC_METRICS_IP=0.0.0.0 THALAMIC_IPC_DISABLED=true \
  cargo run --bin thalamic-relay -- --force-software-only --step-interval-ms 50
```

## Next

- [CLI and Configuration](CLI-and-Configuration)
- [UDP IPC](UDP-IPC)
- [Safety](Safety)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
