# Testing

![Banner](images/banner.jpg)

```bash
cargo test
cargo test -p vahtisiru-telemetry-csv
```

## GPU-less integration harness

The pure policy (`SafetyMachine`), typed telemetry, and publish path are
tested **without a GPU, without subprocesses, and without an event loop**:

- `FakeActuator` (in-memory `SafetyActuator`) makes apply/release deterministic
- CSV edge matrix: schema freeze, blank/padded/skipping rows, short rows,
  truncated header mismatch, `header mismatch` fail-closed
- Monotonic clock: duplicate, backward, missing, and very large source
  timestamps do not regress the sample sequence
- Shutdown contract: unresolved brake stays engaged; leftover-brake restart
  classified as adopted vs operator cap
- Publish isolation: `AbsentPublisher` / failing / slow / disconnected /
  full-queue sinks do not stall `SafetyMachine::evaluate`
- Device-aware policy: `SafetyPolicyConfig::resolve` against device defaults
  and operator overrides
- Companion crate: `telemetry-csv/tests/{cli,parity}.rs`

## Coverage themes

| Area | Location |
|------|----------|
| CLI parse / env | `daemon` unit tests |
| SafetyMachine states / hysteresis / worst-fault-wins | `safety` |
| Device-aware power resolve | `safety/policy` |
| TelemetrySample validity / freshness / provenance | `telemetry` |
| CSV contract (in-crate + companion) | `telemetry_csv`, `vahtisiru-telemetry-csv` |
| Monotonic clock provenance | `time` |
| Shutdown + leftover-brake restart | `shutdown` |
| Publish isolation + queue retention | `publish` |
| Library consumer API | `tests/library_surface.rs` |
| FakeActuator brake intent | `tests/` |

No external GPU required for the default unit suite. Trusted GPU hardware
validation is a separate maintainer-dispatched workflow (see [CI and Quality](CI-and-Quality)).

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
