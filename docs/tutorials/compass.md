# Compass

## What is a Compass?

A compass is an instrument used for navigation and orientation that shows direction relative to the geographic cardinal directions. Usually, a diagram called a compass rose shows the directions North, South, East, and West on the compass face.

---

## Choose the Sensor Source

Open the Compass settings and find **Sensor Source**. Select **In-built
Sensor** to use the phone's magnetometer. This is the default and requires a
phone with a magnetometer. No PSLab board is needed in this mode.

To use an external magnetometer, connect an HMC5883L to the PSLab I²C bus,
connect the PSLab board to the app, and select **HMC5883L**. If the board or
sensor is unavailable, switch back to **In-built Sensor** on a compatible phone.

When using the HMC5883L with a phone, keep both the phone and the sensor level
while taking readings. The app uses the phone's accelerometer to compensate
for tilt, so tilting the phone separately can change the reported heading.

## Experiment 1: Basic Navigation

### Goal
To determine the geographic direction of a place using the PSLab app.

### Materials Required
- A phone with a built-in magnetometer or a computer connected to a PSLab board with an HMC5883L
- The **PSLab App** installed

### Procedure

1. Open the **PSLab app**.
2. Select the **Compass** instrument.
3. In **Sensor Source**, select the sensor you are using:
    - **Phone:** Select **In-built Sensor**. Move the phone in a figure-eight motion if its compass readings need calibration.
    - **Computer:** Connect the HMC5883L as described in [Choose the Sensor Source](#choose-the-sensor-source), then select **HMC5883L**.
4. Rotate the phone or the external sensor to face a cardinal direction. Keep the external sensor level as you turn it.

### Observations

- On rotating the phone or external sensor from one direction to another, the compass dial will rotate to denote the precise direction (N, S, E, W, or Subcardinal directions).
- Alternatively, you may also select axes parallel to the ground like the **X-axis, Y-axis, or Z-axis** for advanced readings.
- You can record the interaction using the built-in record option present in the top right corner of the instrument.

<div style="clear: both;"></div>

---

## Experiment 2: Magnetic Field Detection

We can conduct an experiment to understand how mobile compasses detect magnetic fields and whether they use physical magnets.

### Procedure

1. Set up a simple circuit with a coiled wire connected to a battery. Turn the switch on so that a current starts flowing through the circuit, inducing a magnetic field.
2. Place a traditional magnetic compass near the coiled wire; you will notice a clear deflection.
3. Now, place the PSLab Compass near the coiled wire. Depending on the device's specific magnetometer hardware, you may or may not see a deflection. 

### Conclusion

Modern devices use digital magnetometer sensors (like Hall effect sensors) to measure the Earth's magnetic field and provide orientation. This digital integration prevents physical magnets from interfering with other delicate electrical components inside the device.

---

## Experiment 3: Map Navigation with PSLab

### Objective

To learn how to use the PSLab compass alongside a physical map for navigating in an environment. 

!!! info "Magnetic Declination"
    This basic experiment doesn't consider elements like magnetic declination, which are critical for long-range navigation. Even with a 1-degree variance, you can drift significantly off course over long distances!

### Materials Required
- A phone with a built-in magnetometer and the PSLab app installed
- A physical map (or a printed reference map)
- A known initial location and destination

### Procedure

1. **Initial setup:** Open **Compass**, then set **Sensor Source** to **In-built Sensor**. Mark your initial position and destination on the map and draw a straight line between them. Place your phone vertically on the map.
2. **Orientation:** Orient your entire setup to face North with the help of the PSLab compass. The **N** on the compass should face the top of your screen, and the angle should read near **0 degrees**.
3. **Knowing the proceeding angle:** After ensuring you are correctly oriented North, tilt your phone to align with the line you drew.
4. Note down the angle formed (e.g., 270 degrees). This is your bearing.

### Tips for Success

- **Detailed Maps:** Always use detailed, high-quality topographic maps when navigating outdoors.
- **Landmarks:** Look for distinct landmarks (hills, ridges, unique buildings) along your route on the map well before you travel, and use them as visual checkpoints.
