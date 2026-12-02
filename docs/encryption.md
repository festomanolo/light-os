# Light OS — Encryption

## File encryption with GPG

```bash
# Encrypt a file
gpg --symmetric --cipher-algo AES256 secret.txt
# Creates secret.txt.gpg, prompts for passphrase

# Decrypt
gpg --decrypt secret.txt.gpg > secret.txt

# Encrypt to a specific recipient (key-based)
gpg --encrypt --recipient user@example.com secret.txt
```

## File encryption with age (simpler)

Install `age` via a Porteus module:

```bash
# Generate a key
age-keygen -o ~/.config/age/key.txt

# Encrypt
age -r age1<pubkey> -o secret.txt.age secret.txt

# Encrypt with passphrase
age -p -o secret.txt.age secret.txt

# Decrypt
age --decrypt -i ~/.config/age/key.txt secret.txt.age > secret.txt
```

## Encrypted archive

```bash
# Create encrypted tar archive
tar czf - /path/to/files | gpg --symmetric --cipher-algo AES256 -o backup.tar.gz.gpg

# Decrypt and extract
gpg --decrypt backup.tar.gz.gpg | tar xzf -
```

## LUKS encrypted partition

For encrypting the persistence partition (advanced — not set up by default):

```bash
# CAUTION: destroys all data on the partition
cryptsetup luksFormat /dev/sdX2
cryptsetup open /dev/sdX2 lightos_crypt
mkfs.ext4 /dev/mapper/lightos_crypt

# Mount
mount /dev/mapper/lightos_crypt /mnt/data

# Close
umount /mnt/data
cryptsetup close lightos_crypt
```

## Encrypted USB stick (full disk)

```bash
# Format entire USB stick as LUKS (data loss)
cryptsetup luksFormat /dev/sdX
cryptsetup open /dev/sdX encrypted_usb
mkfs.ext4 /dev/mapper/encrypted_usb
```

## Secure file deletion

Standard `rm` does not wipe file contents from flash storage (wear-levelling means the data may remain). For sensitive files:

```bash
# Overwrite before delete (not fully reliable on SSDs/flash)
shred -uz secret.txt

# More reliable: use a RAM tmpfs for sensitive work
mount -t tmpfs -o size=256m tmpfs /mnt/secure_work
# Work in /mnt/secure_work — data never touches flash
umount /mnt/secure_work
```
