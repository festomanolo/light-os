# Light OS — Remote Desktop

## Connecting to a remote desktop

### VNC client

```bash
# Install a VNC viewer via module (vncviewer, tigervnc-viewer)
vncviewer 192.168.1.10:5900

# With password prompt
vncviewer -PasswordFile ~/.vnc/passwd 192.168.1.10:5900
```

### RDP client (connecting to Windows)

Install `remmina` or `freerdp` via a Porteus module (or the transitional module for 5.1):

```bash
# FreeRDP
xfreerdp /v:192.168.1.10 /u:alice /p:password /dynamic-resolution

# Remmina (GUI)
remmina &
```

## Running a VNC server on Light OS

Install a VNC server via module, then:

```bash
# Start a VNC session on display :1
vncserver :1 -geometry 1280x720 -depth 24

# Stop it
vncserver -kill :1
```

Connect from another machine: `vncviewer lightos-ip:5901`

## x11vnc (share the existing X session)

```bash
# Share the current display (display :0) over VNC
x11vnc -display :0 -nopw -forever &

# With password
x11vnc -display :0 -passwd secretpass -forever &
```

Connect to port 5900.

## SSH-tunnelled VNC (secure)

Never expose VNC directly over the internet. Tunnel it through SSH:

```bash
# On the client: create a tunnel
ssh -L 5900:localhost:5900 user@remote-host

# Then connect locally
vncviewer localhost:5900
```

## NoMachine / NX

NoMachine (install via module) provides a faster remote desktop experience than VNC for LANs. Connect with the NoMachine client on any platform.
