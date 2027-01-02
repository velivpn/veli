<img src="icon.png" width="96" alt="Veli">

# Veli VPN

[English](README.md) · [Русский](README.ru.md) · **简体中文** · [العربية](README.ar.md) · [فارسی](README.fa.md)

免费的 VPN 客户端，支持 Windows、macOS、Linux、Android 和 Android TV。粘贴 VPN 服务商给的链接，或者让应用在你自己的服务器上装好 VPN。无需注册，也不要邮箱。

**[下载](https://velivpn.com/zh/download/)** · [网站](https://velivpn.com/zh/) · [文档](https://velivpn.com/zh/docs/)

<p>
<img src="images/zh/home.webp" width="49%" alt="主页，VPN 已开启">
<img src="images/zh/profiles.webp" width="49%" alt="配置">
</p>

- [下载](#下载)
- [安装](#安装)
- [四步连接](#四步连接)
- [VPN 服务商的链接](#vpn-服务商的链接)
- [自己的服务器](#自己的服务器)
- [什么走 VPN](#什么走-vpn)
- [保护](#保护)
- [自动化](#自动化)
- [快捷键](#快捷键)
- [连不上时](#连不上时)
- [简短回答](#简短回答)
- [校验文件](#校验文件)

## 下载

| 系统 | 选哪个 | |
|---|---|---|
| Windows 10 和 11，x64 | 安装程序，`.exe` | [下载](https://velivpn.com/dl/windows/) |
| Windows 免安装 | 便携版，`.zip` | [下载](https://velivpn.com/dl/windows-portable/) |
| macOS 12 及更新版本，Apple Silicon 和 Intel | `.dmg` | [下载](https://velivpn.com/dl/macos-arm64/) |
| Ubuntu 22.04+、Debian 12+、Linux Mint 21+ | `.deb`，x86_64 | [下载](https://velivpn.com/dl/linux-deb/) |
| 同样的系统，ARM64 | `.deb`，ARM64 | [下载](https://velivpn.com/dl/linux-deb-arm64/) |
| Fedora 40+、Arch | `.AppImage` | [下载](https://velivpn.com/dl/linux-appimage/) |
| Android 8.0 及更新版本，Android TV | `.apk` | [下载](https://velivpn.com/dl/android/) |

这些链接始终指向最新版本。针对单一处理器的较小 Android 文件：[veli-android](https://github.com/velivpn/veli-android)。

## 安装

### Windows

1. 运行安装程序。
2. 如果看到「Windows 已保护你的电脑」，点「更多信息」，再点「仍要运行」。安装程序暂时还没有 Microsoft 证书签名。想确认文件是我们发布的，可以[校验文件](#校验文件)。
3. 首次启动时，应用会请求管理员权限。没有它，VPN 开不起来。

**便携版。** 解压 `Veli` 文件夹，运行里面的 `Veli.exe`。没有管理员权限时，浏览器和使用 Windows 代理的程序走 VPN；有管理员权限时，整台电脑都走 VPN。密钥和服务器保存在程序旁边的 `data` 文件夹里，可以用密码锁住。便携版没有 kill switch，不会随 Windows 启动，需要手动更新。

### macOS

1. 打开 `.dmg`，把 Veli 拖进「应用程序」。
2. 第一次打开时，macOS 会说无法验证这个应用。关掉提示，打开「系统设置 → 隐私与安全性」，往下找到关于 Veli Client 的那一行，点「仍要打开」。只需要这一次。
3. 点窗口顶部提示里的按钮并输入密码：会安装系统组件，没有它隧道建不起来。

### Linux

Ubuntu、Debian、Mint：

```
sudo apt install ./veli_*_amd64.deb
```

Fedora、Arch：

```
chmod +x Veli-*.AppImage
./Veli-*.AppImage
```

使用 AppImage 时，点窗口顶部提示里的按钮并输入系统密码：系统组件只装一次。`.deb` 已经自带。应用无法在 Ubuntu 20.04 和 Debian 11 上启动。

### Android 和电视

见 [veli-android](https://github.com/velivpn/veli-android)。

### 更新

有新版本时，右上角会出现一条提示，点「更新」即可安装。每个更新都有我们的签名：不是我们发布的文件，应用不会安装。自动检查可以在「设置」→「关于」里关掉。

## 四步连接

1. 安装并打开应用。
2. 打开「配置」→「添加」。
3. 粘贴链接，把文件拖进窗口，或选择「自己的服务器」。
4. 在主页按下大按钮。按钮变绿，下方出现速度，窗口底部显示「已受保护」。

## VPN 服务商的链接

服务商给的任何东西都放进同一个输入框：链接、配置文本、文件或订阅地址。应用会自己识别。

| 你手上有什么 | 长什么样 |
|---|---|
| 单个服务器的链接 | `vless://`、`vmess://`、`trojan://`、`ss://`、`hysteria2://`、`tuic://`、`veli://` |
| 订阅 | 以 `https://` 开头的地址 |
| WireGuard 或 AmneziaWG 文件 | `.conf` |
| OpenVPN 文件 | `.ovpn` |
| Clash 订阅 | 地址或 YAML 文件 |

- 一个链接在「配置」里是一行。订阅是一个分组，里面是它的服务器，会自动更新。
- 「最快」会测速，然后连接最好的服务器。
- 文件夹把配置放在一起：工作、家里、电视用。
- 「⋯」→「手机二维码」把配置传到手机。二维码里有密钥，不要给陌生人看。

不用再装别的程序：WireGuard、AmneziaWG、OpenVPN、sing-box 和 Xray 都已经在应用里。

更多：[链接或订阅](https://velivpn.com/zh/docs/subscriptions/)、[协议](https://velivpn.com/zh/docs/protocols/)

## 自己的服务器

<p>
<img src="images/zh/server.webp" width="70%" alt="应用中的自有服务器">
</p>

你租服务器，其余的交给应用。大约 15 分钟，只需要付主机商的钱。

1. 在任意一家境外主机商租一台最便宜的 VPS，系统选 Ubuntu 24.04。主机商会发来 IP 地址、用户名和密码。
2. 在应用里打开「配置」→「添加」→「自己的服务器」。
3. 填入地址和密码，点「添加服务器」。
4. 「推荐组合」已经选中：两三种互相补充的协议。点「安装推荐组合」。
5. 装好后点「连接」。
6. 要连其他设备，填一个名称，点「添加设备」，再扫描二维码。

之后在同一个页面上还可以：

- 再加一种协议：Veli、VLESS Reality、Hysteria2、AmneziaWG 或 WireGuard、Shadowsocks、OpenVPN、经 CDN 的 VLESS
- 给别人访问权限：访客拿到一个链接，可以用所有协议，也可以限制流量、速度和期限
- 更换端口、DNS 或伪装站点，无需重新安装
- 把整个服务器存成一个带密码的备份，再搬到新服务器

**什么样的服务器合适：** Ubuntu 22.04、24.04 或 26.04，Debian 12 或 13，Fedora 43 或 44，CentOS Stream、Rocky Linux 或 AlmaLinux 9 或 10，Arch Linux，以及 Windows Server 2019、2022、2025。需要 1 GB 内存、公网 IPv4 地址，以及 root 或有 sudo 权限的用户。

更多：[自己的服务器](https://velivpn.com/zh/docs/server/)、[Windows 服务器](https://velivpn.com/zh/docs/windows-server/)。习惯用终端？见 [veli-panel](https://github.com/velivpn/veli-panel)。

## 什么走 VPN

<p>
<img src="images/zh/apps-and-sites.webp" width="70%" alt="应用与网站">
</p>

在「应用与网站」里设置。有两种模式：

- **除以下之外全部走 VPN……** 全部流量进隧道，列表里的直连：银行、本地网站、打印机。默认就是这样。
- **仅以下走 VPN……** 反过来：只有列表里的网站和应用走 VPN。

怎么填列表：

| 什么 | 怎么写 |
|---|---|
| 网站及其子域名 | `example.com` |
| 只匹配这个名称 | `full:login.example.com` |
| 含有这个词的任何名称 | `keyword:google` |
| 地址、网段、范围 | `10.0.0.5`、`10.0.0.0/8`、`10.0.0.1-10.0.0.50` |
| 程序 | 「选择应用」，或填程序名：`telegram.exe` |
| 现成列表 | 500 多个：AI、视频、社交、通讯、游戏、工作 |
| 整个国家直连 | 「整个中国大陆」、「整个俄罗斯」或「整个伊朗」 |

不确定某个网站走哪条路？在页面底部输入它：应用会告诉你它走 VPN 还是直连，以及是哪条规则决定的。

按应用和网站名称的规则适用于 VLESS、VMess、Trojan、Shadowsocks、Hysteria2、TUIC 和 Veli。WireGuard、AmneziaWG 和 OpenVPN 只认 IP 地址。

更多：[分流](https://velivpn.com/zh/docs/routing/)

## 保护

- **Kill switch。** VPN 开着或正在重连时，没有流量会绕过隧道。安装后默认关闭，在「设置」→「安全」里打开。「允许局域网」会放过打印机和路由器。
- **DNS。** 默认用服务器的 DNS。可以开启去广告过滤，也可以用自己的 DNS，包括 DoH 和 DoT。
- **泄漏检查。** 「诊断」→「隐私」会显示网站看到的地址和 DNS，以及 IPv6 有没有绕过隧道。
- **密钥只在你手里。** 配置和密钥只存在你的设备上。备份是带密码的文件。
- **不记录连接日志。** 我们不记录谁从哪里连接，也不记录打开了哪些网站。[隐私](https://velivpn.com/zh/privacy/)

更多：[安全](https://velivpn.com/zh/docs/security/)

## 自动化

都在「设置」里。

- **随系统启动**并马上连接。安装后默认开启。
- **断线重连。** 默认开启。
- **备用服务器。** 失败三次后，应用会换到另一台服务器。默认关闭，需要你自己打开。
- **网络。** 你列出信任的网络。在其他网络里，比如咖啡馆或酒店，应用可以自动开启 VPN，在家可以自动关闭。
- **按时间表**，按星期和时间开关。
- **暂停** 15 分钟、30 分钟或 1 小时，之后 VPN 自己恢复。先打开这个按钮：「设置」→「连接」→「暂停」。
- **快速连接。** 一个按钮同时选好服务器和保护，每个地方一套。

更多：[自动化](https://velivpn.com/zh/docs/automation/)

## 快捷键

| | |
|---|---|
| 连接或断开 | `Ctrl+Enter` |
| 在任何程序里连接或断开 | `Ctrl+Alt+V` |
| 查找任何操作或服务器 | `Ctrl+K` |
| 主页、配置、应用与网站、诊断、设置 | `Ctrl+1` … `Ctrl+5` |
| 新建配置 | `Ctrl+N` |
| 导入文件 | `Ctrl+O` |
| 完整列表 | `F1` |

Mac 上用 ⌘ 代替 Ctrl。

## 连不上时

先打开「诊断」→「全部检查」。它会检查网络、网站、隐私和速度，并告诉你问题在哪。

| 看到什么 | 怎么办 |
|---|---|
| 链接无法识别 | 重新复制，从第一个字符到最后一个。以 `happ://crypt` 开头的链接无法读取：请在服务商后台取普通的订阅地址 |
| 连不上 | 原因写在按钮下方。换一台服务器试试。检查应用有没有管理员权限 |
| 显示已连接，但没有网络 | 网络切断了这类连接。应用会自己换一种方式。还不行就换一台服务器，或用 VLESS Reality |
| 网站打不开 | 开着 kill switch 时，等按钮变绿。检查是不是在「仅以下走 VPN……」模式 |
| 另一个 VPN 开着 | 关掉它，只留一个。两个同时开会互相干扰 |
| 银行打不开 | 「应用与网站」→「从列表中选择」→ 你的国家，或把银行网站加入例外 |
| 找不到打印机 | 「设置」→「安全」→「允许局域网」 |
| 规则不生效 | 点「重新连接」。WireGuard、AmneziaWG 和 OpenVPN 上只有 IP 地址有效 |
| 地址没有变 | 「诊断」→「隐私」。检查模式，以及有没有 IPv6 泄漏 |
| 每次启动 Windows 都要求授权 | 「设置」→「系统」→「随 Windows 启动」 |

更多：[连不上时](https://velivpn.com/zh/docs/troubleshoot/)、[诊断](https://velivpn.com/zh/docs/diagnostics/)

## 简短回答

**免费吗？** 是的。没有付费功能，也没有限制。只有租服务器时才要付主机商的钱。

**一定要有自己的服务器吗？** 不用。任何 VPN 服务商的链接或订阅都可以。

**你们提供服务器吗？** 不提供。Veli 是一个应用：你用它连接自己的服务商或自己的服务器。

**怎么换到另一台电脑？** 在「设置」里做一个备份，再在新电脑上用同一个密码打开。

**Veli 协议是什么？** 我们自己的协议，用于 VPN 被封锁的网络。从外面看，它像浏览器打开了一个普通网站。它可以装在你自己的服务器上，也可以用在支持它的服务商那里。[更多](https://velivpn.com/zh/protocol/)

**能装在路由器上吗？** 可以，见 [veli-routers](https://github.com/velivpn/veli-routers)。

更多：[常见问题](https://velivpn.com/zh/docs/faq/)

## 校验文件

每个文件的 SHA-256 都在[下载页面](https://velivpn.com/zh/download/)底部。你的文件算出来必须一样。

```
certutil -hashfile <文件> SHA256   # Windows
shasum -a 256 <文件>               # macOS
sha256sum <文件>                   # Linux
```

请只从 [velivpn.com](https://velivpn.com/zh/download/) 下载 Veli。

## 更多 Veli 项目

- [veli-android](https://github.com/velivpn/veli-android)：手机、平板和 Android TV
- [veli-panel](https://github.com/velivpn/veli-panel)：`veli` 命令和自建面板
- [veli-routers](https://github.com/velivpn/veli-routers)：OpenWrt、Keenetic、ASUS、MikroTik

## 提问和报告问题

请新建一个 [issue](https://github.com/velivpn/veli/issues)，写明系统、Veli 版本和你的操作。「诊断」里的报告很有帮助：密钥和服务器地址已经从里面去掉了。

不要公开你的链接和密钥：看到链接的人都能连接。

## 关于这个仓库

代码目前是私有的。这个仓库用来放下载链接、文档和问题。安装程序在网站上。

Veli 是免费的。[条款](https://velivpn.com/zh/terms/) · [隐私](https://velivpn.com/zh/privacy/)
