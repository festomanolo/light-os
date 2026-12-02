# Light OS — Accessibility

## Font scaling

Increase the global font size from the MATE desktop settings:
- System → Preferences → Appearance → Fonts
- Or via command line: `gsettings set org.gnome.desktop.interface text-scaling-factor 1.5`

## High-contrast theme

Enable from MATE's Appearance settings, or:
```bash
gsettings set org.mate.interface gtk-theme HighContrast
gsettings set org.mate.interface icon-theme HighContrast
```

## Screen magnifier

MATE includes a magnifier:
```bash
# Start magnifier
magnifier &

# Or use xmag for a quick zoom
xmag -mag 2
```

## Screen reader

Install Orca via a Porteus module. Once installed:
```bash
orca &
```

Orca works with GTK applications. For terminal accessibility, increase the font size in the terminal preferences.

## Keyboard navigation

MATE is fully keyboard-navigable:
- `Alt+F2`: application launcher
- `Alt+F1`: applications menu
- `Super+D`: show desktop
- `Alt+Tab`: window switcher
- `F10`: menu bar in most GTK apps

## Sticky keys and other input aids

Enable from MATE:
System → Preferences → Keyboard → Accessibility tab.

Or:
```bash
# Enable sticky keys
gsettings set org.gnome.desktop.a11y.keyboard stickykeys-enable true

# Enable slow keys
gsettings set org.gnome.desktop.a11y.keyboard slowkeys-enable true
```

## Display scaling for HiDPI screens

MATE 1.x has limited HiDPI support. For 2x scaling:
```bash
gsettings set org.mate.desktop.interface window-scaling-factor 2
xrandr --dpi 192
```

For fractional scaling, use `xrandr`:
```bash
xrandr --output HDMI-1 --scale 0.75x0.75
```
