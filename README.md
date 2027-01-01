<img src="icon.png" width="96" alt="Veli">

# Veli VPN

**English** · [Русский](README.ru.md)

A free VPN app for Windows, macOS, Linux, Android and Android TV. Paste a link from your VPN service, or let the app set up a VPN on your own server. No sign-up, no email.

**[Download](https://velivpn.com/download/)** · [Website](https://velivpn.com) · [Docs](https://velivpn.com/docs/)

## Download

| System | What to take | |
|---|---|---|
| Windows 10 and 11, x64 | installer, `.exe` | [Download](https://velivpn.com/dl/windows/) |
| Windows without an install | portable, `.zip` | [Download](https://velivpn.com/dl/windows-portable/) |
| macOS 12 and newer, Apple Silicon and Intel | `.dmg` | [Download](https://velivpn.com/dl/macos-arm64/) |
| Ubuntu 22.04+, Debian 12+ | `.deb`, x86_64 | [Download](https://velivpn.com/dl/linux-deb/) |
| Ubuntu 22.04+, Debian 12+ on ARM64 | `.deb`, ARM64 | [Download](https://velivpn.com/dl/linux-deb-arm64/) |
| Fedora 40+, Arch | `.AppImage` | [Download](https://velivpn.com/dl/linux-appimage/) |
| Android 8.0 and newer, Android TV | `.apk` | [Download](https://velivpn.com/dl/android/) |

The links always lead to the latest version. Smaller files for Android, one per processor: [veli-android](https://github.com/velivpn/veli-android).

What the first launch asks on each system: [Install and update](https://velivpn.com/docs/install/).

## What it does

- Connects links, files and subscriptions: VLESS Reality, VMess, Trojan, Shadowsocks, Hysteria2, TUIC, WireGuard, AmneziaWG, OpenVPN
- Sets up a VPN on your own server over SSH: [how it works](https://velivpn.com/veli-server/)
- Chooses which sites and apps go through the VPN and which go directly
- Has a kill switch, DNS and IPv6 leak checks, and a check that says why a site doesn't open
- Has its own [Veli protocol](https://velivpn.com/protocol/), made for networks where a VPN gets blocked

## Check the file

The SHA-256 sum of every file is at the bottom of the [download page](https://velivpn.com/download/). The sum of your file has to be the same.

```
certutil -hashfile <file> SHA256   # Windows
shasum -a 256 <file>               # macOS
sha256sum <file>                   # Linux
```

Download Veli only from [velivpn.com](https://velivpn.com/download/).

## More from Veli

- [veli-android](https://github.com/velivpn/veli-android): phones, tablets and Android TV
- [veli-panel](https://github.com/velivpn/veli-panel): the `veli` command and a panel for your own server
- [veli-routers](https://github.com/velivpn/veli-routers): OpenWrt, Keenetic, ASUS, MikroTik

## Questions and bugs

Look in the [docs](https://velivpn.com/docs/troubleshoot/) first. If the answer isn't there, open an [issue](https://github.com/velivpn/veli/issues). Please don't post your links and keys: whoever sees a link can connect with it.

## About this repository

The code is private for now. This repository is here for the download links, docs and questions. The installers are on the website.

Veli is free. [Terms](https://velivpn.com/terms/) · [Privacy](https://velivpn.com/privacy/)
