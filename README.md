<img src="icon.png" width="96" alt="Veli">

# Veli VPN

**English** · [Русский](README.ru.md) · [简体中文](README.zh.md) · [العربية](README.ar.md) · [فارسی](README.fa.md)

A free VPN app for Windows, macOS, Linux, Android and Android TV. Paste a link from your VPN service, or let the app set up a VPN on your own server. No sign-up, no email.

**[Download](https://velivpn.com/download/)** · [Website](https://velivpn.com) · [Docs](https://velivpn.com/docs/)

<p>
<img src="images/en/home.webp" width="49%" alt="Home, the VPN is on">
<img src="images/en/profiles.webp" width="49%" alt="Profiles">
</p>

- [Download](#download)
- [Install](#install)
- [Connect in four steps](#connect-in-four-steps)
- [A link from a VPN service](#a-link-from-a-vpn-service)
- [Your own server](#your-own-server)
- [What goes through the VPN](#what-goes-through-the-vpn)
- [Protection](#protection)
- [Automation](#automation)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [If it does not work](#if-it-does-not-work)
- [Short answers](#short-answers)
- [Check the file](#check-the-file)

## Download

| System | What to take | |
|---|---|---|
| Windows 10 and 11, x64 | installer, `.exe` | [Download](https://velivpn.com/dl/windows/) |
| Windows without an install | portable, `.zip` | [Download](https://velivpn.com/dl/windows-portable/) |
| macOS 12 and newer, Apple Silicon and Intel | `.dmg` | [Download](https://velivpn.com/dl/macos-arm64/) |
| Ubuntu 22.04+, Debian 12+, Linux Mint 21+ | `.deb`, x86_64 | [Download](https://velivpn.com/dl/linux-deb/) |
| The same systems on ARM64 | `.deb`, ARM64 | [Download](https://velivpn.com/dl/linux-deb-arm64/) |
| Fedora 40+, Arch | `.AppImage` | [Download](https://velivpn.com/dl/linux-appimage/) |
| Android 8.0 and newer, Android TV | `.apk` | [Download](https://velivpn.com/dl/android/) |

The links always lead to the latest version. Smaller files for Android, one per processor: [veli-android](https://github.com/velivpn/veli-android).

## Install

### Windows

1. Run the installer.
2. If you see "Windows protected your PC", click "More info", then "Run anyway". The installer is not signed with a Microsoft certificate yet. To be sure the file is ours, [check its sum](#check-the-file).
3. On the first launch the app asks for administrator rights. Without them the VPN can't turn on.

**Portable version.** Unpack the `Veli` folder and run `Veli.exe`. Without administrator rights the browser and the programs that use the Windows proxy go through the VPN, with them the whole computer does. Keys and servers stay in the `data` folder next to the program and can be locked with a password. There is no kill switch in this version, it does not start with Windows, and it is updated by hand.

### macOS

1. Open the `.dmg` and move Veli to Applications.
2. The first time macOS says it can't verify the app. Close the message, open System Settings → Privacy & Security, scroll down to the line about Veli Client and click "Open Anyway". This is needed once.
3. Click the button in the notice at the top of the window and enter your password: it installs the system component that brings the tunnel up.

### Linux

Ubuntu, Debian, Mint:

```
sudo apt install ./veli_*_amd64.deb
```

Fedora, Arch:

```
chmod +x Veli-*.AppImage
./Veli-*.AppImage
```

With the AppImage, press the button in the notice at the top of the window and enter the system password: the system component is installed once. With the `.deb` it is already there. The app does not start on Ubuntu 20.04 and Debian 11.

### Android and TV

See [veli-android](https://github.com/velivpn/veli-android).

### Updates

The app tells you about a new version with a line at the top right, and "Update" installs it. Every update is signed with our key: the app won't install a file that we did not release. The automatic check is turned off in Settings → About.

## Connect in four steps

1. Install the app and open it.
2. Open Profiles → Add.
3. Paste a link, drop a file into the window, or choose "Your own server".
4. Press the big button on Home. It turns green, the speed appears under it, and the bottom of the window says "Protected".

## A link from a VPN service

Everything a service gives you goes into one field: a link, the text of a configuration, a file or a subscription address. The app works out what it is.

| What you have | What it looks like |
|---|---|
| A link to one server | `vless://`, `vmess://`, `trojan://`, `ss://`, `hysteria2://`, `tuic://`, `veli://` |
| A subscription | an address that starts with `https://` |
| A WireGuard or AmneziaWG file | `.conf` |
| An OpenVPN file | `.ovpn` |
| A Clash subscription | an address or a YAML file |

- One link becomes a row in Profiles. A subscription becomes a group with its own servers and refreshes by itself.
- "Fastest" measures the servers and connects to the best one.
- Folders keep profiles together: work, home, for the TV.
- "⋯" → "QR code for the phone" moves a profile to your phone. The code holds the key, don't show it to strangers.

Nothing else has to be installed: WireGuard, AmneziaWG, OpenVPN, sing-box and Xray are already inside the app.

More: [Link or subscription](https://velivpn.com/docs/subscriptions/), [Protocols](https://velivpn.com/docs/protocols/)

## Your own server

<p>
<img src="images/en/server.webp" width="70%" alt="Your own server in the app">
</p>

You rent a server, the app does the rest. It takes about 15 minutes, and you pay only the host.

1. Rent the cheapest VPS from any host, with Ubuntu 24.04. The host sends you an IP address, a login and a password.
2. In the app: Profiles → Add → "Your own server".
3. Enter the address and the password, then click "Add the server".
4. "Recommended" is already selected: two or three protocols that cover for each other. Click "Install the recommended".
5. When it is done, press "Connect".
6. For other devices type a name, press "Add a device" and scan the QR code.

What you can do with the server later, from the same screen:

- add one more protocol next to the first: Veli, VLESS Reality, Hysteria2, AmneziaWG or WireGuard, Shadowsocks, OpenVPN, VLESS through a CDN
- give access to another person: a guest gets one link to every protocol, with a traffic limit, a speed and an end date if you want
- change the port, the DNS or the cover site without a reinstall
- save a copy of the whole server under a password and move to a new one

**What the server needs:** Ubuntu 22.04, 24.04 or 26.04, Debian 12 or 13, Fedora 43 or 44, CentOS Stream, Rocky Linux or AlmaLinux 9 or 10, Arch Linux, or Windows Server 2019, 2022, 2025. 1 GB of memory, a public IPv4 address, root or a user with sudo.

More: [Your server](https://velivpn.com/docs/server/), [Windows server](https://velivpn.com/docs/windows-server/). If you prefer a terminal, see [veli-panel](https://github.com/velivpn/veli-panel).

## What goes through the VPN

<p>
<img src="images/en/apps-and-sites.webp" width="70%" alt="Apps and sites">
</p>

This is in "Apps and sites". There are two modes:

- **Everything through the VPN except…** All traffic is in the tunnel, and what you list goes directly: a bank, a local site, a printer. This is how it works from the start.
- **Through the VPN only…** The other way around: only the sites and apps on the list go through the VPN.

How to fill the list:

| What | How |
|---|---|
| A site with its subdomains | `example.com` |
| One exact name | `full:login.example.com` |
| Any name with this word | `keyword:google` |
| An address, a network, a range | `10.0.0.5`, `10.0.0.0/8`, `10.0.0.1-10.0.0.50` |
| A program | "Pick apps", or type its name: `telegram.exe` |
| A ready-made list | more than 500: AI, video, social, messengers, games, work |
| Your whole country directly | "All of Russia", "All of Iran" or "All of China" |

Not sure where a site goes? Type it at the bottom of the page: the app answers whether it goes through the VPN or directly, and which rule decided that.

Rules for apps and site names work on VLESS, VMess, Trojan, Shadowsocks, Hysteria2, TUIC and Veli. WireGuard, AmneziaWG and OpenVPN take only IP addresses.

More: [Routing](https://velivpn.com/docs/routing/)

## Protection

- **Kill switch.** While the VPN is on or reconnecting, nothing leaves past the tunnel. It is off after the install: Settings → Security. "Allow the local network" keeps the printer and the router.
- **DNS.** The server's DNS from the start. You can turn on a filter for ads or your own resolver, DoH and DoT too.
- **Leak check.** Diagnostics → Privacy shows which address and which DNS sites see, and whether IPv6 goes past the tunnel.
- **Keys stay with you.** Profiles and keys are on your device only. A backup is a file under a password.
- **No connection logs.** We don't record who connected, from where, or which sites were opened. [Privacy](https://velivpn.com/privacy/)

More: [Security](https://velivpn.com/docs/security/)

## Automation

All of this is in Settings.

- **Start with the system** and connect right away. On from the install.
- **Reconnect** after a drop. On from the start.
- **Fallback servers.** After three failures the app moves to another server. Off until you turn it on.
- **Networks.** You list the networks you trust. In any other one, a café or a hotel, the app can turn the VPN on by itself, and at home it can turn it off.
- **A schedule** by days and hours.
- **Pause** for 15 minutes, 30 minutes or an hour, then the VPN comes back by itself. Turn the button on first: Settings → Connection → Pause.
- **Quick connections.** A server and its protection in one button, one set per place.

More: [Automation](https://velivpn.com/docs/automation/)

## Keyboard shortcuts

| | |
|---|---|
| Connect or disconnect | `Ctrl+Enter` |
| The same from any program | `Ctrl+Alt+V` |
| Find any action or server | `Ctrl+K` |
| Home, Profiles, Apps and sites, Diagnostics, Settings | `Ctrl+1` … `Ctrl+5` |
| New profile | `Ctrl+N` |
| Import files | `Ctrl+O` |
| The whole list | `F1` |

On a Mac it is ⌘ instead of Ctrl.

## If it does not work

Start with Diagnostics → "Check everything". It looks at the network, sites, privacy and speed and says what is wrong.

| What you see | What to do |
|---|---|
| The link is not recognized | Copy it again, from the first character to the last. A link that starts with `happ://crypt` can't be read: take the ordinary subscription address from your service |
| It does not connect | The reason is under the button. Try another server. Check that the app has administrator rights |
| "Connected", but no internet | The network cuts such connections. The app tries another way by itself. If it doesn't help, take another server or a server with VLESS Reality |
| Sites don't open | With the kill switch on, wait until the button is green. Check that you are not in "Through the VPN only…" |
| Another VPN is on | Turn it off and keep one. Two at once get in each other's way |
| The bank doesn't open | "Apps and sites" → "Pick from the list" → your country, or add the bank's site to the exceptions |
| The printer is not found | Settings → Security → "Allow the local network" |
| The rules don't work | Press "Reconnect". On WireGuard, AmneziaWG and OpenVPN only IP addresses work |
| The address has not changed | Diagnostics → Privacy. Check the mode and whether there is an IPv6 leak |
| Windows asks for permission at every launch | Settings → System → "Start with Windows" |

More: [If it does not work](https://velivpn.com/docs/troubleshoot/), [Diagnostics](https://velivpn.com/docs/diagnostics/)

## Short answers

**Is it free?** Yes. There are no paid features and no limits. You pay only for a server if you rent one.

**Do I need my own server?** No. A link or a subscription from any VPN service is enough.

**Do you give servers?** No. Veli is an app: you connect it to your service or to your server.

**How do I move to another computer?** Backup → Export, then import on the new one with the same password.

**What is the Veli protocol?** Our own protocol for networks where a VPN gets blocked. From the outside it looks like a browser on an ordinary website. It works on your own server and in services that have it. [More](https://velivpn.com/protocol/)

**Can I use it on a router?** Yes, see [veli-routers](https://github.com/velivpn/veli-routers).

More: [FAQ](https://velivpn.com/docs/faq/)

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

Open an [issue](https://github.com/velivpn/veli/issues). Say your system, the version of Veli and what you did. A report helps a lot: Diagnostics → "Report". Keys and server addresses are already taken out of it.

Please don't post your links and keys: whoever sees a link can connect with it.

## About this repository

The code is private for now. This repository is here for the download links, docs and questions. The installers are on the website.

Veli is free. [Terms](https://velivpn.com/terms/) · [Privacy](https://velivpn.com/privacy/)
