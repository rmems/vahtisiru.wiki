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

## Hysteresis

- After brake: require configured consecutive **real Ok** readings before release (default 3).
- Simulated telemetry: **hold brake** (never release on fake Ok).
- Warn or critical **immediately after a successful release** re-applies.
- Failed apply/release is retried on the safety cadence, not every tick.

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

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
