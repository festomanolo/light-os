# Light OS — SSH

## Connecting to a remote server

```bash
ssh user@hostname
ssh user@192.168.1.100
ssh -p 2222 user@hostname    # non-standard port
```

## SSH keys

```bash
# Generate a key pair (ed25519 is recommended)
ssh-keygen -t ed25519 -C "lightos-$(date +%Y%m%d)"

# Copy public key to a server
ssh-copy-id user@hostname

# Or manually
cat ~/.ssh/id_ed25519.pub | ssh user@hostname "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

## SSH agent

```bash
# Start the agent
eval "$(ssh-agent -s)"

# Add your key
ssh-add ~/.ssh/id_ed25519

# List loaded keys
ssh-add -l
```

## SSH config file

Create `~/.ssh/config` for shortcuts:

```
Host myserver
    HostName 192.168.1.100
    User alice
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60
```

Then: `ssh myserver`

## Port forwarding

```bash
# Local port forward (access remote service locally)
ssh -L 8080:localhost:80 user@hostname
# Now http://localhost:8080 accesses port 80 on the remote host

# Remote port forward (expose local service remotely)
ssh -R 9090:localhost:3000 user@hostname

# SOCKS proxy (route all browser traffic through the remote host)
ssh -D 1080 user@hostname
# Configure browser to use SOCKS5 proxy at localhost:1080
```

## Persistent SSH session with mosh

Install `mosh` via a Porteus module for a connection that survives network changes:

```bash
mosh user@hostname
```

## SSH server on Light OS

The SSH daemon is not running by default. To enable:
```bash
/etc/rc.d/rc.sshd start
```

Default credentials: `root` / `toor` — **change before exposing to any network**.
