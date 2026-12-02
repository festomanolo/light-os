# Light OS — VOLUMA Disk Manager

**VOLUMA** is the cross-platform filesystem and disk manager bundled with Light OS. It provides user-space drivers for filesystems that Linux does not support natively with full read/write capability.

## Installed files

| Path | Purpose |
|------|---------|
| `/usr/local/bin/voluma` | Main CLI/GUI launcher |
| `/usr/local/bin/voluma-helper` | Privileged block-device helper (runs as root over Unix socket) |
| `/usr/local/lib/voluma/libvoluma_ffi.so` | Rust FFI library with filesystem drivers |
| `/usr/share/applications/voluma.desktop` | Desktop entry |

## Supported filesystems

| Filesystem | Read | Write | Notes |
|------------|------|-------|-------|
| NTFS | ✅ | ✅ | User-space Rust driver |
| APFS | ✅ | ✅ | User-space Rust driver |
| HFS+ | ✅ | ✅ | User-space Rust driver |
| EXT2/3/4 | ✅ | ✅ | User-space Rust driver |
| FAT12/16/32 | ✅ | ✅ | User-space Rust driver |
| exFAT | ✅ | ✅ | User-space Rust driver |

## Features

**Copier** — Non-overwriting file copy. If the destination already has a file with the same name, VOLUMA renames the incoming file rather than silently overwriting it.

**Storage Lens** — Visual disk usage breakdown by directory and file type.

**Privileged helper** — Block device operations (mount, unmount, format) are delegated to `voluma-helper` over a Unix socket, so the main process never needs to run as root.

## Usage

```bash
# Launch the GUI
voluma

# Mount a disk image (CLI)
voluma mount /path/to/image.ntfs /mnt/point

# Copy files without overwriting
voluma copy /src/file.txt /dst/

# Disk usage breakdown
voluma lens /mnt/point
```

## Why VOLUMA on a live USB?

A live USB session frequently needs to access disks from other operating systems — NTFS volumes from Windows installs, APFS from macOS, and HFS+ from older Macs. The kernel's native NTFS-3g and lack of write support for APFS make a user-space alternative practical for a general-purpose live environment.

## Permissions

VOLUMA uses `voluma-helper` for privileged operations via Unix socket at `/run/voluma.sock`. The socket is created by `voluma-helper` on first launch. Regular users can interact with block devices through the helper without needing `sudo`.
