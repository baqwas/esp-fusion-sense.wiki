## 📄 Exercise 3.2: Proportional-Integral (PI) Control Loop (pid_purifier.cpp)
This module implements a closed-loop Proportional-Integral (PI) feedback system. By reading real-time volatile organic compound (TVOC) metrics from the ENS160 sensor, the microcontroller calculates an error offset against a target setpoint and dynamically computes the precise PWM duty cycle required to scrub the air efficiently.
### Hardware & Wiring Configuration
* **Microcontroller**: DFRobot FireBeetle 2 ESP32-C6
* **Sensors**: Fermion ENS160 Air Quality Sensor and BME280 Meteorological Sensor
* **Pin Mapping**:
    * `I2C SDA` ➔ `GPIO 19`
    * `I2C SCL` ➔ `GPIO 20`
    * **Fan PWM Control** ➔ `GPIO 3`

### Key Concepts & Customization Points
* **PI Gain Coefficients**: The proportional gain (K<sub>p</sub>) and integral gain (K~i~) dictate how aggressively the fan responds to pollution fluctuations.
* **Integral Anti-Windup**: Bounds the accumulated error term to prevent over-saturation during prolonged pollution spikes, ensuring stable recovery when air quality improves.
* **How to change it**: Adjust `TARGET_TVOC`, K~p~, or K~i~ constants to tune the loop response characteristics.

### Compilation & Deployment
To compile and flash the firmware, run:

```
pio run -e air_purifier_pid_c6 -t upload -t monitor
```
