<img src="icon.png" width="96" alt="Veli">

# Veli VPN

**English** · [Русский](README.ru.md)

A free VPN app for Windows, macOS, Linux, Android and Android TV. Paste a link from your VPN service, or let the app set up a VPN on your own server. No sign-up, no email.

**[Download the latest version](https://github.com/velivpn/veli/releases/latest)** · [Website](https://velivpn.com) · [Docs](https://velivpn.com/docs/)

## Download

| System | What to take | From the website |
|---|---|---|
| Windows 10 and 11, x64 | installer, `.exe` | [Download](https://velivpn.com/dl/windows/) |
| Windows without an install | portable, `.zip` | [Download](https://velivpn.com/dl/windows-portable/) |
| macOS 12 and newer, Apple Silicon and Intel | `.dmg` | [Download](https://velivpn.com/dl/macos-arm64/) |
| Ubuntu 22.04+, Debian 12+ | `.deb`, x86_64 | [Download](https://velivpn.com/dl/linux-deb/) |
| Ubuntu 22.04+, Debian 12+ on ARM64 | `.deb`, ARM64 | [Download](https://velivpn.com/dl/linux-deb-arm64/) |
| Fedora 40+, Arch | `.AppImage` | [Download](https://velivpn.com/dl/linux-appimage/) |
| Android 8.0 and newer, Android TV | `.apk` | [Download](https://velivpn.com/dl/android/) |

If the website doesn't open on your network, take the same files from [Releases](https://github.com/velivpn/veli/releases/latest). The Android files are in [veli-android](https://github.com/velivpn/veli-android/releases/latest).

What the first launch asks on each system: [Install and update](https://velivpn.com/docs/install/).

## What it does

- Connects links, files and subscriptions: VLESS Reality, VMess, Trojan, Shadowsocks, Hysteria2, TUIC, WireGuard, AmneziaWG, OpenVPN
- Sets up a VPN on your own server over SSH: [how it works](https://velivpn.com/veli-server/)
- Chooses which sites and apps go through the VPN and which go directly
- Has a kill switch, DNS and IPv6 leak checks, and a check that says why a site doesn't open
- Has its own [Veli protocol](https://velivpn.com/protocol/), made for networks where a VPN gets blocked

## Check the file

Every release has a `SHA256SUMS` file. The sum of your download has to match the line with its name.

Windows:

```
certutil -hashfile Veli-1.17.0-x64-setup.exe SHA256
```

Linux:

```
sha256sum -c --ignore-missing SHA256SUMS
```

macOS:

```
shasum -a 256 Veli-1.17.0-universal.dmg
```

Download Veli only from here and from [velivpn.com](https://velivpn.com/download/).

## More from Veli

- [veli-android](https://github.com/velivpn/veli-android): phones, tablets and Android TV
- [veli-panel](https://github.com/velivpn/veli-panel): the `veli` command and a panel for your own server
- [veli-routers](https://github.com/velivpn/veli-routers): OpenWrt, Keenetic, ASUS, MikroTik

## Questions and bugs

Look in the [docs](https://velivpn.com/docs/troubleshoot/) first. If the answer isn't there, open an [issue](https://github.com/velivpn/veli/issues). Please don't post your links and keys: whoever sees a link can connect with it.

## About this repository

It holds the installers and this page. The source code is not published, so the "Source code" archives that GitHub adds to every release contain only this page.

Veli is free. [Terms](https://velivpn.com/terms/) · [Privacy](https://velivpn.com/privacy/)

The installers include sing-box and OpenVPN, which are under the GPL. Archives with their source code are attached to every release.
