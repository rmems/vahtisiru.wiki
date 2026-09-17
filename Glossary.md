# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Meaning here |
|------|----------------|
| **thalamic-relay** | This crate — sensory + deterministic hardware-safety relay |
| **HardwareBridge** | GPU acquisition (`src/gpu.rs`); privileged `NvmlActuator` brake |
| **TelemetrySample** | Typed reading: signal, value, observed_at, source, validity, unit |
| **SafetyMachine** | Pure safety policy state machine (`src/safety.rs`) — no side effects |
| **SafetyActuator** | Trait for brake apply/release; failures typed `ActuatorError` |
| **Emergency brake** | Cut GPU power limit (e.g. 50%) via `nvidia-smi -pl` |
| **Fail closed** | Missing/stale/invalid telemetry → brake applies; shutdown never dispatches a power-limit restore |
| **SampleClock** | Monotonic clock stamping `session_id` / `batch_id` (`src/time.rs`) |
| **`IpcMessage::Stimuli`** | Canonical `corpus-ipc` sensory datagram published to Brainstem |
| **brainstem-daemon** | SNN tick, neuromodulation, neural state, reward/plasticity |
| **Lockfile** | `/tmp/thalamic_relay.lock` single-instance guard |
| **Software-only** | `--force-software-only` simulated telemetry (`TelemetrySource::SoftwareFallback`); never drives thresholds |


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
