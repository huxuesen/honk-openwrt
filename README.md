# honk-openwrt

Independent packaging of [daeuniverse/honk](https://github.com/daeuniverse/honk)
for OpenWrt (aarch64_cortex-a53, apk), decoupled from firmware builds.

- Core: official upstream precompiled `aarch64-unknown-linux-musl-full`
  release tarball, pinned to **v0.1.0-beta.7** (beta.8 has a kernel panic
  report; do not bump until fixed upstream). SHA256 verified against the
  upstream `SHA256SUMS` in CI.
- Packaging: `apk mkpkg` (Alpine apk-tools) with a minimal own procd init
  script and UCI config. No LuCI package; use honk's built-in Doona panel.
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
apk add --allow-untrusted honk-*.apk
vi /etc/honk/config.dae
uci set honk.config.enabled=1; uci commit honk
/etc/init.d/honk enable; /etc/init.d/honk start
```
