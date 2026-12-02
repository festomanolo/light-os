# Light OS — VPN Kill Switch

Light OS enforces an **iptables/ip6tables kill switch** that blocks all non-VPN internet traffic before any network interface comes up. This prevents IP leaks during the window between Wi-Fi association and VPN tunnel establishment.

## How it works

1. At boot, `lightos-vpn-killswitch` runs and sets up two iptables chains: `LIGHTOS_KS_OUT` (outbound) and `LIGHTOS_KS_IN` (inbound).
2. The NetworkManager dispatcher hook (`/etc/NetworkManager/dispatcher.d/pre-up.d/00-lightos-vpn-killswitch`) re-arms the rules before each network interface connects.
3. Only the following traffic is permitted without a VPN:
   - Loopback (`lo`)
   - DHCP negotiation (UDP 67:68 / 546:547) so the interface can get an IP
   - Whitelisted OpenVPN server endpoints (resolved to IPs once at import time)
   - Traffic inside the active `tun+`/`tap+` tunnel

## Default behaviour

| Condition | Kill switch state |
|-----------|------------------|
| Fresh install, no VPN profile | **Off** (network is open) |
| After importing a `.ovpn` profile | **On** |
| `KILLSWITCH_REQUIRE_PROFILE=0` in `killswitch.conf` | **Always on** |

## Managing the kill switch

### CLI

```bash
# Check current state
lightos-vpn-killswitch status

# Connect (arms kill switch + starts VPN)
lightos-vpn-killswitch connect

# Disconnect (drops VPN, keeps kill switch armed)
lightos-vpn-killswitch disconnect

# Import a profile (also arms the kill switch)
lightos-vpn-killswitch import /path/to/config.ovpn

# Temporarily disable
lightos-vpn-killswitch disable

# Re-enable
lightos-vpn-killswitch enable
```

### GUI

Launch **Light OS VPN & Kill Switch** from the application menu, or run:
```bash
lightos-vpn-gui
```

### Kernel cmdline options

Add these to the boot menu entry (press Tab in Syslinux) to disable at boot:

| Option | Effect |
|--------|--------|
| `novpn` | Skip VPN autostart |
| `nokillswitch` | Skip kill switch at boot |

## Configuration

`/etc/openvpn/killswitch.conf`:

```bash
# Set to 0 to always enforce the kill switch even without a profile
KILLSWITCH_REQUIRE_PROFILE=1

# Space-separated list of VPN server IPs (populated automatically on import)
LIGHTOS_VPN_REMOTES=""
```

## DNS leak prevention

By default, DNS queries inside the VPN tunnel go through the VPN's DNS server. The kill switch blocks DNS on the unencrypted interface once a profile is active. If you use a custom DNS resolver, add its IP to `LIGHTOS_VPN_REMOTES` in `killswitch.conf`.

## Verifying the kill switch is active

```bash
iptables -L LIGHTOS_KS_OUT -n -v
ip6tables -L LIGHTOS_KS_OUT -n -v
```

Both chains should show DROP rules for non-whitelisted destinations.
