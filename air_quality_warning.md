# 🌬️ Air Quality & Environmental Control Wiki

Welcome to the Air Quality & Environmental Control learning module. This wiki documents the stepwise progression of building a complete, responsive environmental monitoring system.

## 📁 Module 01: Air Quality Warning (`/01_air_quality_warning/`)

This module establishes our baseline sensor telemetry and gradually introduces advanced embedded concepts to make the node production-ready.

### 📄 Exercise 1.1: Baseline Telemetry (`main.cpp`)

* **Concepts:** I2C bus initialization, sensor instantiation, basic polling loops.
* **Description:** The foundational code that reads raw temperature, humidity, eCO2, and TVOC data, using the BME280 to compensate the ENS160 readings.
* **Output:** Prints qualitative AQI metrics (🟢 to 🔴) directly to the serial monitor.

### 📄 Exercise 1.2: Hardware Interrupts & Thresholds (`interrupt_warnings.cpp`)

* **Concepts:** Interrupt Service Routines (ISRs), GPIO hardware interrupts, threshold triggers.
* **Description:** Instead of constantly polling and wasting CPU cycles, this exercise teaches students how to configure the ENS160 to trigger a hardware interrupt on the ESP32-C6 only when the air quality crosses into a dangerous threshold (e.g., AQI 4 or 5).

### 📄 Exercise 1.3: Networked Telemetry Broadcast (`mqtt_telemetry.cpp`)

* **Concepts:** Wi-Fi provisioning, Publish/Subscribe architecture, payload serialization.
* **Description:** A remote sensor is only useful if it can communicate. This exercise upgrades the node to format its AQI warnings and broadcast them to a Mosquitto MQTT broker, allowing external systems to monitor the environmental state asynchronously.

### 📄 Exercise 1.4: Low-Power Deep Sleep (`sleep_optimizations.cpp`)

* **Concepts:** ESP32 sleep states, RTC memory, wake stubs.
* **Description:** For battery-operated deployments, this exercise demonstrates how to put the microcontroller into deep sleep, waking up periodically to take a compensated reading, and only keeping the Wi-Fi radio on long enough to transmit critical warnings.

---

## 📁 Module 02: HVAC Relay Control (`/02_hvac_relay/`)

*Expanding beyond monitoring into physical actuation.*

* **Exercise 2.1:** Basic GPIO Relay Switching (`relay_test.cpp`)
* **Exercise 2.2:** State Machine Debouncing (`hvac_controller.cpp`)
* **Exercise 2.3:** Failsafes and Watchdog Timers (`failsafe_relay.cpp`)

---

## 📁 Module 03: Dynamic Air Purifier (`/03_dynamic_air_purifier/`)

*Implementing closed-loop feedback systems.*

* **Exercise 3.1:** PWM Fan Speed Control (`fan_pwm.cpp`)
* **Exercise 3.2:** Proportional-Integral (PI) Control Loop (`pid_purifier.cpp`)

---

## 📁 Module 04: Dashboard Metrics (`/04_dashboard_metrics/`)

*Visualizing the data and cluster health.*

* **Exercise 4.1:** Local Web Server & REST API (`api_server.cpp`)
* **Exercise 4.2:** Prometheus Metrics Exporter (`prometheus_metrics.cpp`)

---

This structure gives students a very clear "zero to hero" progression within the `01_air_quality_warning` directory before they even touch the relays or purifiers.

Which of these advanced exercises (Interrupts, MQTT, or Deep Sleep) would you like to draft the C++ source code for next?