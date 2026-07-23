---

### 📡 Fermion C4002 mmWave Human Presence Sensor (SEN0691)

---

#### 📋 Overview
The **DFRobot Fermion C4002 24GHz mmWave Human Presence Sensor (SEN0691)** is an advanced radar sensor designed for precise motion detection, stationary occupancy tracking, and micro-motion monitoring (such as human breathing). Operating in the 24GHz millimeter-wave band, it overcomes the limitations of traditional passive infrared (PIR) sensors by reliably detecting both moving and stationary human targets regardless of ambient lighting or temperature variations.

---

#### ⚙️ Key Specifications
* **Operating Frequency:** 24GHz ISM band
* **Detection Capabilities:** 
  * Stationary presence detection (micro-motions / breathing)
  * Active motion detection
  * Distance and target state telemetry output
* **Communication Interface:** UART serial protocol (default baud rate: 9600)
* **Operating Voltage:** 3.3V / 5V DC compatible via onboard regulation
* **Form Factor:** Compact Fermion breakout layout designed for seamless integration with microcontrollers such as the FireBeetle 2 ESP32-C6 / ESP32-S3.

---

#### 🌐 Typical IoT Applications
* **Smart Home Automation:** Automated lighting, climate control, and entertainment systems that activate only when a room is occupied, maintaining presence states even when occupants are seated quietly or sleeping.
* **Security & Surveillance:** Intrusion detection systems capable of distinguishing stationary human presence from environmental interference or pets.
* **Workspace & Energy Management:** Automated room occupancy tracking for smart offices to optimize HVAC and power consumption.
* **Elderly & Healthcare Monitoring:** Non-intrusive presence and breathing monitoring in assisted living spaces to detect prolonged inactivity or emergency situations.

---

#### 💻 Basic Integration Example
Below is an example snippet demonstrating how to interface and poll target states from the C4002 sensor using an ESP32 microcontroller:

```cpp
#include <Arduino.h>
#include <DFRobot_C4002.h>

#define MMWAVE_RX_PIN 17
#define MMWAVE_TX_PIN 16

DFRobot_C4002 c4002(&Serial1);

void setup() {
    Serial.begin(115200);
    delay(1000);
    
    Serial.println("\n[INIT] Initializing DFRobot C4002 mmWave Sensor...");
    Serial1.begin(9600, SERIAL_8N1, MMWAVE_RX_PIN, MMWAVE_TX_PIN);

    while (!c4002.begin()) {
        Serial.println("[ERROR] C4002 Sensor not detected. Retrying...");
        delay(2000);
    }
    Serial.println("[SUCCESS] C4002 Sensor connected.");
}

void loop() {
    sRetResult_t retResult = c4002.getNoteInfo();
    
    if (retResult.noteType == eResult) {
        if (retResult.targetState == 0) {
            Serial.println("[TARGET] State: No Target Detected");
        } else if (retResult.targetState == 1) {
            Serial.println("[TARGET] State: Stationary Presence (Breathing)");
        } else if (retResult.targetState == 2) {
            Serial.println("[TARGET] State: Active Motion Detected");
        }
    }
    delay(1000);
}