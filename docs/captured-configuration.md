# Captured configuration and privacy notes

This snapshot was collected from the working Steam Deck LCD installation on
2026-12-12. The GitHub Desktop Flatpak input-method override was verified on
2026-12-13. Paths in this repository are portable copies; replace them with the
current user's home directory where a command requires an absolute path.

## Machine and software snapshot

- Hardware: Steam Deck LCD (Valve `Jupiter`, board revision 1). No serial number
  or unique device identifier is included.
- OS: Kubuntu 26.04.1 LTS / Ubuntu 26.04 (`resolute`).
- Plasma packages at capture: 6.6.7; `plasma-keyboard` 6.6.6.
- Kernel at capture: `7.0.0-48-generic`.
- GitHub Desktop Flatpak at IME verification: `3.4.13-linux1`.
- Fcitx 5 is installed from APT, not Flatpak: `fcitx5` 5.1.19,
  `fcitx5-chinese-addons` 5.1.12, and `fcitx5-pinyin` 5.1.12.
- `fcitx5-osk` is built from source and installed under both `/usr/local` (for
  SDDM and the privileged key helper) and `~/.local` (for the Plasma session).
- The user-session build also installs the `fcitx5oskmoderecovery` addon under
  `~/.local/lib/fcitx5`. It watches the Fcitx virtual keyboard D-Bus service;
  when that service disappears, it switches the UI back to physical keyboard
  mode so the classic candidate window and Fcitx status item can return.
- The patch targets upstream `fortime/fcitx5-osk` commit
  `4f9db789aa840fa5acf2eae90d1a3621c84d7850` (2026-12-05).

Package versions are a dated snapshot. Use the currently available Kubuntu
packages when reproducing this setup and check the upstream project before
applying the patch to a different commit.

## Files included

- `configs/fcitx5-osk/config.toml`: the active OSK settings, including dock
  placement, hidden floating indicator, and modifier key workaround keycodes.
- `configs/fcitx5/profile`, `config`, and `conf/pinyin.conf`: active Fcitx
  profile and preferences. The profile uses the US keyboard plus Pinyin.
- `configs/fcitx5-osk/layouts/`: two landscape layouts used on the Deck.
- `configs/fcitx5-osk/custom_actions/`: the generic Ctrl shortcut and F1–F12
  actions.
- `configs/chatgpt/chatgpt.desktop`: the app launch options that currently
  enable native Wayland text input for the ChatGPT Linux desktop app.
- `configs/github-desktop/io.github.shiftey.Desktop.desktop`: the per-user
  Flatpak launcher override that enables Fcitx 5 Wayland IME support in GitHub
  Desktop.
- `configs/sddm/90-fcitx5-osk.conf.example`: a portable form of the working
  SDDM drop-in. SDDM needs system-wide binaries under `/usr/local`.
- `patches/fcitx5-osk-steam-deck.patch`: includes the source and build rules for
  `fcitx5oskmoderecovery` as well as the OSK tray and KWin integration.

The private `otp.toml` and `pw.toml` custom actions are deliberately omitted
because their filenames suggest they may contain personal authentication or
password behavior. Personal dictionaries, Fcitx caches, ChatGPT/Codex data,
logs, and machine-specific absolute paths are also not included.

`conf/pinyin.conf` has `CloudPinyinEnabled=True`, matching the captured setup.
Cloud Pinyin may send typed pinyin queries to a remote service; disable it in
Fcitx settings if that is not acceptable.
