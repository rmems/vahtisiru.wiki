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
- Supervisor fault table (RM-1459 / [#84](https://github.com/rmems/vahtisiru/pull/84)):
  `cargo test --lib supervisor` drives `Supervisor::step` in-process with
  `FakeActuator`, scripted or hanging telemetry acquirers, and an injected
  clock. Cases: hung NVML acquire (on the tick and on the post-actuation
  re-read), `sudo -n` denied on apply, release failure, apply in flight while
  telemetry turns healthy (no overlapping release), a panicking actuator
  worker, a slow sensory consumer, and `--force-software-only` with a leftover
  real brake. The tick sleep and signal `select!` in `daemon::run` are the
  only loop parts not covered in-process
- Safety independence ([#85](https://github.com/rmems/vahtisiru/pull/85), `15a3bc6`): `cargo test --test safety_independence` proves the snapshot sequence is identical when a shadow/learned advisor is absent, panics, returns NaN/inf garbage, or recommends the opposite action; statically checks that `src/safety*.rs` does not reference `corpus_ipc`, `publish`, `gpu`, `daemon`, NVML, tokio, or Brainstem; and covers exact threshold, freshness, and hysteresis boundaries plus trip events. Supervisor tests add a spawned-apply episode, a gate-busy-then-dropped apply, and a panicking publisher on a publish-only tick
- Companion crate: `telemetry-csv/tests/{cli,parity}.rs`
- Shared conformance fixtures: `tests/telemetry_csv_conformance.rs` runs every
  file in `tests/fixtures/telemetry_csv/` through the public
  `vahtisiru::telemetry_csv` API (RM-1904 / [#82](https://github.com/rmems/vahtisiru/pull/82));
  see [Telemetry CSV](Telemetry-CSV#conformance-fixtures)

## Coverage themes

| Area | Location |
|------|----------|
| CLI parse / env | `daemon` unit tests |
| Supervisor step / fault injection | `supervisor` (`cargo test --lib supervisor`) |
| SafetyMachine states / hysteresis / worst-fault-wins | `safety` |
| Learned-component independence, boundaries, trip events | `tests/safety_independence.rs` |
| `safety_trips_total{reason}` export | `cpu` |
| Device-aware power resolve | `safety/policy` |
| TelemetrySample validity / freshness / provenance | `telemetry` |
| CSV contract (in-crate + companion) | `telemetry_csv`, `vahtisiru-telemetry-csv` |
| Monotonic clock provenance | `time` |
| Shutdown + leftover-brake restart | `shutdown` |
| Publish isolation + queue retention | `publish` |
| Library consumer API | `tests/library_surface.rs` |
| Frozen CSV contract fixtures | `tests/telemetry_csv_conformance.rs` + `tests/fixtures/telemetry_csv/` |
| FakeActuator brake intent | `tests/` |

No external GPU required for the default unit suite. Trusted GPU hardware
validation is a separate maintainer-dispatched workflow (see [CI and Quality](CI-and-Quality)).

---

*Last updated: 2026-10-21*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `15a3bc6`*
