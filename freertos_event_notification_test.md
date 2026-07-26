# 🌐 Event Groups & Direct Task Notifications Test

---

### 🎯 Purpose of the Test

* **Bitmask Event Coordination:** Evaluates FreeRTOS Event Groups to synchronize tasks across multiple simultaneous asynchronous condition flags.
* **Direct Task Notifications:** Orchestrates lightweight, low-overhead task signaling and value passing directly through internal task control block storage.
* **Kernel Signaling Pacing:** Validates deterministic task awakening and blocking behaviors under multi-event workflows without external peripheral dependencies.

---

### ▶️ How to Run the Test

#### **Step 1: Verify Configuration**

Ensure your `platformio.ini` contains the dedicated environment block targeting your board configuration:

```ini
[env:freertos_event_notification_test_c6]
platform = espressif32
board = dfrobot_firebeetle2_esp32c6
framework = arduino
monitor_speed = 115200
upload_protocol = esptool
upload_port = /dev/ttyACM5
monitor_port = /dev/ttyACM5
monitor_rts = 0
monitor_dtr = 0
build_src_filter = +<tests/freertos_event_notification_test.cpp> -<main.cpp>

```

> **N.B.** Your environment may require a value other than `/dev/ttyACM5` as the port connected to the desktop/notebook.

#### **Step 2: Execute Atomic Build, Upload, & Monitor**

Run the combined target command in your project root directory to compile, flash, and open the serial stream without port locking issues:

```bash
pio run -e freertos_event_notification_test_c6 -t upload -t monitor

```

---

### 📊 Reviewing the Output & Troubleshooting

#### **✅ Expected Serial Output:**

```text
[Signaler] Set BIT_SENSOR_READY
[Signaler] Set BIT_NETWORK_OK
[HandlerTask] Event group triggered! Bits received: 0x07 | Free Heap: 431976 bytes
[Signaler] Set BIT_CONFIG_LOAD
[HandlerTask] Direct notification received! Payload value: 1
[Signaler] Sent direct notification with value 1

```

#### **⚠️ Troubleshooting Port Locks (Resource temporarily unavailable):**

If a background process holds an exclusive lock on `/dev/ttyACM5`, force-release the resource or check dangling file descriptors before relaunching:

```bash
fuser -k /dev/ttyACM5

```

> **N.B.** Your environment may require a value other than `/dev/ttyACM5` as the port connected to the desktop/notebook.

#### **❌ Synchronization Warning Note:**

If the handler task experiences timeouts or misses expected event bits, verify your bitmask flag definitions and check that signaling delays match the expected task execution windows.