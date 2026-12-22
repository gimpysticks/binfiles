# Pop!_OS Custom Keybindings Reference

Last synced: `2026-12-18 15:43`
Live COSMIC Path: `~/.config/cosmic/com.system76.CosmicSettings.Shortcuts/v1/custom`  
Repository Copy: [`cosmic-custom-keybindings.ron`](cosmic-custom-keybindings.ron)  
System Actions Copy: [`cosmic-system-actions.ron`](cosmic-system-actions.ron)  
Symlink: [`keybindings.ron`](keybindings.ron)  

---

## Overview

- **Active in Pop!_OS COSMIC**: 48
- **Global Wayland Input Daemons (`evdev`)**: 2 (`discord-ptt` Push-to-Talk & Mode Toggle)
- **Removed - app not installed**: 6
- **Removed - explicitly requested**: 3 (Guake, Digikam, Handy)
- **Preserved COSMIC Defaults**: 1 (`Super + t` -> `cosmic-term` in `system_actions`)

---

## TildaZ Migration (2026-09-27)

Guake has been fully uninstalled and replaced by TildaZ as the drop-down terminal:

- Guake processes killed, its autostart entries removed (`~/.config/autostart/guake.desktop` and `.disabled`), and the package removed via `pkexec apt remove -y guake`.
- TildaZ was already installed at `/home/sticks/.local/opt/tildaz/tildaz`, with autostart enabled (`~/.config/autostart/tildaz.desktop`, `X-GNOME-Autostart-enabled=true`) and its own config at `~/.config/tildaz/config_0.toml`.
- TildaZ is bound to `F12` in COSMIC (`/home/sticks/.local/opt/tildaz/tildaz --toggle 0`).

---

## Active Keybindings Table

| Key Combination | Name | Command | Notes |
| :--- | :--- | :--- | :--- |
| `F12` | TildaZ_0 | `/home/sticks/.local/opt/tildaz/tildaz --toggle 0` | Replaces Guake; toggles TildaZ drop-down terminal |
| `Super + e` | Thunderbird | `gtk-launch thunderbird` |  |
| `Super + Escape` | Lock Screen | `loginctl lock-session` | Manual session lock |
| `Super + F10` | Youtube Music | `xdg-open https://music.youtube.com/` |  |
| `Super + F2` | VimWiki | `gnome-terminal -- zsh -l -c "nvim"` | routed through `~/.local/bin/gnome-terminal` shim to `cosmic-term` |
| `Super + F3` | Gimp | `flatpak run org.gimp.GIMP` |  |
| `Super + F4` | Inkscape | `/bin/inkscape` |  |
| `Super + l` | Lock Screen | `loginctl lock-session` | Manual session lock |
| `Super + Ctrl + a` | AI Urls | `/home/sticks/bin/aiurls` |  |
| `Super + Ctrl + b` | Bpytop | `gnome-terminal -- bash -c "bpytop"` |  |
| `Super + Ctrl + c` | Connections | `flatpak run org.gnome.Connections` |  |
| `Super + Ctrl + d` | Discord | `/home/sticks/.local/bin/discord` |  |
| `Super + Ctrl + g` | agy | `cosmic-term -e agy` | Launch Antigravity CLI in cosmic-term |
| `Super + Ctrl + m` | Meta AI | `xdg-open https://www.meta.ai` |  |
| `Super + Ctrl + o` | ChatGPT | `chatgpt` |  |
| `Super + Ctrl + r` | Read Human | `/home/sticks/bin/readgTTS` |  |
| `Super + Ctrl + s` | Steam | `steam` | updated from flatpak to native `steam` install |
| `Super + Ctrl + space` | Wispr Flow Command Mode | `gdbus call --session --timeout 2 --dest ai.wispr.Flow --object-path /ai/wispr/Flow --method ai.wispr.Flow.Dictation.Hold 162+91+32` | Wispr Flow command mode |
| `Super + Ctrl + w` | War Thunder | `steam steam://rungameid/236390` | updated from flatpak to native `steam` install |
| `Super + Alt + b` | Change Browser | `/home/sticks/bin/chgbrowser` |  |
| `Super + Alt + d` | Discord Web | `xdg-open https://discord.com/channels/411154143567282177/1182420235672887397` |  |
| `Super + Alt + e` | Eleven Labs | `xdg-open https://elevenlabs.io/app/home` |  |
| `Super + Alt + f` | Facebook | `xdg-open https://www.facebook.com/gimpysticks` |  |
| `Super + Alt + g` | Gemini | `xdg-open https://gemini.google.com/app` |  |
| `Super + Alt + i` | Instagram | `xdg-open https://www.instagram.com` |  |
| `Super + Alt + j` | Midjourney | `xdg-open https://www.midjourney.com` | Moved from Super + Alt + m to keep Wispr Flow default bindings |
| `Super + Alt + k` | Grok | `xdg-open https://www.grok.com` |  |
| `Super + Alt + l` | Linktree to Clipboard | `/home/sticks/bin/cplinktree` |  |
| `Super + Alt + m` | Wispr Flow Open Meeting Recorder | `gdbus call --session --timeout 2 --dest ai.wispr.Flow --object-path /ai/wispr/Flow --method ai.wispr.Flow.Dictation.Press 164+91+77` | Open Wispr Flow meeting recorder |
| `Super + Alt + o` | OBS-Studio | `flatpak run com.obsproject.Studio` |  |
| `Super + Alt + r` | Redbubble | `xdg-open https://www.redbubble.com/portfolio/manage_works?ref=account-nav-dropdown` |  |
| `Super + Alt + t` | TikTok | `xdg-open https://www.tiktok.com` |  |
| `Super + Alt + w` | War Thunder | `steam steam://rungameid/236390` |  |
| `Super + Alt + x` | X.com | `xdg-open https://x.com/home` |  |
| `Super + Shift + m` | Monitor Off | `/home/sticks/bin/monitor-off` | Turn off monitor power (DPMS sleep) via wlopm |
| `Super + Shift + s` | Shotcut | `flatpak run org.shotcut.Shotcut` |  |
| `Super + Shift + t` | Twitch | `xdg-open https://www.twitch.tv` |  |
| `Ctrl + space` | Wispr Flow Dictation | `gdbus call --session --timeout 2 --dest ai.wispr.Flow --object-path /ai/wispr/Flow --method ai.wispr.Flow.Dictation.Toggle` | Toggle Wispr Flow speech-to-text dictation (replaces Handy) |
| `Ctrl + Alt + BackSpace` | Restart X | `/home/sticks/bin/restartx` |  |
| `Ctrl + Alt + Left` | Variety Previous | `/usr/bin/variety --previous` |  |
| `Ctrl + Alt + Right` | Variety Next | `variety --next` |  |
| `Ctrl + Shift + space` | Wispr Flow Hands-Free | `gdbus call --session --timeout 2 --dest ai.wispr.Flow --object-path /ai/wispr/Flow --method ai.wispr.Flow.Dictation.ToggleHandsFree` | Toggle Wispr Flow hands-free dictation mode |
| `Alt + Left` | variety Previous | `/usr/bin/variety --previous` |  |
| `Alt + Right` | Variety Next | `/usr/bin/variety --next` |  |
| `Alt + Shift + s` | Standard Notes | `xdg-open https://app.standardnotes.com/` |  |
| `Alt + Shift + w` | Work URLS | `bash -c /home/sticks/bin/workurls` |  |
| `Alt + Shift + x` | Wispr Flow Copy Last Transcript | `gdbus call --session --timeout 2 --dest ai.wispr.Flow --object-path /ai/wispr/Flow --method ai.wispr.Flow.Dictation.Press 160+164+88` | Copy last Wispr Flow transcript |
| `Alt + Shift + z` | Wispr Flow Paste Last Transcript | `gdbus call --session --timeout 2 --dest ai.wispr.Flow --object-path /ai/wispr/Flow --method ai.wispr.Flow.Dictation.Press 160+164+90` | Paste last Wispr Flow transcript |

---

## Global Wayland Input Daemons (`evdev` / PipeWire)

In addition to COSMIC's `custom` shortcuts, global hardware-level hotkeys are handled by background user services:

| Key Combination | Daemon / Script | Action | Notes |
| :--- | :--- | :--- | :--- |
| `Ctrl + Alt + v` *(Hold)* | `discord-ptt` (`discord-ptt.service`) | Push-to-Talk (Unmute while held) | Gates Discord Standalone & Browser WebRTC mic streams via `pactl` when PTT mode is `ON` |
| `Ctrl + Alt + Shift + v` | `discord-ptt` (`discord-ptt.service`) | Toggle PTT Mode ↔ Open Mic Mode | Defaults to `OFF (Open Mic)` on startup so browser web apps (e.g., Gemini) work normally |

---

## Removed Keybindings

### Removed - application not installed
| Former Binding | App | Evidence |
| :--- | :--- | :--- |
| `Launch1` | WiFi (`gnome-control-center wifi`) | `gnome-control-center` not on PATH; Pop!_OS 24.04/COSMIC uses `cosmic-settings` |
| `Ctrl + Alt + b` | Beeper AppImage | `Beeper-4.0.747.AppImage` file no longer exists |
| `Ctrl + Alt + g` | Glances | `glances` not on PATH, not in dpkg |
| `Ctrl + Alt + o` | OpenRGB (flatpak) | `org.openrgb.OpenRGB` not in `flatpak list` |
| `Ctrl + Alt + p` | polychromatic-tray-applet | binary not on PATH, not in dpkg |
| `Super + Alt + h` | Hypnotix | binary not on PATH, not in dpkg |

### Removed - explicitly requested (both were actually installed)
| Former Binding | App | Installed evidence |
| :--- | :--- | :--- |
| `F12` | Guake | was `install ok installed` via dpkg and running; package fully uninstalled 2026-09-27, replaced by TildaZ |
| `Ctrl + Alt + d` | Digikam | installed via flatpak (`org.kde.digikam` 9.1.0); removed per explicit user request |
| `Super + F8` | Handy | AppImage & wrappers removed 2026-12-16, replaced by Wispr Flow |

---

## Incident Notes (2026-09-27)

The live COSMIC file (`~/.config/cosmic/com.system76.CosmicSettings.Shortcuts/v1/custom`) had diverged from this repository and become corrupted: a truncated `F12` entry made the entire RON document fail to parse, which silently disabled all custom shortcuts. The file was repaired directly and re-synced.

Backups of the corrupted live file are kept at:
- `custom-live-CORRUPTED-backup-20260927-100423.ron` (this repo)
- `~/.config/cosmic/com.system76.CosmicSettings.Shortcuts/v1/custom.corrupted-backup-20260927-100423` (live config directory)

---

## Pop!_OS COSMIC Default Keybindings Cheatsheet

For your reference, Pop!_OS COSMIC includes these built-in system shortcuts that were left untouched:

| Shortcut | Action in COSMIC |
| :--- | :--- |
| `Super + t` | Open Terminal (`cosmic-term`) |
| `Super + b` | Open Default Web Browser |
| `Super + f` | Open Files (`cosmic-files`) |
| `Super + /` | Open Launcher |
| `Super + a` | Open Applications Library |
| `Super + w` | Open Workspaces Overview |
| `Super + q` | Close Focused Window |
| `Super + m` | Maximize / Unmaximize |
| `Super + y` | Toggle Auto-Tiling |
| `Super + g` | Float / Unfloat Window |
| `Super + s` | Toggle Stacking |
| `Super + o` | Toggle Orientation |
| `Super + x` | Swap Window Position |
| `Super + 1..9, 0` | Switch to Workspace 1..9, Last |
| `Super + Shift + 1..9, 0` | Move Window to Workspace 1..9, Last |
| `Super + Ctrl + Left/Right/Up/Down` | Navigate Workspaces |
| `Super + Alt + Left/Right/Up/Down` | Switch Output Monitor Display |
| `Alt + Tab` | Window Switcher |
| `Print` | Interactive Screenshot |
