# 🌐 FreeRTOS Mutex Synchronization & Software Timer Test

---

### 🎯 Purpose of the Test

* **Mutual Exclusion Protection:** Evaluates FreeRTOS Mutex mechanisms to manage competing task access to shared resources and serial output buffers without race conditions.
* **Software Timer Callbacks:** Orchestrates periodic auto-reload background operations managed directly by the FreeRTOS timer daemon task.
* **Timing Determinism & Pacing:** Validates timeout management, task yield scheduling, and execution stability across multiple asynchronous concurrent workloads.

---

### ▶️ How to Run the Test

#### **Step 1: Verify Configuration**

Ensure your `platformio.ini` contains the dedicated environment block targeting your board configuration:

```ini
[env:freertos_sync_timer_test_c6]
platform = espressif32
board = dfrobot_firebeetle2_esp32c6
framework = arduino
monitor_speed = 115200
upload_protocol = esptool
upload_port = /dev/ttyACM5
monitor_port = /dev/ttyACM5
monitor_rts = 0
monitor_dtr = 0
build_src_filter = +<tests/freertos_sync_timer_test.cpp> -<main.cpp>

```

> **N.B.** Your environment may require a value other than `/dev/ttyACM5` as the port connected to the desktop/notebook.

#### **Step 2: Execute Atomic Build, Upload, & Monitor**

Run the combined target command in your project root directory to compile, flash, and open the serial stream without port locking issues:

```bash
pio run -e freertos_sync_timer_test_c6 -t upload -t monitor

```

---

### 📊 Reviewing the Output & Troubleshooting

#### **✅ Expected Serial Output:**

```text
[Timer Callback] Periodic software timer event fired at 14007 ms | Free Heap: 433160 bytes
[Task Alpha] Acquired mutex. Iteration #9 | Uptime: 14606 ms
[Task Beta] Acquired mutex. Iteration #9 | Uptime: 14807 ms
[Timer Callback] Periodic software timer event fired at 15007 ms | Free Heap: 433160 bytes

```

#### **⚠️ Troubleshooting Port Locks (Resource temporarily unavailable):**

If a background process holds an exclusive lock on `/dev/ttyACM5`, force-release the resource or check dangling file descriptors before relaunching:

```bash
fuser -k /dev/ttyACM5

```

> **N.B.** Your environment may require a value other than `/dev/ttyACM5` as the port connected to the desktop/notebook.

#### **❌ Synchronization Warning Note:**

If task logs overlap unexpectedly or output initialization timeout warnings, verify your mutex handle creation checks and ensure critical section delay intervals do not exceed task timeout windows.