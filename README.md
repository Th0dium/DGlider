# DGlider

DGlider is a modular mouse-gesture engine for Windows (AutoHotkey v1) with a flexible, profile‑based configuration. It lets you bind directional gestures (Up, Down, Left, Right, Default) per hotkey (keyboard/mouse) to send keys or call functions.

## Features

- Directional gesture recognition: Up / Down / Left / Right / Default
- Per‑hotkey gesture mapping (keyboard combos and mouse buttons)
- Action types: send key sequences or call built‑in functions (`fn:Name`)
- Profiles: multiple profiles in one INI, with per‑profile hotkey sections
- `Off` profile that gives the mouse buttons back to Windows
- Logging for debugging (%LOCALAPPDATA%\DGlider\gesture_log.txt)

## Getting Started

Prerequisites
- AutoHotkey v1

Quick Start
1. Run `GestureV1.ahk` to activate gestures.
2. Edit `gesture_config.ini` to customize mappings.
3. Use a gesture mapped to `fn:SelectProfile` to switch profiles via a small selector GUI.

Example Usage
1. Hold `Ctrl+Alt+1` (or a mouse button you’ve mapped).
2. Move mouse Up → Copy (Ctrl+C)
3. Move mouse Down → Paste (Ctrl+V)
4. Move mouse Left → Undo (Ctrl+Z)
5. Move mouse Right → Redo (Ctrl+Y)
6. Release without moving (Default) → e.g. Screenshot

## Configuration Overview

The config file `gesture_config.ini` stores everything.

- `[Settings]` → `ActiveProfile` selects which profile is active.
- `[Profiles]` → `Names` lists available profiles (comma/pipe/semicolon separated).
- For each profile, gestures live under sections:
  - `Profile_<profile>_Hotkey_<hotkey>` with keys: `up`, `down`, `left`, `right`, `default`.
  - Example hotkeys: `^!1`..`^!8`, `{mbutton}`, `{rbutton}`, `{xbutton1}`, `{xbutton2}`.
- Empty directions should be written as `{}` (no‑op). The engine ignores `{}`.

Example (simplified)

```
[Settings]
ActiveProfile=dglider

[Profiles]
Names=dglider,default,Off

[Profile_dglider_Hotkey_^!2]
up=fn:SelectProfile
default={Enter}

[Profile_default_Hotkey_^!2]
default={Enter}

[Profile_dglider_Hotkey_{xbutton1}]
right=^+{Tab}
down=^+{t}
up=^{w}
default=!{left}

[Profile_default_Hotkey_{xbutton1}]
default=^!5
```

## Profiles

- Multiple profiles in the same file: e.g., `dglider`, `default`, `Off`.
- Select a profile via gesture mapped to `fn:SelectProfile` (opens a two‑column selector GUI) or `fn:ProfilePrompt` (input box).
- The script logs active profile per gesture for transparency.

The `Off` profile turns off gestures on the mouse buttons, so they work as normal. Press `Win+Esc` (or map a gesture to `fn:ToggleOff`) to switch it on, and again to go back.

## Built‑in Functions

- `fn:SelectProfile` — open the profile selector GUI (two columns of buttons).
- `fn:ToggleOff` — switch to the `Off` profile, or back to the profile used before it.
- `fn:ProfilePrompt` — prompt to enter/select a profile by name.
- `fn:TypeText` — prompt for text and type it raw.
- `fn:SCI` — save clipboard image to `Pictures\DGlider\yyyy-MM-dd_HH-mm-ss.png` in your user folder (change it in `personal.ahk`).
- `fn:VolumeOSD` — show a simple volume OSD at the bottom‑left; use mouse wheel to adjust.
- `fn:WorkTimerToggle` — toggle work timer start/pause and show its OSD for 3 seconds.
- `fn:WorkTimerShow` — show timer OSD for 3 seconds without changing timer state.
- `fn:WorkTimerReset` — if OSD is visible and paused: reset to `00:00:00`; if timer is running: subtract 10 seconds (floor at `00:00:00`).
- `fn:ScreenRotateOSD` — move the mouse up, down, left or right within half a second to rotate that screen.
- `fn:SnippetRecord` — copy the selected text, then press a key to save it under that key (Esc cancels).
- `fn:SnippetPaste` — press a key to paste the snippet saved under it.
- `fn:SnippetReset` — move all saved snippets to the Recycle Bin.

## Personal Settings

Create `personal.ahk` next to `GestureV1.ahk` for your own settings and hotkeys. It loads if it exists, and Git ignores it. Put settings above hotkeys:

```
ScreenshotDir := "D:\Screenshots"

^+v::SnippetPaste()
^+c::SnippetRecord()
```

## Snippets

- Each snippet is a UTF‑8 text file in the `snippets` folder, named by character code (`a` = `0061.txt`), so you can edit or back them up.
- `a` and `A` are separate slots. If one is empty, the other is used.
- An old `snippets.ini` is converted on the next start and kept as `snippets.ini.bak`.

## Volume OSD Notes

- When the OSD opens, the script enables wheel handling immediately to avoid missing the first wheel tick.
- The wheel hotkeys are active only while OSD is open; they won’t interfere otherwise.

## Tips

- Use `{}` for “no action” to keep INI fields explicit and avoid parse quirks.
- You can assign mouse buttons and keyboard combos in the same profile.
- Logs live at %LOCALAPPDATA%\DGlider\gesture_log.txt for troubleshooting.

