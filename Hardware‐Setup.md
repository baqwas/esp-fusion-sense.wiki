[🏠 Home](Home) > **⚙️ Hardware Setup**
---

# ⚙️ Hardware Architecture & Pinout Specifications

> **System Scope:** This document defines the hardware topology, signal routing, and power distribution parameters for the `esp-fusion-sense` embedded node architecture.

---

## 🏗️ 1. Component Topology
The hardware subsystem integrates high-precision environmental sensing with millimeter-wave (mmWave) spatial presence detection, anchored by a low-power microcontroller.

* **Microcontroller Unit (MCU):** Espressif ESP32-C6 (RISC-V architecture)
* **Presence Detection:** mmWave Radar Sensor (UART Serial Telemetry)
* **Environmental Matrix:** I2C-based multi-sensor array (Temperature, Humidity, Pressure, Air Quality)
* **Power Regulation:** Isolated 3.3V power bus with transient voltage suppression (TVS)

---

## 🔌 2. Signal Routing & Pin Mapping

| Peripheral | MCU GPIO Pin | Bus Interface | Operational Parameters |
| :--- | :--- | :--- | :--- |
| **mmWave TX** | GPIO 16 | UART1 (RX) | 115200 Baud, 8-N-1 |
| **mmWave RX** | GPIO 17 | UART1 (TX) | 115200 Baud, 8-N-1 |
| **Environmental SDA** | GPIO 6 | I2C0 | Standard/Fast Mode (100kHz–400kHz) |
| **Environmental SCL** | GPIO 7 | I2C0 | Standard/Fast Mode (100kHz–400kHz) |
| **Status Telemetry LED** | GPIO 8 | Push-Pull Digital | Active-High Output |

---

## ⚡ 3. Power Distribution & Safety Protocols
* **Current Draw Profile:** Peak transient current during Wi-Fi transmission bursts reaches ~350mA. Ensure external 3.3V rails can source adequate headroom.
* **Grounding Integrity:** Maintain a unified star-ground topology between the sensor modules and the MCU chassis to prevent ground-loop voltage offsets on low-level analog or serial data lines.

---
⬅️ [Previous: Home](Home) | [Top of Page](#) | [Next: Configuration Guide ➡️](Configuration-Guide)