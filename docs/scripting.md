# Light OS — Shell Scripting

## Running scripts

```bash
# Give execute permission
chmod +x script.sh

# Run
./script.sh

# Or without execute permission
bash script.sh
```

## Basic script template

```bash
#!/bin/bash
set -euo pipefail

# Script description
# Usage: ./script.sh [options]

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

main() {
    echo "Hello from Light OS"
}

main "$@"
```

## Porteus-specific paths

| Path | Contents |
|------|---------|
| `/mnt/live/memory/data` | Persistence data mount |
| `/etc/porteus-version` | Porteus version string |
| `/porteus/modules/` | Loaded module directory (varies) |

## Detecting if running on Light OS

```bash
if grep -q "Light OS" /etc/os-release 2>/dev/null || \
   grep -q "Porteus" /etc/os-release 2>/dev/null; then
    echo "Running on Light OS / Porteus"
fi
```

## USB device detection

```bash
# Wait for a USB device
inotifywait -e create /dev &
INOTIFY_PID=$!
# plug in device
wait $INOTIFY_PID
lsblk
```

## Conditional persistence check

```bash
if mountpoint -q /mnt/live/memory/data 2>/dev/null; then
    PERSISTENT=1
    DATA_DIR="/mnt/live/memory/data"
else
    PERSISTENT=0
    DATA_DIR="/tmp"
fi
```

## Light OS installer script conventions

The installer scripts use these conventions:
- `INFO:`, `WARN:`, `ERROR:` prefixes for log messages
- `DEVEL=1` enables verbose/dry-run mode
- `ROOT_UID=0` check at the top to require root
- Functions named `check_<thing>`, `setup_<thing>`, `write_<thing>`

## Testing scripts safely

```bash
# Syntax check only
bash -n script.sh

# Trace execution (shows each command)
bash -x script.sh

# Dry run with fake device (loop device)
dd if=/dev/zero of=/tmp/fake_usb.img bs=1M count=200
DEVICE=$(losetup -f --show /tmp/fake_usb.img)
bash lightos-usb-install.sh LightOS-v1.0-x86_64.iso "$DEVICE"
losetup -d "$DEVICE"
```
