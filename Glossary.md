# Glossary

![Banner](images/banner.jpg)

| Term | Meaning here |
|------|----------------|
| **vahtisiru** | This crate — sensory + deterministic hardware-safety relay (formerly `thalamic-relay`) |
| **thalamic-relay** | Pre-rename name (RM-1902 / #77); legacy lock path still checked |
| **HardwareBridge** | GPU acquisition (`src/gpu.rs`); privileged `NvmlActuator` brake |
| **TelemetrySample** | Typed reading: signal, value, observed_at, source, validity, unit |
| **SafetyMachine** | Pure safety policy state machine — no side effects |
| **SafetyPolicyConfig::resolve** | Device-aware power limits (85%/100% of NVML default, or operator pair) |
| **SafetyActuator** | Trait for brake apply/release; failures typed `ActuatorError` |
| **Emergency brake** | Cut GPU power limit (50% of device default) via `nvidia-smi -i <UUID> -pl` |
| **Fail closed** | Missing/stale/invalid telemetry → brake applies; shutdown never restores PL |
| **SampleClock** | Monotonic clock stamping `session_id` / `batch_id` |
| **IsolatedPublishQueue** | Bounded sensory buffer (default capacity 32; drop-oldest / reject-newest) |
| **`IpcMessage::Stimuli`** | Canonical `corpus-ipc` sensory datagram published to Brainstem |
| **vahtisiru-telemetry-csv** | Standalone zero-dep CSV contract validator crate + CLI |
| **brainstem-daemon** | SNN tick, neuromodulation, neural state, reward/plasticity |
| **Lockfile** | `/tmp/vahtisiru.lock` single-instance guard |
| **Software-only** | `--force-software-only` simulated telemetry (`SoftwareFallback`); never drives thresholds |

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
