# 🌐 FreeRTOS Unified Validation Test

---

### 🎯 Purpose of the Test

* **Multi-Task Scheduling Verification:** Orchestrates background worker tasks alongside the main execution loop to validate real-time kernel scheduling and core resource distribution.
* **Dynamic Heap Management & Leak Resilience:** Executes continuous runtime heap allocation and release cycles to monitor memory fragmentation, peak usage thresholds, and reclamation stability.
* **System Telemetry & Uptime Tracking:** Streams synchronized real-time status packets, free memory metrics, and system uptime counters over the native USB-CDC UART interface.

---

### ▶️ How to Run the Test

#### **Step 1: Verify Configuration**

Ensure your `platformio.ini` contains the dedicated environment block targeting your board configuration:

```ini
[env:freertos_unified_test_c6]
platform = espressif32
board = dfrobot_firebeetle2_esp32c6
framework = arduino
monitor_speed = 115200
upload_protocol = esptool
upload_port = /dev/ttyACM5
monitor_port = /dev/ttyACM5
monitor_rts = 0
monitor_dtr = 0
build_src_filter = +<tests/freertos_unified_test.cpp> -<main.cpp>

```

> **N.B.** Your environment may require a value other than `/dev/ttyACM5` as the port connected to the desktop/notebook.

#### **Step 2: Execute Atomic Build, Upload, & Monitor**

Run the combined target command in your project root directory to compile, flash, and open the serial stream without port locking issues:

```bash
pio run -e freertos_unified_test_c6 -t upload -t monitor

```

---

### 📊 Reviewing the Output & Troubleshooting

#### **✅ Expected Serial Output:**

```text
[Loop] Main loop running on core 0 | Uptime: 12035 ms | Free Heap: 439032 bytes
[WorkerTask] Core 0 | Allocated 1024 bytes | Free Heap: 437992 bytes
[Loop] Main loop running on core 0 | Uptime: 13035 ms | Free Heap: 439032 bytes
[Loop] Main loop running on core 0 | Uptime: 14040 ms | Free Heap: 439032 bytes
[Loop] Main loop running on core 0 | Uptime: 15040 ms | Free Heap: 439032 bytes
[WorkerTask] Core 0 | Allocated 1024 bytes | Free Heap: 437992 bytes

```

#### **⚠️ Troubleshooting Port Locks (Resource temporarily unavailable):**

If a background process holds an exclusive lock on `/dev/ttyACM5`, force-release the resource or check dangling file descriptors before relaunching:

```bash
fuser -k /dev/ttyACM5

```

> **N.B.** Your environment may require a value other than `/dev/ttyACM5` as the port connected to the desktop/notebook.

#### **❌ Memory Allocation Failure Note:**

If the serial monitor outputs `[WorkerTask] Allocation failed!`, it indicates that system heap memory has been exhausted or severely fragmented. Verify your task stack size allocations and block sizing parameters in the source code.