## Overview

The `interrupt_warnings.cpp` module demonstrates how to transition from a resource-heavy polling loop to an efficient, event-driven architecture. By utilizing the ESP32-C6's hardware interrupt capabilities, the microcontroller can remain idle and only process environmental telemetry when the ENS160 sensor explicitly signals that new, actionable data is ready.

This approach minimizes CPU cycles and establishes the foundation for low-power battery deployments.

---

## 🛠️ Hardware & Wiring Configuration

To deploy this code, ensure your physical breadboard or PCB matches the following pinout.

* **Microcontroller:** DFRobot FireBeetle 2 ESP32-C6
* **Sensors:** Fermion ENS160 (Air Quality) and BME280 (Meteorological)
* **I2C Mapping:**
* `SDA` ➔ GPIO 19
* `SCL` ➔ GPIO 20


* **Interrupt Mapping:**
* `ENS160 INT` ➔ GPIO 10 (Configured with internal pull-up resistor)



> **Note for Students:** If you wire the `INT` pin to a different GPIO on the ESP32-C6, you must update the `#define ENS160_INT_PIN` macro at the top of the source code.

---

## 🧠 Key Concepts & Customization Points

Students should review the following core mechanics within the code and experiment with adjusting the parameters to suit different environmental requirements.

### 1. The Interrupt Service Routine (ISR)

When the ENS160 finishes a reading, it pulls the `INT` pin LOW. The ESP32-C6 detects this hardware state change and immediately pauses its main program to execute the `ens160_isr()` function.

* **IRAM_ATTR:** Notice the `IRAM_ATTR` prefix on the function. This forces the microcontroller to load the ISR into internal RAM rather than fetching it from flash memory, preventing cache-miss crashes.
* **Flag Management:** The ISR does not process data; it strictly sets a lightweight boolean flag (`dataReadyFlag = true;`). The heavy lifting (I2C reads, Serial printing) is left to the main `loop()` to maintain system stability.

### 2. Custom Warm-Up Countdown Window

Gas sensors require a stabilization period before providing accurate readings. This code implements a customized software countdown window that intentionally overrides the sensor's baseline hardware reset timing loop.

* **Customization:** By default, the window is set to 3 minutes to allow the heating element to stabilize.
* **How to change it:** Locate `const uint32_t WARMUP_DURATION_MS = 180000;` and modify the millisecond value. For example, change it to `300000` for a 5-minute warm-up.

### 3. Actionable Threshold Triggers

Instead of spamming the serial monitor with "Good" readings, this module introduces strict threshold logic. The system remains entirely silent unless the Air Quality Index (AQI) crosses into dangerous territory.

* **Customization:** The current logic triggers on `aqi >= 4` (Poor or Unhealthy).
* **How to change it:** Modify the `if (aqi >= 4)` statement in the main loop. You can lower it to `if (aqi >= 3)` to trigger warnings on "Moderate" air quality, or add conditional logic to trigger based on specific `eco2` (ppm) or `tvoc` (ppb) concentrations.

---

## 🚀 Compilation & Deployment

Because this module utilizes a dedicated PlatformIO environment, you can compile and flash the firmware directly via the command line interface.

To deploy the code and immediately open the serial monitor to view the warm-up sequence, run the following command in your terminal:

```bash
pio run -e air_quality_interrupts_c6 -t upload -t monitor

```

**Troubleshooting:**

* If the upload fails, ensure your device is properly connected and mapped (typically `/dev/ttyACM0` on Linux host machines).
* If you see `[ERROR] ENS160 initialization failed`, verify that the sensor is receiving 3.3V power and that the I2C wires are secure.