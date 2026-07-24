# ⚙️ Hardware Setup & Architecture Guide

---

## 🛠️ Hardware Bill of Materials (BOM)

| Category | Component Description | Identifier / Model | Qty |
| :--- | :--- | :--- | :--- |
| **Microcontroller** | FireBeetle 2 ESP32-C6 / ESP32-S3 Core Board | `dfrobot_firebeetle2_esp32c6` / `s3` | 1 |
| **Radar Sensor** | Fermion 24GHz mmWave Human Presence Sensor | DFRobot C4002 (SEN0691) | 1 |
| **Air Quality Sensor** | Fermion Digital Air Quality Sensor (eCO2, TVOC, AQI) | DFRobot ENS160 | 1 |
| **Environmental Sensor** | Environmental Sensor (Temp, Humidity, Pressure) | DFRobot BME280 | 1 |
| **Prototyping** | Solderless Breadboard (830 Tie-Points) | Generic Standard | 2 |
| **Wiring & Cabling** | Premium Jumper Wires (Male-to-Male, Male-to-Female) | 20cm Assorted | 1 Set |
| **Connectivity** | USB-A to USB-C Data / Programming Cable | High-Speed Shielded | 1 |
| **Power Supply** | 5V / 3.3V Regulated Bench Power Supply (or USB bus) | USB / External Rail | 1 |

---

## 🔧 Assembly & Build Tools / Accessories

* **Soldering & Rework:** Temperature-controlled soldering station (for permanent header pinning).
* **Diagnostic Tools:** Digital Multimeter (DMM) for continuity and rail voltage verification.
* **Wire Management:** Wire strippers, precision tweezers, and heat-shrink tubing.
* **Inspection:** Magnifying loupe or digital microscope for checking fine-pitch solder joints.

---

## 📐 Logical Diagram & Wiring Schematic

```

                              ┌──────────────────────────┐
                              │   FireBeetle 2 ESP32     │
                              │   (C6 / S3 Core Board)   │
                              └────┬────────────┬────────┘
                                   │ UART       │ I2C Bus
                                   │ (Serial1)  │ (Wire)
                ┌──────────────────┘            └──────────────────┐
                ▼                                                  ▼
  ┌─────────────────────────────┐                    ┌─────────────────────────────┐
  │  Fermion C4002 mmWave Radar │                    │ ENS160 & BME280 Sensors     │
  │  • TX -> GPIO 16 (RX)       │                    │ • SDA -> GPIO 6             │
  │  • RX -> GPIO 17 (TX)       │                    │ • SCL -> GPIO 7             │
  │  • VCC -> 5V / 3.3V         │                    │ • VCC -> 3.3V               │
  │  • GND -> GND               │                    │ • GND -> GND                │
  └─────────────────────────────┘                    └─────────────────────────────┘

```

