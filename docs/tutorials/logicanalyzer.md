# Logic Analyzer

## Overview
A logic analyzer is an electronic instrument that captures and displays multiple signals from a digital system or digital circuit. While an oscilloscope measures continuous analog voltage, a logic analyzer reads discrete digital logic levels (0s and 1s) over time.

![Logic Analyzer](../images/logic_analyzer.jpg){ width="800" }

---

## Working Principle
The Logic Analyzer records transitions between HIGH and LOW on the digital inputs. The app plots those transitions over time so you can compare when edges occur on different channels.

---

## How to use it in the PSLab App

The Logic Analyzer is built directly into the PSLab hardware and is fully accessible via the PSLab app across all supported platforms.

1. **Connect the Pins:** Connect the digital signals you wish to analyze to the Logic Analyzer pins (`LA1`, `LA2`, `LA3`, `LA4`) on the PSLab board. Ensure you also connect the ground of your circuit to a `GND` pin on the PSLab.
2. **Open the Instrument:** Launch the PSLab app and select the **Logic Analyzer** instrument from the home screen.
3. **Configure Channels:** Choose the channel count, then select the inputs and an edge mode for each channel. Choose **Every Edge** to see both rising and falling transitions.
4. **Analyze:** Press **Analyze** to capture and plot the signals. Pan or zoom to inspect the timing diagram.
5. **Measure Timing:** Select an edge on the waveform to read its timestamp. Compare timestamps to measure an interval between edges.

!!! tip "Serial Bus Timing"
    Use the timing diagram to compare clock and data transitions. The app displays digital waveforms and timestamps. Use a separate protocol decoder to read I2C, SPI, or UART messages.

---

## Applications
- Debugging digital circuits and communication protocols.
- Verifying strict timing relationships between multiple digital signals.
- Analyzing state machine transitions in microcontrollers or FPGAs.

## Specifications
- **Channels:** The PSLab board supports up to four channels for simultaneous measurement.
- **Input Limits:** Check the limits for your hardware before connecting an input.

---

## References
- [PSLab Open Source Hardware](https://pslab.io/)
