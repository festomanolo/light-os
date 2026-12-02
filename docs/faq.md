# Light OS — Frequently Asked Questions

## General

**Q: What is Light OS?**
A: Light OS is a live USB operating system built on Porteus (Slackware). You plug it in, boot, work, then unplug it. The host machine's storage is never touched, and RAM is wiped on unplug.

**Q: Who is it for?**
A: Anyone who needs a portable, privacy-respecting Linux desktop that leaves no trace — security researchers, journalists, travellers, people who share computers, or anyone who wants a clean environment on demand.

**Q: Does it work on my machine?**
A: If your machine is x86_64 and can boot from USB with Secure Boot off, it will work. See [Supported Hardware](supported-hardware.md).

---

## Installation

**Q: What's the difference between LIVE, persistent, and EXT4 install?**
A: See the full explanation in [Persistence vs Installation](persistence.md). Short version: LIVE saves nothing, persistent saves up to 128 MB, EXT4 install is a full system.

**Q: Can I install it to an internal drive?**
A: Yes, with `dd` from a RAM-only Porteus boot. See the README. Be careful — this overwrites everything on the target.

**Q: The installer says it's done in 30 seconds. Is that right?**
A: Yes for LIVE with persistence on a decent USB 3.x stick. The first boot is slower because EXT4 finalises lazily. See [Kiosk Mode](kiosk-guide.md).

**Q: Do I need to verify the ISO?**
A: Yes. Always check the SHA256 checksum before writing to a stick. The expected hash is in the [Releases](https://github.com/festomanolo/light-os/releases) page.

---

## VPN and privacy

**Q: Is the VPN kill switch on by default?**
A: Only after you import a `.ovpn` profile. On a fresh system without a profile, the network is open. See [VPN Kill Switch](vpn-killswitch.md).

**Q: What VPN providers work?**
A: Anything that provides a standard `.ovpn` config file. The kill switch is provider-agnostic.

**Q: Can I use it without a VPN?**
A: Yes. Add `nokillswitch` to the kernel command line, or run `lightos-vpn-killswitch disable`.

**Q: Does it prevent DNS leaks?**
A: Yes, when the kill switch is active. All DNS on the unencrypted interface is blocked once a profile is imported.

---

## Hardware

**Q: Does it support Wi-Fi?**
A: Most Intel, Realtek RTL8188/RTL8192, and Atheros cards work out of the box. Broadcom requires an extra module.

**Q: What USB stick should I buy?**
A: Samsung FIT Plus 64 GB (USB 3.1) for performance and size. Any USB 2.0 stick ≥ 2 GB works; it will just be slower.

**Q: Can I boot from an SD card?**
A: Only if the SD reader is on the PCIe bus (ThinkPad X220 internal reader) AND your firmware lists it as a boot device — which most don't. Use a secondary bootloader or boot from USB first. See [Supported Hardware](supported-hardware.md).

---

## Troubleshooting

**Q: The system does not boot.**
A: Check Secure Boot is off, USB boot is enabled, and the stick was written correctly. See [Troubleshooting](troubleshooting.md).

**Q: All traffic is blocked and I can't get online.**
A: The VPN kill switch is active. Run `lightos-vpn-killswitch disable` or reboot with `nokillswitch` on the kernel command line.

**Q: The first boot is very slow.**
A: Normal. EXT4 is finalising in the background. Wait for `iotop` to show no kernel write threads, then reboot.
