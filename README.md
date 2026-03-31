# chrome-fcitx-wayland-fix

A Claude Code skill for diagnosing and fixing Chinese input method (fcitx4 / Sogou Pinyin) not working in Google Chrome on Ubuntu Wayland.

Chinese mirror: [README.zh-CN.md](README.zh-CN.md)

## Problem

After Chrome auto-updates to version 146+, Chinese input via fcitx4 (Sogou Pinyin) stops working inside Chrome while all other apps remain unaffected. Two root causes compound:

1. **GTK4 vs fcitx4**: Chrome 146 defaults to Wayland native + GTK4. fcitx 4.2.9.8 only ships GTK2/GTK3 IM modules -- no GTK4 module exists, so input events never reach fcitx.
2. **chrome-flags.conf trap**: `~/.config/chrome-flags.conf` is an Arch Linux-only mechanism. Google Chrome's `.deb` package on Ubuntu/Debian does NOT read this file, so flags placed there are silently ignored.

## Validated Environment

| Component | Version |
|-----------|---------|
| Ubuntu | 22.04.5 LTS (Jammy) |
| Google Chrome | 146.0.7680.164 |
| fcitx | 4.2.9.8 |
| Input Method | Sogou Pinyin |
| Display Server | GNOME on Wayland |
| Kernel | 6.8.0-85-generic |

## What Ships

- `chrome-fcitx-wayland-fix/`: installable Claude Code skill package
- `chrome-fcitx-wayland-fix/agents/openai.yaml`: Claude Code metadata
- `chrome-fcitx-wayland-fix/references/diagnosis-and-fix.md`: detailed root cause analysis and fix procedures

## Install

1. Copy `chrome-fcitx-wayland-fix/` into your Claude Code skills directory.
2. Restart Claude Code or refresh local skills.
3. Invoke the skill as `$chrome-fcitx-wayland-fix`.

## Use Cases

Ask Claude Code to:

- fix Chinese input method not working in Chrome on Ubuntu Wayland
- diagnose why fcitx / Sogou Pinyin stopped working after a Chrome update
- check whether `chrome-flags.conf` is actually being read on your system
- apply the `.desktop` file override to force Chrome into XWayland mode

## Fix Summary

Force Chrome to run under XWayland by overriding the `.desktop` launcher:

```bash
cp /usr/share/applications/google-chrome.desktop \
   ~/.local/share/applications/google-chrome.desktop

sed -i 's|Exec=/usr/bin/google-chrome-stable|Exec=/usr/bin/google-chrome-stable --ozone-platform=x11|g' \
   ~/.local/share/applications/google-chrome.desktop
```

Close all Chrome windows and relaunch from the desktop.

## Trigger Examples

- `Chrome can't type Chinese after update, other apps work fine.`
- `Sogou Pinyin doesn't work in Chrome on Wayland.`
- `I added flags to chrome-flags.conf but nothing changed.`

## Privacy Boundary

This repository ships only the portable skill logic and reference documentation. It does not include private memory files, local personal paths, or user-specific workflow dependencies.

## Repository Layout

- `chrome-fcitx-wayland-fix/`: Claude Code skill package
- `README.md`: English overview
- `README.zh-CN.md`: Chinese overview
