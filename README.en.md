# Steam Deck LCD + Kubuntu 26.04: Fcitx 5 and fcitx5-osk

This repository documents a working Fcitx 5 Chinese input and touchscreen keyboard setup on a Steam Deck LCD running Kubuntu 26.04 LTS / KDE Plasma Wayland, including desktop input in ChatGPT and Flathub's GitHub Desktop.

It contains reusable copies of the active settings, a patch against a pinned upstream `fcitx5-osk` commit, SDDM configuration, tray controls, and Wayland IME launch options for the ChatGPT Linux desktop app and GitHub Desktop Flatpak. Both use `--ozone-platform=wayland --enable-wayland-ime --wayland-text-input-version=3`. A small Fcitx addon restores the physical keyboard UI when the OSK exits, so candidate UI and the Fcitx tray item return while the Fcitx process stays running. The Exit switch is limited to the current Plasma session and leaves Plasma autostart and SDDM behavior enabled.

- Full setup procedure: [`docs/setup-zh_CN.md`](docs/setup-zh_CN.md)
- Captured versions and included configuration: [`docs/captured-configuration.md`](docs/captured-configuration.md)
- GitHub Desktop Flatpak launch entry: [`configs/github-desktop/io.github.shiftey.Desktop.desktop`](configs/github-desktop/io.github.shiftey.Desktop.desktop)
- Upstream source and patch instructions: [`patches/fcitx5-osk-steam-deck.patch`](patches/fcitx5-osk-steam-deck.patch)
- Licensing notes: [`NOTICE.md`](NOTICE.md)

Kubuntu 26.04 does not normally include the Fcitx 5 Chinese input packages in a fresh install. Install them before following the guide:

```bash
sudo apt update
sudo apt install fcitx5 fcitx5-chinese-addons fcitx5-pinyin fcitx5-module-lua
im-config -n fcitx5
```

The package names correspond to **Fcitx 5** (`fcitx5`), **Fcitx 5 - Chinese Addons** (`fcitx5-chinese-addons`), and **Fcitx 5 - Lua Support** (`fcitx5-module-lua`). Chinese Addons depends on the Pinyin package and recommends Lua support; the command lists Lua explicitly so it is installed even when APT recommendations are disabled. See the [full setup guide](docs/setup-zh_CN.md) for details.

The tested snapshot is dated 2026-12-12. Package versions and application flags can change; check the current Kubuntu packages and upstream project before applying the patch. This is an independent community configuration, not an official Valve, Kubuntu, KDE, Fcitx, OpenAI, or upstream `fcitx5-osk` project.

The guide, configuration examples, and original Deck-specific integration changes are MIT-licensed. `fcitx5-osk` remains under its upstream MIT license; retain its license and copyright notices when applying the patch.
