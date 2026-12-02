# Light OS — Boot Options (Kernel Command Line)

These options are added to the kernel command line from the Syslinux boot menu. Press **Tab** on the highlighted entry to edit the line, then Enter to boot.

## Light OS specific options

| Option | Effect |
|--------|--------|
| `nounplug` | Disable the USB unplug watchdog and udev rule. The machine will not reboot when the stick is removed. |
| `novpn` | Skip OpenVPN autostart at boot. |
| `nokillswitch` | Skip the VPN kill switch at boot. Network is unrestricted. |

## Porteus standard options (also apply to Light OS)

| Option | Effect |
|--------|--------|
| `copy2ram` | Copy the entire system into RAM before booting. Slower start, but you can then remove the USB stick. Requires RAM ≥ ISO size + ~200 MB. |
| `noswap` | Disable swap (default in Light OS via `cmdline.txt`). |
| `nomodeset` | Disable kernel mode-setting. Use if the screen is blank after boot. |
| `iommu=pt` | Enable IOMMU in passthrough mode (default in Light OS via `cmdline.txt`). |
| `quiet` | Suppress most kernel boot messages (default in Light OS). |
| `debug` | Show verbose kernel boot messages. Opposite of `quiet`. |
| `ro` | Mount root read-only. |

## Combining options

Options are space-separated on the kernel line:

```
/boot/syslinux/../vmlinuz ... quiet noswap nounplug nokillswitch
```

## Persistent kernel options

To make options permanent (survive reboots), edit `cmdline.txt` in the root of the boot partition. Light OS reads this file and appends its contents to every boot entry.

Current defaults in `cmdline.txt`:
```
noswap iommu=pt
```

## Syslinux menu entries

The boot menu has two entries by default:

1. **Light OS** (default, 0.5 s timeout) — boots directly from the USB stick.
2. **Light OS (copy to RAM)** — copies to RAM first, then boots.

Both entries inherit options from `cmdline.txt`.
