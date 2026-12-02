# Light OS — Disk Partitioning and Formatting

> **Warning:** these commands destroy data. Always confirm the device name
> with `lsblk` before you run them, and never touch the stick Light OS is
> running from.

## Identify the disk

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MODEL,MOUNTPOINT
blkid
```

## Partitioning

### fdisk (MBR or GPT, interactive)

```bash
fdisk /dev/sdX
#   g  create a new GPT table   (o for MBR)
#   n  new partition
#   t  change type
#   p  print the table
#   w  write and exit           (q quits without saving)
```

### parted (scriptable)

```bash
# One partition filling the whole disk, GPT
parted -s /dev/sdX mklabel gpt mkpart primary ext4 1MiB 100%

# Show the result
parted /dev/sdX print
```

### GParted (graphical)

Install the GParted module, then run `gparted` as root. It can also resize
and move partitions.

## Formatting

```bash
mkfs.ext4 -L DATA /dev/sdX1          # Linux, supports persistence
mkfs.vfat -F 32 -n DATA /dev/sdX1    # FAT32, works everywhere, 4 GB file limit
mkfs.exfat -n DATA /dev/sdX1         # exFAT, large files, Windows/macOS friendly
mkfs.ntfs -f -L DATA /dev/sdX1       # NTFS (needs ntfs-3g)
```

For a slow USB stick, ext4 lazy initialisation keeps formatting fast; see the
[Kiosk guide](kiosk-guide.md) for details.

## Mounting

```bash
mkdir -p /mnt/data
mount /dev/sdX1 /mnt/data
umount /mnt/data
```

The [VOLUMA disk manager](voluma.md) does most of this from the desktop.

## Checking and repairing

```bash
fsck.ext4 -f /dev/sdX1      # partition must be unmounted
fsck.vfat -a /dev/sdX1
```
