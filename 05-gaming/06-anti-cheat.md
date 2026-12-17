# Anti-Cheat (EAC v2): Fortnite and Other EAC Games

---

## Table of Contents

- [What EAC Checks](#what-eac-checks)
- [Getting Set Up](#getting-set-up)
- [The Anti-Cheat Lockdown Boot Entry](#the-anti-cheat-lockdown-boot-entry)
  - [Picking It at Boot](#picking-it-at-boot)
  - [Making It the Default](#making-it-the-default)
- [What Anti-Cheat Mode Blocks](#what-anti-cheat-mode-blocks)
- [NVIDIA and DKMS](#nvidia-and-dkms)
- [Checking Everything](#checking-everything)
- [Good to Know](#good-to-know)
- [Troubleshooting](#troubleshooting)
  - [A Game Says My System Isn't Allowed](#a-game-says-my-system-isnt-allowed)
  - [A Module Won't Load in Anti-Cheat Mode](#a-module-wont-load-in-anti-cheat-mode)
- [Related Guides](#related-guides)

---

Easy Anti-Cheat for Linux v2 is Epic's updated anti-cheat. It went live on December 2, 2026, bringing the Windows version of Fortnite to Linux through Proton in beta, and more games are expected to follow.

Unlike the usual image of anti-cheat on Linux, EAC v2 doesn't load a kernel module of its own. It rides on security features that are already in the mainline kernel, plus Epic's own eBPF logic and an anti-cheat service that only runs while the game is running. What it does check is how your PC booted, and it only lets a protected game start if the boot passes.

---

## What EAC Checks

- A kernel and kernel modules signed with a key Epic accepts. The PikaOS Secure Boot key is on Epic's list.
- A TPM 2.0. On AMD it's usually called fTPM, on Intel PTT. Turn it on in your firmware if it's off.
- Secure Boot on.
- Measured boot (the firmware recording the boot in the TPM).
- The IOMMU on, with DMA translation (no passthrough).
- Kernel lockdown in integrity mode.
- kexec turned off.
- The BPF security module active.

PikaOS already takes care of the signed kernel, measured boot and the BPF module, and your firmware gives you the TPM 2.0 and Secure Boot. The rest are boot options that get in the way of some everyday things, so they live in their own rEFInd entry instead of being on all the time.

---

## Getting Set Up

1. Set up Secure Boot if you haven't already: the installer checkbox, the Welcome app, or the terminal. The [Secure Boot guide](../07-guides/04-secure-boot.md) walks through all three and the key enrollment.
2. Turn on the TPM (fTPM/PTT) in your firmware if it isn't on yet.
3. Boot into **Boot with anti-cheat lockdown** (see below) and launch your game.

---

## The Anti-Cheat Lockdown Boot Entry

**Boot with anti-cheat lockdown** is the standard rEFInd entry plus:

```text
lockdown=integrity module.sig_enforce=1 sysctl.kernel.kexec_load_disabled=1 iommu.passthrough=0 intel_iommu=on
```

It's rebuilt from your standard options whenever `pika-secureboot` runs, which includes updates, so your own tweaks carry over.

### Picking It at Boot

In rEFInd, select **PikaOS** and press **F2** (or **Insert** or **Tab**), then pick **Boot with anti-cheat lockdown**. The standard options are always one press away there too.

### Making It the Default

- Welcome: tick **Start in anti-cheat mode by default** on the Secure Boot tile.
- Installer: tick **Start in anti-cheat mode by default** on the Destination page.
- Terminal: `sudo pika-secureboot lockdown-default on` (and `off` to undo).

---

## What Anti-Cheat Mode Blocks

In anti-cheat mode these won't work. Boot the standard options when you need them.

- Unsigned or self-signed kernel modules. That includes anything built by DKMS, like xone, xpadneo, VirtualBox or DKMS NVIDIA drivers.
- Hibernation.
- kexec.
- Tools that poke hardware directly, like some undervolting, RGB or fan control tools.
- Custom ACPI tables.

---

## NVIDIA and DKMS

The NVIDIA modules that come prebuilt for the PikaOS kernel are signed with the PikaOS key, so they work with Secure Boot and in anti-cheat mode. That's what PikaOS installs by default. Avoid the `nvidia-kernel-dkms` packages if you play anti-cheat games.

If you need DKMS modules with Secure Boot on, enroll your DKMS key as well:

```bash
sudo pika-secureboot enable --dkms
```

Then restart and enroll the key again.

> 💡 **Gamers:** EAC only allows well-known keys as MOKs. Your DKMS key was made on your own PC, so enrolling it will block protected games. Stick with the prebuilt modules if you play those.

---

## Checking Everything

```bash
pika-secureboot status
```

All set up and booted in anti-cheat mode, it looks like this:

```text
enabled=yes
secure_boot=enabled
key=enrolled
lockdown_default=yes
lockdown_active=yes
```

- `key=queued` means the key is waiting for you on the blue MOK Manager screen. Restart.
- `secure_boot=disabled` means you still need to turn it on in your firmware.
- `lockdown_active=no` means this boot isn't in anti-cheat mode.

A few more checks if you're curious:

```bash
mokutil --sb-state                       # SecureBoot enabled
cat /sys/kernel/security/lockdown        # [integrity] in anti-cheat mode
cat /proc/sys/kernel/kexec_load_disabled # 1 in anti-cheat mode
```

Community checkers like the [EAC v2 Linux checker](https://github.com/javier3822007/Easy-anticheat-v2-linux-checker) can go through the whole list for you. They read your system the way EAC might, but they're unofficial and don't all know about the PikaOS key yet, so they may flag the kernel, modules and MOK as "unrecognized" even though Epic accepts them. Everything else should pass in anti-cheat mode.

---

## Good to Know

Steam Deck and Steam Machine don't currently support the Secure Boot features EAC v2 relies on, so Fortnite won't run on them yet.

Tournament play has special integrity requirements that aren't supported yet.

You don't have to do anything when updates come in. New kernels and modules get copied to your EFI partition automatically, and the lockdown entry is rebuilt from your standard options.

---

## Troubleshooting

### A Game Says My System Isn't Allowed

- Make sure you booted **Boot with anti-cheat lockdown**. `pika-secureboot status` should say `lockdown_active=yes`.
- Make sure Secure Boot and the TPM are on in your firmware.
- Don't enroll your own keys (like the DKMS key) as MOKs.

### A Module Won't Load in Anti-Cheat Mode

It isn't signed by PikaOS, so lockdown refuses it. Boot the standard options when you need it, or use the prebuilt PikaOS version if there is one.

---

## Related Guides

* [**Secure Boot**](../07-guides/04-secure-boot.md) — Set up the signed boot chain and the PikaOS key
* [**Gaming on PikaOS**](01-gaming-on-pikaos.md) — The rest of the gaming setup