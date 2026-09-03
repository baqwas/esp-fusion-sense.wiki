### ⚡ Case Study 3: Occupancy Standby Wiki Page (`Occupancy-Standby.md`)

```markdown
# ⚡ Case Study 3: Occupancy Standby (C4002 mmWave Radar)

Welcome to the **Occupancy Standby** documentation for the **esp-fusion-sense** platform.

## 🎯 Purpose & Overview
* 🟡 **Objective:** Reduce SOHO power consumption by transitioning peripheral subsystems into light sleep when the C4002 detects zero human presence over a configurable timeout window.
* 🔵 **Modules Involved:**
  * 🔵 `src/radar_mmwave/03_occupancy_standby/main.cpp`: Power management state coordinator.
  * 🟢 `src/radar_mmwave/03_occupancy_standby/presence_timer.cpp`: Non-blocking countdown state handler.
  * 🟣 `src/radar_mmwave/03_occupancy_standby/wake_interrupt.cpp`: Configures external GPIO interrupt triggers from radar target detection pins.

## 🛠️ Autonomous Test Verification
Run the power state transition verification:
```bash
pio test -e test_occupancy_standby

✅ Pass Criteria: Successful wake from light sleep mode within 15ms of radar target acquisition.
