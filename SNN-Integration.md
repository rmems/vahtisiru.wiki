# SNN Integration

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Dependency

```toml
neuromod = "0.4.0"
```

## Construction

```rust
let mut network = SpikingNetwork::with_dimensions(num_lif, num_izh, num_channels);
let mut stimuli = vec![0.0_f32; network.num_channels];
let mut modulators = NeuroModulators::default(); // dopamine / cortisol / acetylcholine paths
```

## Per-step

1. Optionally update `stimuli` and modulators from UDP  
2. `network.step(&stimuli, &modulators)` → spike result / count  
3. Export counts into `RelayMetrics` and optional console dashboard  

## Boundary

- **thalamic-relay** owns the orchestration loop, telemetry, IPC, safety.  
- **neuromod** owns neuron models / network dynamics.  
- No in-tree silicon-bridge / FPGA export in this crate.

## Related

- [UDP IPC](UDP-IPC)
- [Ecosystem](Ecosystem)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `e09cd4a` (main)*
*Devin DeepWiki: commit `e09cd4a` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/thalamic-relay?branch=main)*

