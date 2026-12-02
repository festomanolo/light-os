# Light OS — Security Hardening

## Default security posture

Light OS ships with a reasonably secure default configuration:
- VPN kill switch (once a profile is imported)
- Internal disks not auto-mounted
- RAM wiped on USB unplug
- No SSH daemon running
- No printing service running

## Change the root password

The default root password (`toor`) is publicly known. Change it after first boot if the stick will be used for sensitive work:

```bash
passwd root
```

With persistence enabled, the new password survives reboots.

## Firewall (iptables)

The VPN kill switch sets up iptables rules automatically. For custom rules:

```bash
# View current rules
iptables -L -n -v

# Block all inbound connections except established
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -j DROP

# Save rules (if persistence is enabled)
iptables-save > /etc/iptables/rules.v4
```

## Disable unused services

Check what is running:
```bash
systemctl list-units --type=service --state=running
```

Disable any service you do not need:
```bash
systemctl disable --now <service-name>
```

## SSH hardening

If you enable SSH (see [Networking](networking.md)), harden it:

```bash
# /etc/ssh/sshd_config changes:
# PermitRootLogin no          # Disable root SSH login
# PasswordAuthentication no   # Key-only auth
# AllowUsers youruser         # Allowlist specific users
```

## USB device control

Block USB storage devices to prevent data exfiltration from the kiosk:
```bash
modprobe -r usb_storage    # unload the USB storage driver
echo 'blacklist usb_storage' >> /etc/modprobe.d/blacklist.conf
```

## Audit tools

```bash
# Check open ports
ss -tlnp

# Check SUID binaries (potential privilege escalation)
find / -perm /4000 -type f 2>/dev/null

# Check world-writable directories
find / -writable -type d 2>/dev/null | grep -v proc | grep -v sys
```
