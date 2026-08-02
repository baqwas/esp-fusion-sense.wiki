## 📁 Module 02: HVAC Relay Control (/02_hvac_relay/)
*Expanding beyond monitoring into physical actuation.*

### 📄 Exercise 2.1: [Basic GPIO Relay Switching](https://github.com/baqwas/esp-fusion-sense/wiki/relay_test) (relay_test.cpp)
* **Concepts**: Digital output configuration, GPIO relay actuation, active-high vs. active-low signal evaluation.
* **Description**: Demonstrates foundational physical actuation by toggling an electromechanical relay connected to an ESP32-C6 output pin, establishing baseline control for compressors or circulation fans.

### 📄 Exercise 2.2: [State Machine Debouncing](hvac_controller) (hvac_controller.cpp)
* **Concepts**: Non-blocking Finite State Machines (FSM), hysteresis, anti-short-cycle lockout timers.
* **Description**: Implements a robust state machine to govern HVAC compressor staging, preventing equipment chattering and enforcing mandatory minimum off-time intervals to protect compressor motors.

### 📄 Exercise 2.3: [Failsafes and Watchdog Timers](failsafe_relay) (failsafe_relay.cpp)
* **Concepts**: Task Watchdog Timers (TWDT), network heartbeat supervisors, safe default states.
* **Description**: Integrates hardware watchdog timers and network communication failsafes to automatically disengage relay contacts if application threads freeze or remote supervision drops.

