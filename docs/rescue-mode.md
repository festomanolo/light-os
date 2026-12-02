# Light OS — Rescue and Recovery Use Cases

A live USB system is a natural rescue tool. This page covers common recovery scenarios where Light OS can help.

## Recovering data from a failing drive

Boot Light OS, then mount the internal drive manually:

```bash
# Find the drive
lsblk
fdisk -l /dev/sda

# Mount read-only (safest approach)
mkdir /mnt/rescue
mount -o ro /dev/sda1 /mnt/rescue

# Copy files to a second USB stick (must be mounted separately)
cp -r /mnt/rescue/Users/username/Documents /mnt/backup/
```

For failing drives with read errors, use `ddrescue` (install via module) to image the drive before it gets worse:

```bash
ddrescue -d /dev/sda /mnt/backup/disk.img /mnt/backup/disk.map
```

## Resetting a forgotten Windows/Linux password

**Linux password reset:**

```bash
mount /dev/sda1 /mnt/rescue           # mount the Linux root partition
chroot /mnt/rescue                     # enter the installed system
passwd username                        # set new password
exit
umount /mnt/rescue
```

**Windows password reset** requires a third-party tool like `chntpw` (install via Porteus module):

```bash
mount /dev/sda2 /mnt/rescue
chntpw -u "Administrator" /mnt/rescue/Windows/System32/config/SAM
```

## Repairing a corrupted filesystem

```bash
# EXT4
e2fsck -f /dev/sda1

# NTFS (read-only check)
ntfsfix /dev/sda1
```

## Cloning a drive

```bash
# Full disk clone (source → destination)
dd if=/dev/sda of=/dev/sdb bs=4M conv=fsync status=progress

# Or use a compressed image
dd if=/dev/sda bs=4M | gzip > /mnt/backup/disk.img.gz
```

## Booting in copy2ram for extended rescue work

Add `copy2ram` to the kernel command line. The entire system loads into RAM, freeing the USB port for another stick (e.g. a backup drive). This is useful when you need both a rescue OS and a drive for data recovery simultaneously.

## Network rescue (SSH access)

Enable SSH for remote assistance:

```bash
# Start the SSH daemon (not running by default)
/etc/rc.d/rc.sshd start

# Check the IP address
ip addr show
```

Then connect from another machine: `ssh root@<ip>` (password: `toor`).

**Security note**: only do this on a trusted local network. The default root password is public knowledge.
