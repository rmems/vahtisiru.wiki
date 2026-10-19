# Telemetry CSV

![Banner](images/banner.jpg)

Standalone workspace member **`vahtisiru-telemetry-csv`** (version **0.1.0**,
RM-1905 / [#83](https://github.com/rmems/vahtisiru/pull/83)) — a zero-dependency
validator for the frozen hardware-telemetry CSV contract that
[corinth-canal](https://github.com/rmems/corinth-canal) ingests. No NVML, GPU,
privileged commands, or the `vahtisiru` supervisor required.

The same semantics also live in-crate as `vahtisiru::telemetry_csv` for
producers that already depend on the main library. The companion crate exists
so CI and producers can validate **without** pulling supervisor dependencies.

## Frozen header

```text
timestamp_ms,gpu_temp_c,gpu_power_w,cpu_tctl_c,cpu_package_power_w
```

After trimming, the header must match **exactly**. Extra columns are a header
mismatch, not a compatible superset.

## CLI

```bash
cargo run -p vahtisiru-telemetry-csv -- samples.csv
# or after install:
vahtisiru-telemetry-csv samples.csv
vahtisiru-telemetry-csv --json broken.csv
cat samples.csv | vahtisiru-telemetry-csv -
```

| Exit | Meaning |
|------|---------|
| `0` | Contract-valid input with ≥1 usable row |
| `1` | Contract failure: empty input, header mismatch, or no usable rows |
| `2` | I/O or usage error |

`--json` prints a single-line object: `input`, `status`, `rows`, `skipped`, `error`.

## Library

```rust
use vahtisiru_telemetry_csv::{load_csv, parse_csv};

let result = load_csv(std::path::Path::new("samples.csv"))?;
assert!(result.has_usable_rows());
```

Semantics: whitespace-only lines ignored; malformed data rows skipped and
counted in `LoadResult.skipped`; `row_for_tick` replays with `timestamp_ms`
rewritten to `tick + 1`.

## Conformance fixtures

Shared byte-level fixtures for the frozen contract live in
[`tests/fixtures/telemetry_csv/`](https://github.com/rmems/vahtisiru/tree/main/tests/fixtures/telemetry_csv)
(RM-1904 / [#82](https://github.com/rmems/vahtisiru/pull/82)), pinned by
[`tests/telemetry_csv_conformance.rs`](https://github.com/rmems/vahtisiru/blob/main/tests/telemetry_csv_conformance.rs)
through the public `vahtisiru::telemetry_csv` API only. The fixture README
lists the normative reader rules and names downstream producers that may
vendor the directory (spikenaut-telemetry-etl#27, gaming-telemetry#50,
Theseus-Quarry#24). Two rules it spells out beyond the summary above: a
missing sensor value is a malformed row (not `None`, unlike the live
`TelemetrySample`), and individual fields are never trimmed, only whole lines.

| Fixture | Expected result |
|---------|-----------------|
| `canonical.csv` | `Ok`: 2 rows, `skipped = 0` |
| `canonical_crlf.csv` | Same as canonical (CRLF accepted) |
| `no_trailing_newline.csv` | Same as canonical |
| `header_extra_column.csv` | `Err(HeaderMismatch)` (the `session_label` producer case) |
| `header_mismatch.csv` | `Err(HeaderMismatch)` |
| `empty.csv` | `Err(Empty)` |
| `header_only.csv` | `Ok`: 0 rows, `!has_usable_rows()`; `row_for_tick` returns `None` |
| `malformed_rows.csv` | `Ok`: 3 rows (`timestamp_ms` 1000, 4000, 7000), `skipped = 7` (short row, `NaN`, `inf`, `-inf`, non-`u64` timestamp, extra column, non-numeric field) |
| `whitespace_lines.csv` | `Ok`: 2 rows, `skipped = 0` (whitespace-only lines ignored, not skipped) |

The test also checks `row_for_tick` wrap-around on the canonical rows and
that `format_csv` output starts with `HEADER`, ends with a newline, and
round-trips cleanly.

## Parity

`telemetry-csv/tests/parity.rs` keeps observable semantics aligned with
corinth-canal's one-way copy. There is **no** Cargo dependency either way;
copies may diverge — parity tests catch drift.

Normative docs: [`docs/telemetry_csv.md`](https://github.com/rmems/vahtisiru/blob/main/docs/telemetry_csv.md).

## Related

- [GPU Telemetry](GPU-Telemetry)
- [Getting Started](Getting-Started)
- [CI and Quality](CI-and-Quality)

---

*Last updated: 2026-10-19*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `4feb196`*
