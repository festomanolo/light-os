# Light OS — Porteus Module System

Light OS uses the Porteus `.xzm` module system to extend the base system without modifying the read-only base layer.

## What is a module?

A `.xzm` file is a compressed SquashFS image. At boot, Porteus stacks it on top of the base filesystem using OverlayFS. From the user's perspective the files in the module appear as if they were always there.

## Where to put modules

Place `.xzm` files in the `porteus/modules/` directory on the data partition (EXT4 partition, second partition on the USB stick). They are loaded automatically at next boot.

```
/mnt/usb2/porteus/modules/
├── 001-core.xzm       ← base (do not touch)
├── 002-firmware.xzm   ← base firmware (do not touch)
└── remmina.xzm        ← your extra module
```

## Downloading modules

Use the included download helper:

```bash
bash lightos-xzm-download.sh
```

Or download directly from a Porteus mirror:

```
https://<mirror>/x86_64/current/modules/
```

## Transition module (Porteus 5.01 → 5.1)

Porteus 5.01 and 5.1 have some ABI differences. A transition module bridges the gap for older applications like **remmina** and **netsurf**:

- Download URL: [tinyurl.com/22r4jnf5](https://tinyurl.com/22r4jnf5)
- Supported since Light OS v0.3.6

Place it in `porteus/modules/` before booting.

## Creating your own module

On a running Porteus/Light OS system:

```bash
# Install software normally
installpkg /path/to/package.txz

# Then squash the new files into a module
dir2xzm /path/to/new/files mymodule.xzm
```

The `dir2xzm` utility is included in Porteus.

## Deactivating a module without removing it

Rename the file to add a `.off` suffix:

```bash
mv porteus/modules/remmina.xzm porteus/modules/remmina.xzm.off
```

It will be ignored at next boot.

## Module load order

Modules are loaded in alphabetical order. Prefix with numbers to control order:

```
001-core.xzm
002-firmware.xzm
010-extra-fonts.xzm
020-remmina.xzm
```

## Persistence vs modules

| | Persistence loop | Module (.xzm) |
|-|-----------------|---------------|
| Format | EXT4 loop file | SquashFS |
| Writable | Yes | No (read-only) |
| Loaded at | Runtime (overlay) | Boot |
| Use for | User files, settings | Installed software |
| Space limit | 128 MB (default) | Only USB free space |
