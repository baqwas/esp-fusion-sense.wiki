### 📄 Exercise 2.1: Basic GPIO Relay Switching (`relay_test.cpp`)

#### Overview

The `relay_test.cpp` module transitions your ESP32-C6 from passive environmental monitoring into active physical actuation. By controlling an opto-isolated electromechanical relay connected to a digital output pin, you can switch high-voltage or high-current HVAC equipment (such as compressor contactors, circulation fans, or auxiliary heaters) using low-voltage 3.3V microcontroller logic.

#### Hardware & Wiring Configuration

To deploy this code, ensure your physical setup matches the following wiring schema:

* **Microcontroller**: DFRobot FireBeetle 2 ESP32-C6
* **Relay Actuator**: Standard 5V opto-isolated single-channel relay module
* **Pin Mapping**:
* Relay Trigger (IN) ➔ GPIO 4
* VCC ➔ 5V (or 3.3V depending on optocoupler requirements)
* GND ➔ System Ground



#### Key Concepts & Customization Points

1. **Digital Output States**: The pin is configured via `pinMode(HVAC_RELAY_PIN, OUTPUT);`. Driving the pin HIGH or LOW switches transistor gates on the relay module.
2. **Active-High vs. Active-LOW**: Most opto-isolated relay modules trigger when the input pin is pulled LOW. Adjust your initial states (`digitalWrite`) to match your hardware module specifications.

#### Compilation & Deployment

To compile and flash the firmware, run the following command in your terminal:

```bash
pio run -e hvac_relay_test_c6 -t upload -t monitor

```

---

### 📄 Exercise 2.2: State Machine Debouncing (`hvac_controller.cpp`)

#### Overview

Directly toggling relays based on raw sensor thresholds can cause rapid oscillation (chattering) when ambient conditions hover right around setpoints. Exercise 2.2 implements a non-blocking Finite State Machine (FSM) combined with mandatory anti-short-cycle lockout timers to protect expensive HVAC compressor motors from electrical and mechanical damage.

#### Hardware & Wiring Configuration

* **Microcontroller**: DFRobot FireBeetle 2 ESP32-C6
* **Actuation Pin**: Relay trigger connected to GPIO 4

#### Key Concepts & Customization Points

1. **Finite State Machine (FSM)**: The code transitions cleanly between `STATE_IDLE`, `STATE_CALL_FOR_COOLING`, and `STATE_LOCKOUT_DELAY`.
2. **Anti-Short-Cycle Protection**: Compressor motors must remain off for a designated safety window (set to 30 seconds for lab testing; 300 seconds recommended for production units) after shutting down to equalize refrigerant pressures.
* **How to change it**: Modify `#define LOCKOUT_DURATION_MS 30000` to adjust the dwell time.



#### Compilation & Deployment

To compile and flash the firmware, run:

```bash
pio run -e hvac_controller_c6 -t upload -t monitor

```

---

### 📄 Exercise 2.3: Failsafes and Watchdog Timers (`failsafe_relay.cpp`)

#### Overview

In unattended SOHO or remote automation deployments, software lockups, memory leaks, or network disconnects can leave HVAC relays permanently energized, risking equipment burnout or flooding. Exercise 2.3 integrates hardware Task Watchdog Timers (TWDT) and software heartbeat supervisors to guarantee that the system defaults to a safe state if anomalies occur.

#### Hardware & Wiring Configuration

* **Microcontroller**: DFRobot FireBeetle 2 ESP32-C6
* **Actuation Pin**: Relay trigger connected to GPIO 4

#### Key Concepts & Customization Points

1. **ESP32 Task Watchdog Timer (TWDT)**: Automatically triggers a system panic and reboot if the main loop thread hangs or fails to refresh within the timeout window (`WDT_TIMEOUT_SEC`).
2. **Heartbeat Failsafe**: Listens for periodic supervision packets. If network communication drops for longer than `HEARTBEAT_TIMEOUT_MS`, the relay is forced LOW regardless of software state.
* **How to change it**: Adjust `#define WDT_TIMEOUT_SEC` or `HEARTBEAT_TIMEOUT_MS` to modify sensitivity thresholds.



#### Compilation & Deployment

To compile and flash the firmware, run:

```bash
pio run -e hvac_failsafe_c6 -t upload -t monitor

```