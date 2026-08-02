The relay_test.cpp module transitions the ESP32-C6 from passive environmental monitoring into active physical actuation. By controlling an opto-isolated electromechanical relay connected to a digital output pin, you can switch high-voltage or high-current HVAC equipment (such as compressor contactors, circulation fans, or auxiliary heaters) using low-voltage 3.3V microcontroller logic.

### Hardware & Wiring Configuration

To deploy this code, ensure your physical setup matches the following wiring schema:

* **Microcontroller**: DFRobot FireBeetle 2 ESP32-C6
* **Relay Actuator**: Standard 5V opto-isolated single-channel relay module
* **Pin Mapping**:
    * Relay Trigger (`IN`) ➔ `GPIO 4`
    * `VCC` ➔ 5V (or 3.3V depending on optocoupler requirements)
    * `GND` ➔ System Ground

### Key Concepts & Customization Points

* **Digital Output States**: The pin is configured via pinMode(`HVAC_RELAY_PIN`, `OUTPUT`);. Driving the pin `HIGH` or `LOW` switches transistor gates on the relay module.
* **Active-High vs. Active-LOW**: Most opto-isolated relay modules trigger when the input pin is pulled `LOW`. Adjust your initial states (`digitalWrite`) to match your hardware module specifications.

### Compilation & Deployment

To compile and flash the firmware, run the following command in your terminal:

```
pio run -e hvac_relay_test_c6 -t upload -t monitor
```
