# ⚙️ Configuration Guide: ESP-Fusion-Sense

Welcome to the configuration guide for the **esp-fusion-sense** platform. This document outlines hardware wiring, power supply considerations, and guidelines for future system expansions.

---

## 🛠️ 1. Development Environment & Targets

Our development workflow utilizes **JetBrains CLion** equipped with the **PlatformIO plugin** to provide advanced code intelligence and toolchain management for embedded C++ development.

To manage our diverse set of hardware configurations and test modules effectively, our project relies on a flexible `platformio.ini` configuration file. This permits seamless target filtering, environment switching, and precise compilation of specific source modules without cluttering the build pipeline.

---

## ⚡ 2. Power Stability & The Pololu Step-Up/Step-Down Voltage Regulator

A critical requirement for reliable sensor fusion—especially when operating the **Fermion C4002 mmWave presence sensor** alongside environmental suites—is maintaining a clean and rock-solid power rail.

The VIN from the FireBeetle was not stable enough to work reliably for UART tasks. To overcome voltage fluctuations and meet these strict requirements, a **Pololu step-up/step-down voltage regulator** is integrated into the hardware stack. This ensures a consistent and reliable voltage supply regardless of input variations from USB lines or heavy peripheral loads.

---

## 🔌 3. Microcontroller to Sensor Pin Connections

The system utilizes an I2C bus architecture combined with dedicated digital lines for sensor communication. Below are the pin connections linking the microcontroller to the two key Fermion sensors:

### 🗂️ I2C Bus (Shared Line)
* **`SDA` (Data):** Connected to Microcontroller GPIO `19`
* **`SCL` (Clock):** Connected to Microcontroller GPIO `20`

### 🌡️ Fermion BME280 (Environmental Sensor)
* **`VCC`:** 3.3V / Regulated Rail
* **`GND`:** System Ground
* **`SDA`:** GPIO `19`
* **`SCL`:** GPIO `20`

### 🍃 Fermion ENS160 (Air Quality Sensor)
* **`VCC`:** 3.3V / Regulated Rail
* **`GND`:** System Ground
* **`SDA`:** GPIO `19`
* **`SCL`:** GPIO `20`
* **`I2C` Address Select:** Default `0x53`

### 👁️ Fermion C4002 mmWave Presence Sensor
* **`VCC`**: Pololu Regulated 5V Rail (isolated for reliable UART stability)
* **`GND`**: System Ground
* **`TX`** (Sensor Transmit): Connected to Microcontroller RX (GPIO `16` or board-specific hardware UART RX)
* **`RX`** (Sensor Receive): Connected to Microcontroller TX (GPIO `17` or board-specific hardware UART TX)

---

## 🔮 4. Future Expansion & Considerations

To scale the capabilities of the **esp-fusion-sense** platform beyond telemetry and monitoring, the following expansions are reserved for future architectural consideration:
* **Relay Interlocks:** Integrating opto-isolated relay modules driven by GPIO pins to dynamically trigger air purifiers, ventilation fans, or HVAC relays based on real-time eCO2, TVOC, or AQI thresholds.
* **Sensor Bus Expansion:** Adding secondary I2C multiplexers to accommodate extended chains of environmental or particulate matter (PM2.5) sensors across larger SOHO deployment zones.
* **Actuator Feedback Loops:** Implementing local feedback mechanisms where C4002 spatial presence triggers automated light dimming or localized air quality management sequences.