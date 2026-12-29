# Gyroscope 

## Introduction

The PSLab includes a Gyroscope instrument which provides an easy way to measure rotational motion at a scientific level, right in your pocket. The accompanying PSLab app gives the user real-time angular velocity data from the gyroscope on the device.

---

## Layout

The layout consists of three different dynamic graph plots for rotational motion along the X, Y, and Z axes. 

There is also an option to deeply configure the Gyroscope using the settings menu in the top right corner.

![Gyroscope Active](../images/gyroscope.jpg){ width="400" }

<div style="clear: both;"></div>

---

## Configuration



You can change the update period, the high and low limits, the active sensor and the sensor gain, turn on graph auto-scaling, and optionally include location data for your experiments.

- **Update Period:** How often the gyroscope reading is updated (in milliseconds).
- **High Limit:** The largest positive angular velocity that is recorded, in rad/s. Faster rotations are recorded as this value.
- **Low Limit:** The size of the largest negative angular velocity that is recorded, in rad/s.
- **Active Sensor:** **In-built Sensor** for your device's gyroscope, or **MPU6050** or **MPU925X** for a sensor connected to the PSLab board.
- **Sensor Gain:** A factor that every reading is multiplied by.
- **Auto-Scale Graph:** Scales the graph axes to fit the data.
- **Include Location Data:** Whether you want to include your GPS location coordinates alongside the logged gyroscope data.

<div style="clear: both;"></div>

---

## How to Use it

The Gyroscope continuously records rotational motion data from your device. You can rotate and turn it in whichever way you would like to observe the angular velocity changes across all three axes. 

!!! tip "Data Logging"
    You can easily choose to record the data session, which will save all the rotational measurements into a CSV file for advanced analysis on your computer later!
