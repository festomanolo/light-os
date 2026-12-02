# Light OS — Date, Time and Time Zone

## Show the time

```bash
date
date -u                     # UTC
date '+%F %T %Z'            # 2026-12-03 14:05:00 EAT
hwclock --show              # hardware (BIOS) clock
```

## Time zone

```bash
# Pick from the list
ls /usr/share/zoneinfo/
ls /usr/share/zoneinfo/Africa/

# Set it system-wide (as root)
ln -sf /usr/share/zoneinfo/Africa/Dar_es_Salaam /etc/localtime

# Or just for one shell
TZ=Europe/Rome date
```

Slackware also ships `timeconfig`, an interactive menu for the same job.

In a LIVE session the change is lost at reboot; use [persistence](persistence.md)
or add the Porteus `timezone=` option to the boot line, e.g.
`timezone=Africa/Dar_es_Salaam`.

## Hardware clock: UTC or local time

Linux expects the BIOS clock in UTC. Windows uses local time. On a machine
that dual-boots Windows the clock will look wrong by a few hours. Either tell
Light OS the clock is local:

```bash
hwclock --systohc --localtime
```

or set Windows to UTC. Add the `utc` boot option if your BIOS clock is UTC.

## Setting the time by hand

```bash
date -s '2026-12-03 14:05:00'
hwclock --systohc           # copy system time to the BIOS clock
```

## Network time

```bash
# One-shot sync
ntpdate pool.ntp.org

# Or keep it in sync with the NTP daemon
/etc/rc.d/rc.ntpd start
```

If the VPN [kill switch](vpn-killswitch.md) is active, NTP traffic is blocked
until the tunnel is up. A wrong clock can make TLS and VPN handshakes fail,
so set the time manually first if the connection never comes up.
