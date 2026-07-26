# 🌐 FreeRTOS Inter-Task Queue Synchronization Test

---

### 🎯 Purpose of the Test

* **Inter-Task Communication & Message Passing:** Orchestrates safe, decoupled data transfer between concurrent FreeRTOS tasks using thread-safe queues.
* **Blocking & Timeout Management:** Validates non-blocking queue receives and bounded blocking transmissions under deterministic timing schedules.
* **Payload Integrity & Synchronization:** Verifies that structured telemetry packets maintain complete data fidelity across task boundaries without corruption or race conditions.

---

### ▶️ How to Run the Test

#### **Step 1: Verify Configuration**

Ensure your `platformio.ini` contains the dedicated environment block targeting your board configuration:

```ini
[env:freertos_queue_test_c6]
platform = espressif32
board = dfrobot_firebeetle2_esp32c6
framework = arduino
monitor_speed = 115200
upload_protocol = esptool
upload_port = /dev/ttyACM5
monitor_port = /dev/ttyACM5
monitor_rts = 0
monitor_dtr = 0
build_src_filter = +<tests/freertos_queue_sync_test.cpp> -<main.cpp>

```

> **N.B.** Your environment may require a value other than `/dev/ttyACM5` as the port connected to the desktop/notebook.

#### **Step 2: Execute Atomic Build, Upload, & Monitor**

Run the combined target command in your project root directory to compile, flash, and open the serial stream without port locking issues:

```bash
pio run -e freertos_queue_test_c6 -t upload -t monitor

```

---

### 📊 Reviewing the Output & Troubleshooting

#### **✅ Expected Serial Output:**

```text
[Producer] Sent message #1 at 1005 ms
[Consumer] Received -> Counter: 1 | Timestamp: 1005 ms | Free Heap: 438992 bytes
[Producer] Sent message #2 at 3005 ms
[Consumer] Received -> Counter: 2 | Timestamp: 3005 ms | Free Heap: 438992 bytes

```

#### **⚠️ Troubleshooting Port Locks (Resource temporarily unavailable):**

If a background process holds an exclusive lock on `/dev/ttyACM5`, force-release the resource or check dangling file descriptors before relaunching:

```bash
fuser -k /dev/ttyACM5

```

> **N.B.** Your environment may require a value other than `/dev/ttyACM5` as the port connected to the desktop/notebook.

#### **❌ Queue Communication Warning Note:**

If the serial monitor outputs `[Producer] Queue send failed!`, it indicates that the inter-task queue is full due to consumer task starvation or mismatched pacing delays. Verify your task frequency intervals and queue capacity limits.