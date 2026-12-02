# Light OS — Install Guide

## Prerequisites

- A Linux, macOS, or Windows host to run the installer
- A USB stick of at least 2 GB
- The Light OS ISO (or internet access to download it)
- Root / administrator access on the host

## Writing the ISO directly (simplest)

This creates a **read-only live USB** — no persistence, no saves:

**Linux:**
```bash
sudo dd if=LightOS-v1.0-x86_64.iso of=/dev/sdX bs=4M conv=fsync status=progress
```
Replace `/dev/sdX` with your stick's device (check with `lsblk`).

**macOS:**
Use [Ndaga Fijo](https://festomanolo.com/ndaga-fijo/) in direct-image mode.

**Windows:**
Use [Rufus](https://rufus.ie/) in DD mode (not ISO mode).

## LIVE install with persistence (recommended)

Creates a bootable USB with 128 MB of persistent storage:

```bash
sudo bash lightos-usb-install.sh LightOS-v1.0-x86_64.iso /dev/sdX
```

- First boot is slightly slower because EXT4 finalises lazily in the background.
- After that, performance is normal.
- Italian keyboard layout: add `it` as a third argument.

## EXT4 full install

Creates a fully installed system on the USB stick (not live):

```bash
sudo bash lightos-usb-install.sh LightOS-v1.0-x86_64.iso /dev/sdX --ext4-install
```

This takes about 38 seconds on a USB 2.0 stick at 30 MB/s.

## Network install (download + write in one step)

```bash
mkdir lightos-install && cd lightos-install
bash <(wget -qO- https://raw.githubusercontent.com/festomanolo/light-os/main/lightos-net-install.sh)
```

## BIOS/UEFI notes

- The ISO is hybrid: it boots on both legacy BIOS and UEFI systems.
- **Secure Boot must be disabled** — the Syslinux EFI loader is not signed.
- If the USB does not appear in the boot menu, check that USB boot is enabled in firmware settings.

## Verifying the ISO

```bash
sha256sum LightOS-v1.0-x86_64.iso
```

Compare the output against the checksum published in the [Releases](https://github.com/festomanolo/light-os/releases) page.
