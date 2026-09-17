# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
cargo test
```

## GPU-less integration harness

The pure policy (`SafetyMachine`), typed telemetry, and publish path are
tested **without a GPU, without subprocesses, and without an event loop**:

- `FakeActuator` (in-memory `SafetyActuator`) makes apply/release
  deterministic — actuator-failure overlays are tested via typed errors.
- CSV edge matrix: schema freeze, blank/padded/skipping rows, short rows,
  truncated header mismatch, `header mismatch` fail-closed behavior.
- Monotonic clock: duplicate, backward, missing, and very large source
  timestamps do not regress the sample sequence.
- Shutdown contract: unresolved critical/unverified/recovering brake stays
  engaged; leftover-brake restart classified as adopted vs operator cap.
- Publish isolation: `AbsentPublisher` / failing / slow / disconnected
  sinks do not stall `SafetyMachine::evaluate`.

## Coverage themes

| Area | Location |
|------|----------|
| CLI parse / env | daemon unit tests |
| SafetyMachine states / hysteresis / worst-fault-wins | `safety.rs` |
| TelemetrySample validity / freshness / provenance | `telemetry.rs` |
| CSV contract edge matrix | `telemetry_csv.rs` |
| Monotonic clock provenance | `time.rs` |
| Shutdown + leftover-brake restart | `shutdown.rs` |
| Publish isolation | `publish.rs` |
| FakeActuator brake intent tests | `tests/` |

No external GPU required for the default unit suite (software paths +
simulated telemetry only; simulated numbers never drive thresholds).

## Related

- [CI and Quality](CI-and-Quality)
- [Safety](Safety)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
