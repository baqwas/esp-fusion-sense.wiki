📄 Exercise 1.4: Low-Power Deep Sleep (`sleep_optimizations.cpp`)

## Overview

For battery-operated environmental deployments, keeping the microcontroller and Wi-Fi radio fully powered at all times drains power rapidly. This module demonstrates how to put the ESP32-C6 into deep sleep, waking up periodically to take compensated readings, and only activating the Wi-Fi radio long enough to transmit critical threshold warnings to your MQTT broker.

---

## Hardware & Wiring Configuration

To deploy this code, ensure your physical breadboard or PCB matches the following pinout:

* **Microcontroller**: DFRobot FireBeetle 2 ESP32-C6
* **Sensors**: Fermion ENS160 (Air Quality) and BME280 (Meteorological)
* **I2C Mapping**:
* SDA ➔ GPIO 19
* SCL ➔ GPIO 20


* **Note for Students**: Ensure your `secrets.h` file contains valid Wi-Fi credentials and MQTT broker parameters before flashing the device.

---

## Key Concepts & Customization Points

Students should review the following core mechanics within the code and experiment with adjusting parameters for field deployments:

1. **RTC Persistent Memory (`RTC_DATA_ATTR`)**
Because standard RAM is wiped when the ESP32 enters deep sleep, `RTC_DATA_ATTR int bootCount = 0;` is used to store variables in the Real-Time Clock memory domain. This allows the node to track total wake cycles across reboots.
* **Customization**: You can add additional state variables (such as consecutive error counts) to RTC memory.


2. **Conditional Network Activation**
To maximize battery efficiency, the code evaluates the Air Quality Index (AQI) *before* touching the Wi-Fi radio. If the air quality is nominal, the radio remains off entirely.
* **Customization**: The threshold is currently set to `aqi >= 4`. You can adjust this condition to fit stricter monitoring environments.


3. **Configurable Sleep Intervals**
The deep sleep duration is defined using a macro multiplier:
* **How to change it**: Locate `#define TIME_TO_SLEEP_SEC 60` and modify the value to change how frequently the node wakes up (e.g., `300` for a 5-minute sampling interval).



---

## Compilation & Deployment

To compile and flash the firmware using the dedicated PlatformIO environment, run the following command in your terminal:

```bash
pio run -e air_quality_sleep_c6 -t upload -t monitor

```

**Troubleshooting**:

* If the board fails to enter download mode automatically during a deep sleep cycle, hold down the `BOOT` button on the FireBeetle board while initiating the upload.
* Verify your deep-sleep current draw using a multimeter to ensure peripherals are cleanly isolated during sleep states.