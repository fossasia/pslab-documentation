# PSLab Python Library

The **PSLab Python Library** provides direct, programmatic access to PSLab hardware from your desktop computer. This allows you to write custom scripts to automate scientific experiments, log data over time, and precisely control all built-in instruments and sensors using Python.

---

## 📦 Installation

The easiest way to install the PSLab Python library is via `pip`. Open your terminal or command prompt and run:

```bash
pip install pslab
```

---

## 💻 Source Code & API Reference

The library is fully open-source and actively maintained by the community. You can view the source code, report issues, and read the comprehensive API documentation on our GitHub repository:

- 🐙 **[pslab-python on GitHub](https://github.com/fossasia/pslab-python)**

---

## 🔌 Desktop USB Serial Setup { #desktop-driver-requirements }

Use a data-capable USB cable and check that your operating system detects the
board. PSLab v5 uses USB ID `04d8:00df` and PSLab v6 uses `10c4:ea60`.

- **Windows and macOS:** If the serial port for a PSLab v6 does not appear,
  check whether your system needs the
  [Silicon Labs CP210x driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers).
  The CP210x driver applies to v6 hardware.
- **Linux:** If the board appears but the Python library reports a permission
  error, check your account's access to the serial device. The library checks
  for membership in `dialout` (common on Debian-based systems) or `uucp`
  (common on Arch Linux), or for the `99-pslab.rules` udev file. After a group
  change, sign out and back in before trying again.
