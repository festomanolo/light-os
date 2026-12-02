# Light OS — Developer Guide

## Project structure

```
light-os/
├── lightos-usb-install.sh      Main USB installer
├── lightos-net-install.sh      Network installer (downloads ISO + scripts)
├── lightos-mem-install.sh      In-memory installer
├── lightos-mirror-selection.sh Mirror benchmark/selection
├── lightos-iso-kmapchange.sh   On-the-fly ISO keymap patch
├── lightos-porteux-usb-install.sh  PorteuX wrapper
├── lightos-xzm-download.sh     Module downloader
├── cmdline.txt                 Default kernel parameters
├── initrd/                     Patched initrd files
├── efiboot/                    EFI boot assets (Syslinux)
├── branding/                   Light OS logos and wallpaper
├── openvpn/                    OpenVPN source (bundled)
├── docs/                       User documentation
└── .github/                    GitHub workflows, templates, labels
```

## Testing installer scripts

**Never test on a machine where you cannot afford to lose the USB stick contents.**

Recommended test workflow:

1. Boot Porteus in RAM-only (copy2ram) mode on the test machine.
2. Download the scripts from the repo.
3. Run against a spare USB stick:

```bash
DEVEL=1 bash lightos-usb-install.sh LightOS-v1.0-x86_64.iso /dev/sdX
```

`DEVEL=1` enables verbose output and skips some destructive steps.

## Benchmarking install performance

```bash
# Reset the stick for a clean benchmark
DEVEL_ZEROING=1 sudo bash lightos-usb-install.sh LightOS-v1.0-x86_64.iso /dev/sdX

# Then measure a fresh install
time sudo bash lightos-usb-install.sh LightOS-v1.0-x86_64.iso /dev/sdX
```

Wait for `iotop` to show no EXT4 finalisation threads before measuring boot time.

## Shell script conventions

- Target `bash` (bashisms are intentional)
- `set -euo pipefail` at the top of new scripts
- Quote all variable expansions: `"$var"`
- `local` variables inside functions
- Conventional Commits for commit messages
- Run `bash -n script.sh` for a syntax check before committing

## CI

The ShellCheck workflow runs on all `.sh` files on push and PR. Fix any warnings before merging.

## Branching model

- `main` is the stable branch
- Feature branches: `feat/<name>`
- Docs branches: `docs/<name>`
- Fix branches: `fix/<name>`
- Each branch → one PR → merge to main

## Creating a release

1. Update `CHANGELOG.md` with the new version section.
2. Commit and merge.
3. Tag: `git tag vX.Y.Z && git push fork vX.Y.Z`
4. The release workflow creates a GitHub Release automatically.
