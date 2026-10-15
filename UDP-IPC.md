# UDP IPC

![Banner](images/banner.jpg)

Vahtisiru **publishes** sensory data; it does not listen. The old **control**
surface (`Stimuli` / `LearningReward` / `GetNeuroState` JSON at
`127.0.0.1:9898`) was retired when in-process SNN execution was removed
(RM-1143 / GH#39). There is still **no control/query IPC**.

## Sensory publish: `corpus-ipc` `IpcMessage::Stimuli`

One datagram = one JSON `IpcMessage` value, serde externally tagged. The
supervisor binds an ephemeral local socket and `sendto`s to the destination
(default `127.0.0.1:9900`, `--ipc-endpoint` / `VAHTISIRU_IPC_ENDPOINT`);
`--ipc-disabled` turns it off entirely (safety still evaluates).

```json
{"Stimuli":{"session_id":"…","batch_id":1,"timestamp":1700000000000000000,"values":[0.65,0.5714286,0.6,0.0],"valid_mask":[true,true,true,true]}}
```

- `timestamp`: emission wall time in Unix-epoch nanoseconds (not the freshness clock).
- `batch_id`: increments per successful enqueue; `session_id` defaults to the
  telemetry-generated session when `--ipc-session-id` is empty (`DEFAULT_IPC_SESSION_ID`).
  A restart is a new `session_id` with `batch_id` reset.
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

## Bounded sensory queue (RM-1329 / GH#56, GH#68)

`IsolatedPublishQueue` is a validated finite buffer:

- Capacity: `--sensory-queue-capacity` / `VAHTISIRU_SENSORY_QUEUE_CAPACITY` (default **32**, range 1–4096)
- Full policy: `--sensory-queue-full-policy` / `VAHTISIRU_SENSORY_QUEUE_FULL_POLICY` (`drop-oldest` default, or `reject-newest`)
- Session-scoped sequence keys keep newest frames under pressure (`session_seq` / `batch_id` mapping)
- Validation failures call `record_publish_loss` without stalling safety

Prometheus: `sensory_queue_depth`, `sensory_queue_capacity`, `sensory_queue_enqueued_total`, `sensory_queue_dropped_total{reason}`, `sensory_queue_full_policy{policy}`.

## Off the safety path

`CorpusIpcPublisher` runs detached from the supervisor loop. Send failures,
disconnects, slow consumers, queue drops, and Brainstem absence **cannot stall**
`SafetyMachine::evaluate`. Brainstem has no authority over Vahtisiru hard-safety
policy: there is no IPC command that can inhibit the brake.

Normative contract: [`docs/ipc.md`](https://github.com/rmems/vahtisiru/blob/main/docs/ipc.md).

## Related

- [GPU Telemetry](GPU-Telemetry)
- [Safety](Safety)
- [CLI and Configuration](CLI-and-Configuration)
- [Prometheus and Logging](Prometheus-and-Logging)

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
