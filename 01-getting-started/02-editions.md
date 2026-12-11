# PikaOS Desktop Editions Guide

---

## Table of Contents

- [Available Desktop Environments](#available-desktop-environments)
- [GNOME - Focused & Calm](#gnome---focused--calm)
- [KDE Plasma - Familiar & Flexible](#kde-plasma---familiar--flexible)
- [Hyprland - Polished Tiling](#hyprland---polished-tiling)
- [Niri - Scrollable Tiling](#niri---scrollable-tiling)
- [COSMIC - Modern Rust Desktop](#cosmic---modern-rust-desktop)
- [Which Edition Should You Choose?](#which-edition-should-you-choose)
- [Converting Between Editions](#converting-between-editions)
- [Related Guides](#related-guides)

---

**PikaOS offers multiple editions to suit different preferences and hardware configurations.** Every edition gets the same PikaOS base; you choose your desktop environment based on workflow preferences and GPU requirements.

---

## Available Desktop Environments

The desktop environment determines your graphical interface and workflow style. Choose a familiar traditional desktop or jump straight into a modern tiling window manager.

---

## GNOME - Focused & Calm

**Best for:** Users who prefer simplicity and minimal configuration. Ideal for first-time Linux users.

- **Philosophy:** Stays out of your way, focused on content
- **Workflow:** Mouse-first, intuitive gestures
- **Customization:** Minimal by default, extensible via extensions
- **Experience:** Calm, distraction-free interface

**Downloads:**

| Version              | Description                               | Link                                                                   |
|:-------------------- |:----------------------------------------- |:---------------------------------------------------------------------- |
| **Standard Edition** | Open-source drivers for AMD/Intel         | [Download GNOME ISO](https://pika-os.com/#editions)               |
| **NVIDIA Edition**   | Pre-configured proprietary NVIDIA drivers | [Download GNOME NVIDIA ISO](https://pika-os.com/#editions) |

> 💡 **Tip:** GNOME is perfect if you want the computer to stay out of your way and focus on your work.

---

## KDE Plasma - Familiar & Flexible

**Best for:** Windows users transitioning to Linux who want customization without complexity.

- **Philosophy:** Deeply adjustable, becomes exactly your desktop
- **Workflow:** Traditional desktop metaphor with modern features
- **Customization:** Extensive configuration options out of the box
- **Experience:** Familiar interface with powerful capabilities

**Downloads:**

| Version              | Description                               | Link                                                               |
|:-------------------- |:----------------------------------------- |:------------------------------------------------------------------ |
| **Standard Edition** | Open-source drivers for AMD/Intel         | [Download KDE ISO](https://pika-os.com/#editions)               |
| **NVIDIA Edition**   | Pre-configured proprietary NVIDIA drivers | [Download KDE NVIDIA ISO](https://pika-os.com/#editions) |

> 💡 **Tip:** KDE Plasma is ideal if you want a familiar Windows-like experience with endless customization options.

---

## Hyprland - Polished Tiling

**Best for:** Keyboard-first users who want modern aesthetics without manual configuration.

- **Philosophy:** Dynamic tiling with motion and flexibility
- **Workflow:** Keyboard-driven, window auto-arrangement
- **Customization:** Pre-configured but fully customizable via Lua scripts
- **Experience:** Modern, animated tiling window manager

**Downloads:**

| Version              | Description                               | Link                                                                         |
|:-------------------- |:----------------------------------------- |:---------------------------------------------------------------------------- |
| **Standard Edition** | Open-source drivers for AMD/Intel         | [Download Hyprland ISO](https://pika-os.com/#editions)               |
| **NVIDIA Edition**   | Pre-configured proprietary NVIDIA drivers | [Download Hyprland NVIDIA ISO](https://pika-os.com/#editions) |

> 💡 **Tip:** Hyprland is perfect if you want a modern tiling workflow with beautiful animations already dialed in.

---

## Niri - Scrollable Tiling

**Best for:** Users who prefer unconventional workflows and smooth animations.

- **Philosophy:** Vertical scrollable tiling with unique interaction model
- **Workflow:** Keyboard-driven, vertical workspace organization
- **Customization:** Configurable via KDL (`Kdl DSL`) configuration language
- **Experience:** Learn by using it, unconventional but powerful

**Downloads:**

| Version              | Description                               | Link                                                                 |
|:-------------------- |:----------------------------------------- |:-------------------------------------------------------------------- |
| **Standard Edition** | Open-source drivers for AMD/Intel         | [Download Niri ISO](https://pika-os.com/#editions)               |
| **NVIDIA Edition**   | Pre-configured proprietary NVIDIA drivers | [Download Niri NVIDIA ISO](https://pika-os.com/#editions) |

> 💡 **Tip:** Niri is ideal if you want to experiment with a unique tiling approach and learn by using it.

---

## COSMIC - Modern Rust Desktop

**Best for:** Users who want innovation and a unique desktop experience built from the ground up.

- **Philosophy:** Built in Rust, designed for productivity and modern workflows
- **Workflow:** Tiling support, intelligent workspaces, workspace overview
- **Customization:** Growing ecosystem with focus on usability
- **Experience:** Innovative desktop environment with forward-thinking design

**Downloads:**

| Version              | Description                               | Link                                                                     |
|:-------------------- |:----------------------------------------- |:------------------------------------------------------------------------ |
| **Standard Edition** | Open-source drivers for AMD/Intel         | [Download COSMIC ISO](https://pika-os.com/#editions)               |
| **NVIDIA Edition**   | Pre-configured proprietary NVIDIA drivers | [Download COSMIC NVIDIA ISO](https://pika-os.com/#editions) |

> ⚠️ **Note:** COSMIC is in early development by System76. The PikaOS COSMIC edition may be experimental and subject to change.

---

## Which Edition Should You Choose?

If you're not sure, the short version:

| If you... | Pick |
|-----------|------|
| Are new to Linux and want something that just works | GNOME (Standard) |
| Are coming from Windows and like to tinker | KDE Plasma (Standard) |
| Like the keyboard and want tiling without the setup work | Hyprland (Standard) |
| Want something different and don't mind learning it | Niri (Standard) |
| Want to try the new Rust desktop | COSMIC (Standard) |

**Picking the right ISO variant:**

> 💡 **Use the NVIDIA ISO** for RTX cards and GTX 1650 or newer GPUs. The pre-installed proprietary drivers ensure optimal performance out of the box.

For older NVIDIA GPUs or AMD/Intel systems, the Standard ISO includes open-source drivers that work perfectly well.

---

## Converting Between Editions

Side-by-side installs are not officially supported. If you try an edition and it isn't for you, the supported way to change is a clean reinstall with the ISO for the edition you want.

> ⚠️ **Warning:** Swapping desktop packages by hand is technically possible, but it's unsupported and tends to leave conflicting configuration behind. Back up your data and reinstall instead.

---

## Related Guides

* [**BIOS Checklist**](./03-bios-checklist.md) — Prepare your system before installation
* [**Installation Overview**](../02-installation/01-overview.md) — Complete installation methods and options
* [**NVIDIA Drivers Guide**](../04-hardware-and-drivers/01-nvidia-drivers.md) — GPU driver troubleshooting steps
