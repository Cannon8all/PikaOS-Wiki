# What PikaOS Changes from Debian

---

## Table of Contents

- [Modifications](#modifications)
- [Related Guides](#related-guides)

---

## Modifications

- Debian console-data replaced with KBD (allows systemd-locale1 to be enabled)
- systemd configured with KBD support, libxkbcommon, and locale1 fixed.
- mkinitramfs replaced with booster.
- Blender built with CUDA, OptiX, HIP, HIPRT, OneAPI, and many more.
- PPD replaced with tuned.
- `OBS Studio` built with `Stream API Keys`, and [a few patches](https://git.pika-os.com/multimedia-packages/obs-studio/src/branch/main/patches/series).
- GNOME: replaced gnome-console with ptyxis.
- KDE: replaced kdepartitionmanager with `Gnome Disks`.
- Replaced Debian's kernel patches with CachyOS kernel patches.
- switcheroo patched with Jan's Patches and Nvidia vaapi driver patch.
- Debian's minimal hwdata replaced with full hwdata with -dev headers.
- grub replaced with refind.
- `software-properties-gtk3` replaced with the APT Settings Page in Pikman Update Manager.
- and many many more...

---

## Related Guides

* [**Bootloader & Initramfs**](03-bootloader-and-initramfs.md) — System internals reference
* [**PikaOS Additions**](04-additions.md) — System enhancements & packages
* [**Wiki Home**](../README.md) — Complete PikaOS documentation hub