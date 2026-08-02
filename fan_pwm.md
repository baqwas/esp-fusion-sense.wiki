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
