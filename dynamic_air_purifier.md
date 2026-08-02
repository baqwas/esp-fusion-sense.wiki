## 📄 Module 03: Dynamic Air Purifier (/src/air_quality/03_dynamic_air_purifier/)

This module implements closed-loop feedback systems, graduating from discrete relay switching into proportional and integral output control to dynamically scale air purification based on real-time pollution metrics.

### 📄 Exercise 3.1: [PWM Fan Speed Control](fan_pwm) (fan_pwm.cpp)
* **Concepts**: LEDC hardware PWM channels, frequency configuration, duty cycle mapping.
* **Description**: Demonstrates how to drive and control a brushless DC fan speed across a sliding scale using pulse-width modulation, replacing binary on/off switching with granular speed tiers.

### 📄 Exercise 3.2: [Proportional-Integral (PI) Control Loop](pid_purifier) (pid_purifier.cpp)
* **Concepts**: Closed-loop feedback, error terms, integral windup protection.
* **Description**: Combines environmental sensor feedback with a PI control algorithm to automatically scale fan speeds relative to real-time TVOC and eCO2 concentrations, ensuring smooth air scrubbing.