# Prometheus and Logging

![Banner](images/banner.jpg)

**Module:** `src/cpu.rs` (`init_telemetry`, `RelayMetrics`, metrics collector)

## Init

`init_telemetry(metrics_addr)`:

1. Global `tracing` subscriber (default max level INFO)  
2. Prometheus HTTP listener via `PrometheusBuilder` on `metrics_addr` (host from CLI; **port 9000**)  
3. Pre-registers sensory-queue metrics and every `safety_trips_total{reason}` series at 0  

## Shared state

`RelayMetrics` holds last telemetry receive Instant, safety/policy state, brake
engagement, hysteresis Ok count, and shutdown classification fields. A
background collector reads `Arc<Mutex<RelayMetrics>>` and updates gauges/counters.

## Safety / shutdown gauges

- `safety_brake_engaged` — last successful brake still claimed
- `safety_hysteresis_ok_count` — Ok streak while braked
- `safety_state` / `policy_state` — current policy vs actuator-observed state
- `telemetry_freshness_s` — scrape-time freshness from receive Instant
- `shutdown_total{reason}` / `shutdown_unresolved_brake` /
  `shutdown_unresolved_actuator` / `shutdown_brake_left_engaged`
- `safety_transitions_total` / `safety_actuator_failures_total` counters (GH#42 / GH#51)
- `safety_trips_total{reason}` — one per fail-closed trip episode, labelled with the closed `SafetyReason` set; `register_safety_trip_series()` pre-registers every reason at 0 during `init_telemetry` so "never tripped" is distinguishable from "missing" ([#85](https://github.com/rmems/vahtisiru/pull/85), `15a3bc6`; see [Safety](Safety#trip-events-and-reason-codes))

## Sensory-queue metrics (RM-1329)

- `sensory_queue_depth`
- `sensory_queue_capacity`
- `sensory_queue_enqueued_total`
- `sensory_queue_dropped_total{reason}` (closed label set)
- `sensory_queue_full_policy{policy}`

Relay/hardware state is observable from Vahtisiru. Neural-runtime state is
Brainstem's and is not queried here.

## Endpoint

```text
http://<metrics-ip>:9000/metrics
```

## Related

- [CLI and Configuration](CLI-and-Configuration)
- [UDP IPC](UDP-IPC)
- [Architecture](Architecture)
- [Safety](Safety)

---

*Last updated: 2026-10-21*
*Refreshed by: Wiki Keeper (Grok Bot) — main @ `15a3bc6`*
