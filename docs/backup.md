# Light OS — Backup and Restore

Light OS runs from a USB stick, so anything you care about should live in a
persistent location (see [Persistence](persistence.md)) **and** be backed up
somewhere else.

## Saving the live session

```bash
# Save the current changes into a .dat/.xzm container (Porteus tool)
/opt/porteus-scripts/save-session

# Turn the changes of this session into a module you can load later
/opt/porteus-scripts/make-changes
```

## rsync

`rsync` copies only what changed, which makes repeated backups fast.

```bash
# Mirror your home directory to an external disk
rsync -aAXh --info=progress2 /home/guest/ /mnt/sdb1/backup/home/

# Same, but delete files on the target that were removed from the source
rsync -aAXh --delete /home/guest/ /mnt/sdb1/backup/home/

# Dry run first: show what would change, copy nothing
rsync -aAXhn --delete /home/guest/ /mnt/sdb1/backup/home/

# Back up to another machine over SSH
rsync -aAXhz -e ssh /home/guest/ user@192.168.1.20:/backups/lightos/
```

## tar archives

```bash
# Dated, compressed archive of a directory
tar -czpf /mnt/sdb1/home-$(date +%F).tar.gz -C /home guest

# List the contents without extracting
tar -tzf /mnt/sdb1/home-2026-12-03.tar.gz | less

# Restore into place
tar -xzpf /mnt/sdb1/home-2026-12-03.tar.gz -C /home
```

## Imaging the whole USB stick

```bash
# Find the stick first — double-check the device name!
lsblk -o NAME,SIZE,MODEL,MOUNTPOINT

# Create a compressed image
dd if=/dev/sdX bs=4M status=progress | gzip > lightos-stick.img.gz

# Restore it to a stick of the same size or larger
gunzip -c lightos-stick.img.gz | dd of=/dev/sdX bs=4M status=progress conv=fsync
```

## Verifying a backup

```bash
# Checksum the archive and keep the result next to it
sha256sum home-2026-12-03.tar.gz > home-2026-12-03.tar.gz.sha256
sha256sum -c home-2026-12-03.tar.gz.sha256
```

> A backup you have never restored is only a hope. Test a restore now and then.
