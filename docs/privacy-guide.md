# Light OS — Privacy Guide

Light OS is designed to leave no trace. This page explains the mechanisms, their limits, and how to maximise privacy.

## What Light OS does by default

| Mechanism | What it protects |
|-----------|-----------------|
| RAM-only session | No writes to the host's internal disks |
| USB unplug → RAM wipe | Session data cleared from RAM on unplug |
| VPN kill switch | Prevents IP leaks before the VPN tunnel is up |
| `noswap` default | No session data swapped to any disk |
| Internal disks `noauto` | Host storage never auto-mounted |

## What Light OS does NOT do

- It does not encrypt the USB stick itself. Anyone who gets the stick can read the persistence data.
- It does not wipe RAM cryptographically. A cold-boot attack is theoretically possible.
- It does not prevent the host from logging boot events (BIOS/UEFI logs, TPM event log).
- It does not anonymise traffic on its own — it only prevents leaks *before* the VPN connects.

## Threat model recommendations

### Scenario: Shared/borrowed computer, no sensitive data

- Use LIVE (no persistence). No `.ovpn` needed.
- Unplug the stick to end the session.

### Scenario: Personal carry-around system, some personal files

- Use LIVE with persistence.
- Import a VPN profile to arm the kill switch.
- Encrypt sensitive files inside the session with `gpg` or `age`.

### Scenario: High-risk work (journalism, activism)

- Use LIVE (no persistence) on a dedicated machine you control.
- Use a VPN or Tor inside the session.
- Consider full-disk encryption if using EXT4 install mode (not configured by default — set up LUKS manually).
- Use [Tails OS](https://tails.boum.org/) if you need memory forensics protection — Tails actively wipes RAM on shutdown.

## Encrypting the persistence partition

The 128 MB persistence loop file is on an unencrypted EXT4 partition. To encrypt it manually:

```bash
# From a running live session, unmount the data partition first
# Then set up LUKS on the partition (data loss)
cryptsetup luksFormat /dev/sdX2
cryptsetup open /dev/sdX2 lightos_crypt
mkfs.ext4 /dev/mapper/lightos_crypt
```

This is not automated — it requires manual setup and is not officially supported.

## VPN

See the [VPN Kill Switch](vpn-killswitch.md) guide for full details. Summary:

- The kill switch blocks all non-VPN traffic before any interface connects.
- It activates automatically once a `.ovpn` profile is imported.
- VPN server hostnames are resolved once at import time, so DNS does not leak even while the tunnel is starting.

## Network fingerprinting

Light OS uses standard NetworkManager and a default hostname. If network fingerprinting is a concern:

```bash
# Change hostname for this session
hostnamectl set-hostname anonymous

# Randomise MAC address for a specific interface
ip link set wlan0 address $(openssl rand -hex 6 | sed 's/\(..\)/\1:/g; s/.$//')
```

NetworkManager can be configured to randomise MAC addresses automatically — this is not the default.
