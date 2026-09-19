# thalamic-relay

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Sensory + deterministic hardware-safety relay: hardware telemetry in → validated `corpus-ipc` sensory publish + fail-closed GPU safety brake → Prometheus.**

**Version:** 0.1.0 ([GitHub release v0.1.0](https://github.com/rmems/thalamic-relay/releases), 2026-08-05) | **MSRV:** 1.98.1 (single-sourced: `package.rust-version` is authoritative; edition 2024 is separate) | **License:** MIT OR Apache-2.0

Thalamic observes GPU/CPU hardware telemetry and publishes validated, normalized sensory mappings as canonical `corpus-ipc` `IpcMessage::Stimuli` UDP datagrams for Brainstem. It enforces a **fail-closed hardware safety brake** (NVML/`nvidia-smi` power-limit actuation) as an isolated failure domain — safety never waits on IPC, and Brainstem cannot override the brake. **No in-process SNN execution** (neural execution lives in `brainstem-daemon`); the old `127.0.0.1:9898` UDP control surface (`Stimuli`/`LearningReward`/`GetNeuroState`) is retired.

> **Not on crates.io** (as of 2026-09-16): CI qualifies crates.io packaging (`cargo package --locked`, `cargo publish --dry-run --locked`) but real `cargo publish` is manual and has not happened. Install from source.

## Features

| Area | Capability |
|------|------------|
| GPU telemetry | NVML / nvidia-smi → typed `TelemetrySample` contract (validity, freshness, provenance) |
| Safety | Pure `SafetyMachine` policy + `SafetyActuator` trait; thermal 85°C / power 350W critical; fail-closed SIGINT/SIGTERM shutdown; leftover-brake restart |
| Sensory IPC | `corpus-ipc` 0.1.0 `StimulusBatch` / `IpcMessage::Stimuli`, fire-and-forget UDP (default `127.0.0.1:9900`), off the safety path |
| Time | Monotonic `SampleClock`: `session_id` per restart, strictly increasing `batch_id`; `timestamp_origin` / `source_time_status` |
| Metrics | Prometheus `:9000/metrics` — safety/brake/transition/actuator-failure + shutdown counters |
| Library | Purpose-based public surface: `thalamic_relay::{telemetry, safety, publish}` (`#![deny(missing_docs)]`) |
| Process | Single-instance lockfile `/tmp/thalamic_relay.lock` |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Mission + DeepWiki map |
| [Getting Started](Getting-Started) | Build, run, config |
| [Architecture](Architecture) | Loop and modules |
| [UDP IPC](UDP-IPC) | corpus-ipc sensory contract |
| [CLI and Configuration](CLI-and-Configuration) | Flags / env |
| [GPU Telemetry](GPU-Telemetry) | TelemetrySample contract |
| [Safety](Safety) | States, brake, fail-closed shutdown |
| [SNN Integration](SNN-Integration) | Retired — now brainstem-daemon |
| [Prometheus and Logging](Prometheus-and-Logging) | Observability |
| [Testing](Testing) | GPU-less integration harness |
| [CI and Quality](CI-and-Quality) | GHA: exact MSRV + crates.io qualification |
| [Ecosystem](Ecosystem) | Sibling crates |
| [Glossary](Glossary) | Terms |

## Quick start

```bash
cargo build --release
cargo run --bin thalamic-relay
# software-only:
cargo run --bin thalamic-relay -- --force-software-only
# disable sensory publish (safety still evaluates):
cargo run --bin thalamic-relay -- --ipc-disabled
```

Sensory publish (default `127.0.0.1:9900`) — one JSON datagram per frame:

```json
{"Stimuli":{"session_id":"thalamic-relay","batch_id":1,"timestamp":1700000000000000000,"values":[0.65,0.571,0.6,0.0],"valid_mask":[true,true,true,true]}}
```

Metrics: `http://127.0.0.1:9000/metrics`

## License

Dual-licensed under MIT or Apache-2.0 at your option.


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
