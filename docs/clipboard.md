# Light OS — Clipboard

## Command-line clipboard access

```bash
# Copy to clipboard from stdin
echo "hello world" | xclip -selection clipboard

# Paste from clipboard to stdout
xclip -selection clipboard -o

# Copy a file's contents to clipboard
xclip -selection clipboard < /path/to/file.txt
```

## xclip vs xsel

Both are available (install via module). `xclip` is more common; `xsel` has a slightly friendlier syntax:

```bash
# xsel
echo "hello" | xsel --clipboard --input
xsel --clipboard --output
```

## Clipboard in scripts

```bash
# Copy command output to clipboard
ls -la | xclip -selection clipboard

# Use clipboard content in a command
xclip -selection clipboard -o | wc -l
```

## X11 clipboard types

X11 has three clipboard buffers:
- **PRIMARY**: auto-populated on text selection; paste with middle mouse button
- **CLIPBOARD**: explicit copy/paste (Ctrl+C / Ctrl+V)
- **SECONDARY**: rarely used

```bash
# Access PRIMARY selection (what you highlighted)
xclip -selection primary -o

# Access CLIPBOARD (Ctrl+C)
xclip -selection clipboard -o
```

## Clipboard manager

For a persistent clipboard history, install `parcellite` or `clipit` via a Porteus module:

```bash
parcellite &    # adds a tray icon with clipboard history
```
