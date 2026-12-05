# Winload for 小米路由器 3G (MIPS)

> [winload](https://github.com/VincentZyuApps/winload) 的 Fork —— 为**小米路由器 3G**（联发科 MT7621, MIPS32 小端序, OpenWrt 23.05）交叉编译。

![路由器信息](docs/小米路由器的fastfetch和uname-a和etc-os-release信息呢.png)

> 想了解更多路由器信息（外观、闲鱼商品页等）？请看[这个讨论](https://github.com/fastfetch-cli/fastfetch/discussions/2271)。

| 路由器正面实拍 | 背面铭牌信息 | 闲鱼商品页 |
|:-:|:-:|:-:|
| ![路由器正面](docs/r3g-front.jpg) | ![路由器背面](docs/r3g-back.jpg) | ![闲鱼商品页](docs/r3g-xianyu.jpg) |

| TUI 图表 | F3 调试信息 |
|:-:|:-:|
| ![TUI 图表](docs/winload在小米路由器R3G的字符画图表.preview.png) | ![F3 调试](docs/winload在小米路由器R3G的F3信息.preview.png) |

## 快速开始

```bash
# 从 GitHub Releases 下载
# https://github.com/VincentZyu233/winload_ForMiWifiRouter3G/releases

scp ./winload-*-mipsel-unknown-linux-musl root@<路由器IP>:/usr/bin/winload
chmod +x /usr/bin/winload
winload
```

## 构建信息

| 项目 | 值 |
|------|------|
| 目标 | `mipsel-unknown-linux-musl` |
| 工具链 | Rust nightly + `-Zbuild-std=std,panic_abort` |
| 链接方式 | 动态链接 (musl, soft-float) |
| 浮点 | 软浮点 (`mipsel-linux-muslsf-gcc`) |
| 构建工具 | `cross` + Docker |
| CI | [`.github/workflows/build_mips.yml`](.github/workflows/build_mips.yml) |

## 踩坑记录

给 OpenWrt MIPS 交叉编译 Rust TUI 程序并不简单，以下是遇到的问题和解决方案：

| 问题 | 根本原因 | 解决方案 |
|------|---------|---------|
| `AtomicU64` 编译报错 | MIPS32 没有 64 位原子指令 | `loopback.rs` 中 `AtomicU64` -> `AtomicU32` |
| 路由器上运行提示 "not found" | 链接了 glibc（`/lib/ld.so.1`），OpenWrt 用的是 musl | 切换目标为 `mipsel-unknown-linux-musl` |
| 启动时段错误 (Segfault) | `mipsel-linux-gnu` 默认硬浮点；MT7621 / OpenWrt 需要软浮点 | 使用 `musl` 目标（cross 镜像的链接器 `mipsel-linux-muslsf-gcc` 已经是软浮点） |
| TUI 报错 "Not a tty" (ENOTTY) | crossterm 默认用 `rustix` 做直接系统调用；在 dropbear SSH 下 MIPS 的 termios ioctl 可能不正确 | 启用 crossterm 的 `libc` feature，走 musl C 库 |
| `window_size()` 报 "Not a tty" | crossterm 硬编码 `File::open("/dev/tty")` 获取窗口大小；dropbear 下 `/dev/tty` 的 ioctl 不支持 | 绕过 `ratatui::init()`，直接用 `libc::ioctl(STDIN_FILENO, TIOCGWINSZ)` |

## 校验

```bash
file winload-*-mipsel-unknown-linux-musl
# 预期：ELF 32-bit LSB pie executable, MIPS, MIPS32 rel2 ... interpreter /lib/ld-musl-mipsel-sf.so.1

ls -lah winload-*-mipsel-unknown-linux-musl

sha256sum winload-*-mipsel-unknown-linux-musl
# 与 GitHub Releases 页面上的 sha256 哈希值对比
```

---

![winload](https://socialify.git.ci/VincentZyu233/winload/image?custom_language=Rust&description=1&forks=1&issues=1&language=1&logo=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F250448479%3Fs%3D200%26v%3D4&name=1&owner=1&pulls=1&stargazers=1&theme=Auto)

# Winload <img src="https://github.com/user-attachments/assets/62fec846-0442-47f6-bbba-78acdc8803ef" height="32px">

> 轻量级实时终端网络流量监控工具，灵感来自 Linux 的 nload。

> **[📖 English](readme.md)**
> **[📖 简体中文(大陆)](readme.zh-cn.md)**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/VincentZyuApps/winload)
[![Gitee](https://img.shields.io/badge/Gitee-C71D23?style=for-the-badge&logo=gitee&logoColor=white)](https://gitee.com/vincent-zyu/winload)
> 👆 点击上方徽章跳转到上游 **GitHub**（VincentZyuApps/winload）或 **Gitee**（incent-zyu/winload）。
