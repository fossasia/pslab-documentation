# Lux Meter

## What is a Lux Meter?

A Lux Meter is a scientific instrument used to measure the intensity of light (illuminance) in an environment. The measurement unit used is "lux", which represents one lumen per square meter.

---

## Experiment: Measuring Light Intensity

![Lux Meter Instrument](../images/lux_image_1.jpg){ align="right" width="250" }

### Learning Objectives
To measure and compare the illuminance of different light sources.

### Materials Required
- A device with the **PSLab App** installed
- Either an Android device with a built-in ambient light sensor, or an Android or desktop device connected by USB to a PSLab board with a BH1750 or TSL2561 light sensor

This tutorial covers the built-in Android sensor and the USB setup. The iOS app uses a [Wi-Fi connection](../gettingstarted.md#wi-fi-connection-pslab-v6), and the [flashing guide](../hardware/flashing.md#pslab-v6) lists sensor limitations for that firmware.

### Procedure

1. If using an external sensor, connect it to the PSLab board using the [I²C pins](sensors.md#2-digital-sensor-experiment-temperature-and-humidity), then connect the board to the app.
2. In the **Instruments** section, open **Lux Meter**.
3. Open the options menu and choose **Lux Meter Configurations**. Under **Active Sensor**, select **In-built Sensor** for the Android sensor, or select **BH1750** or **TSL2561** to match the sensor attached to the PSLab board.
4. Return to the meter to view the graph and the current reading in lux.
5. Bring the selected sensor near different light sources and compare the readings.

!!! tip "Locating your Sensor"
    On Android devices with an ambient light sensor, it is usually near the front-facing camera or earpiece. Keep it uncovered while measuring.

<div style="clear: both;"></div>

---

### Observations

![Lux Meter Readings](../images/luxmeter.jpg){ align="right" width="250" }

- As you move the selected light sensor closer to a light source, the lux reading should increase.
- Different types of light bulbs (even of the same perceived brightness) may produce distinctly different lux values.
- You can easily observe these dynamic changes in real-time on both the scrolling graph and the analog-style meter.

### Conclusion

Use readings from the same sensor to compare the illuminance of your light sources.

<div style="clear: both;"></div>
