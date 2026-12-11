# Otter-Shell for Niri - Complete Guide (Deprecated)

---

## Table of Contents

- [Install Otter-Shell](#install-otter-shell)
  - [Disable Hypridle Service](#disable-hypridle-service)
  - [Backup Configuration](#backup-configuration)
  - [Deactivate Default Modules](#deactivate-default-modules)
- [Add the Otter-Shell Autostart Modules](#add-the-otter-shell-autostart-modules)
- [Configure Keybinds](#configure-keybinds)
  - [Launcher](#launcher)
  - [Otter-Logout](#otter-logout)
  - [Otter-Lock](#otter-lock)
- [Otter-OSD](#otter-osd)
  - [CapsLock](#capslock)
  - [NumLock](#numlock)
  - [Audio](#audio)
  - [Brightness](#brightness)
  - [Mediakeys](#mediakeys)
- [Wallpaper and Background Blur](#wallpaper-and-background-blur)
- [Related Guides](#related-guides)

---

## Install Otter-Shell

- First, install the core shell.
- Install wtype to handle toggling and ensure the On-Screen Display (OSD) functions correctly on Niri.

```
```

### Disable Hypridle Service

To prevent conflicts with Otter-Shell's power management, you must stop, disable, and mask the Hypridle service.

```
```

### Backup Configuration

> Before making changes, back up your existing configuration file located at: ~/.config/niri/config.kdl

### Deactivate Default Modules

Edit your ~/.config/niri/config.kdl and remove or comment out the following lines to disable the default Pikabar/Noctalia-Shell shell components:

| **Remove or //** |
| :--- |
| start-at-startup noctalia-shell/pikabar |
| spawn-at-startup "swww-daemon" |
| spawn-at-startup "/usr/bin/mate-polkit" |
| spawn-at-startup "systemctl" "--user" "enable" "--now" "hypridle" |

---

## Add the Otter-Shell Autostart Modules

Add these lines to your config.kdl to ensure the Otter-Shell modules start at boot:

Autostart these for a working desktop:

| Daemon | Required | Purpose |
| :--- | :--- | :--- |
| spawn-at-startup otter-bar | Recommended | Status bar, system tray, workspace indicator |
| spawn-at-startup otter-wallpaper | Recommended | Desktop background |
| spawn-at-startup otter-notifications | Recommended | notify-send and app notifications |
| spawn-at-startup otter-osd | Recommended | Volume/brightness/lock-key overlays |
| spawn-at-startup otter-idle | Recommended | Screen lock and DPMS on idle |
| spawn-at-startup otter-polkit | Recommended | Authentication for privileged actions |
| spawn-at-startup otter-clip daemon | Recommended | Clipboard history |
| spawn-at-startup otter-theme-gen | Optional | Wallpaper-reactive color layer (use with otter-wallpaper) |
| spawn-at-startup otter-search | Optional | File and content search (launcher file / grep modes) |
| spawn-at-startup otter-weather --watch 900 --write-cache | Optional | Bar weather widget data |
| spawn-at-startup otter-jade | Optional | Desktop pet |
| spawn-at-startup otter-transcribe | Optional | Speech transcription (needs otter-shell-extras) |
| spawn-at-startup otter-assist | Optional | Local AI backend for Otter-Shell Assistant (otter-shell-extras) |

---

## Configure Keybinds

Configure your primary navigation and session shortcuts. You can adjust these keys to suit your preference.

The following keybinds can be used as an example.

### Launcher

> Adjust the Pikabar or noctalia app launcher with the new otter-launcher keybind

```kdl
```

### `Otter-Logout`

```kdl
```

### `Otter-Lock`

```kdl
```

---

## `Otter-OSD`

Add the following keybinds to manage system indicators and media controls:

### CapsLock

```kdl
```

### NumLock

```kdl
```

### Audio

```kdl
```

### Brightness

```kdl
```

### Mediakeys

```kdl
```

---

## Wallpaper and Background Blur

To ensure the wallpaper layer and overview blur render correctly, adjust the layer rule like this:

```kdl
```

To enable the blur you must adjust the settings in the `Otter-Settings` application.

---

## Related Guides

* [**Wiki Home**](../README.md) — Complete PikaOS documentation hub