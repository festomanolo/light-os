# Light OS — Tor and Anonymous Browsing

Light OS does not ship Tor by default. This guide covers installing and using Tor on top of the existing VPN kill switch.

## Installing Tor

Install via a Porteus module, or download the Tor Browser Bundle:

```bash
# Download Tor Browser
wget https://www.torproject.org/dist/torbrowser/<version>/tor-browser-linux64-<version>_ALL.tar.xz
tar xJf tor-browser-linux*.tar.xz
cd tor-browser
./start-tor-browser.desktop
```

## Using Tor with the VPN kill switch

The kill switch blocks all non-VPN traffic. To allow Tor through the kill switch, you need to whitelist Tor's ports or disable the kill switch:

**Option 1: Disable the kill switch (simpler)**
```bash
lightos-vpn-killswitch disable
```
Then use Tor Browser normally. All traffic goes through Tor but without the VPN layer.

**Option 2: Tor over VPN (VPN + Tor)**
Connect VPN first (which opens the tunnel), then start Tor. Tor traffic travels inside the VPN tunnel. The VPN provider sees Tor traffic but not its contents; the Tor network sees the VPN's IP.

```bash
lightos-vpn-killswitch connect
# Wait for VPN to connect, then:
tor &
# or start Tor Browser
```

## Tor vs VPN: which to use

| Goal | Recommendation |
|------|---------------|
| Hide IP from websites | Tor Browser |
| Encrypt all system traffic | VPN kill switch |
| Maximum anonymity | Tor (or Tor over VPN) |
| Speed for general use | VPN |
| Access .onion sites | Tor Browser |

## Tails OS for maximum anonymity

If your primary goal is complete anonymity with memory forensics protection, consider [Tails OS](https://tails.boum.org/). It is purpose-built for this, routes all traffic through Tor by default, and wipes RAM on shutdown. Light OS is a general-purpose live desktop — Tails is the specialist tool for high-risk anonymity work.
