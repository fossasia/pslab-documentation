# OLED Display

## What is an OLED Display?

An OLED (Organic Light-Emitting Diode) display is a digital screen technology used to output visual information. In the context of PSLab, small I2C-based OLED screens can be connected to visualize sensor data, text, or shapes without needing a full smartphone or computer screen.

---

## Interfacing with an OLED Display

### Learning Objectives
To successfully connect an external I2C OLED display to the PSLab and render basic text or shapes on it.

### Materials Required
- Your Phone or Computer
- The **PSLab App** installed
- A 3.3 V-compatible I2C OLED display at address `0x3C`. The app supports **SH1106 128x64**, **SSD1306 128x64**, and **SSD1306 128x32**.
- Connecting jumper wires

### Procedure

1. **Connect the Pins:** Match the OLED module's VCC, GND, SDA, and SCL pins to 3.3 V, GND, SDA, and SCL on the PSLab board's I2C header.
2. Connect the PSLab board to the app and open **OLED Display**.
3. Choose the controller and resolution that match your module from the display menu below the canvas. The app defaults to **SH1106 128x64**, so select the appropriate **SSD1306** option if you use that controller.
4. Enter a short message in the **Type and press send...** field. With **Live Render** on, the connected display updates as you type. Use the **Send** icon in the field to keep the text on the canvas. With **Live Render** off, use **Send** to update the display.

If the display stays blank, check the four connections, the module's I2C address, and the controller and resolution selected in the app.


<div style="clear: both;"></div>
