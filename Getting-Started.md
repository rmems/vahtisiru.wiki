# Getting Started

![Banner](images/banner.jpg)

## Prerequisites

- Rust toolchain **1.98.1** (declared MSRV; `rust-toolchain.toml` pins channel `1.98.1`; `Cargo.toml` sets `package.rust-version = "1.98.1"` — edition 2024 is a separate fact)
- Linux (tested)
- Optional: NVIDIA GPU + NVML / `nvidia-smi` for real telemetry and the power-limit brake
- Optional, for actual power-limit actuation: passwordless `sudo -n` for `nvidia-smi -i <UUID> -pl <watts>`
- `pkg-config` for some native deps

## Build & run

```bash
git clone https://github.com/rmems/vahtisiru.git
cd vahtisiru
cargo build --release
cargo run --bin vahtisiru
cargo run --bin vahtisiru -- --force-software-only --step-interval-ms 50
```

Workspace also builds the CSV validator:

```bash
cargo run -p vahtisiru-telemetry-csv -- samples.csv
```

## First interfaces

| Interface | Default |
|-----------|---------|
| Sensory publish (UDP datagrams) | `127.0.0.1:9900` (`--ipc-endpoint`) |
| Prometheus | `http://127.0.0.1:9000/metrics` |
| Lockfile | `/tmp/vahtisiru.lock` |
| Legacy lock (checked) | `/tmp/thalamic_relay.lock` — refuse start if live |

> There is no control/query IPC: the relay publishes `IpcMessage::Stimuli`
> and does not listen. The old `127.0.0.1:9898` control surface is retired.

## Example env + flags

```bash
VAHTISIRU_METRICS_IP=0.0.0.0 VAHTISIRU_IPC_DISABLED=true \
  cargo run --bin vahtisiru -- --force-software-only --step-interval-ms 50
```

## Software-only vs NvmlUnavailable

| Mode | How | Safety |
|------|-----|--------|
| Real NVML | Default (no flag) | Thresholds apply; missing/stale/invalid fail closed |
| Software-only | `--force-software-only` only | `simulated_software_only`; does **not** apply a new brake |
| NVML failure | Driver/device lookup failed without the flag | `NvmlUnavailable` — **fail closed** (not simulated) |

## Next

- [CLI and Configuration](CLI-and-Configuration)
- [UDP IPC](UDP-IPC)
- [Safety](Safety)
- [Telemetry CSV](Telemetry-CSV)

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
