# Watchdog Timers & Exception Recovery (ESP32-C6)

## 🌐 Overview

This wiki page provides operational guidelines and documentation for the Watchdog Timers & Exception Recovery Test designed for the DFRobot FireBeetle 2 ESP32-C6 hardware platform. The test validates system resilience against unexpected production faults, including FreeRTOS Task Watchdog Timer (TWDT) exception recovery during blocking delays and Brownout Detector (BOD) monitoring for low-voltage power dips.

---

## 🛠️ Hardware & Software Prerequisites

* **Hardware:** DFRobot FireBeetle 2 ESP32-C6 single-board node, variable DC power supply for brownout voltage dip simulations.


* **Framework:** Arduino core built over the ESP-IDF v5.x environment using PlatformIO.


* **Dependencies:** FreeRTOS Task Watchdog libraries (`esp_task_wdt.h`) and system reset utilities (`esp_system.h`).



---

## 📂 Code Structure & Customization

Student end-users can modify `src/tests/watchdog_test.cpp` to adapt operational parameters to their lab requirements.

### Key Customization Points

* **🏷️ Task Watchdog Timeout:** The TWDT timeout threshold is configured during initialization. You can modify the duration to test faster or slower panic intervals:
```cpp
esp_task_wdt_config_t twdt_config = {
    .timeout_ms = 5000,
    .idle_core_mask = (1 << portNUM_PROCESSORS) - 1,
    .trigger_panic = true
};

```


* **🔌 Fault Injection Logic:** The background task intentionally starves the watchdog after a set number of iterations to verify clean exception handling and panic reboot generation.



---

## 🚀 Compilation & Execution Commands

### 1. Build and Upload

To compile the test firmware and upload it to the target connected node via USB, run:

```bash
pio run -e watchdog_test -t upload

```

### 2. View Real-Time Diagnostics

To launch the serial terminal monitor, observe reset reasons, track health telemetry, and inspect the core register dump when the watchdog trips:

```bash
pio device monitor -e watchdog_test

```

---

## 📊 Diagnostic Output Reference

During normal execution and intentional fault simulation, the serial console outputs structured checkpoints and system exceptions:

* **🔍 `[DIAGNOSTIC]**`: Traces initialization milestones and loop boundaries.
* **⚙️ `[RESET_CAUSE]**`: Reports the precise cause of the previous boot (e.g., Power-on Reset, Software Reset, Brownout, or Watchdog Panic).
* **⚠️ `[ERR_TWDT_FAULT]**`: Alerts when a task intentionally starves the watchdog to trigger an exception.
* **📈 `[TELEMETRY]**`: Reports active loop health and live heap memory metrics prior to a watchdog trip.