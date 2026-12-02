# Light OS — Terminal and Shell

## Default terminal

The default terminal emulator in MATE is **MATE Terminal**. Launch it with:
- Right-click desktop → Open Terminal
- `Ctrl+Alt+T` (may need configuration)
- Application menu → System Tools → MATE Terminal

## Shell

The default shell is `bash`. The root shell is also `bash`.

## Useful pre-installed tools

| Tool | Purpose |
|------|---------|
| `bash` | Shell |
| `vi` | Text editor |
| `nano` | Beginner-friendly editor |
| `curl` / `wget` | HTTP client |
| `ssh` | SSH client |
| `rsync` | File sync/copy |
| `tar` / `gzip` / `xz` | Archiving |
| `awk` / `sed` / `grep` | Text processing |
| `lsblk` / `fdisk` / `parted` | Disk management |
| `iptables` | Firewall |
| `nmcli` | Network management |
| `ip` | Network interface/routing |
| `dmesg` / `journalctl` | Kernel/system logs |
| `top` / `htop` | Process monitor |
| `iotop` | I/O monitor |

## Useful aliases to add to `.bashrc`

```bash
alias ll='ls -lah'
alias ..='cd ..'
alias df='df -h'
alias du='du -sh'
alias grep='grep --color=auto'
alias ip='ip -c'   # coloured output
```

With persistence enabled, add these to `/root/.bashrc` and they survive reboots.

## Terminal multiplexer

`screen` is usually available. For `tmux`, install via a Porteus module:

```bash
# Start a session
tmux new -s main

# Detach: Ctrl+B then D
# Reattach
tmux attach -t main
```

## Text editors

`vi` and `nano` are included. For a more capable editor, install `vim`, `emacs`, or `mcedit` (from Midnight Commander) via a Porteus module.
