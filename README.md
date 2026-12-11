# PikaOS Documentation

**PikaOS is a rolling-release Linux distribution built on Debian Sid, optimized for gaming, content creation, and daily use.** It ships an x86-64-v3/O3/LTO-optimized package repository, a custom performance kernel with CachyOS patches and switchable SCX schedulers, and a self-maintained graphics stack (latest Mesa, NVIDIA, ROCm, CUDA, OneAPI) so Windows games run out of the box.

New to PikaOS? Start with the [Introduction](01-getting-started/01-intro.md), then follow the [Installation](#installation) section in order. Every page below is listed exactly once, grouped by topic.

---

## Get PikaOS

Download the edition and GPU variant that matches your hardware. Each edition comes in a **Standard** (open-source AMD/Intel drivers) and **NVIDIA** (proprietary drivers pre-configured) ISO. See the [Editions Guide](01-getting-started/02-editions.md) to choose.

| Edition | Standard ISO | NVIDIA ISO |
|---------|--------------|------------|
| **GNOME** | [Download](https://pika-os.com/#editions) | [Download](https://pika-os.com/#editions) |
| **KDE Plasma** | [Download](https://pika-os.com/#editions) | [Download](https://pika-os.com/#editions) |
| **Hyprland** | [Download](https://pika-os.com/#editions) | [Download](https://pika-os.com/#editions) |
| **Niri** | [Download](https://pika-os.com/#editions) | [Download](https://pika-os.com/#editions) |
| **COSMIC** | [Download](https://pika-os.com/#editions) | [Download](https://pika-os.com/#editions) |

Older NVIDIA GPU (GTX 10 / 900 / 750 Ti)? See the [NVIDIA 580 Legacy Driver Setup](04-hardware-and-drivers/03-nvidia-580-legacy-setup.md) for the special driver package.

---

## Documentation

### Getting Started

| Document | Description |
|----------|-------------|
| [Introduction](01-getting-started/01-intro.md) | What PikaOS is, core specifications, and quick-start checklist |
| [Editions Guide](01-getting-started/02-editions.md) | Choose GNOME, KDE, Hyprland, Niri, or COSMIC |
| [BIOS Checklist](01-getting-started/03-bios-checklist.md) | Prepare firmware before install: Secure Boot, CSM, SATA mode |

### Installation

Read in order: overview → prepare USB → install → post-install.

| Document | Description |
|----------|-------------|
| [Installation Overview](02-installation/01-overview.md) | What you need before installing, phase-by-phase summary |
| [Preparing USB and Booting](02-installation/02-prepare-usb-and-boot.md) | Verify checksum, write ISO to USB, boot the installer |
| [Guided Installation](02-installation/03-guided-install.md) | Step-by-step automated partitioning and install |
| [Post-Install Setup](02-installation/04-post-install.md) | First steps after installation: updates, repositories, wizard |
| [Dual Boot Windows](02-installation/05-dual-boot-windows.md) | Install PikaOS alongside Windows |

### System Basics

| Document | Description |
|----------|-------------|
| [Pikman CLI](03-system-basics/01-pikman-cli.md) | Command-line package management (APT + Flatpak) |
| [Pikman GUI](03-system-basics/02-pikman-gui.md) | Graphical software and update manager |
| [Repositories](03-system-basics/03-repositories.md) | Configure package sources: Nest, Raven/Pigeon, Parrot, Cockatiel |
| [PikaOS Welcome App](03-system-basics/04-pika-welcome.md) | First-boot configuration assistant |
| [Kernel Manager](03-system-basics/05-kernel-manager.md) | Switch kernel versions and SCX schedulers |
| [PikaPaste](03-system-basics/06-pika-paste.md) | Securely share logs and command output |
| [Device Manager](03-system-basics/07-pikaos-device-manager.md) | Hardware detection and one-click driver management |

### Hardware & Drivers

| Document | Description |
|----------|-------------|
| [NVIDIA Drivers](04-hardware-and-drivers/01-nvidia-drivers.md) | Install and configure NVIDIA graphics |
| [Intel/AMD Drivers](04-hardware-and-drivers/02-intel-amd-drivers.md) | Open-source driver setup and profiles |
| [NVIDIA 580 Legacy Setup](04-hardware-and-drivers/03-nvidia-580-legacy-setup.md) | Legacy GPU support (GTX 580 and similar) |

### Gaming

| Document | Description |
|----------|-------------|
| [Gaming on PikaOS](05-gaming/01-gaming-on-pikaos.md) | Complete gaming overview: Proton versions, launch commands, Gamescope |
| [falcond](05-gaming/02-falcond.md) | Automatic game optimization daemon with per-game profiles |
| [Falcon Gamemode](05-gaming/03-falcon-gamemode.md) | Manual performance optimization utility |
| [NVIDIA DLSS Switcher](05-gaming/04-nvidia-dlss-switcher.md) | Update and toggle DLSS versions per game |
| [AMD FSR4 Switcher](05-gaming/05-amd-fsr4-switcher.md) | Enable FSR4 upscaling on AMD GPUs |

### Customization

| Document | Description |
|----------|-------------|
| [GNOME Layouts](06-customization/01-gnome-layouts.md) | Switch between Windows, macOS, Unity, and GNOME layouts |

### Guides

| Document | Description |
|----------|-------------|
| [3rd-Party Debian Repositories](07-guides/01-3rd-party-debian-repos.md) | Safely add external repositories with valid codenames |
| [Automount Disks](07-guides/02-automount-disks.md) | Configure persistent automatic disk mounting |
| [CUPS Printers](07-guides/03-cups-printers.md) | Printer and scanner support |
| [Secure Boot](07-guides/04-secure-boot.md) | Enable Secure Boot with MOK enrollment |
| [Snapper + Btrfs](07-guides/05-snapper-btrfs.md) | Automatic snapshots and boot-entry rollback |
| [Chroot from a Live ISO](07-guides/06-chrooting-from-a-live-iso.md) | Repair a broken system from a live environment |
| [Winboat](07-guides/07-winboat.md) | Run Windows applications in containers |
| [Hyprland Guide](07-guides/08-hyprland-guide.md) | Configure the Hyprland compositor and keybindings |
| [Noctalia Shell (Hyprland)](07-guides/09-noctalia-hyprland.md) | Noctalia shell setup for Hyprland |
| [Otter-Shell (Hyprland)](07-guides/10-otter-shell-hyprland.md) | Otter-Shell setup for Hyprland |
| [Niri Guide](07-guides/11-niri-guide.md) | Configure the Niri compositor |
| [Noctalia Shell (Niri)](07-guides/12-noctalia-niri.md) | Noctalia shell setup for Niri |
| [Otter-Shell (Niri)](07-guides/13-otter-shell-niri.md) | Otter-Shell setup for Niri |
| [DualSense Controller Fix](07-guides/14-dualsense-controller-fix.md) | Stop the DualSense touchpad acting as a mouse |

### Troubleshooting

Start with the common steps page — it covers terminal access, boot failures and bluescreens, greeter issues, keyboard problems, legacy NVIDIA cards, and supergfxctl/rEFInd recovery.

| Document | Description |
|----------|-------------|
| [Common Troubleshooting Steps](08-common-faults/01-common-troubleshooting-steps.md) | Fixes for failed updates, broken display managers, keyboard problems, and graphical lockouts |
| [Blender Title Bars](08-common-faults/02-blender-title-bars.md) | Wayland title bar fix for GNOME |
| [Booster SCSI LUKS Crash](08-common-faults/03-booster-scsi-luks-crash.md) | Boot failure workaround |
| [GTK3 Themes Don't Stick](08-common-faults/04-gtk3-themes-dont-stick.md) | Theme persistence fix |
| [KWin Freezing (AMD RA24)](08-common-faults/05-kwin-ra24-freezing.md) | Wayland compositor freeze fix |
| [LACT Stuttering](08-common-faults/06-lact-stuttering.md) | Fan control stutter fix |
| [NVIDIA GTK/GSK Crash](08-common-faults/07-nvidia-gtk-gsk-crash.md) | Application crash fix |
| [Suspend/Wake Fix](08-common-faults/08-suspend-wake-fix.md) | Resume-from-sleep issues |

### Advanced & Internals

| Document | Description |
|----------|-------------|
| [What PikaOS Changes from Debian](09-advanced-and-internals/01-what-pikaos-changes-from-debian.md) | System modifications overview |
| [Default Configuration](09-advanced-and-internals/02-default-configuration.md) | Default system settings reference |
| [Bootloader & Initramfs](09-advanced-and-internals/03-bootloader-and-initramfs.md) | Technical bootloader and initramfs details |
| [Additions to Debian](09-advanced-and-internals/04-additions.md) | Additional packages, tools, and repositories |

### Contributing & Community

| Document | Description |
|----------|-------------|
| [Getting Involved](10-getting-involved/01-overview.md) | All ways to participate: development, design, docs, community |
| [Documentation Guidelines](10-getting-involved/02-documentation-guidelines.md) | Writing standards for wiki contributors |
| [Translate with Weblate](10-getting-involved/03-translate-weblate.md) | Localize PikaOS |
| [Feedback & Support](10-getting-involved/04-feedback.md) | Report issues and suggest improvements |

---

## Support

- **Website & downloads:** [pika-os.com](https://pika-os.com)
- **Discord community:** [discord.gg/Ky4tUXkMZE](https://discord.gg/Ky4tUXkMZE)
- **Source code & packages:** [git.pika-os.com](https://git.pika-os.com)
- **Report a wiki problem:** [Feedback & Support](10-getting-involved/04-feedback.md)