# Light OS — Webcam

## Checking if the webcam is detected

```bash
ls /dev/video*
# or
v4l2-ctl --list-devices
```

Most USB webcams and built-in webcams (uvcvideo driver) work out of the box.

## Testing the webcam

```bash
# Display webcam feed (install mpv or vlc via module)
mpv av://v4l2:/dev/video0

# With VLC
vlc v4l2:///dev/video0

# Simple test with ffmpeg
ffmpeg -f v4l2 -i /dev/video0 -vframes 1 test.jpg
```

## Supported resolutions and formats

```bash
v4l2-ctl --list-formats-ext
```

## Video conferencing

Install a conferencing app via Porteus module or use a web-based one in a browser. The webcam appears as `/dev/video0` to applications.

## Privacy (disable webcam)

```bash
# Unload the driver (until next reboot)
modprobe -r uvcvideo

# Persistent block (with persistence enabled)
echo 'blacklist uvcvideo' >> /etc/modprobe.d/blacklist.conf
```

## Troubleshooting

```bash
# Check if kernel loaded the driver
lsmod | grep uvc
dmesg | grep -i uvc

# Check for permission issues
ls -la /dev/video*
groups    # your user should be in the 'video' group
```

If the webcam is recognised but shows a black image, another application may have exclusive access to it.
