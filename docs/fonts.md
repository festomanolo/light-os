# Light OS — Fonts

## Installed fonts

Light OS ships with the standard Porteus font set. Check what is installed:

```bash
fc-list | sort
```

## Installing additional fonts

**Method 1: User fonts (no root needed)**
```bash
mkdir -p ~/.fonts
cp /path/to/font.ttf ~/.fonts/
fc-cache -fv ~/.fonts
```

**Method 2: System-wide (root)**
```bash
cp /path/to/font.ttf /usr/share/fonts/TTF/
fc-cache -fv
```

**Method 3: Via Porteus module**
Install a module containing fonts. The fonts are available immediately after the module is activated.

## Font management GUI

Install `font-manager` via a Porteus module for a graphical font viewer and manager.

## Checking font availability

```bash
# Find fonts matching a name
fc-list | grep -i "DejaVu"

# Show font details
fc-query /path/to/font.ttf
```

## Rendering quality

Enable subpixel rendering and hinting for sharper fonts on LCD screens:

```bash
# /etc/fonts/local.conf (create if missing)
cat > /etc/fonts/local.conf << 'CONF'
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>
  <match target="font">
    <edit name="antialias" mode="assign"><bool>true</bool></edit>
    <edit name="hinting" mode="assign"><bool>true</bool></edit>
    <edit name="hintstyle" mode="assign"><const>hintslight</const></edit>
    <edit name="rgba" mode="assign"><const>rgb</const></edit>
    <edit name="lcdfilter" mode="assign"><const>lcddefault</const></edit>
  </match>
</fontconfig>
CONF
fc-cache -fv
```

Log out and back in for the changes to take effect.

## Monospace fonts for the terminal

Good terminal fonts available as free downloads:
- JetBrains Mono
- Fira Code (ligature support)
- Hack
- Inconsolata

Download the TTF/OTF files and install to `~/.fonts` as above.
