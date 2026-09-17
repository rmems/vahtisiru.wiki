# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Package | Relation |
|---------|----------|
| **thalamic-relay** (this) | Sensory + deterministic hardware-safety relay; `corpus-ipc` sensory publish; Prometheus |
| **corpus-ipc** (`Limen-Neural`, 0.1.0) | Canonical sensory wire schema (`IpcMessage::Stimuli`, `StimulusBatch`) |
| **brainstem-daemon** | SNN tick, neuromodulation, neural state, reward/plasticity. Consumes thalamic sensory mappings. **Cannot** inhibit or override the Thalamic brake |
| **silicon-bridge** | FPGA export path — **not** a dependency here |
| **kinetic-signals** | Streaming kinetic features (consumer/sibling layer) |
| **metabolic-ledger** | Energy accounting (policy elsewhere) |
| **myelin-accelerator** | Low-level CUDA kernels |

## Retired from this crate

- **neuromod** (in-process SNN engine) — removed (RM-1143 / GH#39); neural
  execution now lives in `brainstem-daemon`.

## Explicit non-goals

- In-process SNN execution / neuromodulation  
- Control or query IPC (no reward signals, no neural-state exposure)  
- Built-in FPGA bridge  
- Domain-specific training loops  
- Full cluster orchestration  

## Related

- [Architecture](Architecture)
- [SNN Integration](SNN-Integration)


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
