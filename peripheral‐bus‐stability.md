# Peripheral Bus Stability & DMA Integrity

## 🌐 Overview

This test validates physical layer communication resilience, bus recovery mechanisms, timeout handling, and long-duration high-frequency polling integrity under maximum CPU clock speeds for sensor integration suites.

---

## 🛠️ Hardware & Software Prerequisites

* **Hardware:** DFRobot FireBeetle 2 ESP32-C6 single-board node, connected I2C/SPI sensor modules.
* **Framework:** Arduino core built over the ESP-IDF environment using PlatformIO.
* **Dependencies:** Arduino `Wire` library and ESP-IDF low-level driver components.

---

## 📂 Code Structure & Customization

Student end-users can modify `src/tests/peripheral_bus_test.cpp` to adapt operational parameters to their lab requirements.

### Key Customization Points

* **🏷️ Bus Pins & Address:** The default I2C pins and target sensor address are defined by macros. You can re-map these constants to match your hardware layout:
```cpp
#define I2C_SDA_PIN 6
#define I2C_SCL_PIN 7
#define SENSOR_I2C_ADDR 0x77

```


* **📶 Polling and Timeout Intervals:** The frequency of sensor sampling and bus transaction limits are controlled via timing macros:
```cpp
#define POLL_INTERVAL_MS 10
#define BUS_TIMEOUT_MS 50

```


* **🔄 Bus Recovery Routine:** The custom `recover_i2c_bus()` function detects lockups, pulses the SCL clock manually to release stuck slave devices, and re-initializes communication parameters.

---

## 🚀 Compilation & Execution Commands

### 1. Build and Upload

To compile the test firmware and upload it to the target connected node via USB, run:

```bash
pio run -e peripheral_bus_test -t upload

```

### 2. View Real-Time Diagnostics

To launch the serial terminal monitor and observe active bus polling, fault recoveries, and heap health:

```bash
pio device monitor -e peripheral_bus_test

```

---

## 📊 Diagnostic Output Reference

During normal execution and intentional fault induction, the serial console outputs structured checkpoints and system diagnostics:

* **🔍 `[DIAGNOSTIC]**`: Traces initialization milestones and loop iteration boundaries.
* **⚠️ `[ERR_BUS_LOCKUP]**`: Alerts when a bus timeout or invalid state is encountered, immediately triggering the hardware recovery sequence.
* **ℹ️ `[INFO]**`: Confirms successful bus recovery and restoration of high-speed communication modes.
* **📈 `[TELEMETRY]**`: Reports cumulative poll counts, bus error frequencies, successful hardware recoveries, and live heap memory metrics.