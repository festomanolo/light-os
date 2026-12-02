# Light OS — Networking

## Overview

Networking in Light OS is managed by **NetworkManager** with **wpa_supplicant** for Wi-Fi. The stack is fully configured at boot — there is no need to run `nmtui` or `nmcli` manually in most cases.

## Wi-Fi

NetworkManager scans and connects automatically if a known network is in range. For first-time connections:

```bash
# List available networks
nmcli device wifi list

# Connect to a network
nmcli device wifi connect "NetworkName" password "yourpassword"

# Check connection status
nmcli
```

NetworkManager stores the profile in `/etc/NetworkManager/system-connections/` on the persistent partition (if persistence is enabled).

## Ethernet

Plug in and it connects automatically via DHCP. For static IP:

```bash
nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses "192.168.1.100/24" \
  ipv4.gateway "192.168.1.1" \
  ipv4.dns "1.1.1.1"
nmcli connection up "Wired connection 1"
```

## Bluetooth

BlueZ is running. Use `bluetoothctl` to pair devices:

```bash
bluetoothctl
> power on
> scan on
> pair AA:BB:CC:DD:EE:FF
> connect AA:BB:CC:DD:EE:FF
```

## DNS

By default, NetworkManager uses the DNS servers provided by DHCP. To set a custom DNS resolver globally:

```bash
nmcli connection modify "your-connection" ipv4.dns "1.1.1.1 9.9.9.9"
nmcli connection up "your-connection"
```

When the VPN kill switch is active, DNS from the unencrypted interface is blocked. DNS goes through the VPN tunnel only.

## Network diagnostics

```bash
ip addr                    # interface addresses
ip route                   # routing table
nmcli                      # all connections and status
ping -c 3 1.1.1.1          # basic connectivity (bypasses DNS)
ping -c 3 one.one.one.one  # DNS resolution test
ss -tupn                   # open sockets and their processes
```

## Sharing internet from a phone (USB tethering)

Plug in an Android phone with USB tethering enabled. NetworkManager recognises it as a USB ethernet device and connects automatically via DHCP.

## Offline / air-gapped use

Add `nokillswitch` to the kernel command line and do not configure a VPN. NetworkManager will still manage interfaces normally, but no kill switch rules will be loaded.
