# Light OS — Hardware Information

A quick reference for identifying hardware from the terminal.

## CPU

```bash
lscpu
cat /proc/cpuinfo | grep -E "model name|cpu MHz|cache size" | head -10
```

## RAM

```bash
free -h
dmidecode -t memory | grep -E "Size|Speed|Type" | grep -v "No Module"
```

## Disks and storage

```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,FSTYPE,MODEL
fdisk -l
hdparm -I /dev/sda | grep -E "Model|Serial|Capacity"
smartctl -a /dev/sda    # SMART health data (install smartmontools via module)
```

## Network interfaces

```bash
ip link show
ethtool eth0            # ethernet details
iwconfig wlan0          # Wi-Fi details
iw dev wlan0 link       # associated AP details
lshw -class network     # (install lshw via module)
```

## PCI devices

```bash
lspci
lspci -v | grep -A5 "VGA"           # graphics card
lspci -v | grep -A5 "Network"       # network cards
lspci -v | grep -A5 "Audio"         # sound cards
```

## USB devices

```bash
lsusb
lsusb -v | grep -E "idVendor|idProduct|iProduct" | head -40
```

## Firmware / BIOS

```bash
dmidecode -t bios
dmidecode -t system
```

## Graphics

```bash
# OpenGL renderer
glxinfo | grep -E "vendor|renderer|version" | head -10

# Direct rendering status
glxinfo | grep "direct rendering"

# Display resolution and modes
xrandr
```

## Sensors (temperature, fan)

```bash
# Install lm_sensors via module, then:
sensors-detect    # one-time setup
sensors           # read temperatures
```

## Full hardware summary

```bash
inxi -Fxz    # (install inxi via module for a complete summary)
```
