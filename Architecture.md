# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Layout

```text
thalamic-relay/
├── src/
│   ├── main.rs        # tiny binary: thalamic_relay::run()
│   ├── daemon.rs      # supervisor loop, CLI, lockfile, shutdown, IPC publish wiring
│   ├── lib.rs         # re-exports purpose-based modules: telemetry, safety, publish
│   ├── telemetry.rs   # typed TelemetrySample contract (validity/freshness/provenance)
│   ├── telemetry_csv.rs # frozen hardware-telemetry CSV contract (RM-629)
│   ├── time.rs        # monotonic SampleClock: session_id / batch_id / timestamp provenance
│   ├── gpu.rs       # HardwareBridge acquisition, NvmlActuator (privileged, private)
│   ├── safety.rs      # pure SafetyMachine policy/state machine (no side effects)
│   ├── publish.rs     # CorpusIpcPublisher — detached, off the safety path
│   ├── shutdown.rs    # fail-closed SIGINT/SIGTERM + leftover-brake restart
│   └── cpu.rs         # RelayMetrics, metrics collector, init_telemetry
├── docs/            # safety.md, ipc.md, telemetry.md, telemetry_csv.md (normative)
├── CHANGELOG.md
└── .github/workflows/ci.yml
```

## Failure-domain split

- **Pure policy** (`safety.rs` — `SafetyMachine`): named states, hysteresis, brake *intents*. No side effects, no IPC.
- **Privileged actuation** (`gpu.rs` — `NvmlActuator` implementing `SafetyActuator`): `nvidia-smi` power-limit apply/release, private to the executable.
- **Sensory publish** (`publish.rs` — `CorpusIpcPublisher`): detached worker; `AbsentPublisher` / failing / slow / disconnected sinks **cannot stall** `SafetyMachine::evaluate`.
- **Library surface** (`thalamic_relay::{telemetry, safety, publish}`): reusable API with `#![deny(missing_docs)]` and a GPU-less consumer example. NVML/`nvidia-smi` backends, Prometheus init, CLI, process lock, and the supervisor loop are private to the binary.

## Main loop (simplified)

1. Parse CLI; acquire `/tmp/thalamic_relay.lock` **before** binding ports  
2. `init_telemetry` → tracing + Prometheus listener  
3. Detect leftover brake (adopt relay-owned 50% PL, leave operator caps untouched)  
4. Each tick (every `step_interval_ms`):  
   - Read telemetry (`HardwareBridge::read_telemetry_with`)  
   - `SampleClock` stamps `session_id` / strictly-increasing `batch_id`  
   - `SafetyMachine::evaluate` → brake intent (never waits on IPC)  
   - `CorpusIpcPublisher` fire-and-forget `IpcMessage::Stimuli` datagram (unless `--ipc-disabled`)  
   - Update `RelayMetrics` / safety gauges  
5. SIGINT/SIGTERM → controlled shutdown: join metrics + in-flight actuation with a bounded timeout, release the process lock; an unresolved critical/unverified/recovering brake **stays engaged** (fail closed)

## Runtime stack

| Piece | Crate / type |
|-------|----------------|
| Async | `tokio` |
| Sensory IPC | `corpus-ipc` 0.1.0 (`IpcMessage::Stimuli`, `StimulusBatch`) |
| GPU | `nvml-wrapper` + nvidia-smi fallbacks |
| Metrics | `metrics` + `metrics-exporter-prometheus` |
| Logging | `tracing` / `tracing-subscriber` |
| CLI | `clap` derive + env |
| Time | process-local `SampleClock` (`src/time.rs`) |

## Related

- [UDP IPC](UDP-IPC)
- [GPU Telemetry](GPU-Telemetry)
- [Safety](Safety)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
