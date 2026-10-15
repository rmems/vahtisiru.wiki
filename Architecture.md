# Architecture

![Banner](images/banner.jpg)

## Layout

```text
vahtisiru/                         # workspace root
├── src/
│   ├── main.rs           # tiny binary: vahtisiru::run()
│   ├── daemon.rs         # supervisor loop, CLI, lockfile, shutdown, IPC wiring
│   ├── lib.rs            # re-exports: telemetry, safety, publish, telemetry_csv, time, shutdown
│   ├── telemetry.rs      # typed TelemetrySample contract
│   ├── telemetry_csv.rs  # in-crate CSV contract (RM-629)
│   ├── time.rs           # SampleClock: session_id / batch_id / provenance
│   ├── gpu.rs            # HardwareBridge, NvmlActuator (privileged, private)
│   ├── nvml_gate.rs      # NVML availability gate (private)
│   ├── safety.rs         # SafetyMachine + SafetyActuator trait
│   ├── safety/policy.rs  # SafetyPolicyConfig::resolve (device-aware power)
│   ├── publish.rs        # CorpusIpcPublisher, IsolatedPublishQueue
│   ├── shutdown.rs       # fail-closed SIGINT/SIGTERM + leftover-brake restart
│   └── cpu.rs            # RelayMetrics, metrics collector, init_telemetry
├── telemetry-csv/                  # workspace member: vahtisiru-telemetry-csv
│   ├── src/{lib,main}.rs           # zero-dep validator + CLI
│   └── tests/{cli,parity}.rs
├── docs/                 # safety.md, ipc.md, telemetry.md, telemetry_csv.md, gpu-hardware-validation.md
├── CHANGELOG.md
└── .github/workflows/{ci,gpu-hardware-smoke,linear-release}.yml
```

## Failure-domain split

- **Pure policy** (`safety` / `safety/policy`): named states, hysteresis, brake *intents*, device-aware power resolution. No side effects, no IPC.
- **Privileged actuation** (`gpu` — `NvmlActuator` implementing `SafetyActuator`): UUID-scoped `nvidia-smi -i <UUID> -pl <watts>`, private to the executable.
- **Sensory publish** (`publish` — `CorpusIpcPublisher` + `IsolatedPublishQueue`): detached worker; full-queue drops cannot stall `SafetyMachine::evaluate`.
- **Library surface** (`vahtisiru::{telemetry, safety, publish, telemetry_csv, time, shutdown}`): reusable API with `#![deny(missing_docs)]`. NVML backends, Prometheus init, CLI, process lock, and the supervisor loop are private to the binary.

## Telemetry → safety → publish loop

```mermaid
flowchart TD
  HW[NVIDIA GPU / NVML] -->|UUID-scoped read| ACQ[Acquire RawTelemetry]
  ACQ --> CLOCK[SampleClock stamp<br/>session_id / batch_id]
  CLOCK --> ASSESS[assess / TelemetryFrame]
  ASSESS --> SAFE[SafetyMachine::evaluate]
  SAFE -->|BrakeIntent| ACT[NvmlActuator<br/>nvidia-smi -i UUID -pl]
  ASSESS -->|to_sensory_mapping| Q[IsolatedPublishQueue<br/>bounded capacity]
  Q -->|detached worker| UDP[corpus-ipc UDP<br/>IpcMessage::Stimuli]
  SAFE --> MET[Prometheus :9000]
  Q --> MET
  ACT --> MET
  UDP -.->|best-effort| BS[brainstem-daemon]
  SAFE -.->|never waits on| UDP
```

Safety evaluates on a ~1 s cadence (every 10 ticks at default 100 ms acquisition). Publish and actuation failures are recorded and retried; they never block evaluation.

## Main loop (simplified)

1. Parse CLI; check legacy `/tmp/thalamic_relay.lock`; acquire `/tmp/vahtisiru.lock` **before** binding ports  
2. Resolve GPU identity once (NVML index 0 → immutable UUID); refuse power-limit mutation if resolution fails  
3. `SafetyPolicyConfig::resolve(device_default_w)` — power 85%/100% of device default unless operator overrides  
4. `init_telemetry` → tracing + Prometheus listener  
5. Detect leftover brake (adopt relay-owned 50% PL, leave operator caps untouched)  
6. Each tick (`--step-interval-ms`):  
   - Read telemetry scoped to the bound UUID  
   - `SampleClock` stamps `session_id` / strictly-increasing `batch_id`  
   - On safety cadence: `SafetyMachine::evaluate` → brake intent (never waits on IPC)  
   - Enqueue sensory frame into bounded `IsolatedPublishQueue` (unless `--ipc-disabled`)  
   - Update `RelayMetrics` / safety + queue gauges  
7. SIGINT/SIGTERM → controlled shutdown: join metrics + in-flight actuation with a bounded timeout, release the process lock; an unresolved critical/unverified/recovering brake **stays engaged** (fail closed)

## Runtime stack

| Piece | Crate / type |
|-------|----------------|
| Async | `tokio` |
| Sensory IPC | `corpus-ipc` 0.1.0 (`IpcMessage::Stimuli`, `StimulusBatch`) |
| GPU | `nvml-wrapper` + `nvidia-smi` actuation |
| Metrics | `metrics` + `metrics-exporter-prometheus` |
| Logging | `tracing` / `tracing-subscriber` |
| CLI | `clap` derive + env (`VAHTISIRU_*`) |
| Time | process-local `SampleClock` (`src/time.rs`) |
| CSV companion | `vahtisiru-telemetry-csv` (workspace, zero deps) |

## Related

- [UDP IPC](UDP-IPC)
- [GPU Telemetry](GPU-Telemetry)
- [Safety](Safety)
- [Telemetry CSV](Telemetry-CSV)

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
