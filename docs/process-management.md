# Light OS — Process Management

## Viewing running processes

```bash
# Interactive process viewer
top
htop    # (install via module for a better experience)

# Snapshot
ps aux
ps aux | grep firefox

# Process tree
pstree

# Sort by memory
ps aux --sort=-%mem | head -20

# Sort by CPU
ps aux --sort=-%cpu | head -20
```

## Killing processes

```bash
# Kill by PID (graceful)
kill 1234

# Force kill
kill -9 1234

# Kill by name
killall firefox
pkill -f "python3 script.py"

# Kill the most recently run background job
kill %1
```

## Background jobs

```bash
# Run in background
sleep 60 &

# List background jobs
jobs

# Bring to foreground
fg %1

# Send running process to background
Ctrl+Z    # suspend
bg %1     # resume in background
```

## Process priority (nice)

```bash
# Start with lower priority (nice 10)
nice -n 10 make -j4

# Change priority of running process
renice -n 5 -p 1234

# Renice all processes from a user
renice -n 10 -u alice
```

## I/O monitoring

```bash
# See I/O per process
iotop

# I/O statistics
iostat -x 2

# Check which process has a file open
lsof /path/to/file

# Check which process is using a port
ss -tlnp | grep :8080
lsof -i :8080
```

## Memory

```bash
# System memory overview
free -h

# Detailed memory stats
vmstat -s

# Memory per process
cat /proc/1234/status | grep VmRSS
```
