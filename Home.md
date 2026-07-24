# 🌐 Welcome to the `esp-fusion-sense` Wiki

---

## 🚀 Advanced Multi-Sensor Fusion Architecture

Welcome to the official documentation and knowledge base for **`esp-fusion-sense`**—an enterprise-grade IoT sensing and automation framework built for modern microcontrollers. 

---

## 🧭 Navigation & Quick Links

* 🏠 **Home:** [Home Page](./Home)
* ⚙️ **Hardware:** [Hardware-Setup](./Hardware-Setup)
* 🔒 **Configuration:** [Configuration-Guide](./Configuration-Guide)
* 🔄 **CI/CD:** [CI-CD-Pipeline](./CI-CD-Pipeline)
* 🙏 **Acknowledgements:** [Acknowledgements](./Acknowledgements)
* 🐙 **Repository:** [GitHub Project](https://github.com/baqwas/esp-fusion-sense) | [Issue Tracker](https://github.com/baqwas/esp-fusion-sense/issues)

---

## 🎯 Project Objectives

The primary objective of **`esp-fusion-sense`** is to bridge the gap between raw hardware telemetry and intelligent, responsive automation. By combining high-precision environmental monitors with mmWave presence detection on ESP32 microcontrollers, this framework aims to:
* **Eliminate False Positives:** Utilize mmWave micro-motion and breathing tracking to ensure precise spatial occupancy detection.
* **Ensure Indoor Health Compliance:** Monitor real-time air quality metrics (eCO2, TVOC, and EPA AQI ratings) to drive automated building ventilation.
* **Standardize Deployment:** Provide clean, modular PlatformIO build environments and structured JSON telemetry compatible with standard MQTT and dashboard backends.

---

## 💡 Benefits for Modern IoT Infrastructure

* ⚡ **Low-Power Efficiency:** Optimized execution loops designed for edge-computing microcontrollers like the FireBeetle 2 ESP32-C6 and ESP32-S3.
* 🔌 **Dual Bus Support:** Seamless integration of mixed peripheral buses, supporting both UART-based radar sensors and shared I2C environmental sensor arrays.
* 🛡️ **Robust Automation Primitives:** Ready-to-use C++ routines for HVAC relays, PWM air purifier modulation, security alerts, and responsive lighting control.
* 📦 **Modular Environment Isolation:** Clean separation of test targets and production firmware using PlatformIO build source filters.

---

## ✨ Summary of Key Features

| Feature Category | Description | Reference Link |
| :--- | :--- | :--- |
| **Radar Presence Detection** | 24GHz mmWave radar tracking (Vacant, Stationary/Breathing, Active Motion) | [Hardware-Setup](./Hardware-Setup) |
| **Air Quality Monitoring** | Real-time tracking of eCO2, TVOC, and EPA AQI ratings via ENS160 sensors | [Configuration-Guide](./Configuration-Guide) |
| **Environmental Sensing** | Ambient temperature, relative humidity, and barometric pressure via BME280 | [Hardware-Setup](./Hardware-Setup) |
| **Automated Actuation** | Built-in trigger logic for HVAC ventilation relays, PWM fan speed control, and security buzzers | [CI-CD-Pipeline](./CI-CD-Pipeline) |

---

## 🔒 Governance & Compliance

* **License:** GNU GPL v3.0
* **Security Policy:** Zero-Leak Credential Standard (`secrets.h` and `config.toml` excluded via `.gitignore`)
* **Publisher:** ParkCircus Productions

---

> © 2026 ParkCircus Productions. All Rights Reserved.  
> *Maintained with enterprise-grade SOHO infrastructure protocols under the GNU GPL v3.0 license. Documentation automatically synchronized with the active `main` development branch.*