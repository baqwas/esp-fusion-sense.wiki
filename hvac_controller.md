## 📄 Exercise 2.2: State Machine Debouncing (hvac_controller.cpp)

Directly toggling relays based on raw sensor thresholds can cause rapid oscillation (chattering) when ambient conditions hover right around setpoints. This exercise implements a non-blocking Finite State Machine (FSM) combined with mandatory anti-short-cycle lockout timers to protect expensive HVAC compressor motors from electrical and mechanical damage.
### Hardware & Wiring Configuration
* **Microcontroller**: DFRobot FireBeetle 2 ESP32-C6
* **Actuation Pin**: Relay trigger connected to `GPIO 4`

### Key Concepts & Customization Points
* **Finite State Machine (FSM)**: The code transitions cleanly between `STATE_IDLE`, `STATE_CALL_FOR_COOLING`, and `STATE_LOCKOUT_DELAY`.
* **Anti-Short-Cycle Protection**: Compressor motors must remain off for a designated safety window (set to 30 seconds for lab testing; 300 seconds recommended for production units) after shutting down to equalize refrigerant pressures.
* **How to change it**: Modify `#define LOCKOUT_DURATION_MS 30000` to adjust the dwell time.

### Compilation & Deployment

To compile and flash the firmware, run:

```
pio run -e hvac_controller_c6 -t upload -t monitor
```
