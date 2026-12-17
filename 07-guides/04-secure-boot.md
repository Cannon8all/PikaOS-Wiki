# Secure Boot and Easy Anti-Cheat (EAC v2)

---

## Table of Contents

- [How It Works](#how-it-works)
- [Before You Start](#before-you-start)
- [Option 1: During Installation](#option-1-during-installation)
  - [Booting the Live ISO with Secure Boot On](#booting-the-live-iso-with-secure-boot-on)
  - [In the Installer](#in-the-installer)
- [Option 2: The Welcome App](#option-2-the-welcome-app)
- [Option 3: Manually from the Terminal](#option-3-manually-from-the-terminal)
- [Enroll the Key in MOK Manager](#enroll-the-key-in-mok-manager)
- [Turn Secure Boot On in Your Firmware](#turn-secure-boot-on-in-your-firmware)
- [Anti-Cheat Mode (EAC v2)](#anti-cheat-mode-eac-v2)
  - [Picking It at Boot](#picking-it-at-boot)
  - [Making It the Default](#making-it-the-default)
  - [What Anti-Cheat Mode Blocks](#what-anti-cheat-mode-blocks)
  - [NVIDIA and DKMS](#nvidia-and-dkms)
- [Checking Everything](#checking-everything)
- [Good to Know](#good-to-know)
  - [Turning It Off Again](#turning-it-off-again)
- [Troubleshooting](#troubleshooting)
  - [I Missed the Blue Screen](#i-missed-the-blue-screen)
  - [Verification Failed or Security Violation](#verification-failed-or-security-violation)
  - [rEFInd Was Not Found](#refind-was-not-found)
  - [It Still Boots the Old rEFInd](#it-still-boots-the-old-refind)
  - [A Game Says My System Isn't Allowed](#a-game-says-my-system-isnt-allowed)
  - [A Module Won't Load in Anti-Cheat Mode](#a-module-wont-load-in-anti-cheat-mode)
- [Related Guides](#related-guides)

---

PikaOS works with Secure Boot turned on, and it has a boot option made for games that use Easy Anti-Cheat for Linux v2 (Fortnite and friends). No signing things yourself with sbctl.

Here's how it works. Your PC trusts Microsoft's keys, so PikaOS uses shim (a tiny bootloader Microsoft has signed) to start rEFInd. rEFInd, the kernel and the kernel modules are signed with the PikaOS key. You tell your PC to trust that key once, and after that updates take care of themselves.

There are three ways to set it up. Pick whichever suits you:

| When | How |
|------|-----|
| Installer | New install — tick **Set up Secure Boot** on the Destination page |
| Welcome app | Existing install — Setup → Secure Boot → Set up Secure Boot |
| Terminal | Existing install — `pikman install pika-secureboot` then `sudo pika-secureboot enable` |

All three end the same way: you enroll the PikaOS key once in the blue MOK Manager screen, then turn Secure Boot on in your firmware.

---

## Before You Start

* **UEFI only.** Legacy BIOS/CSM boot can't do Secure Boot.
* **Microsoft keys.** Your firmware's Secure Boot keys need to include Microsoft's, which is how almost every PC ships. Some PCs (many Lenovo laptops, some Surface and "Secured-core" PCs) have an option called something like **Allow Microsoft 3rd Party UEFI CA**. If yours does, switch it on, or shim won't be allowed to start.
* **TPM 2.0 (for EAC).** Anti-cheat also wants a TPM 2.0. On AMD it's usually called fTPM, on Intel PTT. Turn it on in your firmware if it's off.
* **Up to date.** The signed kernel, signed NVIDIA modules and the Secure Boot version of rEFInd come from the repo, so update first:

```bash
pikman upgrade
```

> 💡 **Tip:** If that pulled in a new kernel, reboot before carrying on.

---

## Option 1: During Installation

### Booting the Live ISO with Secure Boot On

The live ISO boots with Secure Boot on, but the very first time your PC hasn't learned the PikaOS key yet, so it asks you to add it. It only takes a minute. (Or turn Secure Boot off for the install and skip this bit.)

1. Boot the USB stick. You'll see **Verification failed: (0x1A) Security Violation**. That's expected. Press **Enter** on **OK**.
2. When it says **Press any key to perform MOK management**, press a key. It only waits about 10 seconds.
3. Pick **Enroll key from disk**, then the USB stick.
4. Pick `enroll-pikaos-key.der`.
5. Optionally pick **View key 0** to check it's the real thing. It should say **CN=PikaOS Secure Boot CA** with the fingerprint below. Then pick **Continue**, then **Yes**, then **Reboot**. No password needed for this one.

**Fingerprint:** `0C D2 54 F3 57 0C AA 31 8E 64 6C B5 6D C1 EB FB 81 03 2A 41`

The live ISO now boots normally, and so will the installed system later.

### In the Installer

On the **Destination** page, tick **Set up Secure Boot** and type a password twice. It's a one-time password for the blue MOK Manager screen, so something simple is fine. It must only use characters from a US keyboard layout, since that's what the MOK Manager screen understands.

Tick **Start in anti-cheat mode by default** if you want the anti-cheat boot option to be what starts every time.

After the install, restart and enroll the key if the blue screen shows up (it won't if you already enrolled the key from the live ISO), then turn Secure Boot on if it isn't already.

---

## Option 2: The Welcome App

Open Welcome from your app menu (or run `otter-welcome`), go to **Setup** and pick the **Secure Boot** tile.

1. Choose **Set up Secure Boot**. If the `pika-secureboot` package isn't installed, Welcome installs it for you first.
2. Type a one-time password twice and choose **Continue**. You'll type it once more on the blue MOK Manager screen.
3. Welcome tells you what's next. Tick **Start in anti-cheat mode by default** if you want the anti-cheat boot option to start every time.
4. Restart and enroll the key, then turn Secure Boot on.

The tile always shows where you are (key waiting to be enrolled, Secure Boot still off, all set) and whether the current boot is in anti-cheat mode.

---

## Option 3: Manually from the Terminal

Install the package and turn it on:

```bash
pikman install pika-secureboot
sudo pika-secureboot enable
```

You'll be asked to choose a one-time password for the blue MOK Manager screen.

This puts shim and the signed rEFInd in place of your current rEFInd binary, so your config and theme stay as they are. It looks in `/boot/efi/EFI/refind` and `/boot/efi/EFI/BOOT` and handles both. It also adds the **Boot with anti-cheat lockdown** option to `/boot/refind_linux.conf`.

Want anti-cheat mode to be the default?

```bash
sudo pika-secureboot lockdown-default on
```

Then restart and enroll the key, and turn Secure Boot on.

All the commands:

| Command | What it does |
|---------|--------------|
| `sudo pika-secureboot enable` | Install shim and the signed rEFInd, queue the PikaOS key for enrollment |
| `sudo pika-secureboot enable --dkms` | Same, and also enroll your DKMS key (see [NVIDIA and DKMS](#nvidia-and-dkms)) |
| `sudo pika-secureboot lockdown-default on` | Make Boot with anti-cheat lockdown the default boot option |
| `sudo pika-secureboot lockdown-default off` | Make the standard options the default again |
| `sudo pika-secureboot refresh` | Copy shim and the signed rEFInd to the EFI partition again (updates do this for you) |
| `pika-secureboot status` | Show where things stand |
| `sudo pika-secureboot disable` | Go back to the unsigned rEFInd (turn Secure Boot off first!) |

---

## Enroll the Key in MOK Manager

After setting things up with the installer, Welcome or the terminal, restart. You'll get a blue screen. It only waits about 10 seconds, so don't wander off! If you miss it, just restart again.

1. Pick **Enroll MOK**.
2. Pick **Continue**.
3. Pick **Yes**.
4. Type the password you chose and press **Enter**. Nothing shows up as you type, that's normal.
5. Pick **Reboot**.

---

## Turn Secure Boot On in Your Firmware

Head into your firmware settings (usually **Del**, **F2** or **F12** while the PC starts), switch **Secure Boot** on and leave the keys alone (don't clear them or switch to "custom" mode). While you're there, make sure the TPM (fTPM/PTT) is on. Save and reboot.

Check it worked:

```bash
mokutil --sb-state
```

If it says **SecureBoot enabled**, Secure Boot is done.

---

## Anti-Cheat Mode (EAC v2)

Easy Anti-Cheat for Linux v2 checks how your PC booted before it lets you into a protected game. It wants:

* A kernel and kernel modules signed with a key Epic accepts. The PikaOS Secure Boot key is on Epic's list.
* A TPM 2.0
* Secure Boot on
* Measured boot (the firmware recording the boot in the TPM)
* The IOMMU on, with DMA translation (no passthrough)
* Kernel lockdown in integrity mode
* kexec turned off
* The BPF security module active

PikaOS already does 1, 4 and 8, and you get 2 and 3 from your firmware. The rest are boot options that get in the way of some everyday things, so they live in their own rEFInd entry, **Boot with anti-cheat lockdown**. It's the standard entry plus:

```text
lockdown=integrity module.sig_enforce=1 sysctl.kernel.kexec_load_disabled=1 iommu.passthrough=0 intel_iommu=on
```

It's rebuilt from your standard options whenever `pika-secureboot` runs, which includes updates, so your own tweaks carry over.

### Picking It at Boot

In rEFInd, select **PikaOS** and press **F2** (or **Insert** or **Tab**), then pick **Boot with anti-cheat lockdown**. The standard options are always one press away there too.

### Making It the Default

* **Welcome:** tick **Start in anti-cheat mode by default** on the Secure Boot tile.
* **Installer:** tick **Start in anti-cheat mode by default** on the Destination page.
* **Terminal:** `sudo pika-secureboot lockdown-default on` (and `off` to undo).

### What Anti-Cheat Mode Blocks

In anti-cheat mode these won't work. Boot the standard options when you need them.

* Unsigned or self-signed kernel modules. That includes anything built by DKMS, like xone, xpadneo, VirtualBox or DKMS NVIDIA drivers.
* Hibernation.
* kexec.
* Tools that poke hardware directly, like some undervolting, RGB or fan control tools.
* Custom ACPI tables.

### NVIDIA and DKMS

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

* `key=queued` means the key is waiting for you on the blue MOK Manager screen. Restart.
* `secure_boot=disabled` means you still need to turn it on in your firmware.
* `lockdown_active=no` means this boot isn't in anti-cheat mode.

A few more checks if you're curious:

```bash
mokutil --sb-state                       # SecureBoot enabled
cat /sys/kernel/security/lockdown        # [integrity] in anti-cheat mode
cat /proc/sys/kernel/kexec_load_disabled # 1 in anti-cheat mode
```

Community checkers like the [EAC v2 Linux checker](https://github.com/javier3822007/Easy-anticheat-v2-linux-checker) can go through the whole list for you. They read your system the way EAC might, but they're unofficial and don't all know about the PikaOS key yet, so they may flag the kernel, modules and MOK as "unrecognized" even though Epic accepts them. Everything else should pass in anti-cheat mode.

---

## Good to Know

You don't have to do anything when updates come in. New kernels, rEFInd and shim get copied to your EFI partition automatically.

Dual booting Windows? Nothing changes there, and games or anti-cheat on Windows that need Secure Boot will be happy.

Custom kernels and third-party modules that aren't signed by PikaOS (or by your DKMS key) won't load while Secure Boot is on.

### Turning It Off Again

Just switch Secure Boot off in your firmware. PikaOS keeps booting exactly the same way.

To remove it completely, turn Secure Boot off in your firmware first, then:

```bash
sudo pika-secureboot disable
```

(or **Remove Secure Boot** in Welcome). This puts the unsigned rEFInd back, which your PC will refuse to start while Secure Boot is on.

---

## Troubleshooting

### I Missed the Blue Screen

No worries, just restart again. The request sticks around until you enroll it. If the screen still doesn't show up, start the request again and redo the enrollment:

```bash
sudo mokutil --revoke-import
sudo pika-secureboot enable
```

### Verification Failed or Security Violation

That means the key isn't enrolled yet.

* **Live ISO:** follow the live ISO steps above.
* **Installed system:** turn Secure Boot off in your firmware, boot into PikaOS, run `sudo pika-secureboot enable`, then enroll the key and turn Secure Boot back on.

### rEFInd Was Not Found

It looks in `/boot/efi/EFI/refind` and `/boot/efi/EFI/BOOT`. If your EFI partition is mounted somewhere else, point it there:

```bash
sudo PIKA_ESP=/path/to/esp pika-secureboot enable
```

### It Still Boots the Old rEFInd

Put the signed files back and check which file your firmware starts:

```bash
sudo pika-secureboot refresh
efibootmgr -v
```

The PikaOS entry should point to `\EFI\refind\refind_x64.efi` or `\EFI\BOOT\BOOTX64.EFI`. Both get replaced by shim. If it points somewhere else, pick the rEFInd entry in your firmware's boot menu.

### A Game Says My System Isn't Allowed

* Make sure you booted **Boot with anti-cheat lockdown**. `pika-secureboot status` should say `lockdown_active=yes`.
* Make sure Secure Boot and the TPM are on in your firmware.
* Don't enroll your own keys (like the DKMS key) as MOKs.

### A Module Won't Load in Anti-Cheat Mode

It isn't signed by PikaOS, so lockdown refuses it. Boot the standard options when you need it, or use the prebuilt PikaOS version if there is one.

---

## Related Guides

* [**Post-Install Setup**](../02-installation/04-post-install.md) — Initial system configuration guide