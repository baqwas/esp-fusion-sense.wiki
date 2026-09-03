## 🎯 Purpose & Overview

Welcome to the centralized testing and hardware validation portal for your embedded microcontroller architecture. This landing page serves as the primary navigation hub designed to guide end users, developers, and QA engineers directly to individual hardware diagnostic modules, peripheral validation suites, and operational tutorials. By organizing diagnostic routines into structured, isolated environments, this portal allows rapid verification of system clocks, communication buses, and peripheral registers across target microcontrollers.

## 📋 Test Modules

* **[Blink Diagnostic Test](blink_test)**: A high-reliability embedded diagnostic suite that orchestrates synchronous GPIO state transitions and asynchronous telemetry streaming over the native USB-CDC UART interface to validate system clock stability, execution pacing, and physical bus integrity.

* **[Unified Diagnostic Test](freertos_unified_test)**: An embedded diagnostic suite that orchestrates multi-task scheduling, core multiplexing, and dynamic heap allocation/release cycles alongside asynchronous telemetry streaming over the native USB-CDC UART interface to validate real-time kernel stability, memory leak resilience, and system execution pacing.

* **[Queue Synchronization Test](freertos_unified_test)**: A test suite that orchestrates thread-safe inter-task communication using FreeRTOS queues, evaluating deterministic message pacing, blocking timeouts, and payload data integrity across concurrent tasks without external peripheral dependencies.

* **[Synchronization & Software Timer Test](freertos_sync_timer_test)**: This test evaluates thread-safe resource protection using mutual exclusion locks and periodic background execution via software timer callbacks, validating scheduling determinism and task concurrency without external peripheral dependencies.

* **[Event Notification Test](freertos_event_notification_test)**: A test that evaluates bitmask-based event synchronization and lightweight direct task signaling, validating multi-condition task coordination and low-overhead inter-task communication without external peripheral dependencies.

* **[Wireless & Bluetooth]()**: The suite validates concurrent radio stack stability, heap health, and initialization behavior across Wi-Fi 6, Bluetooth Low Energy (NimBLE), and IEEE 802.15.4 interfaces. These tests validate concurrent radio stack stability, heap health, and initialization behavior across Wi-Fi 6, Bluetooth Low Energy (NimBLE), and IEEE 802.15.4 interfaces.:

    * **🌐 Active Multi-Stack Validation**: Simultaneously initializes Wi-Fi station interfaces, custom hostname broadcast beacons, and NimBLE advertisement structures to ensure stable wireless coexistence.

    * **📊 Real-Time Telemetry & Diagnostics**: Outputs live diagnostic checkpoints, hardware MAC configurations, and heap consumption metrics directly to the serial console to track memory health and prevent stack degradation.

    * **🛠️ Modular Customization**: Provides clear guidelines on modifying device identification parameters, integrating localized Access Point credentials, and building/flashing firmware via PlatformIO workflows.

* **[Low-Power Deep Sleep & Wake-Up Reliability](low‐power‐deep‐sleep)**: This test suite provides operational guidelines and code for validating low-power deep sleep states, RTC slow memory retention, and multi-source wake triggers. Key Highlights
    * **⚡ Deterministic Power Transitions**: Validates clean entry and exit from deep sleep states while maintaining precise standby configurations and low current draw.

    * **💾 RTC Memory Persistence**: Utilizes persistent attributes (`RTC_DATA_ATTR`) to preserve boot counts, timestamps, and payload variables across multiple wake cycles without data loss.

    * **🔄 Multi-Source Wake Management**: Tests concurrent wake triggers—including RTC timer expiration and external RTC GPIO interrupts—to prevent system hangs and missed events.  

* **[Peripheral Bus & DMA Integrity](peripheral‐bus‐stability)**: This test validates physical layer communication resilience, autonomous bus lockup recovery, timeout handling, and long-duration high-frequency polling integrity under maximum CPU clock speeds.
Key Highlights

    * **🔄 Autonomous Bus Recovery**: Intentionally detects I2C/SPI physical layer faults, triggers hardware recovery routines (including clock pulsing to release stuck slave lines), and restores high-speed communication without manual power cycles.

    * **📈 High-Frequency Polling & Telemetry**: Executes continuous sampling loops under peak CPU performance while monitoring cumulative poll counts, error frequencies, and heap memory stability.

    * **🛠️ Modular Customization**: Provides clear guidelines on re-mapping SDA/SCL pins, adjusting device addresses, and tuning transaction timeout thresholds via PlatformIO workflows.

* **[Watchdog Timers & Exception Recovery](watchdog‐timers)**: This test validates system resilience against unexpected faults, including Task Watchdog Timer (TWDT) exception recovery during blocking delays and Brownout Detector (BOD) monitoring for low-voltage power dips:

    * **Key Highlights⚠️ Task Watchdog Verification**: Deliberately introduces task starvation to confirm that the Task Watchdog Timer triggers a clean panic dump and automated reboot without compromising critical routines.

    * **⚙️ Reset Diagnostics & Telemetry**: Captures and reports precise previous boot causes (such as cold boots, software panics, or brownout events) alongside continuous loop health monitoring.

    * **🛠️ Configurable Thresholds**: Provides clear configuration parameters for adjusting TWDT timeout intervals and managing background task exception handling via PlatformIO workflows.

* **[I2C Diagnostics & Discovery Suite](I2C_diagnostics_discovery)**: These tests provide comprehensive firmware utilities designed to validate, troubleshoot, and recover Inter-Integrated Circuit (I2C) communications on the DFRobot FireBeetle 2 ESP32-C6 microcontroller. This suite encompasses two core testing modules:

    * 🔍 **Basic I2C Discovery (`i2c_scanner.cpp`)**: Systematically pings all valid 7-bit addresses (0x01 to 0x7F) over designated hardware pins (GPIO 19/20) to rapidly identify and verify connected peripheral nodes, such as the ENS160 gas sensor and BME280 environmental module.


    * 🩺 **Advanced Diagnostics & Recovery (`i2c_advanced_diag.cpp`)**: Executes pre-initialization 9-clock bus recovery protocols to clear stuck data lines, performs multi-frequency sweeps across 10kHz to 400kHz tiers to isolate parasitic breadboard capacitance, and explicitly validates hardware register signatures (such as the BME280 chip ID `0x60`) to ensure reliable, high-speed bus stability.

## 📋 Demonstrations

### 🍃 Air Quality

#### ⚡ [HVAC Relay](hvac_relay)

#### 💨 [Dynamic Air Purifier](dynamic_air_purifier)

#### 🌬️ [Air Quality Warning](air_quality_warning)

#### 📈 [Dashboard/Metrics](dashboard_metrics)

### 👤 Occupancy Monitor

#### 💡 [Smart Lighting](SmartLighting)

#### 🛡️ [Security Alarm](SecurityAlarm)

#### ⏸️ [Occupancy Standby](OccupancyStandby)

#### 🛏️ [Resident Rest Monitor](ResidentRestMonitor)