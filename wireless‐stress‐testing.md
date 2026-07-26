# Wiki: Multi-Protocol Coexistence & Wireless Stress Testing (ESP32-C6)

## 🌐 Overview

This wiki page provides operational guidelines and documentation for the Multi-Protocol Coexistence Test designed for the DFRobot FireBeetle 2 ESP32-C6 hardware platform. The test validates concurrent radio stack stability, heap health, and initialization behavior across Wi-Fi 6, BLE, and IEEE 802.15.4 interfaces.

---

## 🛠️ Hardware & Software Prerequisites

* **Hardware:** DFRobot FireBeetle 2 ESP32-C6 single-board node.


* **Framework:** Arduino core built over the ESP-IDF environment using PlatformIO.
* **Dependencies:** NimBLE-Arduino or native ESP-IDF NimBLE host components, NVS flash storage drivers.

---

## 📂 Code Structure & Customization

Student end-users can modify `src/tests/multi_protocol_test.cpp` to adapt operational parameters to their lab requirements.

### Key Customization Points

* **🏷️ Device Identity / Hostname:** The node broadcasts its identifier based on the build flag (`WIFI_HOSTNAME_DEFAULT`). This can be overridden or mapped inside your `platformio.ini` environment configurations.
* **📶 Wi-Fi Mode Settings:** By default, the interface initializes in station mode (`WIFI_MODE_STA`). You can add explicit SSID and password structures if connection to a localized access point is required for stress testing:
```cpp
wifi_config_t wifi_config = {};
strcpy((char*)wifi_config.sta.ssid, "YOUR_SSID");
strcpy((char*)wifi_config.sta.password, "YOUR_PASSWORD");
esp_wifi_set_config(WIFI_IF_STA, &wifi_config);

```


* **📡 BLE Advertising Payload:** The advertisement fields use the device hostname profile. You can customize manufacturing data or service UUIDs inside `ble_app_advertise()` to simulate specific peripheral loads.

---

## 🚀 Compilation & Execution Commands

### 1. Build and Upload

To compile the test firmware and upload it to the target connected node via USB, run:

```bash
pio run -e multi_protocol_test -t upload

```

### 2. View Real-Time Diagnostics

To launch the serial terminal monitor and observe checkpoints and live telemetry metrics (such as free heap and radio states):

```bash
pio device monitor -e multi_protocol_test

```

---

## 📊 Diagnostic Output Reference

During normal execution, the serial console outputs structured checkpoints and health telemetries:

* **🔍 `[DIAGNOSTIC]**`: Traces sequential initialization of NVS, Wi-Fi, and the NimBLE stack.
* **⚙️ `[CONFIG]**`: Displays the hardware MAC address and active device hostname.
* **📈 `[TELEMETRY]**`: Reports active heap consumption and minimum ever free heap to track memory leaks during stress testing.
* **🟢 `[STATUS]**`: Verifies active radio broadcast parameters and link association states.