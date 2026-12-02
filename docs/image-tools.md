# Light OS — Image Tools

## ImageMagick (command-line)

ImageMagick's `convert` and `identify` commands handle most image operations.

```bash
# View image info
identify image.jpg

# Resize
convert image.jpg -resize 800x600 resized.jpg
convert image.jpg -resize 50% half.jpg
convert image.jpg -resize 800x600\! exact.jpg   # exact dimensions (may distort)

# Convert format
convert image.jpg image.png
convert image.png -quality 85 image.jpg

# Rotate
convert image.jpg -rotate 90 rotated.jpg

# Crop
convert image.jpg -crop 400x300+100+50 cropped.jpg

# Add border
convert image.jpg -bordercolor white -border 10x10 bordered.jpg

# Batch convert (all JPGs to PNG)
mogrify -format png *.jpg

# Create thumbnail
convert image.jpg -thumbnail 128x128 -gravity center \
    -background white -extent 128x128 thumb.jpg
```

## Viewing images

```bash
# eog (Eye of GNOME / Mate)
eog image.jpg &

# gpicview (lightweight)
gpicview image.jpg &

# feh (terminal-friendly, install via module)
feh image.jpg
feh --slideshow-delay 3 *.jpg    # slideshow
```

## GIMP (install via module)

```bash
gimp image.jpg &
```

GIMP for scripting (batch operations):
```bash
gimp -i -b '(gimp-file-load RUN-NONINTERACTIVE "input.xcf" "input.xcf")' \
     -b '(file-jpeg-save RUN-NONINTERACTIVE ...)' \
     -b '(gimp-quit 0)'
```

## Screenshot to clipboard

```bash
scrot /tmp/shot.png && cat /tmp/shot.png | xclip -selection clipboard -t image/png
```

## Optimising images for the web

```bash
# JPEG optimisation (install jpegoptim via module)
jpegoptim --max=85 *.jpg

# PNG optimisation (install optipng via module)
optipng -o5 *.png
```
