# Light OS — Video Tools

## Media playback

```bash
# mpv (lightweight, install via module)
mpv video.mp4
mpv --fullscreen video.mp4
mpv rtsp://192.168.1.10/stream    # network stream

# mplayer (install via module)
mplayer video.mp4

# VLC (install via module)
vlc video.mp4 &
```

## ffmpeg

ffmpeg is the Swiss Army knife of video processing.

```bash
# Get video info
ffprobe -v quiet -print_format json -show_streams video.mp4

# Convert format
ffmpeg -i input.avi output.mp4

# Extract audio
ffmpeg -i video.mp4 -vn -acodec copy audio.aac
ffmpeg -i video.mp4 -vn audio.mp3

# Compress / re-encode
ffmpeg -i input.mp4 -crf 28 -preset fast output.mp4
# Lower CRF = higher quality; 18-28 is a good range

# Trim a clip (from 00:01:30, duration 60 seconds)
ffmpeg -i input.mp4 -ss 00:01:30 -t 60 -c copy clip.mp4

# Resize video
ffmpeg -i input.mp4 -vf scale=1280:720 output.mp4

# Screenshot from video at timestamp
ffmpeg -i video.mp4 -ss 00:01:30 -vframes 1 screenshot.jpg

# Screen recording
ffmpeg -f x11grab -s 1920x1080 -i :0.0 -r 25 -c:v libx264 screen.mp4

# Concat videos (same codec/resolution)
ffmpeg -f concat -safe 0 -i <(printf "file '%s'\n" *.mp4) -c copy output.mp4
```

## Subtitle handling

```bash
# Burn subtitles into video
ffmpeg -i video.mp4 -vf subtitles=subs.srt output.mp4

# Extract subtitles
ffmpeg -i video.mkv -map 0:s:0 subs.srt
```
