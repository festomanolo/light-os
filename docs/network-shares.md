# Light OS — Network Shares

## SMB / Windows shares (CIFS)

```bash
# Mount a Windows share
mkdir -p /mnt/share
mount -t cifs //192.168.1.10/ShareName /mnt/share \
    -o username=alice,password=secret,uid=1000,gid=100

# With a credentials file (more secure)
cat > /root/.smbcreds << 'CREDS'
username=alice
password=secret
CREDS
chmod 600 /root/.smbcreds
mount -t cifs //192.168.1.10/ShareName /mnt/share \
    -o credentials=/root/.smbcreds,uid=1000,gid=100

# Unmount
umount /mnt/share
```

## NFS shares

```bash
# Mount an NFS export
mkdir -p /mnt/nfs
mount -t nfs 192.168.1.10:/export/data /mnt/nfs

# NFS v4
mount -t nfs4 192.168.1.10:/export/data /mnt/nfs

# Unmount
umount /mnt/nfs
```

## SSHFS (mount over SSH)

```bash
# Install sshfs via Porteus module, then:
mkdir -p /mnt/remote
sshfs user@192.168.1.10:/home/user /mnt/remote

# Unmount
fusermount -u /mnt/remote
```

## Browsing network shares in Caja

Caja can browse SMB shares directly:
- Open Caja → Go menu → Network
- Or address bar: `smb://192.168.1.10/`

## Persistent mounts (with persistence enabled)

Add to `/etc/fstab`:

```
//192.168.1.10/ShareName  /mnt/share  cifs  credentials=/root/.smbcreds,uid=1000,gid=100,_netdev  0  0
```

The `_netdev` option ensures the mount waits for the network to be ready.
