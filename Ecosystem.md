# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Package | Relation |
|---------|----------|
| **thalamic-relay** (this) | Telemetry + SNN step + UDP/Prometheus CLI |
| **neuromod** | In-process SNN engine (direct dependency 0.4.0) |
| **silicon-bridge** | FPGA export path — **not** a dependency here |
| **kinetic-signals** | Streaming kinetic features (consumer/sibling layer) |
| **brainstem-daemon** | Broader supervisory host patterns |
| **metabolic-ledger** | Energy accounting (policy elsewhere) |
| **myelin-accelerator** | Low-level CUDA kernels |

## Explicit non-goals

- Built-in FPGA bridge  
- Domain-specific training loops  
- Full cluster orchestration  

## Related

- [Architecture](Architecture)
- [SNN Integration](SNN-Integration)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e09cd4a` (main)*
*Devin DeepWiki: commit `e09cd4a` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/thalamic-relay?branch=main)*

