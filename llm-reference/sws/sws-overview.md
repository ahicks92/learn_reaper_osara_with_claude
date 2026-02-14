# SWS / S&M Extension for REAPER -- Overview and Setup

## What SWS Is

The SWS/S&M extension is a free, open-source plugin collection that adds
hundreds of features to REAPER. It is the single most important third-party
extension for REAPER. The name comes from Standing Water Studios (Tim Payne's
project studio) and S&M (contributed by Jeffos). The project is community-driven
with contributors including Breeder, Fingers, Xenakios, Adam Wathan, and others.

SWS is not a standalone program. It loads inside REAPER automatically and adds
new menus, actions, windows, and capabilities that feel like native features.

### Why You Need It

Without SWS, REAPER is missing:

- **ReaConsole** -- keyboard-driven track control (volume, pan, mute, solo,
  name, arm, FX) without touching the mouse. Essential for accessible workflows.
- **Cycle actions** -- build multi-step macros with conditionals, far beyond
  REAPER's built-in custom actions.
- **Track/item selection save and restore** -- save your current selection, do
  something else, restore it. Critical for complex editing macros.
- **Fill gaps between items** -- extend items to close gaps, with or without
  crossfades. Key for dialogue editing and drum editing.
- **Loudness analysis** -- EBU R128-compliant measurement and normalization.
- **Snapshots** -- save and recall entire mix states (volumes, pans, FX, sends).
- **Region playlist** -- arrange and play back regions in custom order.
- **Notes window** -- attach text notes to projects, tracks, items, markers,
  and regions.
- **Marker/region management** -- advanced marker list window, marker actions
  (trigger actions on playback), copy/paste markers.
- **Auto-color/icon** -- automatically color and icon tracks by name rules.
- **Project management** -- save and open groups of related projects.
- **Groove tool** -- extract and apply groove/swing from audio or MIDI.
- **LFO generator** -- generate automation envelopes from LFO shapes.
- **Contextual toolbars** -- show different toolbars depending on context.
- Over 1000 additional actions available in the Action List.

## Latest Release

**v2.14.0 #7** (September 7, 2025). Requires REAPER v5.982 or later.

## Installation

### Step-by-Step on Windows

1. Go to https://www.sws-extension.org/ and download the Windows x64 installer
   (or x32 if running 32-bit REAPER).
2. Close REAPER completely before running the installer.
3. Double-click the downloaded `.exe` file.
4. The installer will auto-detect your REAPER resource path
   (`C:\Users\<you>\AppData\Roaming\REAPER`) and install the extension DLL into
   the `UserPlugins` folder.
5. Launch REAPER.

### Manual Installation (All Platforms)

If the installer does not work or you are on a platform without an installer:

1. Download the appropriate archive from the SWS website.
2. Extract the `reaper_sws-<arch>.dll` (Windows), `reaper_sws-<arch>.dylib`
   (macOS), or `reaper_sws-<arch>.so` (Linux) file.
3. Copy it into your REAPER resource path's `UserPlugins` folder:
   - **Windows:** `%APPDATA%\REAPER\UserPlugins\`
   - **macOS:** `~/Library/Application Support/REAPER/UserPlugins/`
   - **Linux:** `~/.config/REAPER/UserPlugins/`
4. Restart REAPER.

### Updating

Same process: download the new version, close REAPER, run installer (or
manually replace the DLL), relaunch REAPER.

## Verifying Installation

After launching REAPER with SWS installed, verify with any of these checks:

1. **Extensions menu exists.** Press Alt to reach the menu bar, then arrow right
   to the Extensions menu. If this menu is present, SWS loaded successfully. It
   contains items like "ReaConsole", "Snapshots", "About SWS Extensions", etc.

2. **Action List shows SWS actions.** Open the Action List (default: `?` key
   with OSARA keymap, or Actions > Show action list). Type `SWS` in the filter
   box. You should see hundreds of actions prefixed with "SWS:", "SWS/S&M:",
   "SWS/AW:", "SWS/BR:", or "Xenakios/SWS:".

3. **About dialog.** Go to Extensions > About SWS Extensions. This shows the
   installed version number and build date.

4. **ReaConsole opens.** Press Ctrl+Shift+` (backtick) or run
   Extensions > ReaConsole. If the ReaConsole dialog opens, SWS is working.

## What Changes After Installation

### New Menus

- **Extensions menu** (on the main menu bar) -- this is entirely new and
  contains:
  - ReaConsole
  - Snapshots window
  - Notes window
  - Marker List
  - Region Playlist
  - Auto Color/Icon
  - Cycle Action Editor
  - About SWS Extensions
  - Various other SWS windows and dialogs

- **Existing menus gain new items.** For example, the right-click context menus
  on tracks and items may include SWS-contributed entries.

### New Actions in the Action List

Over 1000 new actions appear in the Action List, all searchable by typing in the
filter field. They use text-based Custom IDs (like `_SWS_SAVESEL`) that are
stable across versions. Numeric Command IDs can change between SWS releases, so
always use the text Custom IDs in scripts and macros.

SWS actions are organized by contributor prefix:

| Prefix | Contributor / Area |
|--------|-------------------|
| `SWS:` | Core SWS actions (Tim Payne) -- selection, track management |
| `SWS/AW:` | Adam Wathan -- gap filling, crossfading, item editing |
| `SWS/BR:` | Dominik Martin Drzic -- loudness, envelopes, tempo |
| `SWS/S&M:` | Jeffos -- snapshots, resources, sends, cycle actions |
| `Xenakios/SWS:` | Xenakios -- item manipulation, track info, nudge |

### New Windows

- **ReaConsole** -- keyboard command interface for tracks
- **Snapshots** -- save/recall mix states
- **Notes** -- project, track, and item annotations
- **Marker List** -- advanced marker/region management
- **Region Playlist** -- non-linear region playback order
- **Cycle Action Editor** -- build advanced macro sequences
- **Resources** -- browse and manage project assets

## How to Access SWS Features

### Via the Extensions Menu

Press Alt to activate the menu bar, arrow right to Extensions, and press Enter.
This gives direct access to SWS windows and tools.

### Via the Action List (Primary Method)

This is the main way to find and use SWS features:

1. Press `?` (OSARA default) or go to Actions > Show action list.
2. Tab to the Filter field and type a search term:
   - `SWS` -- shows all SWS actions
   - `SWS/AW` -- shows gap fill, crossfade, and item editing actions
   - `SWS/BR` -- shows loudness, envelope, and tempo actions
   - `SWS/S&M` -- shows snapshots, resources, send/receive actions
   - `Xenakios` -- shows item manipulation and track info actions
   - Or type a descriptive term like `fill gap`, `crossfade`, `loudness`,
     `snapshot`, `marker list`
3. Tab to the action list, arrow to the desired action, press Enter to run it.
4. To assign a keyboard shortcut: select the action, Tab to the "Add" button,
   press Enter, then press your desired key combination, then press OK.

### Via ReaConsole

Press Ctrl+Shift+` (backtick) to open ReaConsole, then type single-letter
commands to control tracks by keyboard. See `sws-actions.md` for the complete
ReaConsole command reference.

### Via Custom Actions and Cycle Actions

SWS actions can be incorporated into REAPER's built-in custom actions (Actions >
Show action list > New action > Custom action) or into SWS's own Cycle Actions
(Extensions > Cycle Action editor) to build powerful multi-step macros.

## Configuration Files

SWS stores its configuration in the REAPER resource path
(`C:\Users\YOUR_USERNAME\AppData\Roaming\REAPER\`):

- `S&M.ini` -- S&M extension settings
- `sws-autocoloricon.ini` -- auto color/icon rules
- `BR.ini` -- BR extension settings
- `S&M_Cyclactions.ini` -- cycle action definitions

## Source Code and Development

- Repository: https://github.com/reaper-oss/sws
- License: MIT-like (see copying.txt in repo)
- Written in C++ as a REAPER extension plugin
- Bug reports and feature requests via GitHub Issues

## Documentation Resources

- SWS website: https://www.sws-extension.org/
- User manual PDF: "REAPER Plus! The Power of SWS Extensions" v1.7.1 by
  Geoffrey Francis (available from the SWS website downloads page)
- ReaConsole reference: https://sws-extension.org/reaconsole.php
- Reaper Accessibility Wiki SWS page:
  https://www.reaperaccessibility.com/wiki/Reaper_plus!_the_power_of_sws_extensions
