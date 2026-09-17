# SNN Integration

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

> **Retired.** As of RM-1143 / GH#39, `thalamic-relay` no longer runs an
> in-process spiking neural network. The `neuromod::SpikingNetwork` /
> `NeuroModulators` dependency, the `SpikingNetwork::with_dimensions` /
> `network.step` loop, and the UDP control surface that existed to drive it
> (`Stimuli` / `LearningReward` / `GetNeuroState` at `127.0.0.1:9898`, plus
> `--udp-addr`/`--num-channels`/`--num-lif`/`--num-izh`) were removed from
> `Cargo.toml`, the loop, and the docs (`docs/ipc.md` records the removal).

## Current split

- **thalamic-relay** — sensory + deterministic hardware-safety relay:
  `HardwareBridge` acquisition, typed telemetry, `SafetyMachine` policy,
  `NvmlActuator` brake, `corpus-ipc` sensory publish (`IpcMessage::Stimuli`).
- **brainstem-daemon** — SNN tick, neuromodulation, neural state,
  reward/plasticity. Consumes thalamic sensory mappings if transport exists.
  **Cannot** inhibit or override the Thalamic brake.

## Sensory path to Brainstem

`TelemetryFrame::to_sensory_mapping()` is the deterministic mapping surface
toward `corpus-ipc` (GH#41 inventory: `gpu_temp_c`, `power_w`,
`gpu_clock_mhz`, `mem_util_pct` normalized to `[0, 1]`); it is **not** a
second wire schema. `publish` maps it into `corpus_ipc::StimulusBatch` and
sends `IpcMessage::Stimuli` via `CorpusIpcPublisher`, using
`AbsentPublisher` / `IsolatedPublishQueue` off the safety path.

## Related

- [UDP IPC](UDP-IPC)
- [Ecosystem](Ecosystem)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
