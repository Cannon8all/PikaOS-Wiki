# Change the Dualsense Controller to not act as a mouse on desktop

---

## Table of Contents

- [Problem](#problem)
- [Cause](#cause)
- [Solution](#solution)

---

**The Sony DualSense controller's touchpad acts as a mouse on the desktop by default.** This guide shows how to override that behavior with a udev rule.

---

## Problem

The Sony Dualsense Controller acts as a mouse on desktop mode as the default behavior.

---

## Cause

This is the default behavior for the udev rules for the device.

---

## Solution

Manually create a udev rule to override this behavior to prevent your controller as acting as a mouse on your desktop.

From your preferred terminal emulator create a new udev rule be enterting `sudo nano /etc/udev/rules.d/72-ds4tm.rules`

Enter the following:

```
# Disable DS4 touchpad acting as mouse
#USB mode
ATTRS{name}=="Sony Interactive Entertainment DualSense Wireless Controller Touchpad", ENV{LIBINPUT_IGNORE_DEVICE}="1"
#Bluetooth mode
ATTRS{name}=="DualSense Wireless Controller Touchpad", ENV{LIBINPUT_IGNORE_DEVICE}="1"
```

Save the file with `Ctrl+o` and exit with `Ctrl+x`

Reboot your system to reload the udev rules.