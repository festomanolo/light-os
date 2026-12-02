# Light OS — USB Storage

## Auto-mounting

External USB drives are auto-mounted by udisks2/gvfs when plugged in. They appear on the desktop and in the Caja file manager under "Devices".

**Internal disks are NOT auto-mounted** (`noauto` policy). Only explicitly plugged-in external devices mount automatically.

## Finding your USB device

```bash
lsblk
# or
fdisk -l | grep "^/dev/sd"
# or
dmesg | tail -20   # shows new device on plug-in
```

## Manual mount

```bash
mkdir -p /mnt/usb
mount /dev/sdX1 /mnt/usb
ls /mnt/usb
umount /mnt/usb
```

## Formatting a USB stick

**WARNING: destroys all data**

```bash
# VFAT (compatible with Windows/macOS)
mkfs.vfat -F 32 /dev/sdX1

# EXT4 (Linux only, best for Light OS data)
mkfs.ext4 /dev/sdX1

# exFAT (cross-platform, large file support)
mkfs.exfat /dev/sdX1
```

## Safely removing a USB drive

Always unmount before unplugging:
```bash
umount /dev/sdX1
# or for all partitions on the device
umount /dev/sdX*
```

Or right-click the device in Caja → Eject.

## Benchmarking

```bash
# Sequential write speed (simple)
dd if=/dev/zero of=/mnt/usb/test bs=1M count=512 conv=fsync status=progress
rm /mnt/usb/test

# Random write IOPS (requires fio)
fio --name=randwrite --ioengine=libaio --rw=randwrite --bs=4k \
    --numjobs=1 --iodepth=32 --filename=/dev/sdX --direct=1 \
    --size=128m --runtime=10 --time_based
```

## Checking filesystem health

```bash
# EXT4 (unmount first)
e2fsck -f /dev/sdX1

# VFAT
fsck.vfat -n /dev/sdX1    # -n = dry run
```
