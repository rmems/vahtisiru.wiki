# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Wiki map for **rmems/thalamic-relay**, grounded in package `main` @ `94dbd2e` (2026-09-16).

**Devin DeepWiki** (structure reference, same commit):  
https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main  

## One-line mission

Observe hardware telemetry, publish validated sensory mappings for Brainstem as `corpus-ipc`, and enforce a fail-closed GPU safety brake — a **sensory + hardware-safety relay**, not an SNN runtime.

## Architecture change (since August 2026)

Thalamic **no longer runs an in-process spiking neural network**. The `neuromod::SpikingNetwork` / `NeuroModulators` path and the UDP control surface that existed to drive it (`Stimuli` / `LearningReward` / `GetNeuroState` at `127.0.0.1:9898`, plus `--udp-addr`/`--num-channels`/`--num-lif`/`--num-izh`) were removed. Neural execution lives in `brainstem-daemon`. Thalamic publishes *to* Brainstem (`IpcMessage::Stimuli`, default `127.0.0.1:9900`) but never listens — there is no control/query IPC.

## DeepWiki → GitHub page map

| DeepWiki theme | GitHub wiki |
|----------------|-------------|
| Overview / purpose | Home, Overview, Getting Started |
| Core architecture / loop / sensory IPC | Architecture, UDP IPC, SNN Integration (retired) |
| Hardware / GPU / CPU telemetry | GPU Telemetry, Prometheus and Logging |
| Observability / safety | Safety, Prometheus and Logging |
| CI / tests / license / glossary | CI, Testing, Glossary |

## Page map

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro |
| [Getting Started](Getting-Started) | Install / run |
| [Architecture](Architecture) | Main loop |
| [CLI and Configuration](CLI-and-Configuration) | Flags |
| [UDP IPC](UDP-IPC) | corpus-ipc sensory contract |
| [GPU Telemetry](GPU-Telemetry) | Typed telemetry contract |
| [Safety](Safety) | Failure domain, states, brakes |
| [SNN Integration](SNN-Integration) | Retired — brainstem-daemon |
| [Prometheus and Logging](Prometheus-and-Logging) | Metrics |
| [Testing](Testing) | GPU-less tests |
| [CI and Quality](CI-and-Quality) | MSRV + crates.io qualification |
| [Ecosystem](Ecosystem) | Boundaries |
| [Glossary](Glossary) | Terms |


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
