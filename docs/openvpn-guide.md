# Light OS — OpenVPN Guide

Light OS bundles the [OpenVPN](https://github.com/openvpn/openvpn) source repository and ships a pre-built `openvpn` binary for use with the kill switch.

## Importing a VPN profile

```bash
lightos-vpn-killswitch import /path/to/config.ovpn
```

This:
1. Copies the profile to `/etc/openvpn/client.conf`
2. Resolves VPN server hostnames to IPs and writes them to `killswitch.conf`
3. Arms the kill switch (blocks all non-VPN traffic)

## Connecting and disconnecting

```bash
lightos-vpn-killswitch connect       # start VPN + arm kill switch
lightos-vpn-killswitch disconnect    # stop VPN (kill switch stays armed)
lightos-vpn-killswitch status        # show current state
```

## Using the GUI

```bash
lightos-vpn-gui
```

The GUI provides the same connect/disconnect/import actions with a status indicator and log view.

## Using OpenVPN directly

If you prefer to use `openvpn` directly without the kill switch wrapper:

```bash
sudo openvpn --config /path/to/config.ovpn --daemon
```

This bypasses the kill switch. Use `nokillswitch` on the kernel command line or `lightos-vpn-killswitch disable` to prevent traffic blocking.

## Profile format

Standard `.ovpn` files work. If your provider gives you separate `.crt`, `.key`, and `.ca` files, embed them inline:

```
<ca>
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----
</ca>
<cert>
...
</cert>
<key>
...
</key>
```

Or reference them with `ca`, `cert`, `key` directives pointing to absolute paths.

## DNS with OpenVPN

If your `.ovpn` file includes `push "dhcp-option DNS ..."` from the server, NetworkManager's OpenVPN plugin handles DNS automatically. If not, add to your profile:

```
script-security 2
up /etc/openvpn/update-resolv-conf
down /etc/openvpn/update-resolv-conf
```

## Multiple profiles

The kill switch currently supports one active profile. To switch profiles:

```bash
lightos-vpn-killswitch disconnect
lightos-vpn-killswitch import /path/to/other-config.ovpn
lightos-vpn-killswitch connect
```
