# 完整安装与配置步骤

以下步骤整理自一台 Steam Deck LCD + Kubuntu 26.04.1 LTS 的工作配置。补丁基于上游 `fcitx5-osk` commit `4f9db789aa840fa5acf2eae90d1a3621c84d7850`；不要直接把它应用到任意上游版本。补丁采用零上下文格式以避免复制上游空白行中的尾随空格，因此必须先检出指定 commit 并通过 `--unidiff-zero` 应用。

## 1. 更新系统并安装 APT 版 Fcitx 5

本机先完成系统升级：

```bash
sudo apt update
sudo apt full-upgrade
```

这次系统升级也修复了本机 USB-C 扩展坞断连问题；它不是中文输入所需的特殊步骤，但建议先让 Kubuntu 处于完整更新状态。

Kubuntu 26.04 新装后通常不会自带 Fcitx 5 和中文输入组件。先安装以下 APT 软件包：

```bash
sudo apt install fcitx5 fcitx5-chinese-addons fcitx5-pinyin fcitx5-module-lua
im-config -n fcitx5
```

对应的软件包名为 **Fcitx 5** (`fcitx5`)、**Fcitx 5 - Chinese Addons** (`fcitx5-chinese-addons`) 和 **Fcitx 5 - Lua Support** (`fcitx5-module-lua`)。在 Ubuntu 26.04 中，中文附加组件依赖 `fcitx5-pinyin`，并将 Lua 模块列为推荐包而非硬性依赖；APT 通常会自动安装推荐包，但上面的命令明确列出 Lua 模块，避免关闭推荐包时漏装。可查看 Ubuntu 的 [`fcitx5-chinese-addons` 软件包信息](https://packages.ubuntu.com/resolute/fcitx5-chinese-addons)和 [`fcitx5-module-lua` 软件包信息](https://packages.ubuntu.com/resolute/fcitx5-module-lua)。

注销并重新登录 Plasma。通过 Fcitx 5 配置工具添加 **Keyboard - English (US)** 和 **Pinyin**，并按需设置输入法快捷键。当前配置使用 APT 版 Fcitx 5，而非 Flatpak 版。

可将 `configs/fcitx5/` 中的文件复制到 `~/.config/fcitx5/`。复制前备份现有目录；`profile` 会把默认输入组设为 US 键盘与拼音。`conf/pinyin.conf` 是当前拼音偏好快照，启用了云拼音；若不想把输入拼音发送给远程云服务，请先在 Fcitx 设置里关闭云拼音，再使用该文件。

在本仓库根目录执行以下命令可套用公开的配置副本：

```bash
mkdir -p ~/.config/fcitx5/conf
if [ -d ~/.config/fcitx5 ] && [ ! -e ~/.config/fcitx5.backup ]; then
  cp -a ~/.config/fcitx5 ~/.config/fcitx5.backup
fi
install -m 0644 configs/fcitx5/config ~/.config/fcitx5/config
install -m 0644 configs/fcitx5/profile ~/.config/fcitx5/profile
install -m 0644 configs/fcitx5/conf/pinyin.conf ~/.config/fcitx5/conf/pinyin.conf
```

## 2. 获取并应用 `fcitx5-osk` 补丁

安装构建依赖。不同 Kubuntu 镜像中的版本会变化；本配置使用 CMake 4.1、Rust/Cargo 1.93：

```bash
sudo apt install build-essential cmake cargo rustc pkg-config libssl-dev \
  libwayland-dev libxkbcommon-dev libxkbcommon-x11-dev libx11-dev \
  libfcitx5core-dev fcitx5-modules-dev
```

克隆本仓库和上游项目，然后检出补丁对应的上游基线：

```bash
git clone https://github.com/fortime/fcitx5-osk.git
git clone https://github.com/<your-github-account>/steam-deck-kubuntu-fcitx5.git
git -C fcitx5-osk checkout 4f9db789aa840fa5acf2eae90d1a3621c84d7850
git -C fcitx5-osk apply --unidiff-zero ../steam-deck-kubuntu-fcitx5/patches/fcitx5-osk-steam-deck.patch
```

在 `fcitx5-osk/` 内构建用户版：

```bash
cmake -S . -B build-user \
  -DCMAKE_INSTALL_PREFIX="$HOME/.local" \
  -DCMAKE_INSTALL_SYSCONFDIR="$HOME/.local/etc" \
  -DDBUS_CONFIG_PARENT_DIR="$HOME/.local/etc"
cmake --build build-user --parallel
cmake --install build-user --component Fcitx5Osk
cmake --install build-user --component Fcitx5OskKwinLauncher
cmake --install build-user --component Fcitx5OskTray
cmake --install build-user --component Fcitx5OskModeRecovery
```

`Fcitx5OskModeRecovery` 是只用于当前用户桌面会话的 Fcitx 插件。它监听 `org.fcitx.Fcitx5.VirtualKeyboard`：OSK 退出后，如果 Fcitx 仍处于屏幕键盘模式，就切回实体键盘 UI，使经典候选窗与 Fcitx 状态托盘项恢复。插件安装到 `~/.local/lib/fcitx5`，不会影响 SDDM。配置插件搜索路径并让当前用户会话的 D-Bus 启动环境可见，然后重启一次 Fcitx 来加载插件：

```bash
mkdir -p ~/.config/environment.d
printf 'FCITX_ADDON_DIRS=%s/.local/lib/fcitx5:/usr/lib/x86_64-linux-gnu/fcitx5\n' "$HOME" \
  > ~/.config/environment.d/70-fcitx5-osk-mode-recovery.conf
export FCITX_ADDON_DIRS="$HOME/.local/lib/fcitx5:/usr/lib/x86_64-linux-gnu/fcitx5"
dbus-update-activation-environment --systemd FCITX_ADDON_DIRS
fcitx5 -rd
```

重启只需执行一次。后续 Plasma 会话通过 `environment.d` 保留插件路径。确认模块加载可在日志中查找 `Loaded addon fcitx5oskmoderecovery`；OSK 关闭时，Fcitx 的 `CurrentUI` 应回到 `classicui` 或 KDE 面板 UI。

如果要在 SDDM greeter 使用键盘，必须另外把 OSK 和 KWin 启动器安装到系统目录；SDDM 以独立系统用户运行，不能依赖某个用户的 `~/.local/bin`。在同一个源码目录继续运行：

```bash
cmake -S . -B build-system \
  -DCMAKE_INSTALL_PREFIX=/usr/local \
  -DCMAKE_INSTALL_SYSCONFDIR=/etc \
  -DDBUS_CONFIG_PARENT_DIR=/etc \
  -DCARGO_TARGET_DIR="$PWD/build-user/cargo_target"
cmake --build build-system --parallel
sudo cmake --install build-system --component Fcitx5Osk
sudo cmake --install build-system --component Fcitx5OskKwinLauncher
```

`fcitx5-osk` 使用 Rust release 构建和 LTO，首次构建会比较久。系统级步骤需要管理员权限；不使用 SDDM 屏幕键盘时，可跳过系统级安装。

## 3. 设置 KWin 虚拟键盘

打开 **系统设置 → 键盘 → 虚拟键盘**，选择 **Fcitx 5 Osk Kwin Launcher**。本仓库补丁中的 `.desktop` 启动项包含 `--show-on-text-input`，用于在触摸屏仍处于非平板模式时响应文本输入焦点。

也可以用命令设置当前用户的 KWin 配置：

```bash
kwriteconfig6 --file kwinrc --group Wayland --key InputMethod \
  "$HOME/.local/share/applications/fyi.fortime.Fcitx5Osk.KwinLauncher.desktop"
kwriteconfig6 --file kwinrc --group Wayland --key VirtualKeyboardEnabled true
```

若使用系统级安装，把 `InputMethod` 路径改为实际安装的桌面文件，例如 `/usr/local/share/applications/fyi.fortime.Fcitx5Osk.KwinLauncher.desktop`。改完后注销并重新登录，或按需重载 KWin 虚拟键盘设置。

## 4. 启用修饰键服务与托盘

`fcitx5-osk-key-helper` 使用受限的系统服务处理 Wayland 下的修饰键事件。启用它：

```bash
sudo systemctl enable --now fcitx5-osk-key-helper
systemctl status fcitx5-osk-key-helper
```

托盘由 `Fcitx5OskTray` 安装组件写入 Plasma 自动启动目录。左键显示键盘，中键隐藏键盘，右键菜单提供启动、退出和重启。退出只关闭 `fcitx5-osk`，KWin 输入法提供程序与 Fcitx 5 进程保持运行；模式恢复插件会恢复候选 UI 与 Fcitx 托盘项，托盘也可再次启动 OSK。开关状态只属于当前 Plasma 会话，不删除开机自动启动项，也不改动 SDDM 配置。

当前 OSK 配置在 `configs/fcitx5-osk/config.toml`：底部停靠、关闭悬浮圆球，并启用修饰键 workaround。两个横屏布局和 Ctrl/F1–F12 自定义动作位于 `configs/fcitx5-osk/`，可复制到 `~/.local/share/fcitx5-osk/` 对应目录。

```bash
if [ -d ~/.config/fcitx5-osk ] && [ ! -e ~/.config/fcitx5-osk.backup ]; then
  cp -a ~/.config/fcitx5-osk ~/.config/fcitx5-osk.backup
fi
mkdir -p ~/.config/fcitx5-osk ~/.local/share/fcitx5-osk/layouts ~/.local/share/fcitx5-osk/custom_actions
install -m 0644 configs/fcitx5-osk/config.toml ~/.config/fcitx5-osk/config.toml
install -m 0644 configs/fcitx5-osk/layouts/*.toml ~/.local/share/fcitx5-osk/layouts/
install -m 0644 configs/fcitx5-osk/custom_actions/*.toml ~/.local/share/fcitx5-osk/custom_actions/
```

## 5. 在 SDDM 登录界面启用屏幕键盘

使用第 2 节的系统级安装后，复制生成的配置样例：

```bash
sudo install -D -m 0644 \
  /usr/local/share/fcitx5-osk/examples/sddm/90-fcitx5-osk.conf \
  /etc/sddm.conf.d/90-fcitx5-osk.conf
```

配置内容见 [`configs/sddm/90-fcitx5-osk.conf.example`](../configs/sddm/90-fcitx5-osk.conf.example)。它在 `kwin_wayland` 的 `--inputmethod` 参数中使用 `/usr/local/bin/fcitx5-osk-kwin-launcher --sddm --show-on-text-input`。修改 SDDM 配置后重启电脑；不要在仍有桌面任务时用重启 SDDM 的方式验证，因为这会结束当前图形会话。

## 6. 让 ChatGPT Linux 桌面应用支持中文输入

本机 ChatGPT 桌面应用以 Wayland 原生模式运行。复制系统 `.desktop` 文件到用户覆盖目录，并把 `Exec` 行改为：

```ini
Exec=chatgpt --ozone-platform=wayland --enable-wayland-ime --wayland-text-input-version=3 %U
```

对应的可复用样例是 [`configs/chatgpt/chatgpt.desktop`](../configs/chatgpt/chatgpt.desktop)。操作方式：

```bash
mkdir -p ~/.local/share/applications
cp /usr/share/applications/chatgpt.desktop ~/.local/share/applications/chatgpt.desktop
```

然后编辑 `~/.local/share/applications/chatgpt.desktop` 的 `Exec` 行，完全退出 ChatGPT 再从应用菜单启动。请用 `pgrep -af '/usr/lib/chatgpt/ChatGPT'` 检查主进程参数包含上述 Wayland 选项。ChatGPT 应用升级后可能需要重新确认参数名称和支持情况。

## 7. 让 GitHub Desktop Flatpak 支持中文输入

GitHub Desktop 的 Flathub 包 `io.github.shiftey.Desktop` 使用 Electron。为让 Fcitx 5 能在 Wayland 文本框中输入中文，需要在启动项中显式指定 Wayland 和 text-input-v3 IME 参数。此配置已在本机的 GitHub Desktop Flatpak 3.4.13-linux1 上验证。

这类问题不一定代表 Fcitx 配置失效，也不一定能仅凭症状确定应用正在使用 Xwayland。当前 Flathub 清单允许 X11 回退和 Wayland，并把 Ozone 平台选择设为 `auto`；显式启动参数会强制原生 Wayland，并启用 Electron/Chromium 的 Wayland 输入法路径。[Flathub 清单](https://github.com/flathub/io.github.shiftey.Desktop/blob/master/io.github.shiftey.Desktop.yaml)

将仓库提供的用户级启动项覆盖文件安装到 `~/.local/share/applications/`：

```bash
mkdir -p ~/.local/share/applications
install -m 0644 \
  configs/github-desktop/io.github.shiftey.Desktop.desktop \
  ~/.local/share/applications/io.github.shiftey.Desktop.desktop
```

样例的 `Exec` 行保留了 Flatpak 的文件转发参数，并添加了与 ChatGPT 相同的 Electron/Chromium 参数：

```ini
--ozone-platform=wayland --enable-wayland-ime --wayland-text-input-version=3
```

完全退出 GitHub Desktop 后从应用菜单重新启动。若 Flatpak 是用户级安装，应用导出的原始启动项位于 `~/.local/share/flatpak/exports/share/applications/`；本仓库样例可直接用作用户级覆盖项。检查启动参数可运行 `pgrep -af 'github-desktop|start-github-desktop'`。Flatpak 或 Electron 更新后，应确认启动命令与 Wayland 参数仍受支持。

## 8. 检查与故障定位

1. 在 Kate 的文本框里点击，确认屏幕键盘出现。
2. 切换 Fcitx 5 到 Pinyin，输入拼音并选词。
3. 检查 Shift、Ctrl、Alt、Super 和方向键；如修饰键不工作，检查 helper 服务是否处于 `active (running)`。
4. 在 ChatGPT 和 GitHub Desktop 文本框中重复输入测试；如果不工作，确认对应的用户级 `.desktop` 覆盖生效，并且旧进程已完全退出。
5. 重新启动到 SDDM 检查 greeter 键盘；若仅用户桌面可用，先确认 `/usr/local` 系统级安装和 SDDM drop-in。
6. 从托盘退出 OSK 后，检查 `busctl --user call org.fcitx.Fcitx5 /controller org.fcitx.Fcitx.Controller1 CurrentUI`；它应返回 `classicui` 或 KDE 面板 UI，而不是空字符串。若为空，确认当前 Fcitx 加载了 `fcitx5oskmoderecovery` 并且 `FCITX_ADDON_DIRS` 包含两个目录。

可用 `fcitx5-diagnose` 收集 Fcitx 状态。公开日志前先检查并删除用户名、会话地址、个人词库内容和令牌。

## 本次探索中的选择

- Plasma 自带键盘可以输入英文，但在此配置中不负责 Fcitx 拼音候选；KWin 选择 Fcitx 5 OSK KWin Launcher 后，由 `fcitx5-osk` 接入 Fcitx。
- 曾尝试麒麟虚拟键盘，但在当前 Plasma 环境下体验不理想；本仓库记录的是 `fcitx5-osk` 路线。
- ChatGPT 桌面应用原始启动项不带 Wayland IME 参数；用户级覆盖项解决了该应用中的 Fcitx 中文输入问题。
- ChatGPT 和 GitHub Desktop 都通过 Electron 的原生 Wayland/text-input-v3 启动参数使用 Fcitx；GitHub Desktop 的 Flatpak 配置覆盖只安装在当前用户目录。
- 公共仓库省略个人 OTP 和密码动作文件，见[快照与隐私说明](captured-configuration.md)。
