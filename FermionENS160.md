---

### 🌐 Fermion ENS160 Air Quality Sensor

---

#### 📋 Overview

The **DFRobot Fermion ENS160 Air Quality Sensor** is an advanced digital metal-oxide (MOX) semiconductor sensor designed specifically for indoor air quality monitoring. Powered by ScioSense's ENS160 chip and innovative TrueVOC™ technology, it delivers superior accuracy, fast response times, and robust anti-interference capabilities. With intelligent on-chip algorithms, the module directly outputs multi-parameter air quality data without requiring complex external host-side data processing.

---

#### ⚙️ Key Specifications

* **Operating Voltage:** 3.3V to 5.5V DC
* **Working Current:** ~29 mA
* **Communication Interfaces:** I2C (default address: `0x53`, alternative: `0x52`) and SPI
* **Detection Metrics & Ranges:**
* **TVOC (Total Volatile Organic Compounds):** 0 ppb to 65,000 ppb
* **eCO2 (Equivalent Carbon Dioxide):** 400 ppm to 65,000 ppm
* **AQI (Air Quality Index):** 1 to 5 scale (based on US EPA standards)


* **Environmental Operating Ranges:**
* **Temperature:** -40°C to 85°C
* **Humidity:** 5% RH to 95% RH


* **Warm-Up & Stability Features:** <3 minutes warm-up time; built-in automatic baseline correction for long-term drift suppression.

---

#### 🌐 Typical IoT Applications

* **Smart Ventilation & HVAC Systems:** Automatically triggers air exchange or adjusts fan speeds when pollutants or elevated eCO2 levels are detected in closed rooms.
* **Air Purifiers & Home Appliances:** Powers smart air purification equipment and kitchen range hoods by dynamically responding to cooking fumes and chemical vapors.
* **Smart Home Automation Dashboards:** Integrates easily with microcontrollers (like ESP32 nodes) to build real-time environmental monitoring dashboards and automation rules.
* **Building Automation & Smart Thermostats:** Maintains optimal indoor health parameters in commercial spaces, offices, and modern residential structures.

---

#### 💻 Basic Integration Example

Below is an example snippet demonstrating how to initialize and read air quality parameters from the ENS160 sensor using an Arduino/ESP32 environment:

```cpp
#include <Arduino.h>
#include <Wire.h>
#include <DFRobot_ENS160.h>

DFRobot_ENS160_I2C ens160(&Wire, 0x53);

void setup() {
    Serial.begin(115200);
    delay(1000);
    
    Serial.println("\n[INIT] Initializing DFRobot ENS160 Air Quality Sensor...");
    Wire.begin(6, 7); // Configure SDA/SCL pins as applicable

    while (ens160.begin() != NO_ERR) {
        Serial.println("[ERROR] ENS160 not found! Retrying in 2 seconds...");
        delay(2000);
    }
    
    ens160.setPWRMode(ENS160_STANDARD_MODE);
    Serial.println("[SUCCESS] ENS160 initialized in standard mode.");
}

void loop() {
    uint8_t ensStatus = ens160.getENS160Result();
    if (ensStatus == NO_ERR) {
        uint8_t aqi = ens160.getAQI();
        uint16_t tvoc = ens160.getTVOC();
        uint16_t eco2 = ens160.getECO2();

        Serial.println("----------------------------------------");
        Serial.print("[ENS160] AQI Index (1-5): "); Serial.println(aqi);
        Serial.print("[ENS160] TVOC:             "); Serial.print(tvoc); Serial.println(" ppb");
        Serial.print("[ENS160] eCO2:             "); Serial.print(eco2); Serial.println(" ppm");
    } else {
        Serial.println("[WARN] ENS160 data reading error or sensor warming up.");
    }

    delay(5000);
}

```
