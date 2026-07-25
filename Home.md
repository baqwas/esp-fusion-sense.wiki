# 🌐 Welcome to the `esp-fusion-sense` Wiki

---

## 🚀 Advanced Multi-Sensor Fusion Architecture

Welcome to the official documentation and knowledge base for **`esp-fusion-sense`**—an enterprise-grade IoT sensing and automation framework built for modern microcontrollers. This wiki documents the stepwise refinement process for building a spatial and environmental awareness node using the **[DFRobot FireBeetle family of microcontrollers](https://wiki.dfrobot.com/topic-302/#Development%20Boards)**. 

---

## 🎯 Project Objectives

The primary objective of **`esp-fusion-sense`** is to bridge the gap between raw hardware telemetry and intelligent, responsive automation. By combining high-precision environmental monitors with mmWave presence detection on ESP32 microcontrollers, this framework aims to:
* **Eliminate False Positives:** Utilize mmWave micro-motion and breathing tracking to ensure precise spatial occupancy detection.
* **Ensure Indoor Health Compliance:** Monitor real-time air quality metrics (eCO2, TVOC, and EPA AQI ratings) to drive automated building ventilation.
* **Standardize Deployment:** Provide clean, modular PlatformIO build environments and structured JSON telemetry compatible with standard MQTT and dashboard backends.


### 🎯 Learning Objectives
Instead of throwing all the code at the processor at once, we will build the exercises in this repository in a stepwise refinement process _a la_ Wirth [methodology](http://pascal.hansotten.com/uploads/wirth/Program%20development%20by%20step-wise%20refinement%20jan%201971%20002.pdf):
1. **Isolate:** Understand each sensor's raw data independently.
2. **Calibrate:** Use high-accuracy sensors (BME280) to correct dynamic sensors (ENS160).
3. **Fuse:** Write logic that combines data points to deduce physical context.

Use the sidebar on the right to navigate to the specific phase you are currently working on.

### 🎯 [Setup](Hardware-Setup)

Step through these pages to prepare your platform for the tutorials. There are some supplementary pages that dive deeper into the characteristics of the key sensors. These pages are not part of the tutorials.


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
| **Air Quality Monitoring** | Real-time tracking of eCO2, TVOC, and EPA AQI ratings via [ENS160](https://github.com/baqwas/esp-fusion-sense/wiki/ENS160) sensors | [Configuration-Guide](./Configuration-Guide) |
| **Environmental Sensing** | Ambient temperature, relative humidity, and barometric pressure via [BME280](https://github.com/baqwas/esp-fusion-sense/wiki/Bosch_BME280) | [Hardware-Setup](./Hardware-Setup) |
| **Automated Actuation** | Built-in trigger logic for HVAC ventilation relays, PWM fan speed control, and security buzzers | [CI-CD-Pipeline](./CI-CD-Pipeline) |

---

## 💻 Self-Paced Exercises

A short collection of [exercises](Self-Paced-Exercises) to examine the individual components as well as some selected exercises on the integrated environment. The focus with these exercises is to encourage you to develop better applications that are customized to your needs. Starting with the classic sanity check, these tests ramp up the learning by checking the microcontroller features and then branching into the individual sensors before the final set of integrated tests.









