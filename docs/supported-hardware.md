# Light OS — Supported Hardware

Light OS inherits hardware support from [Porteus](https://porteus.org) (Slackware base) and ships additional firmware and drivers for common plug-and-play scenarios.

## CPUs

Any x86_64 CPU. No minimum speed requirement for the base system; 1 GHz or faster is recommended for a usable desktop.

## RAM

Minimum: 512 MB (text-mode/emergency use).  
Recommended: 1 GB or more for a comfortable MATE desktop session.  
The "copy to RAM" boot option requires RAM ≥ ISO size + ~200 MB headroom.

## Storage (boot device)

Any USB 2.0 or 3.x stick of 2 GB or larger. Tested references:

| Device | Bus | Write speed | Notes |
|--------|-----|-------------|-------|
| Samsung FIT Plus 64 GB | USB 3.1 | ~200 MB/s | Primary test device |
| SanDisk Cruzer Fit 32 GB | USB 2.0 | ~25 MB/s | Demonstrated on ThinkPad X220 |
| Generic Temu 64 GB | USB 2.0 | ~8 MB/s | Minimum viable (slow first boot) |

SD cards via PCIe reader (e.g. ThinkPad X220 internal reader) work for running the system but cannot be used as the primary boot device without a secondary bootloader — see the README for details.

## Graphics

The Mesa stack covers Intel (i915), AMD/ATI (radeon, amdgpu), and NVIDIA (nouveau) GPUs. Proprietary NVIDIA drivers are not included.

## Networking

- **Wi-Fi**: Intel iwlwifi, Realtek RTL8188/RTL8192, Atheros ath9k included. Broadcom requires the `broadcom-sta` module (not shipped by default).
- **Ethernet**: Most PCI/USB NICs supported via kernel drivers.
- **Bluetooth**: BlueZ + btusb.

## USB peripherals

- Mass storage (auto-mounted via udisks2/gvfs)
- MTP phones
- USB audio (PulseAudio)
- Webcams (uvcvideo / V4L2)
- USB Wi-Fi dongles based on RTL8188 (good choice for kiosk setups)

## Tested machines

| Machine | CPU | RAM | Boot bus | Notes |
|---------|-----|-----|----------|-------|
| ThinkPad X220 | Intel Core i5/i7 2nd gen | 4–16 GB | USB 2.0 | Primary development target |
| Generic x86_64 desktop | Various | 4+ GB | USB 3.0 | Tested in QEMU (SeaBIOS + EDK2/OVMF) |

## Not supported

- 32-bit (i386/i686) CPUs — x86_64 only
- ARM / RISC-V
- Secure Boot (Syslinux EFI loader is unsigned)
- CUPS / printing (not started by default)
