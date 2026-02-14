# SWS Extensions: Detailed How-To Reference

This is a procedural reference for SWS/S&M extension features in REAPER,
written for screen reader users (NVDA + OSARA). Each section explains how to
actually perform tasks step by step, not just what features exist.

---

## Table of Contents

1. [Snapshots](#snapshots)
2. [Cycle Actions](#cycle-actions)
3. [ReaConsole](#reaconsole)
4. [Custom Action Macros](#custom-action-macros)
5. [Marker Actions / Smart Markers](#marker-actions--smart-markers)
6. [Project Lists](#project-lists)
7. [Loudness Analysis](#loudness-analysis)
8. [Resources Window](#resources-window)
9. [Color Management / Auto-Color](#color-management--auto-color)

---

## Snapshots

Snapshots save and recall the state of your mix -- volume, pan, FX, sends, and
more -- so you can instantly switch between different mix versions or A/B
compare changes.

### Opening the Snapshots Window

- Menu: Extensions > Snapshots
- Or run action: `SWS/S&M: Show/hide snapshot window`
- The window has a snapshot list area and an options/filter panel.

### Saving a Snapshot

1. Open the Snapshots window (Extensions > Snapshots).
2. Configure the filter checkboxes (see below) to choose which parameters you
   want captured.
3. Click the **New** button to save into the next available slot.
   - To save into a specific slot: Ctrl+click the slot, or use the action
     `SWS: Save snapshot [slot number]`.
4. Optionally rename the snapshot by clicking on its name in the list.

### Recalling a Snapshot

1. In the Snapshots window, select the snapshot you want to recall.
2. Double-click it, or click the **Recall** button.
3. Alternatively, use actions: `SWS: Recall snapshot 1` through
   `SWS: Recall snapshot [N]` -- these can be assigned to keyboard shortcuts.

### What Parameters Are Captured

Snapshots can store any combination of:

- **Volume** and **Pan** (including width)
- **Mute** and **Solo** state
- **FX chain** (which plugins are loaded, their order)
- **FX parameters** (all knob/slider values within each plugin)
- **Sends and Receives** (routing, send levels, pan)
- **Track visibility** (TCP and MCP show/hide state)
- **Envelope/automation states**
- **Phase** (polarity inversion)

### Filter Options (Checkboxes)

The filter checkboxes control what is saved and what is recalled:

- **Filter on recall**: When checked, only the ticked parameter categories are
  loaded when you recall a snapshot. This lets you save everything but only
  recall, say, volume and pan while leaving FX untouched.
- **Save Sel Tracks Only**: Only the currently selected tracks are captured in
  the snapshot.
- **Recall Sel Tracks Only**: Only the currently selected tracks are affected
  when recalling, even if the snapshot contains data for all tracks. This is
  very useful for recalling settings to a subset of your mix.

### Practical Workflow

- Save a snapshot before making major mix changes. If the new direction does
  not work out, recall the original snapshot.
- Save two versions of your mix and assign them to shortcuts. Toggle between
  them for instant A/B comparison.
- Use "Save Sel Tracks Only" to snapshot just the drum bus, then recall it
  later even after you have changed other tracks.

### Import / Export

Snapshots are saved within the project file. You can copy snapshot data between
projects by saving the snapshot, opening the target project, and using the
import functionality in the Snapshots window.

---

## Cycle Actions

Cycle actions let you create a single action that does something different each
time you trigger it. Each press advances to the next step. This is different
from a custom action macro (which runs all steps at once).

### Opening the Cycle Action Editor

- Menu: Extensions > Cycle Action editor
- This opens a window with two panes:
  - **Left pane**: List of all your cycle actions.
  - **Right pane**: The steps/actions within the selected cycle action.

### Creating a New Cycle Action -- Step by Step

1. Open Extensions > Cycle Action editor.
2. Make sure the correct section is selected at the top (Main, MIDI Editor,
   or Media Explorer -- usually Main).
3. Right-click in the **left pane** and choose **Add cycle action**.
4. A new entry appears. Right-click it and choose **Rename** to give it a
   descriptive name.
5. With your new cycle action selected, right-click in the **right pane** to
   add actions to it:
   - **Add/learn from 'Actions' window**: Opens the main Actions list so you
     can pick any action. Double-click an action to add it.
   - **Add command**: Inserts a step separator (shown as `!`). This marks the
     boundary between cycle steps. Everything between two `!` markers is one
     step.
6. Build your cycle by adding actions and `!` separators. The structure is:
   ```
   [actions for step 1]
   !
   [actions for step 2]
   !
   [actions for step 3]
   ```
7. Click **Apply** at the bottom to save the cycle action and register it in
   the Actions list.
8. Go to the Actions list, search for your cycle action name, and assign it to
   a keyboard shortcut.

### Conditional Statements

Cycle actions support basic conditional logic:

- **IF**: Only execute the following actions if a condition is true (e.g., a
  toggle state is on).
- **IF NOT**: Execute only if the condition is false.
- **END IF**: Marks the end of the conditional block.

Add these via right-click in the right pane. Every IF or IF NOT must have a
matching END IF.

### Example: Cycle Through Record Modes

This cycle action lets you press one key repeatedly to step through REAPER's
record modes:

```
Step 1: Set record mode: normal
!
Step 2: Set record mode: time selection auto-punch
!
Step 3: Set record mode: selected item auto-punch
```

Each keypress advances to the next mode. After the last step, it wraps back
to step 1.

### Example: Toggle Monitoring States

```
Step 1: Track: Set record monitoring to OFF
!
Step 2: Track: Set record monitoring to ON
!
Step 3: Track: Set record monitoring to AUTO
```

---

## ReaConsole

ReaConsole is a keyboard-only command console for performing common track
operations by typing short commands. It is extremely useful for screen reader
users because it avoids navigating complex menus or using the mouse.

### Opening ReaConsole

- Default shortcut: Press **`** (backtick/grave accent) -- the key to the left
  of 1. If this does not work, search the Actions list for `SWS: Open console`
  and assign a shortcut.
- Action names:
  - `SWS: Open console` (`_SWSCONSOLE`) -- Opens ReaConsole.
  - `SWS: Open console and copy keystroke` (`_SWSCONSOLE2`) -- Opens
    ReaConsole and immediately types the key you pressed.

### Command Syntax

The general format is:

```
[+/-]COMMAND [TRACKSPEC] [PARAMETER]
```

- **COMMAND**: A single letter (see table below).
- **TRACKSPEC**: Which tracks to affect (optional -- defaults to selected
  tracks). See "Track Selection" below.
- **PARAMETER**: A value required by some commands, separated by a space.

Prefix a command with `+` to turn something ON, or `-` to turn it OFF.
Without a prefix, the command toggles the current state.

### Complete Command Reference

| Command | Description | Parameter | Example |
|---------|-------------|-----------|---------|
| `s` | Select track(s) | -- | `s 1-4` selects tracks 1 through 4 |
| `o` | Solo | -- | `o 3` toggles solo on track 3 |
| `m` | Mute | -- | `m *drums*` toggles mute on tracks with "drums" in the name |
| `a` | Arm for recording | -- | `a 1` toggles record arm on track 1 |
| `f` | FX enable/bypass | -- | `f *` toggles FX on all tracks |
| `h` | Phase/polarity invert | -- | `h 2` toggles phase on track 2 |
| `v` | Volume trim (relative) | dB change | `v 1-4 -3` reduces tracks 1-4 by 3 dB |
| `V` | Volume set (absolute) | dB value | `V 3 -6` sets track 3 to -6 dB |
| `p` | Pan trim (relative) | % change | `p 1 -25` pans track 1 left by 25% |
| `P` | Pan set (absolute) | % value (-100 to 100) | `P 5 100` pans track 5 hard right |
| `n` | Set track name | name text | `n 1 Kick` renames track 1 to "Kick" |
| `b` | Prefix track name | prefix text | `b 1-8 DRUM_` prefixes tracks 1-8 |
| `z` | Suffix track name | suffix text | `z 1 _DI` appends "_DI" to track 1's name |
| `i` | Set record input | input number | `i 1 1` sets track 1 input to input 1 |
| `l` | Set channel count | 2-64 (even) | `l 1 4` sets track 1 to 4 channels |
| `x` | Add FX by name | FX name | `x 1 ReaEQ` adds ReaEQ to track 1 |
| `c` | Set track color | color # or name | `c 1 red` colors track 1 red |

### Volume and Pan Details

- **Lowercase `v`** adjusts volume relative to the current value. `v 1 10`
  increases track 1 by 10 dB. `v 1 -10` decreases it by 10 dB.
- **Uppercase `V`** sets the absolute volume. `V 1 -12` sets track 1 to
  exactly -12 dB regardless of its current level.
- **Lowercase `p`** adjusts pan relative to the current value. Range is -100%
  (hard left) to 100% (hard right). `p 1 0` does nothing.
- **Uppercase `P`** sets the absolute pan. `P 1 -100` pans hard left. `P 1 0`
  centers the track.

### Track Selection Syntax

If you omit the track specifier, the command applies to currently selected
tracks.

| Syntax | Meaning |
|--------|---------|
| `3` | Track number 3 |
| `1-4` | Tracks 1 through 4 |
| `*` or `all` | All tracks |
| `*drums*` | All tracks with "drums" anywhere in the name |
| `*kick` | All tracks whose name ends with "kick" |
| `drum*` | All tracks whose name starts with "drum" |

### Input Suffixes

When setting record input with `i`:

- Append `s` for stereo input: `i 1 1s` sets track 1 to stereo input 1/2.
- Append `m` for MIDI input: `i 1 m` sets track 1 to MIDI (all hardware).
- Append `-` for mono with auto-increment: `i 1-8 1-` assigns input 1 to
  track 1, input 2 to track 2, etc.

### Multiple Commands

You can chain commands separated by semicolons:

```
n 1 Kick ; c 1 red ; V 1 -6
```

This renames track 1 to "Kick", colors it red, and sets volume to -6 dB.

### Practical Examples for Screen Reader Users

- **Solo just the vocal**: `o *vocal*`
- **Unsolo everything**: `-o *`
- **Mute tracks 5-8**: `+m 5-8`
- **Rename selected track**: `n My New Name` (no track number = selected track)
- **Arm all tracks named "guitar"**: `+a *guitar*`
- **Set all drum tracks to -3 dB**: `V *drum* -3`

---

## Custom Action Macros

Custom actions (also called macros) chain multiple actions into a single action
that runs all steps in sequence with one keypress. Unlike cycle actions, all
steps execute at once.

### Creating a Custom Action -- Step by Step

1. Open the Actions list: Actions > Show actions list (or press `?` if that
   shortcut is mapped).
2. Click the **New...** button (Tab to it in the dialog). Choose **New custom
   action**.
3. A dialog opens with:
   - A name field at the top. Type a descriptive name (e.g., "Archive Selected
     Tracks").
   - A filter/search field for finding actions.
   - A list of available actions on the left.
   - Your custom action's sequence on the right.
4. Search for the first action you want, select it, and click **Add** (or
   double-click it) to add it to the sequence on the right.
5. Repeat for each action in your macro.
6. Use the **Up/Down** buttons to reorder actions in the sequence.
7. Optionally check **Consolidate undo points** so the entire macro creates a
   single undo entry instead of one per action.
8. Click **OK** to save.
9. Back in the Actions list, find your new custom action and assign it to a
   keyboard shortcut.

### The Store/Restore Selection Pattern

Many macros need to change the track or item selection to do their work, but
you want the original selection back when done. SWS provides actions for this:

**Track selection:**
- `SWS: Save current track selection` -- stores which tracks are selected.
- `SWS: Restore saved track selection` -- restores the previously saved
  selection.

**Item selection:**
- `SWS: Save current item selection` -- stores which items are selected.
- `SWS: Restore saved item selection` -- restores the previously saved item
  selection.

**Time selection:**
- `SWS: Save time selection` -- stores the current time selection.
- `SWS: Restore time selection` -- restores it.

### Pattern Template

Almost every well-designed macro follows this structure:

```
1. SWS: Save current track selection
2. [Select the tracks you need to work on]
3. [Perform operations]
4. SWS: Restore saved track selection
```

### Example: Archive Unused Tracks

This macro mutes tracks, disables their FX, and hides them from view, while
preserving your original track selection:

```
1. SWS: Save current track selection
2. Track: Mute tracks                        (mutes selected tracks)
3. SWS: Disable FX on selected tracks        (saves CPU)
4. Track: Hide tracks from TCP               (removes visual clutter)
5. Track: Hide tracks from MCP
6. SWS: Restore saved track selection
```

### Example: Copy Within Time Selection Only

```
1. SWS: Save current item selection
2. Item: Select all items in current time selection
3. Edit: Copy items
4. SWS: Restore saved item selection
```

### Example: Toggle Folder Collapse Preserving Selection

```
1. SWS: Save current track selection
2. Track: Select parent folder of selected tracks
3. Track: Toggle folder compact state
4. SWS: Restore saved track selection
```

---

## Marker Actions / Smart Markers

Smart markers (also called action markers) are regular REAPER markers that
trigger actions automatically when the play cursor crosses them during
playback.

### How They Work

A smart marker is any marker whose name starts with `!` followed by one or
more action command IDs. When playback reaches that marker, REAPER executes
those actions.

### Creating a Smart Marker -- Step by Step

1. Position the edit cursor where you want the marker.
2. Press **M** (or Shift+M for a marker with a dialog) to create a marker.
3. In the marker name field, type `!` followed by the command ID of the action.
   For example: `!40340` (this is the command ID for "Unsolo all tracks").
4. Press Enter to confirm.

### Finding Command IDs

1. Open the Actions list (Actions > Show actions list).
2. Search for the action you want.
3. Look at the **ID** column (you may need to scroll or Tab right to find it).
4. Alternatively, right-click the action and choose **Copy selected action
   command ID**.
5. For SWS actions, always use the named command ID (e.g.,
   `_SWS_SNAPSHOT_GET1`) rather than the numeric ID, because numeric IDs can
   change between versions.

### Multiple Actions in One Marker

Separate command IDs with spaces. Only one `!` at the beginning:

```
!40340 _SWS_SNAPSHOT_GET1
```

This runs "Unsolo all tracks" followed by "Recall snapshot 1" when the cursor
crosses the marker.

### Enabling and Disabling Smart Markers

Smart markers must be enabled to function:

- Action: `SWS/S&M: Enable marker actions` -- turns on marker action
  processing.
- Action: `SWS/S&M: Disable marker actions` -- turns off processing.
- You can also toggle this from the right-click context menu on the ruler (if
  accessible).

### Practical Uses

- **Live performance**: Insert markers that switch snapshots at different song
  sections. Use `!_SWS_SNAPSHOT_GET1` at the verse, `!_SWS_SNAPSHOT_GET2` at
  the chorus, etc.
- **Automated solo/mute**: Mute or solo tracks at specific points in the
  timeline for demonstration or review.
- **Triggering FX bypass**: Use the command ID for "FX: Toggle bypass on all
  tracks" at a specific point.
- **Playback control**: Use the command ID for "Transport: Stop" to
  auto-stop at a specific point (e.g., end of a section during rehearsal).

---

## Project Lists

Project Lists let you save a group of related REAPER projects as a set, so you
can open them all at once. Useful for multi-song albums, multi-movement pieces,
or related projects you always work on together.

### Creating a Project List (.RPL File)

1. Open all the projects you want in the list. Each project opens in its own
   tab in REAPER.
2. Go to File > SWS Project Management > **Save List of All Open Projects**.
3. Choose a location and filename. The file is saved with the `.RPL` extension.

### Opening a Project List

1. Go to File > SWS Project Management > **Open Projects from List**.
2. Navigate to and select your `.RPL` file.
3. All projects in the list open in separate tabs.

### Adding Projects to an Existing List

1. Open the `.RPL` file (which opens all its projects).
2. Open any additional projects you want to add (File > Open project in new
   tab, or Ctrl+Shift+O depending on your keymap).
3. Re-save: File > SWS Project Management > Save List of All Open Projects.
4. Save to the same filename to update the list.

### Removing Projects from a List

1. Open the list.
2. Close the project tabs you want to remove (right-click the tab, or use
   File > Close project tab).
3. Re-save the list.

### Related Projects (Lighter Alternative)

SWS also supports "Related Projects" which are less tightly coupled:

- Open individual files from a set without opening the entire group.
- Up to 5 related projects can be assigned to keyboard shortcuts via the SWS
  actions list. Search for `SWS: Open related project` in the Actions list.

---

## Loudness Analysis

SWS provides EBU R128-compliant loudness measurement and normalization tools.
These are essential for broadcast, streaming, and professional delivery.

### Opening the Loudness Analyzer

- Menu: Extensions > Loudness...
- Or run the action: `SWS/BR: Analyze loudness`

### Running an Analysis

1. Select the items or tracks you want to analyze.
2. Open the loudness analyzer (Extensions > Loudness...).
3. Click **Analyze** (or run the appropriate action).
4. The analyzer scans the audio and displays loudness readings.

### Understanding the Readings

| Measurement | What It Means |
|-------------|---------------|
| **Integrated LUFS** | The overall average loudness of the entire selection, weighted according to EBU R128. This is the primary delivery target. -23 LUFS is the EBU broadcast standard. Streaming platforms vary: Spotify uses about -14 LUFS, YouTube about -14 LUFS, Apple Music about -16 LUFS. |
| **Short-term LUFS** | Loudness measured in 3-second windows. Shows how loudness varies over time. |
| **Momentary LUFS** | Loudness measured in 400ms windows. Shows the most instantaneous loudness peaks. |
| **Loudness Range (LRA)** | The difference in LUFS between the quietest and loudest sustained passages. A higher LRA means more dynamic range. Typical values: 5-10 LU for pop, 10-20 LU for classical. |
| **True Peak (dBTP)** | The maximum reconstructed sample peak. Broadcast standards typically require this to stay below -1.0 dBTP to avoid clipping in lossy codecs. |

### Key Concept: LUFS vs LU

- **LUFS** (Loudness Units Full Scale) is an absolute measurement. -14 LUFS
  is a specific loudness level.
- **LU** (Loudness Units) is a relative measurement. "2 LU above target"
  means 2 units louder than whatever your reference is.
- 1 LUFS = 1 LU = 1 dB in magnitude. The normalization math is simple: if
  your audio measures -20 LUFS and your target is -14 LUFS, add 6 dB of gain.

### Normalizing Loudness

SWS provides several normalization actions (search the Actions list for these):

- `SWS/BR: Normalize loudness of selected items/tracks` -- normalizes to your
  configured target.
- `SWS/BR: Normalize loudness of selected items to -23 LUFS` -- EBU broadcast
  standard.
- `SWS/BR: Normalize loudness of selected items to -14 LUFS` -- common
  streaming target.
- `SWS/BR: Normalize loudness of selected tracks to -23 LUFS`

Normalization works by analyzing the integrated loudness and then adjusting
the item/track gain by the difference between the measured level and the target.
It does not apply compression or limiting -- it simply shifts the gain.

### Global Loudness Preferences

- Action: `SWS/BR: Global loudness preferences...`
- Or from the Loudness analyzer: Options > Global preferences...
- Here you can set your default target loudness, true peak limit, and other
  analysis parameters.

---

## Resources Window

The Resources window is a central management hub for projects, track templates,
FX chains, and media files. It uses a "slot" system where you assign files to
numbered slots that can be triggered by actions.

### Opening the Resources Window

- Menu: Extensions > Resources
- Or run action: `SWS/S&M: Open/close Resources window`

### How It Works

1. Open the Resources window.
2. Use the **dropdown menu** at the top to select the resource type:
   - **FX Chains** -- saved FX chain presets (.RfxChain files)
   - **Track Templates** -- saved track templates (.RTrackTemplate files)
   - **Projects** -- project files
   - **Media Files** -- audio files
   - **Images** -- image files (for track icons, etc.)
3. Click **Auto-fill** to automatically populate the slots from REAPER's
   resource path (Options > Show REAPER resource path).
4. Alternatively, manually assign files to slots by double-clicking a slot
   and browsing.

### Using Slots with Actions

By default, the first 8 slots of each type have corresponding actions in the
Actions list. For example:

- `SWS/S&M: Resources - Apply FX chain to selected tracks, slot 1`
- `SWS/S&M: Resources - Apply FX chain to selected tracks, slot 2`
- `SWS/S&M: Resources - Import tracks from track template, slot 1`

You can assign these slot actions to keyboard shortcuts for instant access.

### Practical Workflow

- Save your most-used FX chains (e.g., "Vocal Chain", "Drum Bus") and assign
  them to Resources slots 1-8.
- Assign keyboard shortcuts to the slot-apply actions.
- Now you can add your vocal chain to a track with a single keypress.

### Accessing More Than 8 Slots

To use more than 8 slots:

- Use the action `SWS/S&M: Resources - Apply FX chain to selected tracks,
  prompt for slot` which lets you type a slot number.
- Or edit the S&M.ini file in your REAPER resource path to configure up to
  255 action slots.

---

## Color Management / Auto-Color

SWS provides automatic track, marker, and region coloring based on naming
rules. This can help with organization even for screen reader users, as
properly colored tracks are reported by OSARA and can help sighted
collaborators navigate your projects.

### Accessing Auto-Color

- Menu: Extensions > Auto Color/Icon...
- This opens the Auto Color/Icon window with a list of rules.

### Creating Auto-Color Rules -- Step by Step

1. Open Extensions > Auto Color/Icon...
2. Click the **Add** button to create a new rule.
3. A new entry appears in the list with default values.
4. **Set the name filter**: Double-click the "(name)" column and type a
   substring to match against track names. For example:
   - `gtr` -- matches any track with "gtr" in the name (case-insensitive).
   - `kick` -- matches tracks named "Kick", "kick_01", "SubKick", etc.
   - `*` -- matches all tracks (useful for a default color).
5. **Set the color**: Click the color swatch and choose your desired color from
   the color picker.
6. **Set the target type**: Change what the rule applies to:
   - **(track)** -- applies to tracks matching the name filter.
   - **(region)** -- applies to regions matching the name filter.
   - **(marker)** -- applies to markers matching the name filter.
   - **(children)** -- applies the color to child tracks of matching parent
     folders.
7. Click **Apply** to apply the rules to existing tracks/regions.

### Enabling Automatic Coloring

- Check the **Enable** checkbox in the Auto Color/Icon window.
- Once enabled, rules apply automatically whenever you:
  - Rename a track
  - Add a new track
  - Create a marker or region
- This is persistent across sessions.

### How Filter Matching Works

- Matching is **case-insensitive** and uses **substring matching** by default.
- A filter of `drum` will match "Drum Bus", "OH_Drum_L", "Snare Drum", etc.
- Rules are processed in order from top to bottom. The last matching rule wins,
  so put more specific rules below general ones.

### Practical Rule Set Example

| Rule Name Filter | Color | Purpose |
|-----------------|-------|---------|
| `drum` | Orange | All drum tracks |
| `bass` | Yellow | Bass tracks |
| `gtr` or `guitar` | Green | Guitar tracks |
| `vox` or `vocal` | Blue | Vocal tracks |
| `fx` or `reverb` or `delay` | Purple | Effect return tracks |
| `bus` or `master` | Red | Bus and master tracks |

### Icon Assignment

The same rule system supports automatic icon assignment:

1. In the Auto Color/Icon window, the icon column lets you assign icons to
   matching tracks.
2. Icons appear in the TCP next to the track name.
3. This is primarily a visual feature for sighted collaborators.

### Enabling/Disabling Separately

The auto-color, auto-icon, and auto-layout features each have their own enable
checkboxes and can be controlled independently. You can also control them for
tracks, markers, and regions separately.

---

## Sources

- [REAPER Accessibility Wiki: SWS Extensions](https://reaperaccessibility.com/wiki/Reaper_plus!_the_power_of_sws_extensions)
- [SWS Extension Official Site](https://www.sws-extension.org/)
- [SWS ReaConsole Documentation](https://sws-extension.org/reaconsole.php)
- [SWS Marker Actions Documentation](https://sws-extension.org/markeractions.php)
- [Cockos Wiki: Cycle Actions](https://wiki.cockos.com/wiki/index.php/ALR_Main_S%26M_Cycling)
- [SWS GitHub Repository](https://github.com/reaper-oss/sws)
- [REAPER Plus! The Power of SWS Extensions (PDF)](https://sws-extension.org/download/REAPERPlusSWS171.pdf)
- [IDDQD Sound: Smart Markers](https://iddqdsound.com/blog/rfrt/61/)
