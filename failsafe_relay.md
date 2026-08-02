## 📄 Exercise 2.3: Failsafes and Watchdog Timers (failsafe_relay.cpp)
In unattended SOHO or remote automation deployments, software lockups, memory leaks, or network disconnects can leave HVAC relays permanently energized, risking equipment burnout or flooding. Exercise 2.3 integrates hardware Task Watchdog Timers (TWDT) and software heartbeat supervisors to guarantee that the system defaults to a safe state if anomalies occur.
### Hardware & Wiring Configuration
* **Microcontroller**: DFRobot FireBeetle 2 ESP32-C6
* **Actuation Pin**: Relay trigger connected to GPIO 4

### Key Concepts & Customization Points
* **ESP32 Task Watchdog Timer (TWDT)**: Automatically triggers a system panic and reboot if the main loop thread hangs or fails to refresh within the timeout window (`WDT_TIMEOUT_SEC`).
* **Heartbeat Failsafe**: Listens for periodic supervision packets. If network communication drops for longer than `HEARTBEAT_TIMEOUT_MS`, the relay is forced LOW regardless of software state.
* **How to change it**: Adjust #define `WDT_TIMEOUT_SEC` or `HEARTBEAT_TIMEOUT_MS` to modify sensitivity thresholds.

### Compilation & Deployment

To compile and flash the firmware, run:

```
pio run -e hvac_failsafe_c6 -t upload -t monitor
```
