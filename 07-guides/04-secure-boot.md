# Secure Boot

---

## Table of Contents

- [Before You Start](#before-you-start)
- [Option 1: During Installation](#option-1-during-installation)
  - [Booting the Live ISO with Secure Boot On](#booting-the-live-iso-with-secure-boot-on)
  - [In the Installer](#in-the-installer)
- [Option 2: The Welcome App](#option-2-the-welcome-app)
- [Option 3: Manually from the Terminal](#option-3-manually-from-the-terminal)
- [Enroll the Key in MOK Manager](#enroll-the-key-in-mok-manager)
- [Turn Secure Boot On in Your Firmware](#turn-secure-boot-on-in-your-firmware)
- [Checking Where Things Stand](#checking-where-things-stand)
- [Good to Know](#good-to-know)
  - [Turning It Off Again](#turning-it-off-again)
- [Troubleshooting](#troubleshooting)
  - [I Missed the Blue Screen](#i-missed-the-blue-screen)
  - [Verification Failed or Security Violation](#verification-failed-or-security-violation)
  - [rEFInd Was Not Found](#refind-was-not-found)
  - [It Still Boots the Old rEFInd](#it-still-boots-the-old-refind)
- [Related Guides](#related-guides)

---

PikaOS works with Secure Boot turned on. No signing things yourself with sbctl.

Here's how it works. Your PC trusts Microsoft's keys, so PikaOS uses shim (a tiny bootloader Microsoft has signed) to start rEFInd. rEFInd, the kernel and the kernel modules are signed with the PikaOS key. You tell your PC to trust that key once, and after that updates take care of themselves.

There are three ways to set it up. Pick whichever suits you:

| When | How |
|------|-----|
| Installer | New install — tick **Set up Secure Boot** on the Destination page |
| Welcome app | Existing install — Setup → Secure Boot → Set up Secure Boot |
| Terminal | Existing install — `pikman install pika-secureboot` then `sudo pika-secureboot enable` |

All three end the same way: you enroll the PikaOS key once in the blue MOK Manager screen, then turn Secure Boot on in your firmware.

> 💡 **Tip:** Playing games with Easy Anti-Cheat? You'll also need a TPM 2.0 and the anti-cheat boot option. See [Anti-Cheat (EAC v2): Fortnite and Other EAC Games](../05-gaming/02-anti-cheat.md).

---

## Before You Start

* **UEFI only.** Legacy BIOS/CSM boot can't do Secure Boot.
* **Microsoft keys.** Your firmware's Secure Boot keys need to include Microsoft's, which is how almost every PC ships. Some PCs (many Lenovo laptops, some Surface and "Secured-core" PCs) have an option called something like **Allow Microsoft 3rd Party UEFI CA**. If yours does, switch it on, or shim won't be allowed to start.
* **Up to date.** The signed kernel, signed NVIDIA modules and the Secure Boot version of rEFInd come from the repo, so update first:

```bash
pikman upgrade
```

> 💡 **Tip:** If that pulled in a new kernel, reboot before carrying on.

---

## Option 1: During Installation

### Booting the Live ISO with Secure Boot On

The live ISO boots with Secure Boot on, but the very first time your PC hasn't learned the PikaOS key yet, so it asks you to add it. It only takes a minute. Or turn Secure Boot off for the install and skip this bit.

1. Boot the USB stick. You'll see **Verification failed: (0x1A) Security Violation**. That's expected. Press **Enter** on **OK**.
2. When it says **Press any key to perform MOK management**, press a key. It only waits about 10 seconds.
3. Pick **Enroll key from disk**, then the USB stick.
4. Pick `enroll-pikaos-key.der`.
5. Optionally pick **View key 0** to check it's the real thing. It should say **CN=PikaOS Secure Boot CA** with the fingerprint below. Then pick **Continue**, then **Yes**, then **Reboot**. No password needed for this one.

Fingerprint: `0C D2 54 F3 57 0C AA 31 8E 64 6C B5 6D C1 EB FB 81 03 2A 41`

The live ISO now boots normally, and so will the installed system later.

### In the Installer

On the **Destination** page, tick **Set up Secure Boot** and type a password twice. It's a one-time password for the blue MOK Manager screen, so something simple is fine. It must only use characters from a US keyboard layout, since that's what the MOK Manager screen understands.

After the install, restart and enroll the key if the blue screen shows up (it won't if you already enrolled the key from the live ISO), then turn Secure Boot on if it isn't already.

---

## Option 2: The Welcome App

Open Welcome from your app menu (or run `otter-welcome`), go to **Setup** and pick the **Secure Boot** tile.

1. Choose **Set up Secure Boot**. If the `pika-secureboot` package isn't installed, Welcome installs it for you first.
2. Type a one-time password twice and choose **Continue**. You'll type it once more on the blue MOK Manager screen.
3. Welcome tells you what's next. Restart and enroll the key, then turn Secure Boot on.

The tile always shows where you are (key waiting to be enrolled, Secure Boot still off, all set).

---

## Option 3: Manually from the Terminal

Install the package and turn it on:

```bash
pikman install pika-secureboot
sudo pika-secureboot enable
```

You'll be asked to choose a one-time password for the blue MOK Manager screen.

This puts shim and the signed rEFInd in place of your current rEFInd binary, so your config and theme stay as they are. It looks in `/boot/efi/EFI/refind` and `/boot/efi/EFI/BOOT` and handles both.

Then restart and enroll the key, and turn Secure Boot on.

All the commands:

| Command | What it does |
|---------|--------------|
| `sudo pika-secureboot enable` | Install shim and the signed rEFInd, queue the PikaOS key for enrollment |
| `sudo pika-secureboot enable --dkms` | Same, and also enroll your DKMS key |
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

Head into your firmware settings (usually **Del**, **F2** or **F12** while the PC starts), switch **Secure Boot** on and leave the keys alone (don't clear them or switch to "custom" mode). Save and reboot.

Check it worked:

```bash
mokutil --sb-state
```

If it says **SecureBoot enabled**, Secure Boot is done.

---

## Checking Where Things Stand

```bash
pika-secureboot status
```

A set-up system looks like this:

```text
enabled=yes
secure_boot=enabled
key=enrolled
```

- `key=queued` means the key is waiting for you on the blue MOK Manager screen. Restart.
- `secure_boot=disabled` means you still need to turn it on in your firmware.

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

- Live ISO: follow the live ISO steps above.
- Installed system: turn Secure Boot off in your firmware, boot into PikaOS, run `sudo pika-secureboot enable`, then enroll the key and turn Secure Boot back on.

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

---

## Related Guides

* [**Anti-Cheat (EAC v2): Fortnite and Other EAC Games**](../05-gaming/02-anti-cheat.md) — Play Fortnite and other EAC games
* [**Post-Install Setup**](../02-installation/04-post-install.md) — Initial system configuration guide
* [**Dual Boot Windows**](../02-installation/05-dual-boot-windows.md) — Install PikaOS alongside Windows