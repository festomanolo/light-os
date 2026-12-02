# Light OS — Troubleshooting

## USB stick does not appear in boot menu

- Make sure USB boot is enabled in your firmware (BIOS/UEFI setup, usually F2/F12/Del at power-on).
- Secure Boot must be **off** — the Syslinux EFI loader is not signed.
- Some USB 2.0 sticks only support legacy BIOS boot, not UEFI. Try switching the firmware to Legacy/CSM mode.
- Try a different USB port (front-panel ports are sometimes unreliable at boot).

## System boots but hangs at a black screen

- Wait 30 seconds — the first EXT4 boot finalises the filesystem in the background, which can cause brief I/O stalls.
- If it hangs indefinitely, add `nomodeset` to the kernel command line from the boot menu (press Tab on the highlighted entry in Syslinux).

## Wi-Fi is not connecting

NetworkManager should handle Wi-Fi automatically. If it doesn't:

```bash
nmcli device status          # check if wlan0/wlp* appears
nmcli radio wifi on          # make sure Wi-Fi radio is not soft-blocked
nmcli device wifi list       # scan for networks
nmcli device wifi connect "SSID" password "yourpassword"
```

If the interface does not appear at all, check `dmesg | grep -i firmware` — the driver may need firmware files not included in the base ISO.

## VPN kill switch is blocking all traffic

This is expected behaviour on a fresh system without an OpenVPN profile. Options:

1. **Import a profile**: `lightos-vpn-killswitch import /path/to/config.ovpn`
2. **Disable at boot**: add `nokillswitch` to the kernel command line.
3. **Disable from the running system**: `lightos-vpn-killswitch disable`

## USB unplug does not reboot the machine

- Check that `nounplug` is not in the kernel cmdline: `cat /proc/cmdline`
- Check the watchdog service: `systemctl status lightos-boot-watch`
- Check the udev rule: `cat /etc/udev/rules.d/99-lightos-usb-unplug.rules`

## Script fails: "SHA256 checksum files missing or zeroed"

Porteus mirrors have occasionally published zeroed `sha256sums.txt` files (see the README for the March 2025 incident). Try:

1. Run `bash lightos-mirror-selection.sh` to find a working mirror.
2. Pass a different mirror URL explicitly to `lightos-net-install.sh`.
3. If all mirrors are affected, download the ISO manually from [porteus.org](https://porteus.org) and use `lightos-usb-install.sh` with the local file.

## First EXT4 boot is very slow

This is normal. `mkfs.ext4` uses lazy initialisation by default, so the inode table is zeroed in the background during the first boot. Use `iotop` to see `kworker` threads finishing the job. Subsequent boots are fast.

## `dd` write is slower than expected

- Check the USB stick's rated write speed — USB 2.0 sticks are typically 10–30 MB/s write.
- Use `conv=fsync` to get accurate timing (without it, the command returns before data is flushed).
- Compare with the benchmarks in the README (Samsung FIT Plus 64GB on USB 3.1 as reference).

## Logs and diagnostics

```bash
dmesg | tail -50              # kernel messages
journalctl -b -p err          # boot errors
systemctl --failed            # any failed units
nmcli                         # network state
iptables -L -n -v             # firewall rules (kill switch state)
```
