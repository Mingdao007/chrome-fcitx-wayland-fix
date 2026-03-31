# Diagnosis and Fix: Chrome + fcitx4 on Wayland

## Problem Statement

After Chrome auto-updates to version 146+, Chinese input methods (Sogou Pinyin via fcitx4) stop working inside Chrome. All other GTK/Qt applications continue to work normally.

## Root Cause Analysis

### Cause 1: Chrome 146 defaults to Wayland native + GTK4

Starting around Chrome 128-130, Chromium began defaulting to `ozone-platform=wayland` on Wayland sessions. By Chrome 146, this is the standard behavior.

fcitx4 (4.2.9.8) ships IM modules for:
- GTK2: `/usr/lib/x86_64-linux-gnu/gtk-2.0/2.10.0/immodules/im-fcitx.so`
- GTK3: `/usr/lib/x86_64-linux-gnu/gtk-3.0/3.0.0/immodules/im-fcitx.so`
- Qt5: via `fcitx-frontend-qt5`

There is **no GTK4 IM module for fcitx4**, and none will be developed (fcitx4 is in maintenance-only mode). When Chrome runs with GTK4 on Wayland, `GTK_IM_MODULE=fcitx` has no effect because the corresponding `.so` module does not exist.

Additionally, Chrome's Wayland text-input implementation uses `text-input-v1`, while GNOME/Mutter only supports `text-input-v3`. This protocol mismatch means even the Wayland input method path is broken.

### Cause 2: chrome-flags.conf does not work on Ubuntu/Debian

Many online guides suggest adding flags to `~/.config/chrome-flags.conf`. This is **incorrect for Ubuntu/Debian systems**.

The Chrome launcher script at `/opt/google/chrome/google-chrome` on Ubuntu is:

```bash
exec -a "$0" "$HERE/chrome" "$@"
```

It passes through command-line arguments (`$@`) only. It **never** reads any `*-flags.conf` file.

The `chrome-flags.conf` mechanism originates from **Arch Linux's chromium package**, where the launcher explicitly sources the file. This feature was never adopted by Google's official `.deb` packaging.

## Fix: Override .desktop File

The correct approach on Ubuntu is to modify the `.desktop` launcher entry:

```bash
# Create local override (takes priority over system file)
mkdir -p ~/.local/share/applications
cp /usr/share/applications/google-chrome.desktop \
   ~/.local/share/applications/google-chrome.desktop

# Patch all Exec lines to force X11/XWayland mode
sed -i 's|Exec=/usr/bin/google-chrome-stable|Exec=/usr/bin/google-chrome-stable --ozone-platform=x11|g' \
   ~/.local/share/applications/google-chrome.desktop
```

**Why this works**: Under XWayland, Chrome falls back to X11 input method handling. fcitx4's GTK3 IM module (`im-fcitx.so`) works correctly over X11/XIM, restoring full Chinese input support.

**Why `~/.local/share/applications/`**: Files here override `/usr/share/applications/` per the XDG Base Directory Specification. Chrome updates overwrite the system `.desktop` file but never touch the user-local copy.

## Alternative Approaches

### Alternative A: Switch entire session to X11

At the GDM login screen, select "Ubuntu on Xorg" instead of "Ubuntu (Wayland)".

Or permanently disable Wayland:
```bash
sudo sed -i 's/#WaylandEnable=false/WaylandEnable=false/' /etc/gdm3/custom.conf
sudo systemctl restart gdm3
```

**Trade-off**: Loses Wayland benefits (better HiDPI, smoother compositing) for the entire session, not just Chrome.

### Alternative B: Migrate to fcitx5

```bash
# Remove fcitx4 and Sogou
sudo apt purge sogoupinyin fcitx fcitx-frontend-*

# Install fcitx5 with GTK4 support
sudo apt install fcitx5 fcitx5-chinese-addons fcitx5-frontend-gtk4 \
                 fcitx5-frontend-gtk3 fcitx5-frontend-qt5
```

**Trade-off**: Sogou Pinyin is fcitx4-only and will be lost. fcitx5's built-in Pinyin (`fcitx5-chinese-addons`) is a capable replacement but has a different feel. Sogou `.scel` dictionary files can be imported.

### Alternative C: Wrapper script (fragile)

```bash
sudo mv /usr/bin/google-chrome-stable /usr/bin/google-chrome-stable.real
sudo tee /usr/bin/google-chrome-stable << 'EOF'
#!/bin/bash
exec /usr/bin/google-chrome-stable.real --ozone-platform=x11 "$@"
EOF
sudo chmod +x /usr/bin/google-chrome-stable
```

**Trade-off**: Overwritten on every Chrome update. The `.desktop` file approach is strictly better.

## Verification Checklist

- [ ] `echo $XDG_SESSION_TYPE` returns `wayland`
- [ ] `fcitx -v` shows 4.x
- [ ] `google-chrome-stable --version` shows 146+
- [ ] `~/.local/share/applications/google-chrome.desktop` exists and contains `--ozone-platform=x11`
- [ ] `~/.config/chrome-flags.conf` does NOT exist (or is deleted)
- [ ] Chrome is fully closed and relaunched from the desktop launcher
- [ ] Chinese input works in Chrome address bar and web page text fields
