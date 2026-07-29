# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
cargo test
```

## Coverage themes

| Area | Location |
|------|----------|
| CLI parse / env | `main.rs` unit tests |
| UDP Stimuli / Reward / GetNeuroState | `main.rs` |
| Invalid JSON / empty queue | `main.rs` |
| Safety Ok / Warn / Critical | `gpu.rs` |
| Simulated vs real telemetry edge cases | `gpu.rs` |
| RelayMetrics defaults | `cpu.rs` |

No external GPU required for the default unit suite (software paths + simulated telemetry).


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e09cd4a` (main)*
*Devin DeepWiki: commit `e09cd4a` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/thalamic-relay?branch=main)*

