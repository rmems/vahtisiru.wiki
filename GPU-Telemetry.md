# GPU Telemetry

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Modules:** `src/gpu.rs` (`HardwareBridge`, `NvmlActuator`), `src/telemetry.rs` (typed contract)

## Typed `TelemetrySample` contract (GH#41)

The old numeric `GpuTelemetry` fields are gone. Every reading is a
`TelemetrySample<T>`:

| Field | Meaning |
|-------|---------|
| `signal` | Which inventory signal this sample belongs to (`SignalId`) |
| `value` | Engineering-unit value. **`None` for missing and non-finite readings** — never a silent `0.0`/`NaN` |
| `observed_at` | Acquisition timestamp (unix ms) |
| `source` | Provenance of the acquisition path (`TelemetrySource`) |
| `validity` | Validity after range/freshness checks (`SampleValidity`) |
| `unit` | Engineering unit of `value` |

**Sources:** `nvml` (real), `nvml_unavailable` (NVML/driver failure — **fail closed**, not simulated), `software_fallback` (only via `--force-software-only`; simulated numbers never drive thresholds).

**Validity:** non-finite values become `value: None` + `Invalid`; out-of-range values keep the raw number marked `Invalid`; missing stays `None`. Freshness (`telemetry_freshness_s`) uses receive-time `Instant`, not source wall time.

## Timestamp provenance (`SampleClock`, `src/time.rs`, RM-1335)

Process-local clock stamps every emitted frame: stable `session_id` (new on
restart), strictly increasing `batch_id` (corpus-ipc `StimulusBatch` field
names). Source wall time is preserved separately from receive/emit time
(`timestamp_origin` / `source_time_status`). Duplicate, backward, missing, and
very large source timestamps do not regress the sample sequence. CSV/replay
rows share the same clock as live collectors.

## Hardware-telemetry CSV contract (`src/telemetry_csv.rs`, RM-629)

One-way copy of the frozen five-column header, hosted so producers can validate
before corinth ingest: `timestamp_ms,gpu_temp_c,gpu_power_w,cpu_tctl_c,cpu_package_power_w`.
Schema frozen — `header mismatch` fails closed; short / non-numeric / non-finite
rows are skipped; replay wraps and rewrites `timestamp_ms` to `tick + 1`. No
dependency in either direction; corinth's env-truth surface is not copied.
[`docs/telemetry_csv.md`](https://github.com/rmems/thalamic-relay/blob/main/docs/telemetry_csv.md).

## Read path

1. Unless `--force-software-only`, try real sensors (`nvidia-smi` / NVML path).  
2. NVML/driver failure → `TelemetrySource::NvmlUnavailable` (fail closed).  
3. `--force-software-only` → simulated values, tagged `SoftwareFallback`.

## Related

- [Safety](Safety) — thresholds on the same telemetry contract  
- [Architecture](Architecture)
- [UDP IPC](UDP-IPC)


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
