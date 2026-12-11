# Otter-Shell for Hyprland - Complete Guide (Deprecated)

---

## Table of Contents

- [Install Otter-Shell](#install-otter-shell)
  - [Backup Configuration](#backup-configuration)
  - [Deactivate Default Modules](#deactivate-default-modules)
  - [Add the Otter-Shell Autostart Modules](#add-the-otter-shell-autostart-modules)
- [Configure Keybinds](#configure-keybinds)
  - [Launcher](#launcher)
  - [Logout](#logout)
  - [Screenshot](#screenshot)
- [Notifications and OSD](#notifications-and-osd)
  - [Capslock and Numlock](#capslock-and-numlock)
  - [Audio](#audio)
  - [Brightness](#brightness)
- [Related Guides](#related-guides)

---

## Install Otter-Shell

Install the core shell.

```
```

### Backup Configuration

> Before making changes, back up your existing configuration directory located at: `~/.config/hypr/`

### Deactivate Default Modules

In `~/.config/hypr/exec.conf` remove or comment out the following lines to disable the default Pikabar/Noctalia-Shell shell components:

| Remove or // |
| :--- |
| `exec-once=systemctl --user enable --now hypridle` |
| `exec-once=/usr/bin/mate-polkit` |
| `exec-once=swww-daemon` |
| `exec-once=pikabar` |

### Add the Otter-Shell Autostart Modules

Add these lines to your `exec.conf` to ensure the Otter-Shell modules start at boot:

| Daemon | Required | Purpose |
| :--- | :--- | :--- |
| `exec-once=otter-bar` | Recommended | Status bar, system tray, workspace indicator |
| `exec-once=otter-wallpaper` | Recommended | Desktop background |
| `exec-once=otter-notifications` | Recommended | `notify-send` and app notifications |
| `exec-once=otter-osd` | Recommended | Volume/brightness/lock-key overlays |
| `exec-once=otter-idle` | Recommended | Screen lock and DPMS on idle |
| `exec-once=otter-polkit` | Recommended | Authentication for privileged actions |
| `exec-once=otter-clip daemon` | Recommended | Clipboard history |
| `exec-once=otter-theme-gen` | Optional | Wallpaper-reactive color layer (use with `otter-wallpaper`) |
| `exec-once=otter-search` | Optional | File and content search (launcher file / grep modes) |
| `exec-once=otter-weather --watch 900 --write-cache` | Optional | Bar weather widget data |
| `exec-once=otter-jade` | Optional | Desktop pet |
| `exec-once=otter-transcribe` | Optional | Speech transcription (needs `otter-shell-extras`) |
| `exec-once=otter-assist` | Optional | Local AI backend for Otter-Shell Assistant (`otter-shell-extras`) |

---

## Configure Keybinds

Configure your primary navigation and session shortcuts. You can adjust these keys to suit your preference.

The following keybinds can be used as an example.

**Edit** `~/.config/hypr/keybinds.conf`

### Launcher

**Change**

```ini
```

**Into**

```ini
```

### Logout

**Add**

```ini
```

### Screenshot

**Delete** all 5 lines at the bottom of the config from:

bind=CTRL,Print,exec,grim...

This Keybind will use **PrtScn** and save screenshots to the clipboard

**Add**

```ini
```

This keybind will use **Shift+PrtScn** and save screenshots to the Pictures folder

**Add**

```ini
```

---

## Notifications and OSD

### Capslock and Numlock

**Add**

```ini
```

### Audio

**Replace the current 3 XF86Audio keybinds**

```ini
```

### Brightness

**Replace the current XF86MonBrightness keybinds**

```ini
```

> For laptops this could need additional parameters to make sure the correct backlight is controlled.

---

## Related Guides

* [**Wiki Home**](../README.md) — Complete PikaOS documentation hub