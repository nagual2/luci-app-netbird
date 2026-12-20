# netbird 0.85.2 для OpenWrt 25.x

[![release](https://img.shields.io/github/v/tag/nagual2/luci-app-netbird?sort=semver&label=release)](https://github.com/nagual2/luci-app-netbird/releases)
[![build-release](https://github.com/nagual2/luci-app-netbird/actions/workflows/build-release.yml/badge.svg)](https://github.com/nagual2/luci-app-netbird/actions/workflows/build-release.yml)
[![netbird](https://img.shields.io/badge/netbird-0.85.2-0088CC)](https://github.com/netbirdio/netbird/releases/tag/v0.85.2)
[![openwrt](https://img.shields.io/badge/OpenWrt-25.x-blue)](https://downloads.openwrt.org/)
[![archs](https://img.shields.io/badge/arch-x86__64%20%7C%20aarch64__cortex--a53-brightgreen)](https://github.com/nagual2/luci-app-netbird/releases)
[![license](https://img.shields.io/badge/license-BSD--3--Clause-blue)](NOTICE)

[English](README.md) | **Русский** | [Deutsch](README.de.md)

Автономный пакет OpenWrt, выделенный из [openwrt/packages `net/netbird`](https://github.com/openwrt/packages/tree/master/net/netbird) с обновлением версии до апстримной **[v0.85.2](https://github.com/netbirdio/netbird/releases/tag/v0.85.2)**.

Готовые `apk`-пакеты — в разделе [Releases](../../releases).

## Зачем обновляться

Пакет перепрыгивает сразу на **секьюрити-работу апстрима 0.85.0** (официальные фиды OpenWrt на момент написания — 0.82.0/0.85.1):

- **#8441** — на userspace WireGuard-бэкендах пакеты шифровались *не тому пиру*;
- **#8457** — роутинг IP-фрагментов в обход peer-ACL — доступ к локальным сервисам роутера;
- **#8454** — IPv6-трафик пиров проходил firewall, когда у интерфейса нет IPv6-адреса оверлея;
- удалена уязвимая зависимость `pion/dtls` (GO-2026-4479).

Также в 0.84.x: пиры с истёкшим логином больше не раздаются через network map, SSH-сервер больше не активируется DROP-правилами, фикс DNAT/prerouting для опубликованных портов контейнеров (#8433).

## Установка (OpenWrt 25.x / apk)

```sh
# скачать последний релиз под свою архитектуру
URL=$(curl -s https://api.github.com/repos/nagual2/luci-app-netbird/releases/latest \
  | grep -oE 'https://[^"]+x86_64\.apk' | head -1)
curl -L -o /tmp/netbird.apk "$URL"

# установка или обновление (конфиг сохраняется)
apk add --allow-untrusted /tmp/netbird.apk
rm -f /tmp/netbird.apk

/etc/init.d/netbird enable && /etc/init.d/netbird start
netbird up        # регистрация: setup key или SSO
netbird status
```

Либо с рабочей машины по SSH:

```sh
./scripts/install-apk.sh <router-host> x86_64              # x86_64
./scripts/install-apk.sh <router-host> aarch64_cortex-a53  # mediatek/filogic (напр. Xiaomi AX3000T)
```

Поддерживаемые архитектуры: **x86_64**, **aarch64_cortex-a53** (mediatek/filogic). Апгрейд поверх стокового пакета 25.12 работает; procd init-скрипт и конфиги в `/etc/config` сохраняются.

## Сборка из исходников

Нужен Linux (или WSL2). SDK скачивается автоматически:

```sh
./scripts/build-apk-sdk.sh                    # x86_64
SDK_URL=https://downloads.openwrt.org/releases/25.12.5/targets/mediatek/filogic/openwrt-sdk-25.12.5-mediatek-filogic_gcc-14.3.0_musl.Linux-x86_64.tar.zst \
  ./scripts/build-apk-sdk.sh                  # aarch64_cortex-a53
```

Результат в `dist/`. Замечание для WSL: make нужно запускать с чистым PATH — Windows-пути вида `Program Files (x86)` ломают рецепты OpenWrt (`syntax error near unexpected token '('`). Скрипт сборки это уже учитывает.

CI собирает обе архитектуры на каждый push в `main`; push тега (`v*`) прикрепляет пакеты к GitHub Release.

## Синхронизация с апстримом

Дерево пакета зеркалирует `net/netbird` из ветки `openwrt-25.12`:

```sh
./scripts/sync-from-upstream.sh
```

Состояние синка и открытый PR — в [UPSTREAM.md](UPSTREAM.md).

| Ветка | Стоковая версия | Этот репо |
|---|---|---|
| master | 0.85.1 | **0.85.2-1** |
| openwrt-25.12 | 0.82.0 | **0.85.2-1** |

## Тестирование

| Этап | Окружение |
|---|---|
| Сборка | OpenWrt SDK 25.12.5, x86_64 + mediatek/filogic (aarch64_cortex-a53) |
| Запуск | OpenWrt 25.12.4 x86_64 VM: апгрейд → 0.85.2, сервис procd running, CLI/daemon 0.85.2 |

Примечание: после апгрейда через `apk add` работающий демон остаётся на старом бинарнике — нужен один рестарт: `/etc/init.d/netbird restart`.

## Лицензия

BSD-3-Clause (netbird), GPL-2.0 (упаковка OpenWrt) — см. [NOTICE](NOTICE).
