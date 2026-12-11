# Noctalia Shell for Niri - Complete Guide

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Deactivate Otter-Shell and Add Noctalia](#deactivate-otter-shell-and-add-noctalia)
  - [Step 1: Remove Otter-Shell Components](#step-1-remove-otter-shell-components)
  - [Step 2: Add Noctalia to Startup](#step-2-add-noctalia-to-startup)
- [Configure Keybinds](#configure-keybinds)
  - [Remove Otter-Shell Keybinds](#remove-otter-shell-keybinds)
- [Core Noctalia Keybinds](#core-noctalia-keybinds)
  - [Launcher](#launcher)
  - [Control Center](#control-center)
  - [Settings](#settings)
  - [Window Switcher](#window-switcher)
- [Audio Keybinds](#audio-keybinds)
  - [Replace Otter-Shell Audio Bindings](#replace-otter-shell-audio-bindings)
- [Brightness Keybinds](#brightness-keybinds)
  - [Replace Otter-Shell Brightness Bindings](#replace-otter-shell-brightness-bindings)
- [Wallpaper and Overview Configuration](#wallpaper-and-overview-configuration)
- [Compositor Settings](#compositor-settings)
- [Apply Changes](#apply-changes)
- [Related Guides](#related-guides)

---

Complete installation and configuration guide for Noctalia-Shell on Niri desktop.

---

## Prerequisites

Before editing configuration files, backup your previous configuration:

```kdl
```

> 💡 **Tip:** Always create a backup before modifying desktop environment configurations.

---

## Installation

Install the `noctalia-shell` package in the terminal:

```bash
```

---

## Deactivate Otter-Shell and Add Noctalia

**Open your `~/.config/niri/config.kdl`:**

### Step 1: Remove Otter-Shell Components

Remove or comment out (`//`) the following lines:

```kdl
```

> 💡 **Important Notes:**
> 
> - If you disable `otter-polkit`, enable `Polkit-Agent` in Noctalia-Shell settings (**Settings → Security / Authentication / Polkit Agent**)
> - If you disable `otter-idle`, enable idle in Noctalia-Shell settings (**Settings → Screenoff / Idle / Lock and Suspend**)

### Step 2: Add Noctalia to Startup

Add the following line to your config:

```kdl
```

---

## Configure Keybinds

### Remove Otter-Shell Keybinds

Delete or comment out (`//`) these keybinds from your `config.kdl`:

```kdl
```

---

## Core Noctalia Keybinds

### Launcher

**Replace the old keybind:**

Old:
```kdl
```

New:
```kdl
```

### Control Center

Add this keybind to access the control center:

```kdl
```

### Settings

Add this keybind to open Noctalia settings:

```kdl
```

### Window Switcher

Niri has a built-in window switcher. Choose which one you prefer:

**Option 1 - Use Niri's native:**
```kdl
```

**Option 2 - Use Noctalia-Shell's:**
```kdl
```

---

## Audio Keybinds

### Replace Otter-Shell Audio Bindings

Old:
```kdl
```

New:
```kdl
```

---

## Brightness Keybinds

### Replace Otter-Shell Brightness Bindings

Old:
```kdl
```

New:
```kdl
```

---

## Wallpaper and Overview Configuration

To ensure the wallpaper layer renders correctly, update your `layer-rule`:

**Replace:**
```kdl
```

**With:**
```kdl
```

> 💡 **Additional Configuration:** Check out the official [Noctalia-Shell Wiki](https://docs.noctalia.dev/noctalia/compositor-settings/niri/) for additional background and overview configuration options.

---

## Compositor Settings

Add these settings at the bottom of your `config.kdl` file:

```kdl
```

This enables notification actions and window activation from Noctalia components.

---

## Apply Changes

**Restart your Niri session to see all changes take effect.**

You can restart without logging out by:
1. Press `Mod+Shift+E` to exit Niri (saves session)
2. Log back in, or
3. Reboot your system

---

## Related Guides

* [**Wiki Home**](../README.md) — Complete PikaOS documentation hub