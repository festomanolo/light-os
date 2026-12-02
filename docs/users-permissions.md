# Light OS — Users and Permissions

## Default accounts

Light OS inherits the Porteus defaults:

| User | Password | Notes |
|------|----------|-------|
| `root` | `toor` | Administrator |
| `guest` | `guest` | Normal desktop user |

**Change both passwords** if you use persistence or connect to untrusted
networks:

```bash
passwd            # current user
su -c 'passwd'    # root
```

The graphical tool is `/opt/porteus-scripts/gtk-password`.

## Becoming root

```bash
su -          # full root login shell
su -c 'cmd'   # run one command as root
```

## Managing users

```bash
useradd -m -G audio,video,plugdev,netdev -s /bin/bash alice
passwd alice
usermod -aG wheel alice      # add to an extra group
userdel -r alice             # remove user and home directory
id alice                     # show groups
```

## File permissions

```bash
ls -l file
# -rwxr-x---  owner: rwx, group: r-x, others: ---

chmod 640 file          # rw- r-- ---
chmod u+x script.sh     # make executable for the owner
chmod -R go-rwx ~/private

chown alice:users file
chown -R guest:guest /home/guest
```

| Number | Meaning |
|--------|---------|
| 4 | read |
| 2 | write |
| 1 | execute |

## Default permissions (umask)

```bash
umask           # show, e.g. 0022
umask 077       # new files private to you (add to ~/.bashrc)
```

## Filesystems without permissions

FAT32 and exFAT cannot store Unix permissions. Ownership is set when the
partition is mounted:

```bash
mount -o uid=guest,gid=guest,umask=022 /dev/sdX1 /mnt/usb
```
