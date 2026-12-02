# Light OS — Firewall

Light OS uses `iptables` (IPv4) and `ip6tables` (IPv6) for firewall rules. The VPN kill switch configures its own chains; this guide covers manual firewall management alongside or independent of the kill switch.

## Viewing current rules

```bash
iptables -L -n -v              # all IPv4 rules with packet counts
iptables -L -n -v -t nat       # NAT table
ip6tables -L -n -v             # IPv6 rules
```

## Basic patterns

**Allow established connections, block everything else inbound:**
```bash
iptables -F INPUT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -j DROP
```

**Allow SSH inbound:**
```bash
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

**Block a specific IP:**
```bash
iptables -A INPUT -s 203.0.113.42 -j DROP
```

**Allow ping:**
```bash
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT
```

## Saving and restoring rules

```bash
# Save current rules
iptables-save > /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6

# Restore
iptables-restore < /etc/iptables/rules.v4
ip6tables-restore < /etc/iptables/rules.v6
```

## Flushing all rules (open firewall)

```bash
iptables -F
iptables -X
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
```

**Note:** this also removes the VPN kill switch rules. Run `lightos-vpn-killswitch enable` to re-arm them.

## Relationship with the VPN kill switch

The kill switch creates two chains: `LIGHTOS_KS_OUT` and `LIGHTOS_KS_IN`. Manual iptables rules coexist with these chains. If you flush all rules (`iptables -F`), the kill switch chains are removed — run `lightos-vpn-killswitch enable` to restore them.

## UFW (simpler frontend)

Install `ufw` via a Porteus module for a simpler interface:

```bash
ufw enable
ufw allow ssh
ufw deny from 203.0.113.42
ufw status verbose
```
