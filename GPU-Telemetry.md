# GPU Telemetry

![Banner](images/banner.jpg)

**Modules:** `src/gpu.rs` (`HardwareBridge`, `NvmlActuator`), `src/telemetry.rs` (typed contract), `src/time.rs` (`SampleClock`)

## Typed `TelemetrySample` contract (GH#41)

Every reading is a `TelemetrySample<T>`:

| Field | Meaning |
|-------|---------|
| `signal` | Inventory signal (`SignalId`) |
| `value` | Engineering-unit value. **`None` for missing and non-finite** — never silent `0.0`/`NaN` |
| `observed_at` | Acquisition timestamp (unix ms) |
| `source` | Provenance (`TelemetrySource`) |
| `validity` | After range/freshness checks (`SampleValidity`) |
| `unit` | Engineering unit of `value` |

**Sources:** `nvml` (real), `nvml_unavailable` (driver failure — **fail closed**), `software_fallback` (only via `--force-software-only`; simulated numbers never drive thresholds).

## Timestamp provenance (`SampleClock`, RM-1335 / GH#69)

Process-local clock stamps every emitted frame: stable `session_id` (new on
restart), strictly increasing `batch_id`. Source wall time is preserved
separately (`timestamp_origin` / `source_time_status`). Freshness
(`telemetry_freshness_s`) uses receive-time `Instant`, not source wall time.

Safety-channel stale thresholds are `2 × 10 × acquisition_cadence_ms` (two
supervisor evaluation periods). Mapping re-evaluates held frames from receive
time and never upgrades an initial Missing/Invalid/Stale sample. The
`corpus-ipc` `timestamp` is emission wall time in Unix-epoch nanoseconds.

## UUID-scoped acquisition (GH#70)

Telemetry reads and power-limit queries are pinned to the GPU UUID bound at
startup (NVML index 0). Device re-enumeration cannot redirect sampling or a
brake. See [Safety](Safety).

## Hardware-telemetry CSV contract (RM-629)

Frozen five-column header (also exposed via the standalone
[`vahtisiru-telemetry-csv`](Telemetry-CSV) crate):

```text
timestamp_ms,gpu_temp_c,gpu_power_w,cpu_tctl_c,cpu_package_power_w
```

`header mismatch` fails closed; short / non-numeric / non-finite rows are
skipped; replay wraps and rewrites `timestamp_ms` to `tick + 1`. Hosted in
`vahtisiru::telemetry_csv` and `docs/telemetry_csv.md`. No Cargo dependency on
corinth-canal in either direction.

## Read path

1. Unless `--force-software-only`, try real sensors (NVML path, UUID-scoped).  
2. NVML/driver failure → `TelemetrySource::NvmlUnavailable` (fail closed).  
3. `--force-software-only` → simulated values, tagged `SoftwareFallback`.

## Related

- [Safety](Safety)
- [Telemetry CSV](Telemetry-CSV)
- [Architecture](Architecture)
- [UDP IPC](UDP-IPC)

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
