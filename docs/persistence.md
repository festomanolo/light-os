# Light OS — Persistence vs Installation

## Three modes

### LIVE (read-only session)

Write the ISO block-for-block to a USB stick with `dd`, Rufus (DD mode), or Ndaga Fijo. Every boot starts fresh: no session data is saved. Unplug the stick and everything in RAM is gone.

Use when: testing, rescue work, or any situation where leaving no trace is essential.

### LIVE with persistence

The installer creates two partitions: a small VFAT boot partition and a larger EXT4 data partition containing a 128 MB loop file. Changes you make (installed packages, saved files, settings) are written to the loop file and survive reboots.

Use when: a personal carry-around system where persistence is convenient but full installation overhead is not needed.

**Persistence limit**: the loop file is 128 MB by default. Use Porteus module files (`.xzm`) to extend functionality without filling the loop file.

### EXT4 installation

The installer creates the same two partitions but uses the EXT4 partition as a full installed root — not a loop file. The system behaves like a standard installed Linux.

Use when: a dedicated USB stick or SSD that is treated as a primary system.

## Partition layout comparison

**LIVE with persistence** (`lightos-usb-install.sh`):
```
/dev/sdX1  VFAT  ~1.2 GB  boot (ISO contents)
/dev/sdX2  EXT4  ~700 MB  data (128 MB persistence loop file + module space)
```

**EXT4 installation** (`lightos-usb-install.sh --ext4-install`):
```
/dev/sdX1  VFAT   16 MB  EFI + syslinux boot
/dev/sdX2  EXT4  ~1.8 GB  full root filesystem
```

## From persistence to full installation

Boot in RAM-only (Flash) mode from one stick, then run the installer to write a second stick in EXT4 mode:

```bash
sudo bash lightos-usb-install.sh LightOS-v1.0-x86_64.iso /dev/sdX --ext4-install
```

Or clone the EXT4 stick to an internal drive (data loss on target):

```bash
dd if=/dev/sdb bs=1M count=2k of=/dev/sda status=progress oflag=dsync
```

## Module system (Porteus .xzm files)

Porteus modules are compressed filesystem images that the boot system stacks on top of the base system using OverlayFS. They let you add software without modifying the base layer.

Download extra modules with `lightos-xzm-download.sh` and place them in the `porteus/modules/` directory on the data partition.
