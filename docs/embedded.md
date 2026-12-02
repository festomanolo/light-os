# Light OS — Embedded and Kiosk Hardware

This page covers using Light OS concepts on low-power and embedded hardware, and alternatives for use cases where Light OS itself may not be the right fit.

## Light OS on old x86_64 hardware

Light OS targets x86_64 and runs well on hardware as old as the ThinkPad X220 (2011, Intel Sandy Bridge). Any x86_64 machine with 512 MB RAM or more can boot it.

Practical older machines:

| Machine | Min RAM | USB gen | Notes |
|---------|---------|---------|-------|
| ThinkPad X220 | 4 GB (ship) | USB 2.0 | Primary dev target; PCIe SD reader |
| ThinkPad X201 | 4 GB | USB 2.0 | Internal SD reader is USB-limited |
| Any Sandy/Ivy Bridge laptop | 2 GB | USB 2.0–3.0 | Generally plug-and-play |

## On-demand USB builder concept

The README describes a kiosk concept: a minimal OS running on old hardware serves a web form, the user configures the USB parameters, and the system downloads and writes the stick. Required components:

1. **Host OS**: [TinyCore Linux](http://tinycorelinux.net/) — boots in ~15 seconds, runs entirely in RAM.
2. **Browser**: [Dillo](https://dillo-browser.github.io/) — lightweight enough for a kiosk HTML form.
3. **Wi-Fi**: RTL8188-based USB dongle — almost universally supported by Linux, $2–3.
4. **Target USB stick**: 2 GB minimum, USB 2.0 or better.

Total hardware cost for a kiosk builder: ~$15 (Wi-Fi dongle + USB stick + postal stamp).

## TinyCore vs Light OS

| | Light OS | TinyCore |
|-|----------|---------|
| Architecture | x86_64 | x86, x86_64, ARM |
| RAM requirement | 512 MB min | 64 MB min |
| Use case | Live desktop, privacy, rescue | Embedded, kiosk, minimal server |
| Persistence | Loop file or EXT4 | Extension files (.tcz) |
| Desktop | MATE (full) | FLTK (minimal) |

For embedded work, consider [TinyCore Editor](https://github.com/robang74/tinycore-editor) for building custom TinyCore images.

## USB hardware for embedded / kiosk setups

**RTL8188-based Wi-Fi dongles** are the recommended choice for kiosk Wi-Fi:
- Universally supported (in-kernel driver, no firmware needed)
- Low power consumption
- Available for $2–3

**ExpressCard/54 to USB 3.0 adapter**: on laptops with an EC/54 slot (e.g. ThinkPad X220), this provides USB 3.0 bandwidth (~250 MB/s) over the PCIe bus without the USB bus bottleneck. Requires an external power source for high-current devices.

**SATA SSD + USB 3.x to SATA adapter** ($4): fastest storage option for a "permanent live" setup. 3–4× faster than a USB stick at a lower cost per GB.

## Network boot alternative

For environments where USB is impractical, Light OS scripts can feed a PXE/network boot setup. The kernel + initrd can be served via TFTP; the persistent data can be on a network share. This is not an officially supported configuration, but the scripts support fetching the ISO over HTTP (`lightos-net-install.sh`).
