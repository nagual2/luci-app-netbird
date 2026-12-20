# netbird 0.85.2 for OpenWrt 25.x

[![release](https://img.shields.io/github/v/tag/nagual2/luci-app-netbird?sort=semver&label=release)](https://github.com/nagual2/luci-app-netbird/releases)
[![build-release](https://github.com/nagual2/luci-app-netbird/actions/workflows/build-release.yml/badge.svg)](https://github.com/nagual2/luci-app-netbird/actions/workflows/build-release.yml)
[![netbird](https://img.shields.io/badge/netbird-0.85.2-0088CC)](https://github.com/netbirdio/netbird/releases/tag/v0.85.2)
[![openwrt](https://img.shields.io/badge/OpenWrt-25.x-blue)](https://downloads.openwrt.org/)
[![archs](https://img.shields.io/badge/arch-x86__64%20%7C%20aarch64__cortex--a53-brightgreen)](https://github.com/nagual2/luci-app-netbird/releases)
[![license](https://img.shields.io/badge/license-BSD--3--Clause-blue)](NOTICE)

[English](README.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

Standalone OpenWrt package extracted from [openwrt/packages `net/netbird`](https://github.com/openwrt/packages/tree/master/net/netbird) with the version bumped to upstream **[v0.85.2](https://github.com/netbirdio/netbird/releases/tag/v0.85.2)**.

Prebuilt `apk` packages are available in [Releases](../../releases).

## Why update

The package jumps straight to the upstream **0.85.0 security work** (the official OpenWrt feeds ship 0.82.0/0.85.1 at the time of writing):

- **#8441** — on userspace WireGuard backends, packets could be sealed for the *wrong peer*;
- **#8457** — routed IP fragments could bypass peer ACLs and reach local services on the router;
- **#8454** — IPv6 traffic from peers could pass the firewall when the interface has no IPv6 overlay address;
- vulnerable `pion/dtls` dependency removed (GO-2026-4479).

Also notable in 0.84.x: peers with expired logins are no longer distributed via the network map, the SSH server is no longer activated by DROP rules, DNAT/prerouting fix for published container ports (#8433).

## Install (OpenWrt 25.x / apk)

```sh
# download latest release for your arch
URL=$(curl -s https://api.github.com/repos/nagual2/luci-app-netbird/releases/latest \
  | grep -oE 'https://[^"]+x86_64\.apk' | head -1)
curl -L -o /tmp/netbird.apk "$URL"

# install or upgrade (keeps config)
apk add --allow-untrusted /tmp/netbird.apk
rm -f /tmp/netbird.apk

/etc/init.d/netbird enable && /etc/init.d/netbird start
netbird up        # register: setup key or SSO
netbird status
```

Or from a workstation with SSH access:

```sh
./scripts/install-apk.sh <router-host> x86_64            # x86_64
./scripts/install-apk.sh <router-host> aarch64_cortex-a53  # mediatek/filogic (e.g. Xiaomi AX3000T)
```

Supported architectures: **x86_64**, **aarch64_cortex-a53** (mediatek/filogic). Upgrading over the stock 25.12 package works; the procd init script and `/etc/config` files are preserved.

## Build from source

Requires Linux (or WSL2). The SDK is downloaded automatically:

```sh
./scripts/build-apk-sdk.sh                    # x86_64
SDK_URL=https://downloads.openwrt.org/releases/25.12.5/targets/mediatek/filogic/openwrt-sdk-25.12.5-mediatek-filogic_gcc-14.3.0_musl.Linux-x86_64.tar.zst \
  ./scripts/build-apk-sdk.sh                  # aarch64_cortex-a53
```

Output goes to `dist/`. WSL note: run make with a clean PATH — Windows interop entries like `Program Files (x86)` break OpenWrt recipes (`syntax error near unexpected token '('`). The build script already handles this.

CI builds both architectures on every push to `main`; tagged pushes (`v*`) attach packages to a GitHub Release.

## Sync from upstream

The package tree mirrors `net/netbird` from the upstream `openwrt-25.12` branch:

```sh
./scripts/sync-from-upstream.sh
```

See [UPSTREAM.md](UPSTREAM.md) for the sync state and the open PR.

| Branch | Stock version | This repo |
|---|---|---|
| master | 0.85.1 | **0.85.2-1** |
| openwrt-25.12 | 0.82.0 | **0.85.2-1** |

## Tested

| Stage | Environment |
|---|---|
| Compile | OpenWrt SDK 25.12.5, x86_64 + mediatek/filogic (aarch64_cortex-a53) |
| Run | OpenWrt 25.12.4 x86_64 VM: upgrade → 0.85.2, procd service running, CLI/daemon report 0.85.2 |

Note: after an `apk add` upgrade the running daemon keeps the old binary until restarted — do one `/etc/init.d/netbird restart`.

## License

BSD-3-Clause (netbird), GPL-2.0 (OpenWrt packaging) — see [NOTICE](NOTICE).
