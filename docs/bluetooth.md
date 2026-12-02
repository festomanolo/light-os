# Light OS — Bluetooth

## Status check

```bash
bluetoothctl show
# or
hciconfig
```

## Pairing a device

```bash
bluetoothctl
> power on
> agent on
> default-agent
> scan on
# Wait for your device to appear, note its MAC address AA:BB:CC:DD:EE:FF
> pair AA:BB:CC:DD:EE:FF
# Enter PIN if prompted
> trust AA:BB:CC:DD:EE:FF
> connect AA:BB:CC:DD:EE:FF
> scan off
> exit
```

## Reconnecting a trusted device

```bash
bluetoothctl connect AA:BB:CC:DD:EE:FF
```

Trusted devices auto-connect on the next boot if Bluetooth is powered on.

## Bluetooth audio

After pairing, the device appears as a PulseAudio sink. Select it in `pavucontrol` or:

```bash
pactl set-default-sink <bluetooth-sink-name>
```

## Bluetooth file transfer (OBEX)

```bash
# Send a file to a phone
bluetooth-sendto --device=AA:BB:CC:DD:EE:FF /path/to/file

# Or via obexftp (install via module)
obexftp --bluetooth AA:BB:CC:DD:EE:FF --channel 10 --put /path/to/file
```

## Bluetooth keyboard / mouse

Pair as above. The device auto-connects on subsequent sessions if trusted.

## Troubleshooting

```bash
# Check if Bluetooth is blocked
rfkill list

# Unblock if soft-blocked
rfkill unblock bluetooth

# Restart Bluetooth service
systemctl restart bluetooth

# Check for firmware issues
dmesg | grep -i bluetooth
```

## Disabling Bluetooth

To save power when not in use:
```bash
bluetoothctl power off
# or
rfkill block bluetooth
```
