# PS5 Jailbreak Resources

A minimal selection of tools for a clean PS5 homebrew setup and a consistent startup routine.

## Essential tools

- **[WebKit Autoloader](https://github.com/itsPLK/ps5-webkit-autoloader)** — Home-screen launcher for compatible WebKit jailbreak environments and payload loading.
- **[Payload Manager](https://github.com/itsPLK/ps5-payload-manager)** — Install, update, organize and manage payloads from a web interface.

## Recommended payload order

After the jailbreak environment is ready:

| Order | Payload | Purpose |
| --- | --- | --- |
| 1 | [nanoDNS-Encore](https://github.com/niakw/nanoDNS-Encore) | Local DNS filtering and configurable domain blocklists. |
| 2 | [kstuff-lite](https://github.com/EchoStretch/kstuff-lite) | Lightweight kernel patches for homebrew compatibility. |
| 3 | [ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus) | Background mounting and library management. |
| 4 | [ftpsrv](https://github.com/ps5-payload-dev/ftpsrv) | FTP file transfers on the local network (port 2121). |
| 5 | [BFpilot](https://github.com/ItsBlurf/BFpilot) | Lightweight browser-based file manager. |

## Basic recommendations

- Check firmware compatibility and release notes before installing or updating any payload.
- Use one autoload configuration and avoid loading the same payload twice.
- Follow upstream startup-order requirements if they differ for your specific versions.
- Configure network-level update protection before connecting the console; DNS filtering alone is not a complete safeguard.
- Keep FTP and web management services on a trusted local network. Do not expose them to the internet.
- Back up important data and test new payload versions individually before enabling automatic startup.
- Use homebrew and legally obtained content only.

All credits go to the respective project authors. This repository is a resource list, not a payload distribution.
