# Barometer

## What is a Barometer?

A Barometer is an instrument used to measure the magnitude of air pressure (atmospheric pressure) in a certain environment or surrounding.

## Uses of a Barometer

A barometer has widespread use in various physical sciences like physics and astronomy. Some of its practical applications include:
1. Measuring relative altitude and elevation changes.
2. Making short-term weather forecasts.
3. Conducting surface weather analysis.

---

## Digital Barometer in PSLab

### Materials Required
- The **PSLab App** installed on a phone with a built-in barometer, or on a desktop computer or Android device that can connect to a PSLab board over USB.
- For the external setup, a PSLab board and a **BMP180** pressure sensor.

### Procedure

1. For the external setup, connect the BMP180 to the PSLab board's [I²C pins](sensors.md#2-digital-sensor-experiment-temperature-and-humidity), then [connect the board over USB](../gettingstarted.md#usb-connection).
2. In the app, open **Instruments** → **Barometer**.
3. In the Barometer options menu, open **Barometer Configurations** and find **Active Sensor**.
4. Select **In-built Sensor** for a phone's built-in barometer. For the sensor connected to the PSLab board, select **BMP180**. The app uses the built-in setting by default.
5. Return to the Barometer screen to see the pressure graph update.

<div style="clear: both;"></div>
