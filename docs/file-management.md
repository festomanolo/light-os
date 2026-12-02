# Light OS — File Management

## Desktop file manager

Light OS includes the **Caja** file manager (MATE default). Launch from the desktop or:
```bash
caja &
```

Internal disks are **not** auto-mounted. External USB drives and phones are mounted automatically on plug-in via udisks2/gvfs.

## Mounting drives manually

```bash
# Find your device
lsblk
blkid /dev/sdX1

# Mount
mkdir -p /mnt/drive
mount /dev/sdX1 /mnt/drive

# Unmount safely
umount /mnt/drive
```

## Cross-platform filesystems (VOLUMA)

For NTFS, APFS, HFS+, and exFAT, use **VOLUMA**:

```bash
voluma mount /path/to/image.ntfs /mnt/point
# Or launch the GUI
voluma &
```

See the [VOLUMA guide](voluma.md) for full details.

## Connecting an Android phone (MTP)

Plug in the phone, unlock it, and choose "File Transfer" mode. The phone appears in Caja automatically via gvfs-mtp.

For command-line access:
```bash
# Install jmtpfs via module, then:
mkdir /mnt/phone
jmtpfs /mnt/phone
ls /mnt/phone
fusermount -u /mnt/phone
```

## Connecting an iPhone

iPhones require `libimobiledevice`. Install it via a Porteus module:
```bash
idevicepair pair
ifuse /mnt/iphone
ls /mnt/iphone
fusermount -u /mnt/iphone
```

## Common file operations

```bash
# Copy with progress
rsync -ah --progress /source/ /destination/

# Non-overwriting copy (via VOLUMA Copier)
voluma copy /source/file.txt /destination/

# Find large files
du -sh /* 2>/dev/null | sort -h | tail -10

# Find files by name
find / -name "filename.txt" 2>/dev/null

# Check disk usage
df -h
```

## Temporary files

The `/tmp` directory is in RAM (tmpfs). It is fast but limited by available RAM and cleared on reboot.
