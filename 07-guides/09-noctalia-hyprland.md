# Noctalia-Shell V5 for Hyprland

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Deactivate Otter-Shell](#deactivate-otter-shell)
- [Add Noctalia-Shell](#add-noctalia-shell)
- [Configure Keybinds](#configure-keybinds)
  - [Core Noctalia Keybinds](#core-noctalia-shell-keybinds)
    - [Step 1: Remove Otter-Shell Keybinds](#step-1-remove-otter-shell-keybinds)
    - [Step 2: Add Noctalia Variables](#step-2-add-noctalia-shell-variables)
    - [Step 3: Add Noctalia Keybinds](#step-3-add-noctalia-shell-keybinds)
  - [Audio Keybinds](#audio-keybinds)
  - [Brightness Keybinds](#brightness-keybinds)
- [Window Rules](#window-rules)
  - [Enable Blur for Noctalia Components](#enable-blur-for-noctalia-components)
  - [Noctalia Settings Window Rule](#noctalia-shell-settings-window-rule)
- [Apply Changes](#apply-changes)
- [Related Guides](#related-guides)

---

Complete installation and configuration guide for Noctalia-Shell on Hyprland desktop.

---

## Prerequisites

Before editing configuration files, backup your previous configuration:

```bash
```

Backup location: `~/.config/hypr`

---

## Installation

Install the `noctalia-shell` package in the terminal:

```bash
```

---

## Deactivate `Otter-Shell`

**Open your `~/.config/hypr/exec.lua`:**

Remove or comment out (`--`) the following lines:

```lua
```

> 💡 **Important Notes:**
> 
> - If you disable `otter-polkit`, enable `Polkit-Agent` in Noctalia-Shell settings (**Settings → Security / Authentication / Polkit Agent**)
> - If you disable `otter-idle`, enable idle in Noctalia-Shell settings (**Settings → Screenoff / Idle / Lock and Suspend**)

---

## Add Noctalia-Shell

Add the following to your `~/.config/hypr/exec.lua`:

```lua
```

---

## Configure Keybinds

### Core Noctalia-Shell Keybinds

**Open your `~/.config/hypr/keybinds.lua`:**

#### Step 1: Remove `Otter-Shell` Keybinds

Remove or comment (`--`) the following keybinds:

```lua
```

#### Step 2: Add Noctalia-Shell Variables

At the top of the config file, add:

```lua
```

#### Step 3: Add Noctalia-Shell Keybinds

Add the following keybinds:

```lua
```

### Audio Keybinds

**Replace `Otter-Shell` audio bindings:**

Old:
```lua
```

New:
```lua
```

### Brightness Keybinds

**Replace `Otter-Shell` brightness bindings:**

Old:
```lua
```

New:
```lua
```

---

## Window Rules

**Open your `~/.config/hypr/windows.lua`:**

### Enable Blur for Noctalia Components

Add blur to Noctalia-Shell's bar, panels, dock, and notifications:

```lua
```

### Noctalia-Shell Settings Window Rule

Configure the settings window appearance:

```lua
```

> 💡 **Additional Configuration:** Check out the official [Noctalia-Shell Wiki](https://docs.noctalia.dev/noctalia/compositor-settings/hyprland/) for additional window appearance and blur configuration options.

---

## Apply Changes

**Restart your Hyprland session to see all changes take effect.**

For a quick restart without logging out:
```bash
```

---

## Related Guides

* [**Wiki Home**](../README.md) — Complete PikaOS documentation hub