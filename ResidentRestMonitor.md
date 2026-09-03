# 🫀 Case Study 4: Resident Rest Monitor (C4002 mmWave Radar)

Welcome to the **Resident Rest Monitor** documentation for the **esp-fusion-sense** platform.

## 🎯 Purpose & Overview
* 🔵 **Objective:** Non-invasively monitor breathing frequency, heartbeat approximation, and rest quality metrics for elderly or resting residents using high-sensitivity C4002 vital sign radar extraction.
* 🔵 **Modules Involved:**
  * 🟢 `src/radar_mmwave/04_resident_rest_monitor/main.cpp`: Telemetry aggregation loop.
  * 🟣 `src/radar_mmwave/04_resident_rest_monitor/breathing_hz_metrics.cpp`: FFT-based frequency analysis on raw radar phase data.
  * 🟠 `src/radar_mmwave/04_resident_rest_monitor/prometheus_vitals.cpp`: Exposes local Prometheus metrics endpoint for grafana visualization.

## 🛠️ Autonomous Test Verification
Run the vital signs telemetry pipeline validation:
```bash
pio test -e test_resident_rest_monitor
```

✅ Pass Criteria: Breathing frequency calculated within ±1 RPM accuracy against benchmark test signals.
