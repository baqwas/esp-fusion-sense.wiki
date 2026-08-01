The `mqtt_telemetry.cpp` module upgrades the interrupt-driven environmental monitoring node into a fully networked telemetry system. Instead of solely logging local warnings to the serial monitor, the DFRobot FireBeetle 2 ESP32-C6 packages threshold violations into a standard JSON payload and broadcasts them securely over Wi-Fi to a local Mosquitto MQTT broker.

This exercise also introduces a resilient Wi-Fi connection handler that prevents the microcontroller from getting trapped in indefinite blocking loops during network fluctuations.

### 🛠️ Hardware & Wiring Configuration

To deploy this code, ensure your physical breadboard or PCB matches the following pinout.

* **Microcontroller**: [DFRobot FireBeetle 2 ESP32-C6](https://www.dfrobot.com/product-2771.html)
* **Sensors**: Fermion [ENS160](https://dfimg.dfrobot.com/wiki/20177/SEN0537_fermion-ens160-air-quality-sensor_datasheet_1.0.pdf) (Air Quality) and [BME280](https://www.dfrobot.com/product-1606.html) (Meteorological)
* **I2C Mapping**:
    * SDA ➔ GPIO 19
    * SCL ➔ GPIO 20
* **Interrupt Mapping**:
    * ENS160 INT ➔ GPIO 10 (Configured with internal pull-up resistor)

**N.B.**: Verify that the credentials and broker routing are properly defined in the local `secrets.h` configuration file before compiling.


### 🧠 Key Concepts & Customization Points

You should review the following core mechanics within the code and experiment with adjusting the parameters to suit different deployment requirements.

1. Robust Wi-Fi Provisioning & Session Teardown
ESP32 boards can occasionally encounter handshake timeouts during initial access point association. Rather than hanging indefinitely, this version implements a bounded retry count followed by a complete session teardown (`WiFi.disconnect(true, true)`) to reset the stack cleanly before re-attempting connection.
* **Customization**: You can modify the retry threshold (`retries < 20`) or the retry delay inside `setup_wifi()` to accommodate slower access points.
2. Authenticated MQTT Client Integration
The system connects to your SOHO broker dynamically using authentication parameters securely pulled from `secrets.h` (`MQTT_HOST`, `MQTT_PORT`, `MQTT_USER`, and `MQTT_PASS`).
* **Client Identification**: The connection routine leverages the `DEVICE_ID` compiler macro to register unique client IDs automatically, avoiding collision issues across multi-node fleets.
3. JSON Payload Serialization
When an Air Quality Index (AQI) threshold violation occurs, multiple environmental vectors are gathered and packed into a structured JSON string for network transmission.
* **Customization**: You can expand the `snprintf` format string to include additional telemetry keys or adjust precision parameters for variables like temperature and pressure.

### 🚀 Compilation & Deployment
Because this module utilizes a dedicated PlatformIO environment, you can compile and flash the firmware directly via the command line interface.

To deploy the code and immediately open the serial monitor to view the network sequence, run the following command in your terminal:

```bash
pio run -e air_quality_mqtt_c6 -t upload -t monitor

```

**Troubleshooting**:

* If you encounter an `rc=5` MQTT error, double-check your `MQTT_USER` and `MQTT_PASS` parameters in `secrets.h`.
* To verify broadcasts live on your local Linux host, use the Mosquitto subscriber utility:
```bash
mosquitto_sub -h 192.168.1.100 -u user_account -P user_access -t "telemetry/air_quality/+/warnings"

```