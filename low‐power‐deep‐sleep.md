# Low-Power Deep Sleep & Wake-Up Reliability (ESP32-C6)

## 🌐 Overview

This test for the Low-Power Deep Sleep & Wake-Up Reliability Test designed for the DFRobot FireBeetle 2 ESP32-C6 hardware platform. The test validates deterministic power state transitions, RTC slow memory retention across deep sleep cycles, and conflict resolution under simultaneous multiple wake sources (RTC timer and external GPIO interrupts).

---

## 🛠️ Hardware & Software Prerequisites

* **Hardware:** DFRobot FireBeetle 2 ESP32-C6 single-board node, precision digital multimeter or power profiler.


* **Framework:** Arduino core built over the ESP-IDF v5.x environment using PlatformIO.


* **Dependencies:** ESP-IDF sleep management libraries (`esp_sleep.h`) and RTC IO drivers (`driver/rtc_io.h`).



---

## 📂 Code Structure & Customization

You can modify `src/tests/low_power_sleep_test.cpp` to adapt operational parameters to your custom requirements.

### Key Customization Points

* **🏷️ Sleep Duration:** The RTC timer wakeup period is defined by `SLEEP_DURATION_SEC`. You can adjust this macro to lengthen or shorten the sleep interval:
```cpp
#define SLEEP_DURATION_SEC 10

```


* **🔌 External Wakeup Pin:** The designated wakeup pin is set via `WAKEUP_GPIO_PIN` (default is `GPIO_NUM_4`). This can be re-mapped to any valid RTC-capable GPIO on the ESP32-C6:
```cpp
#define WAKEUP_GPIO_PIN GPIO_NUM_4

```


* **💾 Persistent RTC Memory:** Data wrapped inside `RTC_DATA_ATTR` structures remains intact across deep sleep resets, enabling boot count tracking and state validation without losing memory integrity.



---

## 🚀 Compilation & Execution Commands

### 1. Build and Upload

To compile the test firmware and upload it to the target connected node via USB, run:

```bash
pio run -e low_power_sleep_test -t upload

```

### 2. View Real-Time Diagnostics

To launch the serial terminal monitor, observe boot checkpoints, inspect preserved RTC payload states, and measure standby power consumption:

```bash
pio device monitor -e low_power_sleep_test

```

---

## 📊 Diagnostic Output Reference

During normal boot and wake execution, the serial console outputs structured checkpoints and power state telemetries:

* **🔍 `[DIAGNOSTIC]**`: Traces sequential initialization and state machine transitions.
* **💾 `[RTC_MEM]**`: Confirms whether the persistent memory structure was freshly initialized or successfully retained across a sleep cycle.
* **⚡ `[WAKE_CAUSE]**`: Reports the precise wake trigger (e.g., RTC Timer Expiration, External GPIO Interrupt, or Cold Boot / Power-On Reset).
* **⚙️ `[CONFIG]**`: Displays armed wake parameters and pin bindings.
* **📈 `[TELEMETRY]**`: Reports pre-sleep heap health prior to deep sleep boundary entry.