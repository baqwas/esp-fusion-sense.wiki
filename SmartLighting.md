# 💡 Case Study 1: Smart Lighting (C4002 mmWave Radar)

Welcome to the **Smart Lighting** documentation for the **esp-fusion-sense** platform running on the FireBeetle 2 target.

## 🎯 Purpose & Overview
* 🟢 **Objective:** Utilize C4002 mmWave radar presence detection to automatically adjust ambient room illumination based on precise human micro-motion tracking and ambient ambient light sensors.
* 🔵 **Modules Involved:** 
  * 🟣 `src/radar_mmwave/01_smart_lighting/main.cpp`: Core application loop handling radar UART serial frames.
  * 🟡 `src/radar_mmwave/01_smart_lighting/occupancy_trigger.cpp`: Evaluates static vs. moving target vectors.
  * 🟠 `src/radar_mmwave/01_smart_lighting/pwm_dimmer.cpp`: Controls LED driver output smoothing.

## 🛠️ Autonomous Test Verification
Run the dedicated PlatformIO test target to validate radar UART frame parsing:
```bash
pio test -e test_radar_lighting