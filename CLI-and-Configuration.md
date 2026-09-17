# CLI and Configuration

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`clap` derive with env vars (`src/daemon.rs` `Cli`).

| Flag | Env | Default | Role |
|------|-----|---------|------|
| `--ipc-endpoint` | `THALAMIC_IPC_ENDPOINT` | `127.0.0.1:9900` | UDP **destination** for `corpus-ipc` `IpcMessage::Stimuli` datagrams (fire-and-forget; Brainstem absence does not stall safety) |
| `--ipc-disabled` | `THALAMIC_IPC_DISABLED` | `false` | Disable sensory publication entirely. Safety still evaluates. |
| `--ipc-session-id` | `THALAMIC_IPC_SESSION_ID` | `thalamic-relay` | `session_id` stamped on each `StimulusBatch`. Empty omits it. |
| `--metrics-ip` | `THALAMIC_METRICS_IP` | `127.0.0.1` | Prometheus host (**port always 9000**) |
| `--step-interval-ms` | `THALAMIC_STEP_INTERVAL_MS` | `100` | Relay-loop tick interval (≥ 1 ms) |
| `--force-software-only` | `THALAMIC_FORCE_SOFTWARE_ONLY` | `false` | Skip real GPU telemetry attempts; simulated telemetry (`TelemetrySource::SoftwareFallback`) |

> Retired (no longer accepted): `--udp-addr`, `--num-channels`, `--num-lif`,
> `--num-izh` — these belonged to the removed in-process SNN / UDP control
> surface.

Also: `RUST_LOG` for the tracing filter (subscriber defaults INFO).

```bash
thalamic-relay --help
thalamic-relay -V
```

Unit tests cover CLI parse / env equivalence for key flags.


---

*Last updated: September 16, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
