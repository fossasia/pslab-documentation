# PSLab Application

The PSLab application provides an intuitive, easy-to-use interface for interacting with Pocket Science Lab hardware. It allows users to perform experiments, collect data in real-time, and access all PSLab instruments across multiple platforms seamlessly.

---

## Supported Platforms

The PSLab app is built to run anywhere you need it. 

| Platform | Availability & Download Links |
| :--- | :--- |
| **Android** | Available on the [Google Play Store](https://play.google.com/store/apps/details?id=io.pslab) and [F-Droid](https://f-droid.org/de/packages/io.pslab/) |
| **iOS** | Available on the [App Store](https://apps.apple.com/app/pslab/id6740454978) |
| **Windows** | Development builds available through [GitHub](https://htmlpreview.github.io/?https://raw.githubusercontent.com/fossasia/pslab-app/refs/heads/app/index.html) |
| **macOS** | Development builds available through [GitHub](https://htmlpreview.github.io/?https://raw.githubusercontent.com/fossasia/pslab-app/refs/heads/app/index.html) |
| **Linux** | Flatpak available on [Flathub](https://flathub.org/apps/io.pslab.PSLab)<br>Development builds available through [GitHub](https://htmlpreview.github.io/?https://raw.githubusercontent.com/fossasia/pslab-app/refs/heads/app/index.html) |
| **Web** | Access the [Web Application](https://htmlpreview.github.io/?https://raw.githubusercontent.com/fossasia/pslab-app/refs/heads/app/index.html) |

---

## Desktop USB Serial Setup { #desktop-driver-requirements }

- **Windows and macOS:** If the PSLab v6 serial port does not appear, check whether your operating system needs a [Silicon Labs CP210x USB-to-UART driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers).
- **Linux:** The CP210x driver is part of the Linux kernel. If the app cannot access the USB serial device, check the [PSLab app’s Linux setup instructions](https://github.com/fossasia/pslab-app#linux) for the udev rules and serial-device permissions.

---

## Source Code

The PSLab application is fully open-source. The unified Flutter and Rust codebase is available on [GitHub](https://github.com/fossasia/pslab-app). 

Contributions, bug reports, and feature requests are always welcome!