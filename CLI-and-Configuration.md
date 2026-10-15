# CLI and Configuration

![Banner](images/banner.jpg)

`clap` derive with env vars (`src/daemon.rs` `Cli`). All env prefixes are **`VAHTISIRU_*`** (post-rename; `THALAMIC_*` is gone).

## Core

| Flag | Env | Default | Role |
|------|-----|---------|------|
| `--ipc-endpoint` | `VAHTISIRU_IPC_ENDPOINT` | `127.0.0.1:9900` | UDP destination for `corpus-ipc` `IpcMessage::Stimuli` |
| `--ipc-disabled` | `VAHTISIRU_IPC_DISABLED` | `false` | Disable sensory publication; safety still evaluates |
| `--ipc-session-id` | `VAHTISIRU_IPC_SESSION_ID` | empty | Override `session_id` on each `StimulusBatch`; empty keeps telemetry-generated session + sequence |
| `--metrics-ip` | `VAHTISIRU_METRICS_IP` | `127.0.0.1` | Prometheus host (**port always 9000**) |
| `--step-interval-ms` | `VAHTISIRU_STEP_INTERVAL_MS` | `100` | Acquisition tick (≥ 1 ms) |
| `--force-software-only` | `VAHTISIRU_FORCE_SOFTWARE_ONLY` | `false` | Simulated idle (`SoftwareFallback`); not `NvmlUnavailable` |
| `--gpu-hardware-smoke` | — | — | Read-only NVML identity/telemetry/PL check, then exit (no supervisor) |

## Sensory queue

| Flag | Env | Default | Role |
|------|-----|---------|------|
| `--sensory-queue-capacity` | `VAHTISIRU_SENSORY_QUEUE_CAPACITY` | `32` | Finite buffer size (1–4096) |
| `--sensory-queue-full-policy` | `VAHTISIRU_SENSORY_QUEUE_FULL_POLICY` | `drop-oldest` | Also `reject-newest` |

## Safety policy

| Flag | Env | Default | Role |
|------|-----|---------|------|
| `--safety-temp-warn-c` | `VAHTISIRU_SAFETY_TEMP_WARN_C` | `75.0` | Thermal warning (°C) |
| `--safety-temp-critical-c` | `VAHTISIRU_SAFETY_TEMP_CRITICAL_C` | `85.0` | Thermal critical (°C) |
| `--safety-power-warn-w` | `VAHTISIRU_SAFETY_POWER_WARN_W` | unset | Power warn override (W); requires critical override |
| `--safety-power-critical-w` | `VAHTISIRU_SAFETY_POWER_CRITICAL_W` | unset | Power critical override (W); cannot exceed known device default |
| `--safety-release-ok-streak` | `VAHTISIRU_SAFETY_RELEASE_OK_STREAK` | `3` | Consecutive healthy real evals to release brake |
| `--safety-max-sample-age-ms` | `VAHTISIRU_SAFETY_MAX_SAMPLE_AGE_MS` | `2000` | Can tighten, not relax, the 2000 ms telemetry limit |
| `--safety-max-acquisition-interval-ms` | `VAHTISIRU_SAFETY_MAX_ACQUISITION_INTERVAL_MS` | `100` | Max declared acquisition interval |

When power overrides are unset, `SafetyPolicyConfig::resolve` uses **85% / 100%** of the NVML device default power limit. No device default and no overrides → power policy unavailable (real telemetry fails closed).

> Retired (no longer accepted): `--udp-addr`, `--num-channels`, `--num-lif`, `--num-izh`.

Also: `RUST_LOG` for the tracing filter (subscriber defaults INFO).

```bash
vahtisiru --help
vahtisiru -V
vahtisiru-telemetry-csv --help
```

---

*Last updated: 2026-10-14*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `479f57d`*
