---
name: chrome-fcitx-wayland-fix
description: |
  Use when Chinese input method (Sogou Pinyin / fcitx) stops working in Google Chrome
  on Ubuntu with Wayland. Diagnoses GTK4 vs fcitx4 incompatibility and the
  chrome-flags.conf misconception on Debian/Ubuntu systems.
---

# Chrome + fcitx Input Method Fix (Wayland)

## Validated Baseline

| Component | Version |
|-----------|---------|
| Ubuntu | 22.04.5 LTS (Jammy) |
| Google Chrome | 146.0.7680.164 |
| fcitx | 4.2.9.8 |
| Input Method | Sogou Pinyin |
| Display Server | GNOME on Wayland |
| Kernel | 6.8.0-85-generic |

## Quick Start

Pick the branch that matches the symptom:

1. **Chrome cannot type Chinese, other apps are fine** -- most common, see [Diagnosis and Fix](references/diagnosis-and-fix.md)
2. **No input method works anywhere** -- not a Chrome-specific issue, check `GTK_IM_MODULE`, `QT_IM_MODULE`, `XMODIFIERS` in `/etc/environment`
3. **Input method works but candidate window position is wrong** -- known Wayland limitation, consider switching entire session to X11

## Workflow: Chrome Cannot Type Chinese

### Step 1 -- Confirm Environment

```bash
# Display server
echo $XDG_SESSION_TYPE          # expect: wayland

# fcitx version
fcitx -v                        # expect: 4.x (NOT fcitx5)

# Chrome version
google-chrome-stable --version  # expect: 146+

# IM environment variables
env | grep -E "GTK_IM_MODULE|QT_IM_MODULE|XMODIFIERS"
# expect: all set to fcitx
```

### Step 2 -- Identify Root Cause

Two issues compound:

1. **GTK4 vs fcitx4**: Chrome 146+ defaults to Wayland native + GTK4. fcitx4 only ships GTK2/GTK3 IM modules -- no GTK4 module exists. Input events cannot reach fcitx.

2. **chrome-flags.conf trap**: `~/.config/chrome-flags.conf` is an **Arch Linux / Manjaro-only** mechanism. The Google Chrome `.deb` package on Ubuntu/Debian does NOT read this file. The launcher at `/opt/google/chrome/google-chrome` simply runs `exec -a "$0" "$HERE/chrome" "$@"` with no flags-file parsing.

Verify the trap:
```bash
cat /opt/google/chrome/google-chrome | grep -c "flags.conf"
# expect: 0
```

### Step 3 -- Apply Fix

Force Chrome to run under XWayland by overriding the `.desktop` file:

```bash
# Copy to local override (survives Chrome updates)
cp /usr/share/applications/google-chrome.desktop \
   ~/.local/share/applications/google-chrome.desktop

# Add --ozone-platform=x11 to all Exec lines
sed -i 's|Exec=/usr/bin/google-chrome-stable|Exec=/usr/bin/google-chrome-stable --ozone-platform=x11|g' \
   ~/.local/share/applications/google-chrome.desktop
```

### Step 4 -- Verify

1. Close ALL Chrome windows (check with `pgrep chrome`)
2. Reopen Chrome from desktop launcher
3. Test typing Chinese in the address bar and a text field

## Rules

- **Diagnose before fixing**: Confirm the user is on Wayland + fcitx4 + Chrome 146+ before applying the fix
- **Preserve user's .desktop customizations**: Always copy to `~/.local/share/applications/`, never edit the system file in `/usr/share/applications/`
- **Do not suggest fcitx5 migration as first option**: It requires removing Sogou Pinyin (fcitx4-only). Only mention as alternative if the user asks
- **Clean up stale artifacts**: Remove `~/.config/chrome-flags.conf` if it exists -- it does nothing on Ubuntu and creates false confidence
