# Light OS — Disk Usage and Cleanup

In a LIVE session changes are stored in RAM, so "disk full" usually means
"memory full". Freeing space frees RAM too.

## How much space is there?

```bash
df -h                       # all mounted filesystems
df -h /                     # the root (changes) layer
free -h                     # RAM — the live changes live here
```

## What is using it?

```bash
du -sh *                    # size of each item in the current dir
du -h --max-depth=1 / 2>/dev/null | sort -h
du -ah ~ | sort -rh | head -20       # 20 biggest items in home

# ncdu: interactive browser (install via module)
ncdu /
```

## Finding big or old files

```bash
find / -xdev -type f -size +100M -exec ls -lh {} + 2>/dev/null
find ~/Downloads -type f -mtime +30          # older than 30 days
```

## Safe things to clean

```bash
rm -rf ~/.cache/*            # application caches
rm -rf /tmp/*                # temporary files (close apps first)
rm -rf ~/.local/share/Trash/*
```

Browser caches are often the biggest item; clear them from the browser
settings.

## Logs

```bash
du -sh /var/log
# Truncate (don't delete) a large log that is still open
: > /var/log/messages
```

See [System logs](system-logs.md).

## Persistent storage

If you use a `changes=` save file or folder, it grows over time and never
shrinks by itself. Clean up as above, then:

- Use `/opt/porteus-scripts/save-session` to write a fresh, compact copy, or
- Move large data to a separate data partition instead of the changes layer.

## Duplicate files

```bash
# Group files with identical content (by checksum)
find ~ -type f -exec md5sum {} + | sort | uniq -w32 -dD
```
