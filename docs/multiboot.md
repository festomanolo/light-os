# Light OS — Multi-boot and Co-existence

Light OS is designed to co-exist with other operating systems. This page covers common multi-boot and co-existence scenarios.

## Light OS alongside Windows (dual-boot USB)

The simplest setup: Windows on the internal drive, Light OS on a USB stick. No bootloader change needed — select the USB stick from the firmware boot menu (usually F12 at startup).

Nothing on the internal drive is affected. See [Rescue Mode](rescue-mode.md) if you need to access Windows files from within Light OS.

## Light OS alongside Linux on the internal drive

If you have GRUB on the internal drive, you can add a Light OS entry:

```bash
# From your installed Linux, find the UUID of the USB stick's first partition
blkid /dev/sdX1

# Add to /etc/grub.d/40_custom
menuentry "Light OS (USB)" {
    insmod part_msdos
    insmod fat
    search --no-floppy --fs-uuid --set=root YOUR-UUID-HERE
    linux /boot/vmlinuz quiet noswap iommu=pt
    initrd /boot/initrd.xz
}

update-grub
```

This lets you boot Light OS from the USB stick via GRUB without pressing F12.

## Light OS on u/SD + another OS on USB

Boot device hierarchy varies by firmware. A common setup on ThinkPads:

1. USB stick with GRUB or Syslinux as a first-stage bootloader
2. u/SD card (PCIe-attached on X220) with Light OS EXT4 install

Boot from the USB stick → chainload to the u/SD card. The USB stick can be a standard GRUB rescue stick.

## Running Light OS from an external SSD

An external SSD via USB 3.x adapter gives the best performance. Install exactly as you would to a USB stick:

```bash
sudo bash lightos-usb-install.sh LightOS-v1.0-x86_64.iso /dev/sdX --ext4-install
```

The external SSD appears as a USB boot device to the firmware, so no special configuration is needed.

## Light OS and PorteuX

Light OS v0.2.0 and later is reported to work with [PorteuX](https://github.com/porteux/porteux) ISOs. Use `lightos-porteux-usb-install.sh` instead of the standard installer. Compatibility is not officially guaranteed for future releases.

## Shared data partition between Light OS and another OS

The VFAT boot partition on a Light OS stick is accessible from Windows and macOS without drivers (FAT32 is universally readable). You can use it as a shared data area, but keep in mind:

- The boot partition is small (~1.2 GB on LIVE, 16 MB on EXT4 install)
- Writing large files to the VFAT partition can displace boot files if it fills up
- Use the EXT4 data partition (not visible to Windows/macOS without drivers) for Light OS data
