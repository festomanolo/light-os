# Light OS — Display Configuration

## Detecting displays

```bash
xrandr
```

Lists all connected outputs with their supported resolutions and current mode.

## Setting resolution

```bash
xrandr --output HDMI-1 --mode 1920x1080 --rate 60
```

## Multi-monitor (extend desktop)

```bash
# Extend to the right
xrandr --output LVDS-1 --auto --output HDMI-1 --auto --right-of LVDS-1

# Mirror displays
xrandr --output LVDS-1 --auto --output HDMI-1 --same-as LVDS-1
```

## DVI to VGA adapters at 1280x1024

The `.xprofile` included in Light OS sets up a custom mode for DVI-to-VGA adapters:

```bash
# Manual equivalent
cvt 1280 1024 60
# Use the Modeline output from cvt:
xrandr --newmode "1280x1024_60.00" ...
xrandr --addmode VGA-1 "1280x1024_60.00"
xrandr --output VGA-1 --mode "1280x1024_60.00"
```

## Projectors

Projectors typically appear as VGA-1 or HDMI-1. If the projector is not detected:

```bash
# Force detection
xrandr --auto
```

For presentations, mirror the display:
```bash
xrandr --output LVDS-1 --auto --output VGA-1 --same-as LVDS-1 --auto
```

## Brightness

```bash
# Software brightness (works without hardware driver)
xrandr --output LVDS-1 --brightness 0.7

# Hardware brightness (requires acpi_backlight support)
echo 50 > /sys/class/backlight/intel_backlight/brightness
```

## Troubleshooting blank screen on boot

Add `nomodeset` to the kernel command line to disable kernel mode-setting. This uses a generic VESA driver instead of the native GPU driver. Performance is reduced but the display will work.
