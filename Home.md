# vahtisiru

![A watchful shield-like instrument beside a thermal waveform, with an isolated safety lane around a generic hardware module](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/vahtisiru?branch=main)

**Sensory + deterministic hardware-safety relay:** hardware telemetry in → validated `corpus-ipc` sensory publish + fail-closed GPU safety brake → Prometheus.

| | |
|--|--|
| **Version** | 0.2.0 (`Cargo.toml`; prepared, not yet published to crates.io) |
| **Tip (main)** | `4feb196` |
| **MSRV** | 1.98.1 (`package.rust-version`; edition 2024 is separate) |
| **License** | MIT OR Apache-2.0 |
| **Repo** | https://github.com/rmems/vahtisiru |
| **Live wiki** | https://github.com/rmems/vahtisiru/wiki |
| **Formerly** | `thalamic-relay` (renamed RM-1902 / [#77](https://github.com/rmems/vahtisiru/pull/77)) |

Vahtisiru observes GPU/CPU hardware telemetry and publishes validated, normalized sensory mappings as canonical `corpus-ipc` `IpcMessage::Stimuli` UDP datagrams for Brainstem. It enforces a **fail-closed hardware safety brake** (NVML/`nvidia-smi` power-limit actuation, scoped to a startup-resolved GPU UUID) as an isolated failure domain — safety never waits on IPC, and Brainstem cannot override the brake. **No in-process SNN execution** (neural execution lives in `brainstem-daemon`); the old `127.0.0.1:9898` UDP control surface is retired.

> **Not on crates.io** (as of tip `4feb196`): CI qualifies crates.io packaging (`cargo package --locked`, `cargo publish --dry-run --locked`) but real `cargo publish` is manual. First intended publish version is **0.2.0**. Install from source.

## Features

| Area | Capability |
|------|------------|
| GPU telemetry | NVML → typed `TelemetrySample` (validity, freshness, provenance); UUID-scoped device targeting |
| Safety | Pure `SafetyMachine` + `SafetyActuator`; device-aware power limits (85%/100% of NVML default, or operator overrides); thermal defaults 75/85 °C; fail-closed SIGINT/SIGTERM; leftover-brake restart |
| Sensory IPC | `corpus-ipc` 0.1.0 `StimulusBatch` / `IpcMessage::Stimuli`, fire-and-forget UDP (default `127.0.0.1:9900`), bounded queue with drop metrics |
| Time | Monotonic `SampleClock`: `session_id` per restart, strictly increasing `batch_id`; freshness vs safety cadence |
| Metrics | Prometheus `:9000/metrics` — safety/brake/transition/actuator-failure + sensory-queue depth/capacity/drops |
| CSV validator | Workspace crate `vahtisiru-telemetry-csv` + CLI (RM-1905 / [#83](https://github.com/rmems/vahtisiru/pull/83)) |
| Library | `vahtisiru::{telemetry, safety, publish, telemetry_csv, time, shutdown}` (`#![deny(missing_docs)]`) |
| Process | Lockfile `/tmp/vahtisiru.lock` (refuses start if legacy `/tmp/thalamic_relay.lock` is live) |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Mission + DeepWiki map |
| [Getting Started](Getting-Started) | Build, run, config |
| [Architecture](Architecture) | Loop, modules, Mermaid |
| [UDP IPC](UDP-IPC) | corpus-ipc sensory contract + queue |
| [CLI and Configuration](CLI-and-Configuration) | Flags / env (`VAHTISIRU_*`) |
| [GPU Telemetry](GPU-Telemetry) | TelemetrySample + CSV contract |
| [Telemetry CSV](Telemetry-CSV) | Standalone `vahtisiru-telemetry-csv` crate/CLI |
| [Safety](Safety) | States, device-aware policy, brake, fail-closed |
| [SNN Integration](SNN-Integration) | Retired — brainstem-daemon |
| [Prometheus and Logging](Prometheus-and-Logging) | Observability + queue metrics |
| [Testing](Testing) | GPU-less harness |
| [CI and Quality](CI-and-Quality) | GHA: MSRV, crates.io qual, GPU smoke, Linear release |
| [Ecosystem](Ecosystem) | Sibling crates |
| [Glossary](Glossary) | Terms |

## Quick start

```bash
cargo build --release
cargo run --bin vahtisiru
# software-only:
cargo run --bin vahtisiru -- --force-software-only
# disable sensory publish (safety still evaluates):
cargo run --bin vahtisiru -- --ipc-disabled
# validate a telemetry CSV before corinth ingest:
cargo run -p vahtisiru-telemetry-csv -- samples.csv
```

Sensory publish (default `127.0.0.1:9900`) — one JSON datagram per frame:

```json
{"Stimuli":{"session_id":"…","batch_id":1,"timestamp":1700000000000000000,"values":[0.65,0.571,0.6,0.0],"valid_mask":[true,true,true,true]}}
```

Metrics: `http://127.0.0.1:9000/metrics`

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: 2026-10-19*

## Latest documentation refresh

- [Acquisition deadlines and release ordering](Safety#acquisition-deadlines-and-release-ordering)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/vahtisiru?branch=main)
- [Repository revision reviewed](https://github.com/rmems/vahtisiru/tree/f90eb115ec96fc5dd5b4d4ca2351764da2f7fc88)

*Wiki updates by Codex (OpenAI).*
