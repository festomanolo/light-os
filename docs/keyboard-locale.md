# Light OS — Keyboard Layout and Language

## Change the keyboard layout

### For this session

```bash
setxkbmap us                 # US
setxkbmap it                 # Italian
setxkbmap -layout us,de -option grp:alt_shift_toggle   # two layouts, Alt+Shift
setxkbmap -query             # show current settings
```

The graphical picker is `/opt/porteus-scripts/gtk-xkb-select`.

### At boot

Add the Porteus `kmap=` option to the kernel line (see
[Boot Options](boot-options.md)):

```
kmap=de
kmap=us,ru
```

### Inside the ISO

`lightos-iso-kmapchange.sh` writes a different default keyboard map into an
ISO or directly onto a stick, so every boot starts with your layout:

```bash
./lightos-iso-kmapchange.sh LightOS-v1.0-x86_64.iso it boot-it.iso
./lightos-iso-kmapchange.sh LightOS-v1.0-x86_64.iso it /dev/sdX --write-on-device
```

### Console (no X)

```bash
loadkeys it
```

## Language and locale

```bash
locale              # current settings
locale -a           # available locales
```

Set it for your user in `~/.bashrc` or `~/.xprofile`:

```bash
export LANG=it_IT.UTF-8
export LC_TIME=en_GB.UTF-8   # just dates in another format
```

Log out and back in for the desktop to pick it up. Translations for some
applications ship as separate language modules.

## Typing special characters

```bash
# Enable a Compose key (Right Alt), then e.g. Compose ' e → é
setxkbmap -option compose:ralt
```
