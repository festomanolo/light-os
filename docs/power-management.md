# Light OS — Power Management

## Suspend and resume

MATE includes standard suspend support:
- Close the laptop lid → suspend (default on most hardware)
- System → Shut Down → Suspend

From the terminal:
```bash
systemctl suspend
```

## Hibernate

Hibernate requires a swap partition or swap file large enough to hold the RAM contents. Since Light OS disables swap by default, hibernate is not configured out of the box.

To enable hibernate temporarily:
```bash
# Create a RAM-sized swap file
dd if=/dev/zero of=/tmp/swapfile bs=1M count=4096
chmod 600 /tmp/swapfile
mkswap /tmp/swapfile
swapon /tmp/swapfile

# Hibernate
systemctl hibernate
```

## Battery optimisation (ThinkPad)

Install the `tlp` Porteus module for automatic power optimisation:

```bash
# After installing the module and rebooting
tlp start
tlp-stat -s    # check status
```

TLP automatically sets power profiles for AC and battery, manages CPU governors, and handles USB power.

## CPU frequency scaling

```bash
# Check available governors
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors

# Set powersave on all cores
for cpu in /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor; do
    echo powersave > "$cpu"
done

# Set performance
for cpu in /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor; do
    echo performance > "$cpu"
done
```

## Screen backlight timeout

```bash
# Set screen blank after 5 minutes
xset s 300

# Disable screen blanking
xset s off
xset -dpms
```

## Check battery status

```bash
upower -i /org/freedesktop/UPower/devices/battery_BAT0
```
