# netbird 0.85.2 für OpenWrt 25.x

[![release](https://img.shields.io/github/v/tag/nagual2/luci-app-netbird?sort=semver&label=release)](https://github.com/nagual2/luci-app-netbird/releases)
[![build-release](https://github.com/nagual2/luci-app-netbird/actions/workflows/build-release.yml/badge.svg)](https://github.com/nagual2/luci-app-netbird/actions/workflows/build-release.yml)
[![netbird](https://img.shields.io/badge/netbird-0.85.2-0088CC)](https://github.com/netbirdio/netbird/releases/tag/v0.85.2)
[![openwrt](https://img.shields.io/badge/OpenWrt-25.x-blue)](https://downloads.openwrt.org/)
[![archs](https://img.shields.io/badge/arch-x86__64%20%7C%20aarch64__cortex--a53-brightgreen)](https://github.com/nagual2/luci-app-netbird/releases)
[![license](https://img.shields.io/badge/license-BSD--3--Clause-blue)](NOTICE)

[English](README.md) | [Русский](README.ru.md) | **Deutsch**

Eigenständiges OpenWrt-Paket, extrahiert aus [openwrt/packages `net/netbird`](https://github.com/openwrt/packages/tree/master/net/netbird), mit aktualisierter Version auf Upstream **[v0.85.2](https://github.com/netbirdio/netbird/releases/tag/v0.85.2)**.

Fertige `apk`-Pakete finden sich in den [Releases](../../releases).

## Warum aktualisieren?

Das Paket springt direkt auf die **Sicherheitsarbeit von Upstream 0.85.0** (die offiziellen OpenWrt-Feeds stehen beim Verfassen auf 0.82.0/0.85.1):

- **#8441** — auf Userspace-WireGuard-Backends konnten Pakete für den *falschen Peer* versiegelt werden;
- **#8457** — geroutete IP-Fragmente konnten Peer-ACLs umgehen und lokale Dienste auf dem Router erreichen;
- **#8454** — IPv6-Verkehr von Peers passierte die Firewall, wenn das Interface keine IPv6-Overlay-Adresse hatte;
- die anfällige Abhängigkeit `pion/dtls` wurde entfernt (GO-2026-4479).

Auch in 0.84.x: Peers mit abgelaufenem Login werden nicht mehr über die Network Map verteilt, der SSH-Server wird nicht mehr durch DROP-Regeln aktiviert, DNAT/Prerouting-Fix für veröffentlichte Container-Ports (#8433).

## Installation (OpenWrt 25.x / apk)

```sh
# neuestes Release für die eigene Architektur laden
URL=$(curl -s https://api.github.com/repos/nagual2/luci-app-netbird/releases/latest \
  | grep -oE 'https://[^"]+x86_64\.apk' | head -1)
curl -L -o /tmp/netbird.apk "$URL"

# Installation oder Upgrade (Konfiguration bleibt erhalten)
apk add --allow-untrusted /tmp/netbird.apk
rm -f /tmp/netbird.apk

/etc/init.d/netbird enable && /etc/init.d/netbird start
netbird up        # Registrierung: Setup-Key oder SSO
netbird status
```

Oder von einer Workstation per SSH:

```sh
./scripts/install-apk.sh <router-host> x86_64              # x86_64
./scripts/install-apk.sh <router-host> aarch64_cortex-a53  # mediatek/filogic (z. B. Xiaomi AX3000T)
```

Unterstützte Architekturen: **x86_64**, **aarch64_cortex-a53** (mediatek/filogic). Upgrade über das Standardpaket von 25.12 funktioniert; das procd-init script und die Dateien unter `/etc/config` bleiben erhalten.

## Selbst bauen

Benötigt Linux (oder WSL2). Das SDK wird automatisch geladen:

```sh
./scripts/build-apk-sdk.sh                    # x86_64
SDK_URL=https://downloads.openwrt.org/releases/25.12.5/targets/mediatek/filogic/openwrt-sdk-25.12.5-mediatek-filogic_gcc-14.3.0_musl.Linux-x86_64.tar.zst \
  ./scripts/build-apk-sdk.sh                  # aarch64_cortex-a53
```

Ausgabe in `dist/`. Hinweis zu WSL: make mit sauberem PATH ausführen — Windows-Interop-Pfade wie `Program Files (x86)` brechen OpenWrt-Rezepte (`syntax error near unexpected token '('`). Das Build-Skript berücksichtigt das bereits.

Die CI baut beide Architekturen bei jedem Push nach `main`; Tag-Pushes (`v*`) hängen die Pakete an ein GitHub Release an.

## Synchronisation mit Upstream

Der Paketbaum spiegelt `net/netbird` aus dem Upstream-Zweig `openwrt-25.12`:

```sh
./scripts/sync-from-upstream.sh
```

Stand der Synchronisation und offener PR: siehe [UPSTREAM.md](UPSTREAM.md).

| Zweig | Standard-Version | Dieses Repo |
|---|---|---|
| master | 0.85.1 | **0.85.2-1** |
| openwrt-25.12 | 0.82.0 | **0.85.2-1** |

## Getestet

| Phase | Umgebung |
|---|---|
| Kompilieren | OpenWrt SDK 25.12.5, x86_64 + mediatek/filogic (aarch64_cortex-a53) |
| Ausführen | OpenWrt 25.12.4 x86_64 VM: Upgrade → 0.85.2, procd-Dienst läuft, CLI/Daemon melden 0.85.2 |

Hinweis: nach dem `apk add`-Upgrade läuft der Daemon weiter mit dem alten Binary — einmal neu starten: `/etc/init.d/netbird restart`.

## Lizenz

BSD-3-Clause (netbird), GPL-2.0 (OpenWrt-Paketierung) — siehe [NOTICE](NOTICE).
