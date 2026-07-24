# 🌡️ Bosch BME280

---

## 📋 Overview
The **Bosch BME280** is an integrated environmental sensor designed specifically for mobile and IoT applications where size and low power consumption are critical constraints[cite: 2]. It combines high-linearity, high-accuracy sensors for **pressure**, **temperature**, and **humidity** on a single chip[cite: 2]. While raw internal digital filtering utilizes oversampling and IIR filters, several foundational physical equations govern its environmental calculations.

---

## 🌡️ 1. Temperature Compensation Model ($T$)
Temperature measurement serves as the baseline for compensating pressure and humidity readings. The BME280 internal compensation calculation uses a split-second-order polynomial derived from factory calibration parameters (`DIG_T1` through `DIG_T3`):

$$
T = \frac{t\_{\text{fine}}}{5120}
$$

Where 

$$
t\_{\text{fine}}
$$

 represents the intermediate fine-resolution temperature variable calculated via:

In the Bosch BME280 compensation algorithm, the value 5120 is a fixed scaling and conversion factor defined directly in the manufacturer's official datasheet specification.Here is how it functions technically:Resolution Scaling: The intermediate variable $t_{\text{fine}}$ represents a high-resolution, internal fine temperature value scaled by a factor of $512$ relative to the output unit.Unit Conversion to Celsius: The final temperature output $T$ is expected in degrees Celsius ($\text{°C}$) with a resolution of hundredths of a degree (where an integer value like 5125 represents 51.25 °C).

### The Math

Dividing $t_{\text{fine}}$ by 5120 scales down the internal high-precision integer representation into the final floating-point temperature value:

$$
t_{\text{fine}} = [(\mathrm{adc\_T} - \mathrm{DIG\_T1}) \cdot \mathrm{DIG\_T2}] + \left[\left(\frac{\mathrm{adc\_T}}{16384} - \frac{\mathrm{DIG\_T1}}{1024}\right)^2 \cdot \mathrm{DIG\_T3}\right]
$$

#### adc (Analog-to-Digital Converter Output / Raw Measurements)

* **What it represents**: $\text{adc}_T$, $\text{adc}_P$, and $\text{adc}_h$, represent the raw, uncompensated digital values directly measured by the sensor's internal analog-to-digital converters for temperature, pressure, and humidity.

* **How it is obtained**: These values are read dynamically in real-time by querying the BME280's data output registers over an I²C or SPI communication bus after a measurement cycle completes.

#### DIG (Trim / Calibration Parameters)

* **What it represents**: Parameters like `$\text{DIG}_T1$`, `$\text{DIG}_T2$`, and `$\text{DIG}_T3$` are factory-calibrated compensation coefficients specific to each individual silicon chip. Because physical semiconductor elements vary slightly during manufacturing, these constants are used mathematically to tune out manufacturing imperfections and drift.

* **How it is obtained**: These values are permanently burned into the sensor's non-volatile memory (NVM/ROM) during factory production. They are retrieved by the host microcontroller just once during the initialization or startup routine by reading the device's calibration memory registers (starting around address `0x88`).

---

## 🌊 2. Barometric Pressure Compensation Model ($P$)
Absolute barometric pressure ($P$) is computed using high-precision pressure calibration registers (`DIG_P1` through `DIG_P9`) alongside the fine temperature parameter ($t_{\text{fine}}$). The calculation models pressure variation using a comprehensive double-precision compensation formula:

$$
p = \frac{1048576 - \mathrm{adc\_P} - \left(\frac{t_{\text{fine}}}{4096}\right) \cdot 6250}{p_1} \cdot 2
$$

Where $p_1$ and subsequent terms adjust for offset, sensitivity, and pressure range nonlinearity. The resulting output is expressed in Pascals ($\text{Pa}$) or hectopascals ($\text{hPa}$).

* **How does the user know?**: The user doesn't need to hardcode or manually look up these numbers. The host microcontroller automatically queries the sensor's non-volatile memory (NVM) registers during the startup/initialization routine to read the specific values burned into that individual chip at the factory.

---

## 💧 3. Relative Humidity Compensation Model ($RH$)
Relative humidity ($RH$) is determined using raw ADC humidity values combined with calibration coefficients (`DIG_H1` through `DIG_H6`) and temperature compensation factors:

$$
RH = v_{x1\_u32rs}
$$

The internal firmware resolves humidity through a non-linear transfer function that normalizes moisture content against ambient temperature fluctuations to ensure high accuracy across diverse climates.

---

## 📚 Literature References & Standards

* **Bosch Sensortec Datasheet:** *BME280 Combined Pressure, Temperature and Humidity Sensor Datasheet*. Bosch Sensortec GmbH. Provides core specifications on oversampling, IIR filter configuration, and register compensation algorithms[cite: 2].
* **WMO Guidelines:** *World Meteorological Organization Guide to Meteorological Instruments and Methods of Observation*. Establishes reference standards for barometric pressure and ambient temperature measurement accuracy.


