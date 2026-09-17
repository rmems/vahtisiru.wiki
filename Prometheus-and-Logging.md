# Prometheus and Logging

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/cpu.rs` (`init_telemetry`, `RelayMetrics`, metrics collector)

## Init

`init_telemetry(metrics_addr)`:

1. Global `tracing` subscriber (default max level INFO)  
2. Prometheus HTTP listener via `PrometheusBuilder` on `metrics_addr` (host from CLI; **port 9000**)  

## Shared state

```rust
pub struct RelayMetrics {
    pub telemetry_acquired_at: Option<UnixMillis>,
    pub telemetry_received_instant: Option<Instant>,
    pub safety_state: SafetyState,
    pub policy_state: SafetyState,
    pub brake_engaged: bool,
    pub hysteresis_ok_count: u32,
    pub shutdown_reason: Option<&'static str>,
    pub shutdown_unresolved_brake: bool,
    pub shutdown_unresolved_actuator: bool,
}
```

A background collector reads the `Arc<Mutex<RelayMetrics>>` and updates
gauges/counters. Safety/brake gauges are exposed via a private supervisor
exporter (`metrics-exporter-prometheus` private API — no longer through the
crate's old public `MetricsRecorder` surface).

## Gauges / counters

- `safety_brake_engaged` — last successful brake still claimed
- `safety_hysteresis_ok_count` — Ok streak while braked
- `safety_state` / `policy_state` — current policy vs actuator-observed state
- `shutdown_total{reason}` / `shutdown_unresolved_brake` /
  `shutdown_unresolved_actuator` / `shutdown_brake_left_engaged` — last
  shutdown classification
- transition and actuator-failure counters (per GH#42/GH#51 safety contract)

Relay/hardware state is observable from Thalamic (dashboard, Prometheus
safety gauges). Neural-runtime state is Brainstem's and is not queried here.

## Endpoint

```text
http://<metrics-ip>:9000/metrics
```

## Related

- [CLI and Configuration](CLI-and-Configuration)
- [Architecture](Architecture)
- [Safety](Safety)


---

*Last updated: September 17, 2026*
*Updated by: KAI (wiki refresh)*
*Package tip reference: `94dbd2e` (main)*
*Devin DeepWiki: commit `94dbd2e` · [thalamic-relay](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/thalamic-relay?branch=main)*
