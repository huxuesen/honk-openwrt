# honk-openwrt

Independent packaging of [daeuniverse/honk](https://github.com/daeuniverse/honk)
for OpenWrt (aarch64_cortex-a53, apk), decoupled from firmware builds.

- Core: official upstream precompiled `aarch64-unknown-linux-musl-full`
  release tarball, pinned to **v0.1.0-beta.7** (beta.8 has a kernel panic
  report; do not bump until fixed upstream). SHA256 verified against the
  upstream `SHA256SUMS` in CI.
- Packaging: `apk mkpkg` (Alpine apk-tools) with the upstream procd init/UCI config
  (daeuniverse/openwrt-packages @ dc67143, GPL-3.0-or-later) plus a
  `luci-app-honk` package (arch all) vendored from the same feed
  (luci-app-honk + luci-lib-daeuniverse, zh i18n not included).
  The LuCI Start-at-boot switch writes `honk.config.enabled`, which the
  init script checks at boot; config file option is
  `honk.config.config_file` (default `/etc/honk/config.dae`).
- Firmware side must provide: kernel BTF, `vmlinux-btf-builtin`,
  `kmod-veth`, `kmod-sched-bpf`, `kmod-nfnetlink-queue` (declared as apk
  dependencies).

Approach informed by studying kenzok8/openwrt-honk (core precompiled in CI,
OpenWrt side only packages) and daeuniverse/openwrt-packages; implementation
here is original and minimal. Core binary is upstream's, not recompiled —
if a self-compiled core is ever needed, replace the download step with a
rustup+zig cross build of the pinned tag.

## Install

```sh
apk add --allow-untrusted honk-*.apk luci-app-honk-*.apk
vi /etc/honk/config.dae
uci set honk.config.enabled=1; uci commit honk
/etc/init.d/honk enable; /etc/init.d/honk start
```
