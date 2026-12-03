# Wi-Fi Setup Guide

The PSLab v6 supports wireless connectivity via an **ESP-01** Wi-Fi module. This allows you to connect to the PSLab hardware without any USB cables. Wi-Fi connectivity is supported across all platforms, including **Android, iOS, Desktop, and Web**.

Follow these instructions to connect your PSLab over Wi-Fi.

## Prerequisites

The PSLab v6 board and the ESP-01 module use separate firmware images.

1. **Flash the PSLab v6 board:** Download the Wi-Fi variant, `pslab-firmware_v6_esp01.zip`, from the [PSLab firmware releases](https://github.com/fossasia/pslab-firmware/releases/latest). Extract `pslab-firmware.hex` from that archive and follow the [PSLab v6 flashing guide](hardware/flashing.md#pslab-v6).
2. **Prepare the ESP-01:** If the module is not already running the PSLab Wi-Fi firmware, follow only the module-flashing steps in the [ESP-01 installation instructions](https://github.com/fossasia/pslab-esp01-firmware#install-the-released-firmware), then return here before attaching it.
3. **Attach the module:** Turn off the PSLab board before plugging the ESP-01 into its dedicated socket.

The Wi-Fi firmware disables USB communication with the app. The PSLab bootloader still works over USB, so you can reflash the regular v6 firmware from `pslab-firmware_v6.zip` to restore USB use. Both board archives contain a file called `pslab-firmware.hex`, so check the archive name before flashing.

## Connection Steps

Once your hardware is ready, follow these steps to establish a connection:

1. **Power the PSLab:** Provide power to the PSLab board. The ESP-01 module will begin broadcasting its own Wi-Fi network (SSID).
2. **Connect to the Network:** Open your device's main Wi-Fi settings (on your phone or computer) and connect to the Wi-Fi network broadcasted by the PSLab's ESP-01 chip.
3. **Open the PSLab App:** Launch the PSLab application on your preferred platform.
4. **Navigate to Connect Device:** Go to the **Connect Device** screen within the app and select the **Wi-Fi** option.
5. **Connect:** Click the **Connect** button on the Wi-Fi screen. 

The application will now communicate wirelessly with your PSLab hardware!
