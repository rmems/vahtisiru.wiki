# Ecosystem

![Banner](images/banner.jpg)

| Package | Relation |
|---------|----------|
| **vahtisiru** (this) | Sensory + deterministic hardware-safety relay; `corpus-ipc` sensory publish; Prometheus |
| **vahtisiru-telemetry-csv** | Workspace companion: zero-dep CSV contract validator/CLI |
| **corpus-ipc** (`Limen-Neural` / `rmems`, 0.1.0) | Canonical sensory wire schema (`IpcMessage::Stimuli`, `StimulusBatch`) |
| **brainstem-daemon** | SNN tick, neuromodulation, neural state, reward/plasticity. Consumes Vahtisiru sensory mappings. **Cannot** inhibit or override the brake |
| **corinth-canal** | Downstream CSV ingest; shares frozen header semantics (one-way copy, no Cargo dep) |
| **silicon-bridge** | FPGA export path — **not** a dependency here |
| **kinetic-signals** | Streaming kinetic features (consumer/sibling layer) |
| **metabolic-ledger** | Energy accounting (policy elsewhere) |
| **myelin-accelerator** | Low-level CUDA kernels |

## Retired from this crate

- **neuromod** (in-process SNN engine) — removed (RM-1143 / GH#39)
- Crate name **thalamic-relay** — renamed to **vahtisiru** (RM-1902 / #77)

## Explicit non-goals

- In-process SNN execution / neuromodulation  
- Control or query IPC (no reward signals, no neural-state exposure)  
- Built-in FPGA bridge  
- Multi-GPU selection  
- Domain-specific training loops  
- Full cluster orchestration  

## Related

- [Architecture](Architecture)
- [SNN Integration](SNN-Integration)
- [Telemetry CSV](Telemetry-CSV)

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
