# UDP IPC

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Thalamic **publishes** sensory data; it does not listen. The old **control**
surface (`Stimuli` / `LearningReward` / `GetNeuroState` JSON at
`127.0.0.1:9898`) was retired when in-process SNN execution was removed
(RM-1143 / GH#39). There is still **no control/query IPC**: the relay does not
bind a listen port, does not accept reward signals, and does not expose neural
state.

## Sensory publish: `corpus-ipc` `IpcMessage::Stimuli`

One datagram = one JSON `IpcMessage` value, serde externally tagged. The
supervisor binds an ephemeral local socket and `sendto`s one datagram per
frame to the destination (default `127.0.0.1:9900`, `--ipc-endpoint` /
`THALAMIC_IPC_ENDPOINT`); `--ipc-disabled` turns it off entirely (safety
still evaluates).

```json
{"Stimuli":{"session_id":"thalamic-relay","batch_id":1,"timestamp":1700000000000000000,"values":[0.65,0.5714286,0.6,0.0],"valid_mask":[true,true,true,true]}}
```

- `timestamp`: unix nanoseconds (`observed_at` unix-ms × 1e6).
- `batch_id`: increments per successful enqueue; `session_id` defaults to
  `thalamic-relay` (`--ipc-session-id`), empty omits it. A restart is a new
  `session_id` with `batch_id` reset to 0.
- `valid_mask[i] == false` means channel *i* has no valid reading this tick;
  the corresponding `values[i]` is the corpus-ipc placeholder `0.0` and is
  **not** a real zero.

### Channel order (GH#41 runtime-input inventory)

| Index | Signal | Normalized when `Valid` |
|-------|--------|-------------------------|
| 0 | `gpu_temp_c` | linear 0…100 °C → `[0, 1]` |
| 1 | `power_w` | linear 0…350 W → `[0, 1]` |
| 2 | `gpu_clock_mhz` | linear 0…2500 MHz → `[0, 1]` |
| 3 | `mem_util_pct` | linear 0…100 % → `[0, 1]` |

Metadata carries `acquisition_source` (`nvml`, `software_fallback`, or
`nvml_unavailable`), cadence, per-channel validity, and stale thresholds.
Hardware-policy thresholds (85 °C / 350 W) are **not** part of this schema.

## Off the safety path

`CorpusIpcPublisher` runs detached from the supervisor loop. Send failures,
disconnects, slow consumers, and Brainstem absence **cannot stall**
`SafetyMachine::evaluate` — `AbsentPublisher` / `IsolatedPublishQueue`
absorb the failure. Brainstem has no authority over Thalamic hard-safety
policy: there is no IPC command that can inhibit the brake.

Normative contract: [`docs/ipc.md`](https://github.com/rmems/thalamic-relay/blob/main/docs/ipc.md).

## Related

- [GPU Telemetry](GPU-Telemetry)
- [Safety](Safety)
- [CLI and Configuration](CLI-and-Configuration)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
