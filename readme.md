# Winload for MiWiFi Router 3G (MIPS)

> Fork of [winload](https://github.com/VincentZyuApps/winload) — cross-compiled for **Xiaomi Mi Router 3G** (MediaTek MT7621, MIPS32 Little-Endian, OpenWrt 23.05).

![Router Info](docs/小米路由器的fastfetch和uname-a和etc-os-release信息呢.png)

> Want to know more about this router (appearance, where to buy, etc.)? See [this discussion](https://github.com/fastfetch-cli/fastfetch/discussions/2271).

| Router Front | Router Back Label | Xianyu Listing |
|:-:|:-:|:-:|
| ![Router Front](docs/r3g-front.jpg) | ![Router Back](docs/r3g-back.jpg) | ![Xianyu Listing](docs/r3g-xianyu.jpg) |

| TUI Graph | F3 Debug Info |
|:-:|:-:|
| ![TUI Graph](docs/winload在小米路由器R3G的字符画图表.preview.png) | ![F3 Debug](docs/winload在小米路由器R3G的F3信息.preview.png) |

## Quick Start

```bash
# Download from GitHub Releases
# https://github.com/VincentZyu233/winload_ForMiWifiRouter3G/releases

scp ./winload-*-mipsel-unknown-linux-musl root@<router-ip>:/usr/bin/winload
chmod +x /usr/bin/winload
winload
```

## Build Info

| Item | Value |
|------|-------|
| Target | `mipsel-unknown-linux-musl` |
| Toolchain | Rust nightly + `-Zbuild-std=std,panic_abort` |
| Linking | Dynamic (musl, soft-float) |
| Float | Software (`mipsel-linux-muslsf-gcc`) |
| Tool | `cross` + Docker |
| CI | [`.github/workflows/build_mips.yml`](.github/workflows/build_mips.yml) |

## Pitfalls & Fixes

Cross-compiling a Rust TUI app for OpenWrt MIPS is non-trivial. Here's what we hit and how we fixed it:

| Problem | Root Cause | Fix |
|---------|-----------|-----|
| `AtomicU64` compile error | MIPS32 has no 64-bit atomic instructions | `AtomicU64` -> `AtomicU32` in `loopback.rs` |
| Binary "not found" on router | Linked against glibc (`/lib/ld.so.1`), OpenWrt uses musl | Switch target to `mipsel-unknown-linux-musl` |
| Segfault on startup | Default `mipsel-linux-gnu` uses hard-float; MT7621 / OpenWrt requires soft-float | Use `musl` target (cross image linker is `mipsel-linux-muslsf-gcc`, already soft-float) |
| TUI "Not a tty" (ENOTTY) | crossterm uses `rustix` for direct syscalls; `rustix`'s MIPS termios ioctl may not work correctly under dropbear SSH | Enable crossterm `libc` feature to go through musl C library instead |
| TUI "Not a tty" from `window_size()` | crossterm hardcodes `File::open("/dev/tty")` for `TIOCGWINSZ` ioctl; `/dev/tty` under dropbear doesn't support it | Bypass `ratatui::init()`, use `libc::ioctl(STDIN_FILENO, TIOCGWINSZ)` directly |

## Verify

```bash
file winload-*-mipsel-unknown-linux-musl
# Expected: ELF 32-bit LSB pie executable, MIPS, MIPS32 rel2 ... interpreter /lib/ld-musl-mipsel-sf.so.1

ls -lah winload-*-mipsel-unknown-linux-musl

sha256sum winload-*-mipsel-unknown-linux-musl
# Compare with the sha256 hash on GitHub Releases page
```

---

![winload](https://socialify.git.ci/VincentZyu233/winload/image?custom_language=Rust&description=1&forks=1&issues=1&language=1&logo=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F250448479%3Fs%3D200%26v%3D4&name=1&owner=1&pulls=1&stargazers=1&theme=Auto)

# Winload <img src="https://github.com/user-attachments/assets/62fec846-0442-47f6-bbba-78acdc8803ef" height="32px">

> A lightweight, real-time CLI tool for monitoring network bandwidth and traffic, inspired by Linux's nload.

> **[📖 English](readme.md)**
> **[📖 简体中文(大陆)](readme.zh-cn.md)**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/VincentZyuApps/winload)
[![Gitee](https://img.shields.io/badge/Gitee-C71D23?style=for-the-badge&logo=gitee&logoColor=white)](https://gitee.com/vincent-zyu/winload)
> 👆 Click the badges above to jump to upstream **GitHub** (VincentZyuApps/winload) or **Gitee** (incent-zyu/winload).
