# Light OS — Desktop Customisation

## Themes

Change the GTK theme from System → Preferences → Appearance → Theme.

From the terminal:
```bash
# List available themes
ls /usr/share/themes/

# Apply a theme
gsettings set org.mate.interface gtk-theme "Clearlooks"
```

## Icons

```bash
# List available icon sets
ls /usr/share/icons/

# Apply an icon set
gsettings set org.mate.interface icon-theme "menta"
```

## Wallpaper

```bash
# Set a wallpaper
gsettings set org.mate.background picture-filename "/path/to/wallpaper.jpg"

# Set solid colour background
gsettings set org.mate.background color-shading-type solid
gsettings set org.mate.background primary-color "#1a1a2e"
gsettings set org.mate.background picture-options none
```

The default Light OS wallpaper is at `lightos-background.jpg` in the repo root.

## Panel customisation

Right-click the panel → Add to Panel / Properties.

Useful panel applets:
- System Monitor (CPU/RAM graph)
- Network Monitor
- CPU Frequency Scaling Monitor
- Clock (format: `%Y-%m-%d %H:%M`)

## Keyboard shortcuts

System → Preferences → Keyboard Shortcuts.

Common additions:
- `Super+T`: open terminal
- `Super+F`: open file manager
- `Print Screen`: screenshot

## Compositor (window effects)

Lightweight effects (shadows, transparency) via the MATE Compositor:
```bash
gsettings set org.mate.Marco.general compositing-manager true
```

Disable it on slow machines:
```bash
gsettings set org.mate.Marco.general compositing-manager false
```

## Saving customisations

With persistence enabled, all desktop settings are saved automatically in `~/.config/` and `~/.gconf/` on the persistent partition.
