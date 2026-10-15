# SNN Integration

![Banner](images/banner.jpg)

> **Retired.** As of RM-1143 / GH#39, `vahtisiru` (formerly `thalamic-relay`) no
> longer runs an in-process spiking neural network. The `neuromod::SpikingNetwork`
> / `NeuroModulators` dependency, the `SpikingNetwork::with_dimensions` /
> `network.step` loop, and the UDP control surface that existed to drive it
> (`Stimuli` / `LearningReward` / `GetNeuroState` at `127.0.0.1:9898`, plus
> `--udp-addr`/`--num-channels`/`--num-lif`/`--num-izh`) were removed from
> `Cargo.toml`, the loop, and the docs (`docs/ipc.md` records the removal).

## Current split

- **vahtisiru** — sensory + deterministic hardware-safety relay:
  `HardwareBridge` acquisition, typed telemetry, `SafetyMachine` policy,
  UUID-scoped `NvmlActuator` brake, `corpus-ipc` sensory publish
  (`IpcMessage::Stimuli`), bounded queue.
- **brainstem-daemon** — SNN tick, neuromodulation, neural state,
  reward/plasticity. Consumes Vahtisiru sensory mappings if transport exists.
  **Cannot** inhibit or override the Vahtisiru brake.

## Sensory path to Brainstem

`TelemetryFrame::to_sensory_mapping()` is the deterministic mapping surface
toward `corpus-ipc` (GH#41 inventory: `gpu_temp_c`, `power_w`,
`gpu_clock_mhz`, `mem_util_pct` normalized to `[0, 1]`); it is **not** a
second wire schema. `publish` maps it into `corpus_ipc::StimulusBatch` and
sends `IpcMessage::Stimuli` via `CorpusIpcPublisher` / `IsolatedPublishQueue`
off the safety path.

## Related

- [UDP IPC](UDP-IPC)
- [Ecosystem](Ecosystem)

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
