<img src="icon.png" width="96" alt="Veli">

# Veli VPN

[English](README.md) · **Русский**

Бесплатный VPN-клиент для Windows, macOS, Linux, Android и Android TV. Вставьте ссылку от своего VPN-сервиса или поставьте VPN на свой сервер прямо из приложения. Без регистрации и почты.

**[Скачать последнюю версию](https://github.com/velivpn/veli/releases/latest)** · [Сайт](https://velivpn.com/ru/) · [Справка](https://velivpn.com/ru/docs/)

## Скачать

| Система | Что брать | С сайта |
|---|---|---|
| Windows 10 и 11, x64 | установщик, `.exe` | [Скачать](https://velivpn.com/dl/windows/) |
| Windows без установки | portable, `.zip` | [Скачать](https://velivpn.com/dl/windows-portable/) |
| macOS 12 и новее, Apple Silicon и Intel | `.dmg` | [Скачать](https://velivpn.com/dl/macos-arm64/) |
| Ubuntu 22.04+, Debian 12+ | `.deb`, x86_64 | [Скачать](https://velivpn.com/dl/linux-deb/) |
| Ubuntu 22.04+, Debian 12+ на ARM64 | `.deb`, ARM64 | [Скачать](https://velivpn.com/dl/linux-deb-arm64/) |
| Fedora 40+, Arch | `.AppImage` | [Скачать](https://velivpn.com/dl/linux-appimage/) |
| Android 8.0 и новее, Android TV | `.apk` | [Скачать](https://velivpn.com/dl/android/) |

Если сайт у вас не открывается, те же файлы лежат в [Releases](https://github.com/velivpn/veli/releases/latest). Файлы для Android: [veli-android](https://github.com/velivpn/veli-android/releases/latest).

Что спросит первый запуск на каждой системе: [Установка и обновление](https://velivpn.com/ru/docs/install/).

## Что умеет

- Подключает ссылки, файлы и подписки: VLESS Reality, VMess, Trojan, Shadowsocks, Hysteria2, TUIC, WireGuard, AmneziaWG, OpenVPN
- Ставит VPN на ваш сервер по SSH: [как это работает](https://velivpn.com/ru/veli-server/)
- Пускает через VPN только нужные сайты и приложения, остальное идёт напрямую
- Умеет kill switch, проверяет утечки DNS и IPv6 и объясняет, почему сайт не открывается
- Есть свой [протокол Veli](https://velivpn.com/ru/protocol/) для сетей, где VPN блокируют

## Проверить файл

В каждом выпуске есть файл `SHA256SUMS`. Сумма скачанного файла должна совпасть со строкой, где стоит его имя.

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

Скачивайте Veli только отсюда и с [velivpn.com](https://velivpn.com/ru/download/).

## Вопросы и ошибки

Сначала загляните в [справку](https://velivpn.com/ru/docs/troubleshoot/). Если ответа там нет, создайте [issue](https://github.com/velivpn/veli/issues), можно по-русски. Не публикуйте свои ссылки и ключи: по ссылке подключится любой, кто её увидит.

## Об этом репозитории

Здесь установщики и эта страница. Исходный код не опубликован, поэтому в архивах "Source code", которые GitHub сам добавляет к выпуску, лежит только эта страница.

Veli бесплатный. [Условия](https://velivpn.com/ru/terms/) · [Конфиденциальность](https://velivpn.com/ru/privacy/)

Внутри установщиков есть sing-box и OpenVPN под лицензией GPL. Архивы с их исходным кодом приложены к каждому выпуску.
