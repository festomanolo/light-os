# Light OS — Audio

## Default audio stack

Light OS uses **PulseAudio**. The ALSA layer handles hardware, PulseAudio handles mixing and routing.

## Controlling volume

```bash
# CLI mixer
alsamixer

# PulseAudio volume control (GUI)
pavucontrol &

# Set master volume to 70%
pactl set-sink-volume @DEFAULT_SINK@ 70%

# Mute/unmute
pactl set-sink-mute @DEFAULT_SINK@ toggle
```

## USB audio devices

PulseAudio detects USB audio devices automatically on plug-in. If the device is not selected:

```bash
# List available sinks
pactl list sinks short

# Set default sink
pactl set-default-sink <sink-name>
```

## HDMI audio

HDMI audio appears as a separate sink:
```bash
pactl list sinks short | grep hdmi
pactl set-default-sink <hdmi-sink-name>
```

## Bluetooth audio

```bash
bluetoothctl
> power on
> scan on
> pair AA:BB:CC:DD:EE:FF
> connect AA:BB:CC:DD:EE:FF
```

After pairing, the device appears as a PulseAudio sink. Select it in `pavucontrol`.

## Troubleshooting

```bash
# Check if PulseAudio is running
pulseaudio --check -v

# Restart PulseAudio
pulseaudio -k && pulseaudio --start

# Check ALSA devices
aplay -l

# Test a specific ALSA device
aplay -D hw:0,0 /usr/share/sounds/alsa/Front_Center.wav
```

If there is no sound, check that the correct output is not muted in `alsamixer` (press M to toggle mute on the selected channel).
