# Changelog

All notable changes to Light OS are documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/). Versions follow [Semantic Versioning](https://semver.org/).

---

## [1.0.0] — 2026-12

### Added
- **VOLUMA** cross-platform filesystem and disk manager — native Linux x86_64 build with user-space Rust drivers for NTFS, APFS, HFS+, EXT2/3/4, FAT12/16/32, exFAT; non-overwriting file copy (Copier); Storage Lens; privileged block-device helper over Unix sockets.
- **OpenVPN pre-Wi-Fi kill switch** — `lightos-vpn-killswitch` enforces iptables/ip6tables firewall rules before any network interface comes up; `lightos-vpn-gui` desktop app for profile management.
- **NetworkManager dispatcher hook** — `00-lightos-vpn-killswitch` in `pre-up.d` arms the kill switch before Wi-Fi or Ethernet connects.
- **USB unplug watchdog** — `lightos-boot-watch` polls the boot device using shell builtins; `99-lightos-usb-unplug.rules` udev rule as a second independent mechanism.
- Hybrid ISO: boots on both legacy BIOS (Syslinux/MBR) and UEFI (Syslinux EFI).
- Light OS rebranding: custom logo, boot screen, wallpaper, and desktop identity.

### Changed
- Boot menu timeout reduced to 0.5 s; default entry boots directly from USB without copying to RAM.
- Kernel runs quiet by default.
- Internal disks set to `noauto` — the PC's own storage is never touched during a live session.
- `noswap` and IOMMU passthrough set by default in `cmdline.txt`.

### Fixed
- Parallel boot: networking, D-Bus, logger, ACPI, and services start as concurrent background jobs instead of sequentially.

---

## [0.3.6] — 2026-11

### Added
- Support for the v5.01-to-v5.1 Porteus transition module.
- Mirror selection script (`lightos-mirror-selection.sh`) to find the fastest download source.
- PorteuX wrapper script (`lightos-porteux-usb-install.sh`).
- ISO on-the-fly keymap patching script (`lightos-iso-kmapchange.sh`).

### Changed
- Installer scripts now support the transitional Porteus module for legacy applications (remmina, netsurf).

---

## [0.3.x] — 2026-10 / 2026-11

### Changed
- USB stick creation time reduced to ~30 seconds (128 MB persistence).
- EFI boot partition size set to 16 MB (4 MB free with Porteus 5.01).

### Added
- `DEVEL_ZEROING=1` mode for rapid development iteration.
- `nounplug`, `novpn`, `nokillswitch` kernel cmdline options.

---

## [0.2.x] — 2025

### Added
- Initial network installer (`lightos-net-install.sh`).
- In-memory installer (`lightos-mem-install.sh`).
- 128 MB persistence loop file; EXT4 lazy-init kiosk mode.
- Reported compatible with PorteuX (not officially supported).

---

*Versions prior to 0.2.0 were internal development iterations of the upstream scripts by Roberto A. Foglietta.*
