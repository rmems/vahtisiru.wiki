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

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
