## 📄 Exercise 4.1: Local Web Server & REST API (api_server.cpp)
This exercise transitions the environmental node into an active HTTP service provider. By embedding a lightweight web server directly onto the ESP32-C6, the node exposes a structured REST API endpoint (`/api/telemetry`) that responds with live JSON payloads.
### Hardware & Wiring Configuration
* **Microcontroller**: DFRobot FireBeetle 2 ESP32-C6
    * **Sensors**: Fermion ENS160 Air Quality Sensor and BME280 Meteorological Sensor
    * **Pin Mapping**:
        * `I2C SDA` ➔ `GPIO 19`
        * `I2C SCL` ➔ `GPIO 20`

### Key Concepts & Customization Points
* **HTTP Routing**: Leverages the ESP32 Arduino WebServer library to bind URL paths to dedicated handler functions.
* **JSON Serialization**: Manually constructs compact JSON strings to eliminate heavy dependency bloat while ensuring compatibility with external dashboard clients.
* **How to change it**: Update Wi-Fi credentials (SSID & key) and expand JSON key-value pairs to include additional system telemetry parameters.

### Compilation & Deployment

To compile and flash the firmware, run:

```
pio run -e air_quality_api_c6 -t upload -t monitor
```
