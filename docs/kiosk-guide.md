# Light OS — Kiosk Mode Guide

Kiosk mode is the use case where Light OS creates a bootable USB stick as fast as possible, with a filesystem that finalises in the background while the stick is already in use.

## How kiosk mode works

1. The installer writes the VFAT boot partition and EXT4 data partition to the stick.
2. The EXT4 partition is created with **lazy initialisation** (`mkfs.ext4` default). The inode table is not fully zeroed at creation time.
3. The stick is considered **ready to use** as soon as the installer reports success — you can safely unplug it at this point.
4. On first boot, the kernel (`kworker`, `tune2fs`, `mkfs.ext4` threads) completes the EXT4 finalisation in the background. Use `iotop` to watch this.
5. Once finalisation is complete (typically within the first 10–15 minutes of use), the stick performs normally.

## Why this matters

The practical result: a USB stick is **ready in ~30 seconds** instead of waiting for a full filesystem init. The trade-off is a slower first boot.

**Key rule**: do not unplug the stick *while writing to it* — only after the installer says it is done. The lazy EXT4 finalisation happens during boot from the stick, not during the install phase.

## Developer / tester reset

If you are testing installer performance repeatedly and need to reset the stick quickly without unplugging it, use `DEVEL_ZEROING=1`:

```bash
DEVEL_ZEROING=1 sudo bash lightos-usb-install.sh LightOS-v1.0-x86_64.iso /dev/sdX
```

This zeros the EXT4 partitions immediately after creation, making the stick ready for a fresh install run without detaching and reattaching.

**Warning**: the resulting stick is not bootable. It is for benchmarking write performance only.

## Measuring actual write performance

1. Run the install with `DEVEL_ZEROING=1` to zero the stick.
2. Run the install again normally (no `DEVEL_ZEROING=1`).
3. Record the reported time.
4. Use `iotop` to confirm EXT4 finalisation threads have finished before measuring boot time.

## Kiosk USB specs

For kiosk deployments where write performance matters:

| Priority | Recommendation |
|----------|---------------|
| Minimum | Any USB 2.0 stick ≥ 2 GB, 10+ MB/s write |
| Recommended | Samsung FIT Plus 64 GB (USB 3.1) |
| Best value | Generic USB 3.0 stick ≥ 32 GB with U3 rating |
| Fast + cheap | SATA SSD + USB 3.x to SATA adapter (~$4) |

## Kiosk network setup

For offline kiosk use, disable the VPN kill switch at boot:

```
nokillswitch
```

Add this to the kernel command line from the Syslinux boot menu (Tab on the highlighted entry).
