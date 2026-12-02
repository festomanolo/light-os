# Security Policy

## Supported versions

| Version | Supported |
|---------|-----------|
| 1.x     | ✅ Yes    |
| < 1.0   | ❌ No     |

## Reporting a vulnerability

**Do not open a public issue for security vulnerabilities.**

Send a private report by emailing **festomanolofm@gmail.com** with:

- A description of the vulnerability
- Steps to reproduce
- Potential impact
- Any suggested fix

You will receive an acknowledgement within 48 hours. If the vulnerability is confirmed, a fix will be released as quickly as possible and you will be credited in the changelog unless you prefer to remain anonymous.

## Scope

Security issues relevant to this project include:

- The VPN kill switch (`lightos-vpn-killswitch`) failing to block traffic in a scenario it claims to cover
- The USB unplug watchdog triggering in a way that exposes RAM content
- The install scripts (`lightos-usb-install.sh`, `lightos-net-install.sh`) running code from an unauthenticated source
- SHA256 verification bypasses in download scripts

Out of scope: vulnerabilities in upstream Porteus, OpenVPN, or any bundled third-party software. Report those to their respective projects.
