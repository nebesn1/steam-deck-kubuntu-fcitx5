# Configuration files

These are portable copies of selected active files from the tested Steam Deck
LCD setup. Back up your existing Fcitx/OSK settings before copying them.

The files avoid device-specific absolute home paths. The SDDM sample uses
system-wide `/usr/local` binaries because the greeter runs separately from the
Plasma user session.

`github-desktop/io.github.shiftey.Desktop.desktop` is a per-user launcher
override for the Flathub GitHub Desktop app. It forces native Wayland and
enables the text-input-v3 IME path used by Fcitx 5. Install it under
`~/.local/share/applications/` so it overrides the Flatpak exported entry.

Personal `otp.toml` and `pw.toml` actions, personal dictionaries, caches,
machine identifiers, and session logs are not included. See
[`../docs/captured-configuration.md`](../docs/captured-configuration.md).
