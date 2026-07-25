## 🎯 Purpose of the Test

* **System Clock & Pacing Validation:** Orchestrates synchronous GPIO state transitions and precise non-blocking execution loops to verify real-time scheduling stability.


* **Bus & Telemetry Integrity:** Streams synchronized status telemetry over the native USB-CDC UART interface to validate bidirectional serial bridge responsiveness.


* **Framework & Hardware Check:** Confirms that the toolchain, bootloader handshaking, and microcontroller compilation pipelines execute cleanly on target hardware.

---

## ▶️ How to Run the Test

* **Step 1: Verify Configuration**

Ensure your `platformio.ini` contains the dedicated environment block targeting your board configuration:


```ini
[env:blink_test_c6]
platform = espressif32
board = dfrobot_firebeetle2_esp32c6
framework = arduino
monitor_speed = 115200
upload_protocol = esptool
upload_port = /dev/ttyACM5
monitor_port = /dev/ttyACM5
monitor_rts = 0
monitor_dtr = 0
build_src_filter = +<tests/blink_test.cpp> -<main.cpp>
```

**N.B.** your environment may require a value other than `/dev/ttyACM5` as the port connected to the desktop/notebook.

```

* **Step 2: Execute Atomic Build, Upload, & Monitor**

Run the combined target command in your project root directory to compile, flash, and open the serial stream without port locking issues:

```bash
pio run -e blink_test_c6 -t upload -t monitor
```

---

## 📊 Reviewing the Output & Troubleshooting

* **✅ Expected Serial Output:**

```text
[INIT] Starting ESP32-C6 Blink Test...
[STATE] LED HIGH (ON)
[STATE] LED LOW (OFF)
[STATE] LED HIGH (ON)
...
```

* **⚠️ Troubleshooting Port Locks (`Resource temporarily unavailable`):**

If a background process holds an exclusive lock on `/dev/ttyACM5`, force-release the resource or check dangling file descriptors before relaunching:

```bash
fuser -k /dev/ttyACM5
```

**N.B.** your environment may require a value other than `/dev/ttyACM5` as the port connected to the desktop/notebook.

```

* **❌ Visual Feedback Note:**

Pin 15 (`LED_BUILTIN`) drives the display backlight circuit on specific board revisions rather than a standalone status LED. Rely on the serial output confirmation above to verify successful code execution.
