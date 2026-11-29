# Safety

![Banner](images/banner.jpg)

**Normative contract:** [`docs/safety.md`](https://github.com/rmems/vahtisiru/blob/main/docs/safety.md) (GH#42).

Safety evaluation is an **isolated failure domain**: it continues with Brainstem
completely absent, never waits on `corpus-ipc` send/disconnect/slow consumers,
and Brainstem has **no** authority to override hard-safety policy.

## Architecture: pure policy + privileged actuator

- `src/safety.rs` + `src/safety/policy.rs` — pure `SafetyMachine` / `SafetyPolicyConfig::resolve`: named states, hysteresis, brake **intents**, device-aware power. No side effects, no IPC.
- `src/gpu.rs` — privileged `NvmlActuator` implementing `SafetyActuator` (`nvidia-smi -i <UUID> -pl <watts>`). Private to the executable; failures are typed `ActuatorError`.
- Tests — in-memory `FakeActuator` for deterministic apply/release with no GPU.

## Device-aware power policy

`SafetyPolicyConfig::resolve(device_default_w)`:

| Inputs | Effective power limits |
|--------|------------------------|
| Both `--safety-power-warn-w` and `--safety-power-critical-w` set | Operator pair (critical cannot exceed known device default) |
| Neither set, NVML default known | **85% / 100%** of device default (`power_limit_source = device_default`) |
| Neither set, no device default | Power policy unavailable → real telemetry fails closed |
| Only one of warn/critical set | `PolicyError` (must be supplied together) |

Thermal defaults remain operator policy: warn **75 °C**, critical **85 °C** (not inferred from vendor capabilities).

## Scoped GPU identity (GH#70 / RM-1850)

At startup the relay resolves NVML index 0 once, reads its immutable UUID,
validates shape, and confirms `device_by_uuid` round-trip. Every telemetry
read, power-limit query, and brake command for the process lifetime is scoped
to that UUID:

```text
timeout -k 2 5s sudo -n nvidia-smi -i <UUID> -pl <watts>
```

If resolution fails: log, continue with fail-closed `NvmlUnavailable` telemetry,
and **refuse** power-limit mutation (no command is built). Never falls back to
another device; no mid-run re-resolve. Single-GPU (index 0) supervisor only.

## Named states (`SafetyState`)

| State | When | Brake policy |
|-------|------|--------------|
| `healthy_real` | NVML, valid temp/power, below warn, brake released | none |
| `warning` | Valid warn-band | hold if on; **re-apply if just released** |
| `critical_braked` | Valid temp or power exceeds critical | apply / hold |
| `recovering` | Brake on; consecutive **real** Ok streak | release after configured Ok streak (default 3) |
| `telemetry_missing` | Missing sample (incl. `NvmlUnavailable`) | apply / hold (fail closed) |
| `telemetry_stale` | Older than stale threshold (`2 × 10 × acquisition_cadence_ms`) | apply / hold |
| `telemetry_invalid` | Non-finite or out of engineering range | apply / hold |
| `simulated_software_only` | `--force-software-only` | do not apply; **hold** if already on; reset hysteresis |
| `actuator_failure` | Last apply/release failed | overlay; retry last intent |

Missing > invalid > stale when channels disagree; equal rank prefers `gpu_temp_c`.

Classification re-validates every safety sample that claims `Valid`: it must be finite, inside the channel's contract range (0–125 °C, 0–2000 W), labelled as that channel, and observed no later than the frame's `acquired_at`. Otherwise it is `telemetry_invalid`, even for a hand-built or deserialized frame ([#85](https://github.com/rmems/vahtisiru/pull/85), `15a3bc6`).

## Hysteresis

- After brake: require configured consecutive **real Ok** readings before release (default 3).
- Simulated telemetry: **hold brake** (never release on fake Ok).
- Warn or critical **immediately after a successful release** re-applies.
- Failed apply/release is retried on the safety cadence, not every tick.

## Trip events and reason codes ([#85](https://github.com/rmems/vahtisiru/pull/85), `15a3bc6`)

Every `FrameAssessment` and `SafetySnapshot` carries a closed `SafetyReason` code (19 values in `SafetyReason::ALL`): `healthy`, `simulated`, `thermal_critical`, `power_critical`, `thermal_warn`, `power_warn`, `temp_missing`, `power_missing`, `temp_invalid`, `power_invalid`, `temp_stale`, `power_stale`, `policy_stale`, `power_policy_unavailable`, `no_telemetry_yet`, `leftover_brake`, `brake_released`, `apply_failed`, `release_failed`. Free-text `last_reason` is for logs only and never a metric label.

`SafetySnapshot::trip` is `Some(code)` only on the `evaluate` step that opens a fail-closed episode (critical, missing, invalid, or stale while no episode is open). The episode closes only when an evaluation finds the brake not wanted, not engaged, and no apply in flight. An apply counts as in flight only after the supervisor actually spawned its worker (`SafetyMachine::apply_dispatched`) and before `Applied`/`ApplyFailed` is recorded, so an `Apply` parked behind a busy NVML gate and then dropped does not hold the episode open. Holding the brake, warn re-applies, recovery, late actuator acks, `record_actuator`, and adopting a leftover brake never count as new trips. `SafetyMachine::trips_total()` counts them; the supervisor logs `SAFETY TRIP reason=<code> state=<state>` and increments `safety_trips_total{reason}`. This bookkeeping never changes `desired_brake`, the intent, or the state.

## Learned components have no input

`SafetyMachine::evaluate` takes only a `TelemetryFrame` and its immutable `SafetyPolicy`; no parameter, trait, or IPC message lets a learned / SNN / Brainstem component suppress, delay, or override a trip. Sensory publication goes through `publish::try_publish_isolated` (on both evaluation and publish-only ticks), which catches a publisher panic, records a `send_failed` drop, and returns `PublishError::SendFailed("sensory publisher panicked")`. It does not protect against a publisher that blocks.

## Emergency brake

- Apply uses **50%** of the device default power limit (`BRAKE_FRACTION`) via UUID-scoped `nvidia-smi`
- Release restores the default power limit
- Apply/release run on **blocking** tokio tasks so the async loop is not stalled

## Fail-closed shutdown + leftover-brake restart (GH#51)

- SIGINT/SIGTERM: join metrics + in-flight actuation with a bounded timeout, release the process lock.
- Shutdown **never dispatches a new power-limit restore**: unresolved critical/unverified/recovering brake **stays engaged**.
- Restart classifies current vs default PL: relay-owned 50% leftover is adopted; operator-configured sub-default cap is left untouched. Simulated telemetry cannot authorize release of a real persistent brake.

## Process safety

- Lockfile `/tmp/vahtisiru.lock` with PID
- Legacy `/tmp/thalamic_relay.lock` checked: refuse start if a live PID holds it; clear when dead
- Stale lock reclaimed only if recorded PID is dead
- Unreadable lock → refuse to start (fail closed)
- Lock acquired **before** metrics/IPC bind

## Related

- [GPU Telemetry](GPU-Telemetry)
- [CLI and Configuration](CLI-and-Configuration)
- [Architecture](Architecture)

---

*Last updated: 2026-10-21*

## Acquisition deadlines and release ordering

GPU telemetry acquisition has a 900 ms step budget and the safety policy has a separate one-second evaluation deadline. One shared gate permits only one blocking NVML operation at a time. If a driver call remains stuck past the budget, the daemon records telemetry as unavailable and evaluates fail-closed without spawning more blocked workers. A newer safety decision can supersede an in-flight release. The telemetry contract documents failure reasons and their counters.

[docs/safety.md](https://github.com/rmems/vahtisiru/blob/f90eb115ec96fc5dd5b4d4ca2351764da2f7fc88/docs/safety.md) | [docs/telemetry.md](https://github.com/rmems/vahtisiru/blob/f90eb115ec96fc5dd5b4d4ca2351764da2f7fc88/docs/telemetry.md) | [src/supervisor.rs](https://github.com/rmems/vahtisiru/blob/f90eb115ec96fc5dd5b4d4ca2351764da2f7fc88/src/supervisor.rs)
