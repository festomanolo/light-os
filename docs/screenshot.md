# Light OS — Screenshots

## Built-in screenshot key

Press **Print Screen** to take a full screenshot. MATE saves it to `~/Desktop` or `~/Pictures` by default.

## scrot (command-line)

```bash
# Full screenshot
scrot screenshot.png

# With a 3-second delay
scrot -d 3 screenshot.png

# Screenshot of a specific window (click to select)
scrot -s screenshot.png

# Screenshot of active window
scrot -u screenshot.png

# Automatic filename with timestamp
scrot '%Y-%m-%d_%H-%M-%S.png'
```

## import (from ImageMagick)

```bash
# Full screenshot
import -window root screenshot.png

# Screenshot of a specific window (click to select)
import screenshot.png

# Specific region
import -crop 800x600+100+50 region.png
```

## GIMP screenshot

If GIMP is installed (via module):
File → Create → Screenshot

## Annotation tools

Install `gpicview` or `eog` for quick viewing, or `kolourpaint` / `gimp` for annotation (via modules).

For quick annotations from the command line:
```bash
# Add text to an image with ImageMagick
convert screenshot.png -pointsize 20 -fill red \
    -annotate +10+30 "Important!" annotated.png
```

## Screen recording

```bash
# Record screen to a file with ffmpeg
ffmpeg -f x11grab -s 1920x1080 -i :0.0 -r 25 output.mp4

# Record a specific region (800x600 at offset 100,50)
ffmpeg -f x11grab -s 800x600 -i :0.0+100,50 -r 25 output.mp4

# Stop with Ctrl+C
```
