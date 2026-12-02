# Light OS Glossary

| Term | Definition |
|------|-----------|
| **Live USB** | A bootable USB stick that runs an OS entirely from the stick, without installing to the machine's internal storage. |
| **Persistence** | A mechanism to save session data across reboots on a live USB. Light OS uses a 128 MB EXT4 loop file. |
| **EXT4 install** | A full installation onto a USB stick or drive, as opposed to the live/overlay approach. |
| **Porteus module (.xzm)** | A compressed SquashFS image stacked on top of the base system at boot using OverlayFS. |
| **Kill switch** | A firewall policy that blocks all non-VPN internet traffic. Prevents IP leaks if the VPN drops or hasn't connected yet. |
| **copy2ram** | Boot mode where the entire system image is copied to RAM before the desktop starts. Frees the USB port. |
| **IOMMU passthrough** | IOMMU mode that reduces DMA remapping overhead. Enabled by default via the iommu=pt kernel parameter. |
| **initrd** | Initial RAM disk: a temporary root filesystem loaded at boot before the real root is mounted. |
| **Syslinux** | The bootloader used by Light OS for both BIOS/MBR and UEFI boot. |
| **OverlayFS** | Linux kernel filesystem that layers multiple directories into a unified view. Used by Porteus to stack modules. |
| **Loop file** | A regular file used as a block device. The persistence data is stored in an EXT4 loop file on the VFAT partition. |
| **VOLUMA** | Light OS's bundled cross-platform disk and filesystem manager with user-space Rust drivers. |
| **toor** | The default root password (root reversed). |
| **noswap** | Kernel parameter (default in Light OS) that disables swap to prevent USB write wear and performance degradation. |
| **DEVEL_ZEROING** | Environment variable that causes the installer to zero the EXT4 partitions immediately after creation, for benchmarking. |

