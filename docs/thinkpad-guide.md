# Light OS on ThinkPad

ThinkPads are the primary development and test target for Light OS. This page covers model-specific notes.

## ThinkPad X220 (primary target)

Released April 2011. Sandy Bridge (2nd gen Core i5/i7). Still widely available for under $100.

| Feature | Status |
|---------|--------|
| Legacy BIOS boot from USB | ✅ Works |
| UEFI boot from USB | ✅ Works (disable Secure Boot) |
| Wi-Fi (Intel 6205) | ✅ Works (iwlwifi, firmware included) |
| Ethernet (Intel 82579) | ✅ Works |
| Bluetooth | ✅ Works (btusb) |
| Webcam | ✅ Works (uvcvideo) |
| TrackPoint + touchpad | ✅ Works (libinput) |
| ThinkLight | ✅ Works |
| SD card reader | ⚠️ PCIe-attached, not a boot device by default |
| ExpressCard/54 | ✅ PCIe slot — USB 3.0 adapter gives full USB 3.0 speed |
| RAM | Up to 16 GB DDR3 (spec says 8 GB, but 16 GB works) |
| USB 3.0 | Only on i7-2620M models |

**Boot recommendation**: use the USB 2.0 port (left side, bottom). The dock connector USB ports are reliable too.

**BIOS settings for best compatibility**:
- Secure Boot: Off (or not applicable — X220 uses a legacy BIOS/EFI hybrid)
- USB boot: Enabled
- USB 3.0 mode: Auto

## ThinkPad X201

Similar to X220 but older (Arrandale, 1st gen Core). Notes:

- Internal SD card reader is **USB-attached** (not PCIe), so limited to USB 2.0 bandwidth.
- No USB 3.0 on most models.
- 8 GB RAM maximum (and it usually ships with 4 GB).
- Light OS runs fine but USB 2.0 means slower boot from stick.

## ThinkPad X230 / X240

X230 (Ivy Bridge) and X240 (Haswell) are well supported. The X240 has a different touchpad (buttonless) which works with libinput but the classic TrackPoint middle-click scroll takes a configuration tweak:

```bash
# Enable TrackPoint scrolling on X240/X250 style touchpad
xinput set-prop "SynPS/2 Synaptics TouchPad" "Synaptics Scrolling Distance" -111 -111
```

## General ThinkPad tips

**Battery life**: the default Light OS session does not run TLP. For longer battery life on ThinkPads:

```bash
# Install TLP from a Porteus module or manually
tlp start
```

**Screen brightness**: controlled by standard ACPI keys. If Fn+brightness keys do not work, add `acpi_backlight=vendor` to the kernel command line.

**TrackPoint speed**: adjust in `/etc/X11/xorg.conf.d/20-trackpoint.conf` (create if missing):

```
Section "InputClass"
    Identifier "ThinkPad TrackPoint"
    MatchProduct "TPPS/2 IBM TrackPoint"
    Option "AccelSpeed" "0.5"
EndSection
```
