# Overview

![Banner](images/banner.jpg)

Wiki map for **rmems/vahtisiru** (formerly `thalamic-relay`), grounded in package `main` @ `479f57d` (version **0.2.0**).

**Devin DeepWiki** (cross-check only; code wins):  
https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/vahtisiru?branch=main

> DeepWiki still also indexes the old name `rmems/thalamic-relay` and `Limen-Neural/thalamic-relay`. Prefer `rmems/vahtisiru`.

## One-line mission

Observe hardware telemetry, publish validated sensory mappings for Brainstem as `corpus-ipc`, and enforce a fail-closed GPU safety brake — a **sensory + hardware-safety relay**, not an SNN runtime.

## Rename (RM-1902 / #77)

| Old | New |
|-----|-----|
| Crate / binary `thalamic-relay` | `vahtisiru` |
| Env prefix `THALAMIC_*` | `VAHTISIRU_*` |
| Lock `/tmp/thalamic_relay.lock` | `/tmp/vahtisiru.lock` (legacy path still checked) |
| Module path `thalamic_relay::` | `vahtisiru::` |
| Repo `rmems/thalamic-relay` | `rmems/vahtisiru` |

## Architecture change (since August 2026)

Vahtisiru **no longer runs an in-process spiking neural network**. The `neuromod::SpikingNetwork` path and the UDP control surface (`Stimuli` / `LearningReward` / `GetNeuroState` at `127.0.0.1:9898`) were removed. Neural execution lives in `brainstem-daemon`. Vahtisiru publishes *to* Brainstem (`IpcMessage::Stimuli`, default `127.0.0.1:9900`) but never listens.

## DeepWiki → GitHub page map

| DeepWiki theme | GitHub wiki |
|----------------|-------------|
| Overview / crate layout | Home, Overview, Getting Started |
| Telemetry pipeline / CSV | GPU Telemetry, Telemetry CSV |
| Safety subsystem | Safety |
| Supervisor / metrics | Architecture, Prometheus and Logging |
| Sensory publishing | UDP IPC |
| telemetry-csv companion | Telemetry CSV |
| Testing / CI / release | Testing, CI and Quality |
| Glossary | Glossary |

## Page map

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro |
| [Getting Started](Getting-Started) | Install / run |
| [Architecture](Architecture) | Main loop + Mermaid |
| [CLI and Configuration](CLI-and-Configuration) | Flags |
| [UDP IPC](UDP-IPC) | corpus-ipc + bounded queue |
| [GPU Telemetry](GPU-Telemetry) | Typed telemetry contract |
| [Telemetry CSV](Telemetry-CSV) | Standalone validator crate/CLI |
| [Safety](Safety) | Device-aware policy, states, brakes |
| [SNN Integration](SNN-Integration) | Retired — brainstem-daemon |
| [Prometheus and Logging](Prometheus-and-Logging) | Metrics |
| [Testing](Testing) | GPU-less tests |
| [CI and Quality](CI-and-Quality) | MSRV + crates.io + GPU smoke + Linear |
| [Ecosystem](Ecosystem) | Boundaries |
| [Glossary](Glossary) | Terms |

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
