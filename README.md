# Steam Deck LCD + Kubuntu 26.04：Fcitx 5 与 fcitx5-osk 配置

这是一次真实设备上的输入法整合记录，目标是在 Steam Deck LCD 的 Kubuntu 26.04 LTS / Plasma Wayland 中使用 Fcitx 5 中文输入、触屏屏幕键盘、SDDM 登录界面键盘，以及 ChatGPT 和 GitHub Desktop 桌面应用里的中文输入。

本仓库记录的是一套**已在一台 Steam Deck LCD 上工作的配置**，并提供对应的配置副本、完整操作步骤，以及适用于上游 `fcitx5-osk` 的补丁。它不是 Valve、Kubuntu、KDE、Fcitx、OpenAI 或 `fcitx5-osk` 上游的官方项目。

## 测试环境快照

| 项目 | 记录值 |
| --- | --- |
| 设备 | Steam Deck LCD，Valve Jupiter，board revision 1 |
| 系统 | Kubuntu 26.04.1 LTS / Ubuntu 26.04 `resolute` |
| 桌面 | KDE Plasma 6.6.7，Wayland |
| 内核 | `7.0.0-48-generic` |
| Fcitx 5 | APT 安装，5.1.19；中文附加组件和拼音 5.1.12 |
| 屏幕键盘 | 从源码构建的 `fcitx5-osk`，本仓库补丁基于上游 commit `4f9db789aa840fa5acf2eae90d1a3621c84d7850` |
| 快照日期 | 2026-12-12 |

软件包会随 Kubuntu 更新。复现时请以当前仓库、APT 和上游项目状态为准。

## 目录

- [安装与配置步骤](docs/setup-zh_CN.md)：从系统更新到 KWin、SDDM、托盘，以及 ChatGPT 和 GitHub Desktop 桌面应用的完整流程。
- [当前配置快照](docs/captured-configuration.md)：已公开配置文件、版本信息和隐私处理说明。
- [`configs/`](configs)：从当前设备整理出的可复用配置副本。
- [`patches/fcitx5-osk-steam-deck.patch`](patches/fcitx5-osk-steam-deck.patch)：针对这套 Steam Deck 配置的上游补丁。
- [`NOTICE.md`](NOTICE.md)：上游来源与许可边界。

## 方案概览

Kubuntu 自带的 Plasma 屏幕键盘能输入英文，但这台机器上的使用目标是让屏幕键盘与 Fcitx 5 的中文输入共享输入链路。因此，KWin 的 Wayland 虚拟键盘提供程序使用 `Fcitx 5 Osk Kwin Launcher`，由 `fcitx5-osk` 提供触屏键盘。

Steam Deck LCD 虽有触摸屏，但在当前配置中不总是进入 KWin 平板模式。补丁给启动器增加 `--show-on-text-input` 选项，让文本输入焦点也能触发屏幕键盘。`fcitx5-osk-key-helper` 通过受限的系统服务补足 Wayland 下修饰键事件；托盘可显示、隐藏、启动、退出和重启 OSK。新增的 Fcitx 模块会在 OSK 退出后把输入界面切回实体键盘模式，让 Fcitx 候选窗和托盘项恢复。退出只关闭 OSK，KWin 提供程序和 Fcitx 5 进程继续运行；这个开关仅作用于当前 Plasma 会话，不影响开机自启或 SDDM。

ChatGPT Linux 桌面应用和 Flathub 版 GitHub Desktop 都基于 Electron。本机为它们的启动项加入 `--ozone-platform=wayland --enable-wayland-ime --wayland-text-input-version=3` 后，Fcitx 中文输入（包括屏幕键盘输入）均可正常使用。GitHub Desktop 使用用户级 `.desktop` 覆盖项；样例见 [`configs/github-desktop/`](configs/github-desktop/)。应用升级后应重新确认这些参数仍受支持。

## 快速复现

完整命令、用户级与系统级安装的区别，以及 SDDM 的安全边界，都写在[详细步骤](docs/setup-zh_CN.md)。核心顺序如下：

Kubuntu 26.04 新装后通常没有预装 Fcitx 5 中文输入组件。开始配置前，先通过 APT 安装 Fcitx 5、中文附加组件和 Lua 支持：

```bash
sudo apt update
sudo apt install fcitx5 fcitx5-chinese-addons fcitx5-pinyin fcitx5-module-lua
im-config -n fcitx5
```

软件包名对应 **Fcitx 5** (`fcitx5`)、**Fcitx 5 - Chinese Addons** (`fcitx5-chinese-addons`) 和 **Fcitx 5 - Lua Support** (`fcitx5-module-lua`)。中文附加组件依赖 `fcitx5-pinyin`，并将 Lua 支持列为推荐包；常规 APT 安装通常会自动安装推荐包。命令中仍明确列出 Lua 支持，确保关闭 APT 推荐包时也能装齐。详见[完整安装步骤](docs/setup-zh_CN.md)。

核心配置顺序：

1. 配置 APT 版 Fcitx 5 与拼音。
2. 在上游 `fcitx5-osk` 的指定基线上应用本仓库补丁。
3. 安装 OSK、KWin 启动器、托盘；为 SDDM 再做系统级安装。
4. 在 KWin 虚拟键盘设置中选中 Fcitx 5 OSK KWin Launcher。
5. 启用 `fcitx5-osk-key-helper`，为 ChatGPT 和 GitHub Desktop 配置 Wayland IME 启动参数。

```bash
git clone https://github.com/fortime/fcitx5-osk.git
cd fcitx5-osk
git checkout 4f9db789aa840fa5acf2eae90d1a3621c84d7850
git apply --unidiff-zero /path/to/steam-deck-kubuntu-fcitx5/patches/fcitx5-osk-steam-deck.patch
```

## 许可

本仓库的文档、配置样例和原创 Steam Deck 集成修改以 MIT License 发布，见 [`LICENSE`](LICENSE)。补丁是对上游 MIT 项目的修改；使用补丁时须保留上游 `LICENSE` 和版权声明。具体边界见 [`NOTICE.md`](NOTICE.md)。

## English

An end-to-end, device-tested Fcitx 5 and `fcitx5-osk` setup for a Steam Deck LCD running Kubuntu 26.04 LTS / KDE Plasma Wayland. It includes reusable configuration snapshots, detailed installation notes, a patch against a pinned upstream commit, SDDM integration, a tray controller, and native Wayland IME launch options for the ChatGPT Linux desktop app and GitHub Desktop Flatpak. See [`docs/setup-zh_CN.md`](docs/setup-zh_CN.md) and [`docs/captured-configuration.md`](docs/captured-configuration.md). This is an independent community configuration, not an official Valve, Kubuntu, KDE, Fcitx, OpenAI, or upstream `fcitx5-osk` project.
