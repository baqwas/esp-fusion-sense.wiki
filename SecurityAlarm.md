### 🛡️ Case Study 2: Security Alarm Wiki Page (`Security-Alarm.md`)

```markdown
# 🛡️ Case Study 2: Security Alarm (C4002 mmWave Radar)

Welcome to the **Security Alarm** documentation for the **esp-fusion-sense** platform.

## 🎯 Purpose & Overview
* 🔴 **Objective:** Detect unauthorized perimeter intrusion or stationary loitering in restricted zones using long-range C4002 radar sweeps.
* 🔵 **Modules Involved:**
  * 🔴 `src/radar_mmwave/02_security_alarm/main.cpp`: Security state machine controller.
  * 🟠 `src/radar_mmwave/02_security_alarm/intrusion_vector.cpp`: Calculates vector velocity and range bounds.
  * 🟢 `src/radar_mmwave/02_security_alarm/mqtt_panic.cpp`: Publishes high-priority QoS 1 MQTT alert messages.

## 🛠️ Autonomous Test Verification
Execute the security failsafe verification suite:
```bash
pio test -e test_security_alarm

✅ Pass Criteria: MQTT panic payload dispatch latency under 50ms upon trigger event.
