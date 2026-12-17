# Awesome Flipper One

A curated list of resources for the [Flipper One](https://flipper.net/pages/flipper-one), the open Linux multi-tool from Flipper Devices. Unofficial and community-maintained; not affiliated with Flipper Devices.

The Flipper One is a pocket Debian Linux computer built for networking: two Gigabit Ethernet ports, Wi-Fi, an M.2 slot for 5G, LoRa and SDR modules, and HDMI/DisplayPort out. It is **not** a Flipper Zero replacement (no Sub-GHz, NFC, RFID or IR).

Contributions welcome: open a pull request with one line per resource.

## Contents

- [Official](#official)
- [Getting started](#getting-started)
- [Recreate the trailer](#recreate-the-trailer)
- [Networking](#networking)
- [Radio and SDR](#radio-and-sdr)
- [LoRa and mesh](#lora-and-mesh)
- [Media and desktop](#media-and-desktop)
- [Home server](#home-server)
- [Hardware and mods](#hardware-and-mods)
- [Community](#community)

## Official

- [Flipper One product page](https://flipper.net/pages/flipper-one) - Specs, modules and features.
- [Developer Portal](https://docs.flipper.net/one) - Open documentation for every sub-project.
- [How to join development](https://docs.flipper.net/one/how-to-join) - Sub-projects, task tracker and contribution guide.
- [GitHub: flipperdevices](https://github.com/flipperdevices) - Linux, MCU firmware, UI, hardware and docs repos.
- [Kickstarter campaign](https://www.kickstarter.com/projects/flipper-devices/flipper-one) - Campaign page, updates and FAQ.
- [Official trailer](https://vimeo.com/1247270085) - The Kickstarter video.
- ["Flipper One: we need your help"](https://blog.flipper.net/flipper-one-we-need-your-help/) - The open-development announcement.

## Getting started

- [Starter Kit for Flipper One](#) - Day-one setup, travel router, VPN home, ad blocking, network tester, Wi-Fi survey and AI copilot prompts. Free core recipes. *(link added at launch)*
- [Flipper One specs, explained](https://www.cnx-software.com/2026/11/18/flipper-one-a-rockchip-rk3576-powered-portable-arm-linux-computer-and-networking-multi-tool/) - CNX Software's full hardware breakdown.

## Recreate the trailer

Step-by-step "missions" for the scenes in the trailer.

- Hear the planes overhead - Live aircraft map plus tower voice with an SDR. *(Starter Kit mission)*
- Signal where your phone has none - 5G module as a hotspot.
- Texts with no cell signal - LoRa module plus Meshtastic.
- Hotel TV media box - Kodi over HDMI with CEC.
- Home IoT server - Home Assistant with an external SSD.

## Networking

- [WireGuard](https://www.wireguard.com/) - Fast, simple VPN for "VPN home" setups.
- [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) - Network-wide ad and tracker blocking.
- [NetworkManager](https://networkmanager.dev/) - What Flipper OS-style setups use for hotspots, bridges and NAT.
- [iperf3](https://github.com/esnet/iperf) - Network throughput testing (seen in the trailer).
- [Wireshark](https://www.wireshark.org/) - Packet analysis for your own network.

## Radio and SDR

- [Built-in SDR via the Wi-Fi chip](https://www.kickstarter.com/projects/flipper-devices/flipper-one/posts/4886197) - The MT7921 can capture raw I/Q in the 2.4/5/6 GHz bands (BirriaSDR).
- [readsb](https://github.com/wiedehopf/readsb) - ADS-B decoder for live aircraft tracking.
- [tar1090](https://github.com/wiedehopf/tar1090) - The aircraft map web interface.
- [RTL-SDR Blog](https://www.rtl-sdr.com/) - Tutorials and news for cheap SDR dongles.

## LoRa and mesh

- [Meshtastic](https://meshtastic.org/) - Off-grid text messaging over LoRa.
- [MeshCore](https://github.com/meshcore-dev/MeshCore) - Alternative LoRa mesh firmware.
- [Reticulum](https://reticulum.network/) - Networking stack for LoRa and other links.

## Media and desktop

- [Kodi](https://kodi.tv/) - The media center shown in the trailer's hotel scene.
- [FreeCAD](https://www.freecad.org/) - The CAD app shown in desktop mode.

## Home server

- [Home Assistant](https://www.home-assistant.io/) - Smart home hub.

## Hardware and mods

- [Mounting system and 3D models](https://www.kickstarter.com/projects/flipper-devices/flipper-one) - Open module mounts you can design and print.

## Community

- [Flipper communities](https://flipper.net/pages/community) - Official Discord, forum and blog.
- [r/flipperzero](https://www.reddit.com/r/flipperzero/) - Largest Flipper subreddit; Flipper One talk welcome.

## License

[CC0](https://creativecommons.org/publicdomain/zero/1.0/): to the extent possible under law, contributors waive all rights to this list.
