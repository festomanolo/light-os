# Light OS — Web Browsers

## Installing or updating a browser

Porteus ships a helper that downloads a browser and packs it as a module:

```bash
/opt/porteus-scripts/update-browser
```

Pick Firefox, Chrome, Chromium or another supported browser. The resulting
`.xzm` is placed in your modules folder so it loads on every boot; see the
[Module system](module-system.md).

## Saving RAM on old machines

Light OS often runs from RAM, so the browser is usually the biggest consumer.

- Keep few tabs open; unload unused ones (Firefox does this automatically
  under memory pressure).
- Use an ad blocker — it cuts both memory and CPU.
- In Firefox `about:config`, set `browser.sessionstore.interval` to a
  higher value to reduce writes to the USB stick.
- Put the cache in RAM: `browser.cache.disk.parent_directory` → `/tmp/ffcache`.

## Privacy

- Use a private window for throwaway browsing.
- Tor Browser for anonymity: see the [Tor guide](tor.md).
- With the [VPN kill switch](vpn-killswitch.md) active, the browser has no
  network until the tunnel is up.
- Check DNS leaks at a leak-test site after connecting the VPN.

## Profiles and persistence

In a LIVE session bookmarks and logins are lost at reboot. To keep them,
use [persistence](persistence.md) or back up the profile:

```bash
# Firefox
tar -czf ff-profile.tar.gz -C ~ .mozilla

# Chromium / Chrome
tar -czf chromium-profile.tar.gz -C ~/.config chromium
```

## Command-line browsing

```bash
lynx https://example.com      # text-mode browser
w3m https://example.com
curl -I https://example.com   # just the headers
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Black or flickering pages | Disable hardware acceleration in settings |
| Crashes on start | Remove the profile lock: `rm ~/.mozilla/firefox/*/lock` |
| Fonts look wrong | See the [Fonts guide](fonts.md) |
