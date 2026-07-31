# 📖 I2C Diagnostics & Discovery Suite for ESP32-C6

Welcome to the **I2C Diagnostics & Discovery Suite**. This repository contains two essential utilities designed to validate, troubleshoot, and recover Inter-Integrated Circuit (I2C) bus communications on the **DFRobot FireBeetle 2 ESP32-C6** microcontroller.

Whether you are verifying a newly wired breadboard circuit or debugging severe parasitic capacitance issues, these tools provide complete visibility into the physical and protocol layers of your hardware.

---

## 🛠️ Prerequisites & Hardware Setup

Before running either utility, ensure your hardware is wired correctly. A common pitfall on the ESP32-C6 architecture is utilizing the wrong default pins, which can lead to false-positive multimeter readings due to active JTAG debugging pull-up resistors.

* **Target Board:** DFRobot FireBeetle 2 ESP32-C6


* **SDA (Serial Data):** Connect to **GPIO 19** *(Do NOT use GPIO 6)*


* **SCL (Serial Clock):** Connect to **GPIO 20** *(Do NOT use GPIO 7)*


* **Power:** Ensure your sensors share a common Ground (GND) and are powered by the 3.3V (3V3) rail. Leave any Interrupt (INT) pins floating unless explicitly handled.



---

## 🔍 Tool 1: Basic I2C Scanner (`i2c_scanner.cpp`)

**Version:** 1.0.1 | **License:** MIT

### 🎯 Purpose

The Basic I2C Scanner is your first line of defense. It systematically pings all valid 7-bit I2C addresses (0x01 to 0x7F) over the designated SDA and SCL pins, reporting any active, responding nodes to the debugging host via serial output.

### 🚀 Usage Guide

1. Flash `i2c_scanner.cpp` to the ESP32-C6 using PlatformIO.


2. Open the serial monitor at **115200 baud**.


3. The board will transmit empty payload packets and evaluate the error codes to flag active nodes.


4. The scan repeats every **5 seconds**.



### 📊 Expected Output

If a device is wired correctly (e.g., an ENS160 gas sensor), the serial monitor will output the following telemetry:

> `[FOUND] I2C device detected at address 0x53 (!)`

*Troubleshooting:* If the monitor displays `"No I2C devices found on the bus"`, verify your 3.3V power supply, ensure SDA/SCL lines are not swapped, and confirm you are strictly using GPIO 19 and 20.

---

## 🩺 Tool 2: Advanced I2C Diagnostics (`i2c_advanced_diag.cpp`)

**Version:** 1.1.1 | **License:** MIT

### 🎯 Purpose

When the basic scanner fails or physical layer issues (like breadboard capacitance or locked sensors) are suspected, this advanced diagnostic utility takes over. It features automated bus recovery, multi-frequency scanning, and explicit hardware verification for specific sensors like the BME280.

### ⚙️ Key Processing Workflows

* **9-Clock Bus Recovery:** During initialization, the code checks for stuck data lines. If a sensor has locked the bus mid-transmission by holding SDA LOW, the microcontroller acts as the master and manually pulses the SCL clock line 9 times to force the sensor to release the bus.


* **Multi-Frequency Sweep:** The utility iterates through multiple frequency tiers (**10kHz, 50kHz, 100kHz, and 400kHz**). This is crucial for diagnosing parasitic breadboard capacitance. If a device appears at 10kHz but disappears at 100kHz, external pull-up resistors are required.


* **Hardware Verification (BME280):** If address `0x76` or `0x77` is discovered, the code explicitly probes internal register `0xD0`. If it returns `0x60`, it positively verifies the hardware signature of a BME280 chip.



### 🚀 Usage Guide

1. Flash `i2c_advanced_diag.cpp` to the ESP32-C6.
2. Open the serial monitor at **115200 baud**.


3. Review Phase 1 to ensure the bus is clear (`[OK] I2C lines are idle and ready`).


4. Review Phase 2 to verify device stability across all clock speeds.


5. The diagnostic cycle repeats every **10 seconds**.



### ⚠️ Error Responses

If you encounter the following message:

> `[FATAL] SDA line is stuck LOW. Check wiring for shorts to Ground.`
> 

*Resolution:* The SDA wire is physically shorted to Ground, or a sensor has completely locked up. Check your breadboard routing for shorts and reset power to the external sensor modules.