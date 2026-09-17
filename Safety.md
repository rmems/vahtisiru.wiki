# Safety

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Normative contract:** [`docs/safety.md`](https://github.com/rmems/thalamic-relay/blob/main/docs/safety.md) (GH#42).

Safety evaluation is an **isolated failure domain**: it continues with Brainstem
completely absent, never waits on `corpus-ipc` send/disconnect/slow consumers,
and Brainstem has **no** authority to override hard-safety policy — no IPC
command can inhibit the brake.

## Architecture: pure policy + privileged actuator

- `src/safety.rs` — pure `SafetyMachine` state machine: named states, hysteresis,
  brake **intents**. No side effects, no IPC.
- `src/gpu.rs` — privileged `NvmlActuator` implementing the `SafetyActuator`
  trait (`nvidia-smi` power-limit apply/release). Private to the executable;
  the actuator defines no safety semantics. Failures are typed `ActuatorError`.
- `tests/` — in-memory `FakeActuator` enables deterministic apply/release
  tests with no GPU or subprocess.

## Named states (`SafetyState`)

| State | When | Brake policy |
|-------|------|--------------|
| `healthy_real` | NVML, valid temp/power, below warn, brake released | none |
| `warning` | Valid warn-band (75–85 °C or 300–350 W) | hold if on; **re-apply if just released** |
| `critical_braked` | Valid temp > 85 °C or power > 350 W | apply / hold |
| `recovering` | Brake on; consecutive **real** Ok streak | release after 3 Ok |
| `telemetry_missing` | Missing sample (incl. `NvmlUnavailable`) | apply / hold (fail closed) |
| `telemetry_stale` | Older than stale threshold | apply / hold |
| `telemetry_invalid` | Non-finite or out of engineering range | apply / hold |
| `simulated_software_only` | `--force-software-only` | do not apply; **hold** if already on; reset hysteresis |
| `actuator_failure` | Last apply/release failed | overlay; retry last intent |

Missing > invalid > stale when channels disagree; equal rank prefers `gpu_temp_c`.

## Hysteresis

- After brake: require **3 consecutive real Ok** readings before release.
- Simulated telemetry: **hold brake** (never release on fake Ok).
- Warn or critical **immediately after a successful release** re-applies.

## Emergency brake

- `apply_emergency_brake(pct)` — main loop uses **0.5** (50% power limit) via `nvidia-smi -pl`  
- `release_emergency_brake()` — restore default power limit  
- Apply/release run on **blocking** tokio tasks so the async loop is not stalled  

## Fail-closed shutdown + leftover-brake restart (GH#51)

- SIGINT/SIGTERM leave the run loop through a controlled path: joins metrics
  collection and in-flight actuation with a bounded timeout, releases the
  process lock.
- Shutdown **never dispatches a new power-limit restore**: an unresolved
  critical/unverified/recovering brake **stays engaged**.
- Restart classifies current vs default power limit: a relay-owned 50%
  leftover is adopted (released only after the normal Ok streak), while an
  operator-configured sub-default cap is left untouched. Simulated telemetry
  cannot authorize release of a real persistent brake.

## Process safety

- Lockfile `/tmp/thalamic_relay.lock` with PID  
- Stale lock reclaimed only if recorded PID is dead  
- Unreadable lock → refuse to start (fail closed)  
- Lock acquired **before** metrics/IPC bind  

## Related

- [GPU Telemetry](GPU-Telemetry)
- [CLI and Configuration](CLI-and-Configuration)


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
