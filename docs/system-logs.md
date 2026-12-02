# Light OS — System Logs

## Kernel messages

```bash
# Recent kernel messages
dmesg | tail -50

# Follow in real time
dmesg -w

# Filter by severity (err, warn, info)
dmesg -l err,warn

# Messages since last boot
dmesg --since "1 hour ago"
```

## Systemd journal

```bash
# All logs
journalctl

# This boot only
journalctl -b

# Errors and above
journalctl -b -p err

# Follow live
journalctl -f

# From a specific service
journalctl -u NetworkManager
journalctl -u lightos-boot-watch

# Last 100 lines
journalctl -n 100
```

## Syslog

Traditional syslog is at `/var/log/syslog` or `/var/log/messages`:

```bash
tail -f /var/log/syslog
grep -i error /var/log/messages
```

## Application logs

| Application | Log location |
|-------------|-------------|
| NetworkManager | `journalctl -u NetworkManager` |
| OpenVPN | `journalctl -u openvpn` or `/var/log/openvpn.log` |
| Xorg | `~/.local/share/xorg/Xorg.0.log` |
| CUPS | `/var/log/cups/error_log` |

## Hardware-related messages

```bash
# USB device events
dmesg | grep -i usb

# Storage events
dmesg | grep -i "sd\|nvme\|sata"

# Network interface events
dmesg | grep -i "eth\|wlan\|eno\|wlp"

# Graphics
dmesg | grep -i "drm\|i915\|radeon\|nouveau"
```

## Log persistence

Logs are in RAM and lost on reboot unless persistence is enabled. With persistence, systemd journal writes to `/var/log/journal/` on the persistent partition.
