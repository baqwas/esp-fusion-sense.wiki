# 🏠 Welcome to esp-fusion-sense

This wiki documents the stepwise refinement process for building a spatial and environmental awareness node using the **DFRobot FireBeetle 2 ESP32-C6**.

### 🎯 Learning Objectives
Instead of throwing all the code at the processor at once, we will build this systematically:
1. **Isolate:** Understand each sensor's raw data independently.
2. **Calibrate:** Use high-accuracy sensors (BME280) to correct dynamic sensors (ENS160).
3. **Fuse:** Write logic that combines data points to deduce physical context.

Use the sidebar on the right to navigate to the specific phase you are currently working on.

### 🎯 [Setup](https://github.com/baqwas/esp-fusion-sense/wiki/%E2%9A%99%EF%B8%8F-Hardware-Setup)

Step through these pages to prepare your platform for the tutorials. There are some supplementary pages that dive deeper into the characteristics of the key sensors. These pages are not part of the tutorials.

### 🎯 Tests

Starting with the classic sanity check, these tests ramp up the learning by checking the microcontroller features and then branching into the individual sensors before the final set of integrated tests.
