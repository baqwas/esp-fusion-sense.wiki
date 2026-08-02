### 📄 Exercise 3.1: PWM Fan Speed Control (fan_pwm.cpp)
This module introduces proportional hardware control to the user. Rather than treating air purification as an all-or-nothing binary state, this exercise utilizes the ESP32-C6 LEDC PWM peripheral to adjust blower motor speeds dynamically across multiple distinct operating tiers.
### Hardware & Wiring Configuration
* **Microcontroller**: DFRobot FireBeetle 2 ESP32-C6
* **Actuation**: 4-wire PWM-controlled brushless DC fan or transistor-driven DC motor circuit
* **Pin Mapping**:
    * **PWM Control Signal** ➔ `GPIO 3`
    * **Motor Power** ➔ External 5V/12V Power Supply
    * **Ground** ➔ Common System Ground

### Key Concepts & Customization Points
* **LEDC PWM Channels**: Configures a dedicated hardware PWM channel operating at a standard 25 kHz frequency with 8-bit resolution (0 to 255 duty cycle values).
* **Speed Progression**: Cycles through predefined duty cycles (0%, 25%, 50%, 75%, 100%) to test driver response.
* **How to change it**: Modify the `testSteps[]` array values to adjust test tiers or transition intervals.

### Compilation & Deployment
To compile and flash the firmware, run:

```
pio run -e air_purifier_pwm_c6 -t upload -t monitor
```


📄 Exercise 3.2: Proportional-Integral (PI) Control Loop (pid_purifier.cpp)
Overview

Exercise 3.2 implements a closed-loop Proportional-Integral (PI) feedback system. By reading real-time volatile organic compound (TVOC) metrics from the ENS160 sensor, the microcontroller calculates an error offset against a target setpoint and dynamically computes the precise PWM duty cycle required to scrub the air efficiently.
Hardware & Wiring Configuration

    Microcontroller: DFRobot FireBeetle 2 ESP32-C6

    Sensors: Fermion ENS160 Air Quality Sensor and BME280 Meteorological Sensor

    Pin Mapping:

        I2C SDA ➔ GPIO 19

        I2C SCL ➔ GPIO 20

        Fan PWM Control ➔ GPIO 3

Key Concepts & Customization Points

    PI Gain Coefficients: The proportional gain (Kp) and integral gain (Ki) dictate how aggressively the fan responds to pollution fluctuations.

    Integral Anti-Windup: Bounds the accumulated error term to prevent over-saturation during prolonged pollution spikes, ensuring stable recovery when air quality improves.

        How to change it: Adjust TARGET_TVOC, Kp, or Ki constants to tune the loop response characteristics.

Compilation & Deployment

To compile and flash the firmware, run:
Bash

pio run -e air_purifier_pid_c6 -t upload -t monitor