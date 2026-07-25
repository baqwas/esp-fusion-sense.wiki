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

---

## 🗺️ Printed Circuit Board (PCB) Layout & Pin Mapping

| Peripheral / Bus | Microcontroller Pin | Sensor Pin | Description |
| :--- | :--- | :--- | :--- |
| **UART Bus (Radar)** | GPIO 16 (RX) | TX | Sensor telemetry data transmission |
| **UART Bus (Radar)** | GPIO 17 (TX) | RX | Microcontroller command transmission |
| **I2C Bus (Sensors)** | GPIO 6 (SDA) | SDA | Shared data line for ENS160 & BME280 |
| **I2C Bus (Sensors)** | GPIO 7 (SCL) | SCL | Shared clock line for ENS160 & BME280 |
| **Power Rails** | 3.3V / 5V | VCC | Regulated system power distribution |
| **Ground Rail** | GND | GND | Common system reference ground |

---

## ⚡ Key Test Probes & Diagnostic Points

* **TP1 (3.3V / 5V Rail):** Measure voltage drop across power rails using a DMM to ensure stable sensor performance under active load.
* **TP2 (I2C SDA/SCL - GPIO 6 & 7):** Attach oscilloscope or logic analyzer probes to check bus clock integrity and rule out signal contention.
* **TP3 (UART RX/TX - GPIO 16 & 17):** Monitor raw serial data packets streaming between the C4002 mmWave radar and the ESP32 core.
* **TP4 (EN / RST Pin):** Test manual hardware reset response during firmware flashing sequences.

---

# 🗺️ Pin Diagrams

## 📍 Firebeetle 2 ESP32-C6

<img width="320" height="240" alt="Firebeetle ESP32-C6 pin diagram2" src="https://github.com/user-attachments/assets/0799678a-d07b-48e3-89b8-ed1386bfb551" />

_Image courtesy_: (c) DF Robot

## Fermion ENS160 Smart Air Quality Sensor

<img width="120" height="120" alt="SEN0515_3D_STP" src="https://github.com/user-attachments/assets/7939ab11-bd67-4b3d-a143-9441293ba256" />

| Pin Number | Pin Label | Description |
| -- | -- | -- |
| 1 | 3V3 | Power Supply Positive (+3.3V) |
| 2 | GND | Ground Reference |
| 3 | SCL | I2C Clock Line |
| 4 | SDA | I2C Data Line |
| 5 | SCK | SPI Serial Clock (Alternative Mode) |
| 6 | SDI | SPI Serial Data Input |
| 7 | SDO | SPI Serial Data Output |
| 8 | CS | SPI Chip Select |
| 9 | INT | Interrupt Output Pin (Active Low) |

