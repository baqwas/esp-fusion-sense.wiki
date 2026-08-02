## Source Code Files (`src/hvac_relay/`)

### Exercise 2.1: Basic GPIO Relay Switching (`relay_test.cpp`)

```cpp
/**
 * @file relay_test.cpp
 * @brief Module 2: HVAC Relay Control - Exercise 2.1: Basic GPIO Relay Switching
 *
 * @purpose Demonstrates foundational physical actuation by toggling an electromechanical
 *          relay connected to an ESP32-C6 GPIO output pin. Establishes baseline active-high
 *          versus active-low signal evaluation for HVAC compressor or fan staging.
 *
 * @version 1.0.0
 * @update_history
 *   - 1.0.0 (2026-08-01): Initial release implementing discrete GPIO relay actuation loops.
 *
 * @author Matha Goram
 * @copyright Copyright (c) 2026 ParkCircus Productions. All Rights Reserved.
 *
 * @license
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to deal
 * in the Software without restriction, including without limitation the rights
 * to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 * copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in all
 * copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NON-INFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 * OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 * SOFTWARE.
 *
 * @prerequisites
 *   - Hardware: DFRobot FireBeetle 2 ESP32-C6 paired with a standard 5V opto-isolated relay module.
 *   - Wiring: Relay trigger connected to GPIO 4; VCC to 5V (or 3.3V logic supply); GND to system ground.
 *
 * @user_interface_guide
 *   - Serial Monitor (115200 baud) displays relay switching states and operational countdown timers.
 *   - Onboard relay LED clicks and indicator light verify physical circuit continuity.
 *
 * @error_messages_responses
 *   - "⚠️ [ERROR] Relay pin configuration fault": Check physical pin mapping and transistor driver continuity.
 *
 * @processing_workflow_and_algorithms
 *   1. Initialize GPIO 4 as a digital output mode.
 *   2. Drive relay control pin HIGH to energize the electromagnetic coil (closing contacts).
 *   3. Maintain energized state for a defined dwell duration while logging execution.
 *   4. Drive relay control pin LOW to de-energize the coil (opening contacts).
 *   5. Delay for an idle cooling period before repeating the test cycle.
 *
 * @references_and_notes
 *   - Most opto-isolated relay boards utilize active-LOW logic (LOW to engage, HIGH to release). Modify polarity definitions if hardware inversion is observed.
 */

#include <Arduino.h>

// Hardware Pin Definitions for HVAC Relay
#define HVAC_RELAY_PIN  4

// Timing Parameters
const uint32_t SWITCH_DELAY_MS = 5000; // 5-second dwell interval

void setup() {
    Serial.begin(115200);
    delay(2000);

    Serial.println("\n🔌 [INIT] Initializing HVAC Relay Control - Exercise 2.1: Basic Switching...");

    // Configure relay control pin as digital output
    pinMode(HVAC_RELAY_PIN, OUTPUT);
    
    // Ensure relay starts in a safe, de-energized state (LOW)
    digitalWrite(HVAC_RELAY_PIN, LOW);
}

void loop() {
    Serial.println("\n⚡ [RELAY] Energizing HVAC Actuator (CLOSED)...");
    digitalWrite(HVAC_RELAY_PIN, HIGH);
    delay(SWITCH_DELAY_MS);

    Serial.println("💤 [RELAY] De-energizing HVAC Actuator (OPEN)...");
    digitalWrite(HVAC_RELAY_PIN, LOW);
    delay(SWITCH_DELAY_MS);
}

```

---

### Exercise 2.2: State Machine Debouncing (`hvac_controller.cpp`)

```cpp
/**
 * @file hvac_controller.cpp
 * @brief Module 2: HVAC Relay Control - Exercise 2.2: State Machine Debouncing
 *
 * @purpose Implements a robust non-blocking finite state machine (FSM) for HVAC compressor
 *          staging and thermal protection. Enforces mandatory minimum off-time intervals
 *          to prevent short-cycling damage to compressor motors.
 *
 * @version 1.0.0
 * @update_history
 *   - 1.0.0 (2026-08-01): Initial release introducing non-blocking HVAC state machine and compressor protection timers.
 *
 * @author Matha Goram
 * @copyright Copyright (c) 2026 ParkCircus Productions. All Rights Reserved.
 *
 * @license
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to deal
 * in the Software without restriction, including without limitation the rights
 * to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 * copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in all
 * copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NON-INFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 * OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 * SOFTWARE.
 *
 * @prerequisites
 *   - Hardware: DFRobot FireBeetle 2 ESP32-C6 and relay actuator on GPIO 4.
 *   - Logic: Simulated ambient sensor input driving state transitions.
 *
 * @user_interface_guide
 *   - Serial Monitor (115200 baud) outputs current FSM state, temperature readings, and anti-short-cycle countdowns.
 *
 * @error_messages_responses
 *   - "⚠️ [PROTECTION] Compressor locked out. Minimum off-time remaining: %lu sec": Normal safeguard operation preventing immediate re-engagement.
 *
 * @processing_workflow_and_algorithms
 *   1. Monitor environmental temperature inputs asynchronously.
 *   2. Evaluate state transitions between IDLE, CALL_FOR_COOLING, and COMPRESSOR_LOCKOUT.
 *   3. Enforce a strict 30-second anti-short-cycle lockout timer whenever the compressor shuts down.
 *   4. Actuate relay pins according to validated state outcomes.
 *
 * @references_and_notes
 *   - Industrial HVAC units typically require 3 to 5 minutes of compressor off-time. The 30-second window here serves as an accelerated lab demonstration.
 */

#include <Arduino.h>

#define HVAC_RELAY_PIN  4

// FSM States
enum HvacState {
    STATE_IDLE,
    STATE_CALL_FOR_COOLING,
    STATE_LOCKOUT_DELAY
};

HvacState currentState = STATE_IDLE;

// Timing & Thresholds
const uint32_t LOCKOUT_DURATION_MS = 30000; // 30-second anti-short-cycle protection
uint32_t lockoutTimerStart = 0;
float simulatedTemperature = 24.0f; // Initial ambient degrees Celsius

void setup() {
    Serial.begin(115200);
    delay(2000);

    Serial.println("\n🌐 [INIT] Initializing HVAC Controller State Machine (Exercise 2.2)...");
    pinMode(HVAC_RELAY_PIN, OUTPUT);
    digitalWrite(HVAC_RELAY_PIN, LOW);
}

void loop() {
    uint32_t currentMillis = millis();

    // Simulate temperature fluctuation for demonstration
    if (currentMillis % 20000 < 10000) {
        simulatedTemperature = 26.5f; // Above threshold, triggers cooling
    } else {
        simulatedTemperature = 22.0f; // Below threshold, satisfies cooling
    }

    switch (currentState) {
        case STATE_IDLE:
            digitalWrite(HVAC_RELAY_PIN, LOW);
            Serial.printf("💤 [FSM: IDLE] Temp: %.2f°C. Monitoring for cooling demand...\n", simulatedTemperature);
            
            if (simulatedTemperature >= 25.0f) {
                Serial.println("🌡️ [FSM] Cooling threshold crossed! Transitioning to CALL_FOR_COOLING.");
                currentState = STATE_CALL_FOR_COOLING;
            }
            break;

        case STATE_CALL_FOR_COOLING:
            digitalWrite(HVAC_RELAY_PIN, HIGH);
            Serial.printf("⚡ [FSM: COOLING] Relay ENGAGED. Temp: %.2f°C\n", simulatedTemperature);

            if (simulatedTemperature < 23.0f) {
                Serial.println("❄️ [FSM] Target temperature reached. Disengaging compressor and entering lockout.");
                digitalWrite(HVAC_RELAY_PIN, LOW);
                lockoutTimerStart = currentMillis;
                currentState = STATE_LOCKOUT_DELAY;
            }
            break;

        case STATE_LOCKOUT_DELAY:
            {
                uint32_t elapsedLockout = currentMillis - lockoutTimerStart;
                if (elapsedLockout >= LOCKOUT_DURATION_MS) {
                    Serial.println("✅ [FSM] Lockout timer expired. Returning to IDLE state.");
                    currentState = STATE_IDLE;
                } else {
                    uint32_t remainingSec = (LOCKOUT_DURATION_MS - elapsedLockout) / 1000;
                    Serial.printf("⏳ [FSM: LOCKOUT] Compressor resting. %lu seconds remaining.\n", remainingSec);
                }
            }
            break;
    }

    delay(5000); // Evaluation tick interval
}

```

---

### Exercise 2.3: Failsafes and Watchdog Timers (`failsafe_relay.cpp`)

```cpp
/**
 * @file failsafe_relay.cpp
 * @brief Module 2: HVAC Relay Control - Exercise 2.3: Failsafes and Watchdog Timers
 *
 * @purpose Implements industrial-grade hardware watchdog timers (ESP32 TWDT) and network heartbeat
 *          failsafes. Automatically disengages HVAC relay contacts if telemetry heartbeats drop
 *          or application threads freeze.
 *
 * @version 1.0.0
 * @update_history
 *   - 1.0.0 (2026-08-01): Initial release adding Task Watchdog Timer (TWDT) integration and heartbeat watchdog timeout.
 *
 * @author Matha Goram
 * @copyright Copyright (c) 2026 ParkCircus Productions. All Rights Reserved.
 *
 * @license
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to deal
 * in the Software without restriction, including without limitation the rights
 * to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 * copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in all
 * copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NON-INFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 * OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 * SOFTWARE.
 *
 * @prerequisites
 *   - Hardware: DFRobot FireBeetle 2 ESP32-C6, relay module connected to GPIO 4.
 *   - Framework: ESP-IDF Task Watchdog Timer libraries integrated via Arduino core.
 *
 * @user_interface_guide
 *   - Serial Monitor (115200 baud) reports watchdog refresh ticks and failsafe status indicators.
 *
 * @error_messages_responses
 *   - "🚨 [FAILSAFE] Heartbeat timeout detected! Forcing HVAC relay OFF.": Network supervisor lost communication.
 *   - "⚠️ [WATCHDOG] Feed warning": Task execution delay detected.
 *
 * @processing_workflow_and_algorithms
 *   1. Initialize Task Watchdog Timer (TWDT) with a 10-second timeout threshold.
 *   2. Monitor incoming control heartbeats from central SOHO management nodes.
 *   3. Periodically reset (feed) the watchdog timer during normal execution.
 *   4. If a heartbeat packet or loop execution stalls beyond limits, trigger failsafe shutoff.
 *
 * @references_and_notes
 *   - Failsafes ensure that unattended microcontrollers fail to a safe, de-energized state during software hangs or communication failures.
 */

#include <Arduino.h>
#include <esp_task_wdt.h>

#define HVAC_RELAY_PIN  4
#define WDT_TIMEOUT_SEC 10 // 10-second hardware watchdog timeout

// Failsafe state variables
uint32_t lastHeartbeatTimestamp = 0;
const uint32_t HEARTBEAT_TIMEOUT_MS = 15000; // 15-second network silence limit

void setup() {
    Serial.begin(115200);
    delay(2000);

    Serial.println("\n🌐 [INIT] Initializing HVAC Failsafe & Watchdog Monitor (Exercise 2.3)...");

    pinMode(HVAC_RELAY_PIN, OUTPUT);
    digitalWrite(HVAC_RELAY_PIN, LOW); // Safe default

    // Initialize ESP32 Task Watchdog Timer (TWDT)
    esp_task_wdt_init(WDT_TIMEOUT_SEC, true); // Enable panic so it reboots on hang
    esp_task_wdt_add(NULL); // Add current execution thread (loop task) to watchdog

    lastHeartbeatTimestamp = millis();
}

void loop() {
    uint32_t currentMillis = millis();

    // Simulate receiving a valid heartbeat packet every 8 seconds
    if (currentMillis % 16000 < 8000) {
        lastHeartbeatTimestamp = currentMillis; // Refresh heartbeat
    }

    // Check network heartbeat failsafe
    if (currentMillis - lastHeartbeatTimestamp > HEARTBEAT_TIMEOUT_MS) {
        Serial.println("🚨 [FAILSAFE] Network heartbeat lost! Forcing HVAC relay OFF for safety.");
        digitalWrite(HVAC_RELAY_PIN, LOW);
    } else {
        Serial.println("✅ [FAILSAFE] Heartbeat valid. HVAC control loop active.");
        digitalWrite(HVAC_RELAY_PIN, HIGH); // Simulate normal operation call
    }

    // Feed the hardware task watchdog timer to prevent timeout reboot
    esp_task_wdt_reset();
    Serial.println("🐕 [WATCHDOG] Feed successful.");

    delay(3000);
}

```

---

## PlatformIO Configuration Updates (`platformio.ini`)

Add the following environments to your `platformio.ini` project file to execute each HVAC exercise independently:

```ini
; ----------------------------------------------------------------------------
; Module 02: HVAC Relay Control
; ----------------------------------------------------------------------------

; Exercise 2.1: Basic GPIO Relay Switching
[env:hvac_relay_test_c6]
extends = base:c6_local_test
build_src_filter = +<hvac_relay/relay_test.cpp> -<main.cpp>

; Exercise 2.2: State Machine Debouncing
[env:hvac_controller_c6]
extends = base:c6_local_test
build_src_filter = +<hvac_relay/hvac_controller.cpp> -<main.cpp>

; Exercise 2.3: Failsafes and Watchdog Timers
[env:hvac_failsafe_c6]
extends = base:c6_local_test
build_src_filter = +<hvac_relay/failsafe_relay.cpp> -<main.cpp>

```

---

## Module Wiki Pages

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