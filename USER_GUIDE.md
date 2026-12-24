# TouchpadDeck — Complete User Guide

Welcome to the complete manual for **TouchpadDeck** (`v0.2.0`). Whether you just installed the 1-click setup or are customizing per-app workflows and macros, this guide covers every control, mode, and setting in detail.

---

## Table of Contents
1. [Installation, Updates & Uninstallation](#1-installation-updates--uninstallation)
2. [Starting, System Tray & Instant Active/Pause Toggle](#2-starting-system-tray--instant-activepause-toggle)
3. [Operating Modes: Smart Zones vs. Full Deck](#3-operating-modes-smart-zones-vs-full-deck)
4. [Edge Sliders, Hold-to-Arm & Follow-Up Window](#4-edge-sliders-hold-to-arm--follow-up-window)
5. [Corner Taps & Top Edge Action Bar](#5-corner-taps--top-edge-action-bar)
6. [Shape Drawing & Custom Shape Studio](#6-shape-drawing--custom-shape-studio)
7. [Multi-Finger Controls & Windows Conflict Guard](#7-multi-finger-controls--windows-conflict-guard)
8. [App Profiles, Preset Packs & Smart Game Auto-Pause](#8-app-profiles-preset-packs--smart-game-auto-pause)
9. [Pro Features: Window Snapping & Multi-Step Macros](#9-pro-features-window-snapping--multi-step-macros)
10. [Backup, Restore & Offline Pro Licensing](#10-backup-restore--offline-pro-licensing)

---

## 1. Installation, Updates & Uninstallation

### 1-Click Single-File Install
1. Download **[TouchpadDeck-Setup.exe](https://github.com/AH-Muzahid/TouchpadDeck/releases/latest/download/TouchpadDeck-Setup.exe)** (`3.52 MB`).
2. Double-click `TouchpadDeck-Setup.exe`.
   - No wizard steps, no PowerShell script, and no administrator elevation needed.
   - TouchpadDeck installs to `%LOCALAPPDATA%\Programs\TouchpadDeck`, adds Start Menu shortcuts (`TouchpadDeck` and `TouchpadDeck Settings`), starts the background tray engine, and opens the Settings window automatically.
3. Optional: Enable **Launch at Windows startup** inside **General** so TouchpadDeck starts automatically when you sign in to Windows.

### Checking for Updates
- Open **Settings → General → Check for Updates** to query the latest public GitHub release and jump straight to the newest installer if an update is available.

### Clean Uninstall
- Open **Windows Settings → Apps → Installed Apps → TouchpadDeck → Uninstall**.
- This stops the tray engine and removes the application folder, Start Menu shortcuts, startup entry, and uninstall registration cleanly.

---

## 2. Starting, System Tray & Instant Active/Pause Toggle

- **System Tray Control:** Look for the TouchpadDeck icon near the Windows clock (`^` tray area).
  - **Double-click** the tray icon to open **Settings**.
  - **Right-click** for quick actions: **Active / Paused toggle**, **Switch between Smart Zones & Full Deck**, **Open Settings**, or **Exit**.
- **4-Finger Long Touch Toggle:** Place **4 fingers stationary** on your touchpad (`550ms` default, adjustable under **Triggers & HUD**) to toggle **TouchpadDeck ACTIVE ↔ INACTIVE** anytime without touching the tray.
  - When **INACTIVE** (paused), TouchpadDeck passes 100% of touchpad input directly to Windows as if it were not running.
- **Instant Auto-Save:** Every slider, dropdown, or toggle change inside Settings saves automatically after `150ms` and applies live to the running background engine—no manual Save button required.

---

## 3. Operating Modes: Smart Zones vs. Full Deck

TouchpadDeck runs in one of two modes (switchable from the **System Tray**, **General**, or **Live Pad**):

### Smart Zones Mode (Default & Recommended)
- **Center Area = Normal Mouse:** Moving, clicking, dragging, and two-finger scrolling in the center of your touchpad behaves natively.
- **Edge & Corner Controls:** Sliding along configured edges, tapping corners, or performing 3/4-finger gestures triggers mapped actions.
- **Center-Out Safety Lock:** If a touch starts inside the center pointing zone and drifts onto an edge or corner, TouchpadDeck keeps it locked as normal pointer movement so fast cursor sweeps never trigger accidental volume or shortcut jumps.
- **On-Demand Shape Draw Hold Key:** Hold your configured single modifier key (default **`Left Alt`**, customizable to `Right Alt`, `Ctrl`, `Shift`, `Ctrl+Alt`, any custom key, or `Full Deck Only` under **Shape Drawing**) to draw center gesture shapes anytime without locking the cursor afterward.

### Full Deck Mode
- **Full-Pad Shape Canvas:** Suppresses normal touchpad pointer motion across the entire pad while active so you can draw shapes smoothly anywhere in the center (external USB and Bluetooth mice keep normal pointer movement unaffected).
- **Idle Auto-Exit Timeout:** Under **General → Auto-exit Full Deck**, set `5s`, `8s` (default), `12s`, `20s`, or `Never` so TouchpadDeck returns to **Smart Zones** automatically after idle periods—preventing you from ever feeling "stuck" without a cursor.

---

## 4. Edge Sliders, Hold-to-Arm & Follow-Up Window

```text
+---------------+-----------------------------------+---------------+
|  Top-Left     |        Top Edge (3 Slide Slots)   |  Top-Right    |
|  Task View    |  [ Prev ]  [ Play/Pause ]  [Next] |  Mute / Unmute|
+---------------+-----------------------------------+---------------+
|               |                                   |               |
|  Left Edge    |            Center Zone            |  Right Edge   |
|  Slide Up/Dn  |  Smart Zones: Normal Cursor       |  Slide Up/Dn  |
|  Brightness   |  Full Deck:   Shape Drawing       |  Volume       |
|               |                                   |               |
+---------------+-----------------------------------+---------------+
|  Bottom-Left  |            Bottom Edge            |  Bottom-Right |
|  Screenshot   |  Slide Left/Right: Media Seek     |  Play / Pause |
+---------------+-----------------------------------+---------------+
```

- **Right Edge (Vertical Slide):** Adjusts master Windows **Volume** smoothly (`WASAPI`).
- **Left Edge (Vertical Slide):** Adjusts built-in laptop **Screen Brightness** (`WMI` + external monitor `DDC/CI` fallback).
- **Bottom Edge (Horizontal Slide):** Triggers **Media Seek** (`Left/Right` seek step). Under **Triggers & HUD → Media Control Scope**, set this to **Active Media Apps Only** (recommended) so bottom-edge scrubbing never types arrow keys inside text editors or code files.
- **Hold-to-Arm Guard:** When an edge hold delay (`e.g. 140ms`) is enabled, resting your finger on an edge arms the control and pops up the frosted HUD showing the current percentage/state first; sliding right after adjusts smoothly.
- **Instant Follow-Up Window (`Off`, `5s`, `10s`):** Once an edge control is armed and released, further adjustments on the pad respond **immediately without waiting again** for the next `5s` or `10s`—making fine-tuning volume or seeking effortless.

### Visual Tuning in Live Pad
Open **Live Pad** to watch real-time green touch dots on a live trackpad preview while dragging sliders for **Left Edge**, **Right Edge**, **Top Bar**, **Bottom Edge**, and **Corner Size** until every zone matches your fingers.

---

## 5. Corner Taps & Top Edge Action Bar

### 4 Corner Taps
Configure crisp single-finger taps in each corner under **Corner Taps**:
- **Top-Left:** Default `Task View` (`Win + Tab`)
- **Top-Right:** Default `Mute / Unmute`
- **Bottom-Left:** Default `Screenshot Snip` (`Win + Shift + S`)
- **Bottom-Right:** Default `Play / Pause`

Every corner accepts any built-in shortcut, custom keyboard combo, app launch, split-screen snap, or multi-step macro.

### Top Edge 3-Slot Action Bar
- Touch the top edge briefly to reveal the **3-slot macOS-style HUD bar** (`Previous Track` | `Play / Pause` | `Next Track` by default).
- Slide horizontally into the slot you want and lift your finger—even tapping/holding Center plays/pauses smoothly on release without forcing a wide drag.

---

## 6. Shape Drawing & Custom Shape Studio

Draw a single continuous stroke (`Shape Draw` HUD confirms when active) to fire commands instantly:
- **Built-in Library (9 Shapes):**
  - `Circle (O)` → Play / Pause
  - `Check (✓)` → Mute / Unmute
  - `V` → Screenshot Snip
  - `X` → Close Tab (`Ctrl + W`)
  - `Triangle (△)` → Reopen Closed Tab (`Ctrl + Shift + T`)
  - `RightArrow` / `LeftArrow` → Next / Previous Track
  - `UpArrow` / `DownArrow` → Brightness `+10%` / `-10%`
- **Custom Shape Studio (Pro):** Under **Shape Drawing**, draw your own custom stroke 2–3 times to save a personal template and map any hotkey, launch app, snap, or macro to it.
- **Match Threshold:** Tune strictness (`0.55–0.90`) if you prefer forgiving fast flicks or strict exact strokes.

---

## 7. Multi-Finger Controls & Windows Conflict Guard

Open **Multi-Finger** for full independent control:
- **Separate Master Toggles:** Toggle **3-Finger Controls** and **4-Finger Controls** completely independently—for instance, keep 3-Finger native to Windows while enabling custom 4-Finger actions (or vice versa).
- **Supported Gestures:**
  - **3-Finger Tap** & **3-Finger Swipes** (`Up`, `Down`, `Left`, `Right`)
  - **4-Finger Quick Swipes** (`Up`, `Down`, `Left`, `Right`)
  - **2-Finger Pinch** (`In` / `Out`)
- **Windows Conflict Banner:** TouchpadDeck inspects Windows touchpad registry settings and warns only inside the **Multi-Finger** tab if a Windows OS swipe overlaps a gesture you enabled—offering a one-click helper to keep TouchpadDeck responsive without breaking system switching.

---

## 8. App Profiles, Preset Packs & Smart Game Auto-Pause

### Per-App Profiles
- Automatically swap corner taps, 3-finger swipes, or shapes whenever a specific app is focused (e.g., `Chrome` → tab switching; `VS Code` → sidebar/terminal/command palette; `VLC` → fullscreen/speed/seek).
- Use the **Searchable App Picker** (shows friendly app names of running desktop windows & installed Start Menu applications without system noise) or pick one of **13 one-click Curated Preset Packs**.
- *Tier limits:* **Free Core** supports up to **2 App Profiles**; **Pro** unlocks **Unlimited Profiles** and all preset packs.

### Fullscreen & Game Auto-Pause
Open **Triggers & HUD**:
- Toggle **Auto-Pause in Fullscreen Apps / Games** (Pro) to automatically disable TouchpadDeck overrides during fullscreen games, while keeping desktop & video players exempted when configured.
- Add or remove specific **Excluded Apps** (searchable dropdown) that should always pause TouchpadDeck even in windowed mode.

---

## 9. Pro Features: Window Snapping & Multi-Step Macros

Available during the 14-day Pro Trial and with Pro Annual / Lifetime:
- **Instant Split-Screen Window Snap:** Assign `Snap Left Half`, `Snap Right Half`, `Snap Maximize`, or `Snap Restore` to any corner, edge slot, 3F/4F gesture, or shape.
- **Multi-Step Workflow Macros:** Combine up to **5 sequential actions** into one trigger—for example: *Mute Audio → Minimize/Show Desktop → Launch Browser → Snap Window Left*.
- **Launch Any App / Custom Shortcut Recorder:** Visually capture any keyboard shortcut combination cleanly (held modifier keys like `Left Alt` from Hold-to-Draw are cleanly released before injecting shortcuts so combos never misfire).

---

## 10. Backup, Restore & Offline Pro Licensing

- **Settings Backup & Restore:** Under **General**, export your complete configuration (zones, profiles, custom shapes, macros) to `TouchpadDeck-Backup.json` or restore it on another PC with one click.
- **Trial & Licensing (`License & Pro`):**
  - First launch activates a **14-day zero-card Pro Trial** (extendable by **+7 days** once if you need more testing time).
  - Activate your Polar key (`TPD-...`) inside **License & Pro** to unlock up to **3 Windows PCs** with an encrypted **14-day offline grace lease** between background checks.
  - Before retiring or wiping a laptop, click **Deactivate This PC** to free up that activation slot immediately.
