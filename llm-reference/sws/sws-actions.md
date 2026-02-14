# SWS Actions and ReaConsole Reference

This is the detailed reference for SWS extension actions and the ReaConsole
keyboard interface. Organized for accessible workflows using NVDA + OSARA.

---

## How to Find SWS Actions in the Action List

### Step-by-Step

1. Press `?` (OSARA default shortcut) to open the Action List. Alternatively:
   Actions menu > Show action list.
2. You land in the action list view. Press Shift+Tab to move to the Filter
   field.
3. Type a search term. Useful filters:
   - `SWS` -- all SWS actions (hundreds of results)
   - `SWS/AW` -- gap filling, crossfading, item editing actions
   - `SWS/BR` -- loudness analysis, envelope, tempo actions
   - `SWS/S&M` -- snapshots, resources, sends, routing actions
   - `Xenakios` -- item manipulation, track info actions
   - Or type a descriptive word: `fill gap`, `crossfade`, `loudness`,
     `normalize`, `marker list`, `snapshot`, `solo`
4. Press Tab to return to the filtered action list.
5. Arrow up/down to browse results. NVDA reads each action name.
6. Press Enter to run the selected action immediately.
7. To assign a shortcut: Tab to the "Add" button, press Enter, press the key
   combination you want, press OK.

### Reading Action IDs

Each SWS action has two IDs visible in the Action List (scroll right or check
the columns):

- **Command ID** -- a number. Changes between SWS versions. Do not use in
  scripts or macros.
- **Custom ID** -- a text string like `_SWS_SAVESEL` or `_S&M_CYCLACTION_1`.
  Stable across versions. Always use this in scripts, ReaScript, marker
  actions, and cycle actions.

### Section Dropdown

The Action List has a Section dropdown at the top (Main, MIDI Editor, Media
Explorer, etc.). Most SWS actions live in the **Main** section. Make sure Main
is selected if you cannot find an action.

---

## Dumping the Complete Action List

SWS can export every action ID to a text file for reference or scripting.

### How to Dump

1. Open the Action List (`?` key).
2. Search for `dump` in the filter.
3. Run one of these actions:

| Action Name | Custom ID | What It Dumps |
|-------------|-----------|---------------|
| SWS/S&M: Dump action list (all but custom actions) | `_S&M_DUMP_ACTION_LIST` | All native REAPER + SWS actions |
| SWS/S&M: Dump action list (custom actions only) | `_S&M_DUMP_CUST_ACTION_LIST` | Only user-created custom actions |

### Output

The dump creates a tab-separated text file in your REAPER resource path
(`C:\Users\austin\AppData\Roaming\REAPER\`). The file is named something like
`actions_dump.txt`. Each line contains:

```
Command_ID    Custom_ID    Action_Name
```

You can open this in a text editor or spreadsheet. It is the definitive
reference for every action available in your specific installation.

---

## Most Useful SWS Actions by Category

All Custom IDs below are stable text identifiers. To use any action: open the
Action List (`?`), paste or type the Custom ID in the filter field, and run it
or assign a shortcut.

### Track Selection Save/Restore

Essential building blocks for macros. Save your current selection, do other
operations, then restore.

| Action Name | Custom ID |
|-------------|-----------|
| SWS: Save current track selection | `_SWS_SAVESEL` |
| SWS: Restore saved track selection | `_SWS_RESTORESEL` |
| SWS: Toggle between current and saved track selection | `_SWS_TOGSAVESEL` |
| SWS: Toggle (invert) track selection | `_SWS_TOGTRACKSEL` |
| SWS: Select only track(s) with selected item(s) | `_SWS_SELTRKWITEM` |
| SWS: Select only children of selected folder track | `_SWS_SELCHILDREN` |
| SWS: Select all tracks | `_SWS_SELALLTRK` |
| SWS: Unselect all tracks | `_SWS_UNSELALLTRK` |

**Macro pattern:** Many editing macros follow this structure:
1. `_SWS_SAVESEL` -- save current track selection
2. (do your operations -- select different tracks, apply FX, etc.)
3. `_SWS_RESTORESEL` -- put the original selection back

### Track Selection Slots (1-5)

SWS provides 5 numbered slots for saving/restoring track selections:

| Action Name | Custom ID |
|-------------|-----------|
| SWS: Save current track selection, slot 1 | `_SWS_SAVESEL1` |
| SWS: Restore saved track selection, slot 1 | `_SWS_RESTORESEL1` |
| SWS: Save current track selection, slot 2 | `_SWS_SAVESEL2` |
| SWS: Restore saved track selection, slot 2 | `_SWS_RESTORESEL2` |
| (slots 3-5 follow the same pattern) | `_SWS_SAVESEL3` ... `_SWS_SAVESEL5` |

### Time Selection Slots (1-5)

Same concept for time selections:

| Action Name | Custom ID |
|-------------|-----------|
| SWS: Save current time selection, slot 1 | `_SWS_SAVETIME1` |
| SWS: Restore saved time selection, slot 1 | `_SWS_RESTORETIME1` |
| (slots 2-5 follow the same pattern) | `_SWS_SAVETIME2` ... `_SWS_SAVETIME5` |

### Loop Selection Slots (1-5)

| Action Name | Custom ID |
|-------------|-----------|
| SWS: Save loop selection, slot 1 | `_SWS_SAVELOOP1` |
| SWS: Restore loop selection, slot 1 | `_SWS_RESTORELOOP1` |

---

### Gap Filling and Crossfading (SWS/AW)

These are among the most important SWS actions for editing. They extend items
forward or backward to fill gaps, optionally adding crossfades.

| Action Name | Custom ID |
|-------------|-----------|
| SWS/AW: Fill gaps between selected items (quick, no crossfade) | `_SWS_AWFILLGAPSQUICK` |
| SWS/AW: Fill gaps between selected items (advanced) | `_SWS_AWFILLGAPSADV` |
| SWS/AW: Fill gaps between selected items (quick crossfade) | `_SWS_AWFILLGAPSQUICKXFADE` |

**How gap filling works:**

1. Select multiple items on one or more tracks (Ctrl+click or select all items
   on track).
2. Run the fill gaps action.
3. Each item is time-stretched or its edge is extended to meet the next item,
   closing the gap.
4. The "quick" variant uses default settings; "advanced" opens a dialog where
   you can configure crossfade length, whether to stretch or extend, etc.
5. The "quick crossfade" variant fills gaps and applies a crossfade at each
   junction.

**Use cases:**
- Dialogue editing: close gaps between speech clips
- Drum editing: fill gaps after quantizing drum hits
- Sound design: create seamless loops from chopped samples

### Crossfading

| Action Name | Custom ID |
|-------------|-----------|
| SWS/AW: Create crossfades between selected items | `_SWS_AWXFADE` |

This creates crossfades at every overlap point between selected items on the
same track.

---

### Item Manipulation

| Action Name | Custom ID |
|-------------|-----------|
| SWS: Select all items on selected tracks | `_SWS_SELALLITEMS` |
| Xenakios/SWS: Select items under edit cursor on selected tracks | `_XENAKIOS_SELITEMSUNDEDCURSELTX` |
| Xenakios/SWS: Nudge item position left by grid size | `_XENAKIOS_NUDGESELITEMLEFT` |
| Xenakios/SWS: Nudge item position right by grid size | `_XENAKIOS_NUDGESELITEMRIGHT` |
| Xenakios/SWS: Nudge item length left by grid size | `_XENAKIOS_NUDGESELITEMLENLEFT` |
| Xenakios/SWS: Nudge item length right by grid size | `_XENAKIOS_NUDGESELITEMLENRIGHT` |

### Item Properties

| Action Name | Custom ID |
|-------------|-----------|
| Xenakios/SWS: Set item name(s) | `_XENAKIOS_SETITEMNAME` |
| Xenakios/SWS: Set item notes | `_XENAKIOS_SETITEMNOTES` |
| SWS: Copy selected item(s) to clipboard | `_SWS_COPYITEM` |
| SWS: Paste item(s) from clipboard | `_SWS_PASTEITEM` |

---

### Track Management

| Action Name | Custom ID |
|-------------|-----------|
| SWS: Set selected track(s) to folder | `_SWS_MAKEFOLDER` |
| SWS: Set selected track(s) to last in folder | `_SWS_MAKELASTFOLDER` |
| Xenakios/SWS: Select tracks with no items | `_XENAKIOS_SELTRKSWNOITEMS` |
| SWS: Solo (exclusive) selected track(s) | `_SWS_SOLOEXCL` |
| SWS: Mute (exclusive) selected track(s) | `_SWS_MUTEEXCL` |
| SWS: Unsolo all tracks | `_SWS_UNSOLOALL` |
| SWS: Unmute all tracks | `_SWS_UNMUTEALL` |

### Track Archiving (Hide + Mute + Disable FX)

A common macro pattern for archiving unused tracks:

1. Select the tracks you want to archive.
2. Run a custom action that chains: Mute selected tracks, bypass FX on selected
   tracks, hide selected tracks in TCP.
3. To unarchive: show hidden tracks, unmute, un-bypass FX.

---

### Region and Marker Management

| Action Name | Custom ID |
|-------------|-----------|
| SWS: Open marker list | `_SWSMARKERLIST1` |
| SWS: Open region list | `_SWSMARKERLIST2` |
| SWS: Create region from selected items | `_SWS_REGIONSFROMITEMS` |
| SWS: Create marker at start of each selected item | `_SWS_MARKERATITEMSTART` |
| SWS/S&M: Set marker at cursor (with input dialog) | `_S&M_ADD_MARKER_DLG` |
| SWS/S&M: Set region at time selection (with input dialog) | `_S&M_ADD_REGION_DLG` |

### Marker Actions (Smart Markers)

Marker actions let you trigger any REAPER action when the play cursor crosses a
marker. This is powerful for live performance and automation.

**How to use:**

1. Create a marker at the desired timeline position.
2. Edit the marker's name to start with `!` followed by the Custom ID of the
   action you want to trigger. Example: `!_SWS_SOLOEXCL`
3. When REAPER plays past that marker, the action fires automatically.
4. You can chain multiple actions in one marker by separating them with spaces.

**Important:** Always use Custom IDs (text), never numeric Command IDs, because
Command IDs can change between SWS versions.

---

### Loudness Analysis (SWS/BR)

| Action Name | Custom ID |
|-------------|-----------|
| SWS/BR: Analyze loudness | `_BR_ANALAYZE_LOUDNESS_DLG` |
| SWS/BR: Normalize loudness of selected items/tracks | `_BR_NORMALIZE_LOUDNESS_ITEMS` |

**How loudness analysis works:**

1. Select item(s) or track(s) to analyze.
2. Run the analyze action. A dialog shows EBU R128 loudness values: integrated
   loudness (LUFS), loudness range (LU), true peak (dBTP).
3. Use the normalize action to automatically adjust levels to a target loudness.
4. Compliant with broadcast standards (EBU R128, ATSC A/85, etc.).

---

### Snapshots

Snapshots save and recall the state of your mix. You can capture volumes, pans,
mutes, solos, FX parameters, sends, and more.

| Action Name | Custom ID |
|-------------|-----------|
| SWS: Open snapshots window | `_SWSSNAPSHOT_OPEN` |
| SWS: New snapshot | `_SWSSNAPSHOT_NEW` |
| SWS: Recall previous snapshot | `_SWSSNAPSHOT_PREV` |
| SWS: Recall next snapshot | `_SWSSNAPSHOT_NEXT` |

**Workflow:**

1. Open the snapshots window (Extensions > Snapshots or run the action).
2. Create a new snapshot. Choose which parameters to capture (volumes, pans,
   mutes, FX, sends, visibility, etc.).
3. Make changes to your mix.
4. Create another snapshot to save the new state.
5. Switch between snapshots to A/B compare mix versions.
6. Snapshots can be imported/exported for backup.

---

### Notes Window

| Action Name | Custom ID |
|-------------|-----------|
| SWS/S&M: Open notes window | `_S&M_OPEN_NOTES` |

The notes window shows editable text notes for the selected project, track,
item, marker, or region. You can use it for session documentation, lyric sheets,
cue notes, etc.

---

### Auto Color / Auto Icon

| Action Name | Custom ID |
|-------------|-----------|
| SWS/S&M: Open auto color/icon window | `_SWSAUTOCOLOR_OPEN` |

Automatically colors and assigns icons to tracks based on name-matching rules.
Example: any track named "Vox*" gets a blue color and microphone icon.

Configure rules in the auto color/icon window. Rules are saved in
`sws-autocoloricon.ini` in your REAPER resource path.

---

### Cycle Actions

Cycle actions are SWS's advanced macro system. Unlike REAPER's built-in custom
actions which simply run a list of actions in sequence, cycle actions support:

- **Toggling:** alternate between two or more states on each run
- **Conditionals:** run different actions based on current state
- **Looping:** repeat steps

| Action Name | Custom ID |
|-------------|-----------|
| SWS/S&M: Open cycle action editor | `_S&M_OPEN_CYCLACTION_WND` |

**How to create a cycle action:**

1. Open the cycle action editor (Extensions > Cycle Action editor).
2. Create a new cycle action.
3. Add steps. Each step is an existing action (native, SWS, or custom).
4. Set the cycle mode (toggle, sequence, etc.).
5. The cycle action gets its own Custom ID that you can bind to a shortcut.

---

## ReaConsole Command Reference

ReaConsole is a keyboard-driven command interface for controlling tracks. It is
one of the most accessibility-friendly SWS features because everything is done
by typing, with no mouse required.

### Opening ReaConsole

- Default shortcut: **Ctrl+Shift+`** (backtick / grave accent)
- Or: Extensions menu > ReaConsole
- Or: Action List > search "ReaConsole" > run "SWS: Open console"

When ReaConsole opens, a text input field appears. Type a command and press
Enter to execute it. The dialog stays open so you can type multiple commands.
Press Escape to close it.

### Command Syntax

Every ReaConsole command has this structure:

```
[+/-]<command_letter>[track_specifier] [parameter]
```

The parts:

1. **Optional prefix `+` or `-`:** For toggle commands (mute, solo, arm, etc.),
   `+` turns ON, `-` turns OFF. Without prefix, the command toggles.

2. **Command letter:** A single character that says what to do (see table
   below).

3. **Track specifier (optional):** Which track(s) to affect. If omitted, the
   currently selected track(s) are used. Options:
   - A **number**: track by index (e.g., `3` for track 3)
   - A **range**: `1-5` for tracks 1 through 5
   - A **wildcard name**: match tracks by name using `*`:
     - `*drums` -- tracks whose name ends with "drums"
     - `drums*` -- tracks whose name starts with "drums"
     - `*drums*` -- tracks whose name contains "drums"

4. **Parameter (after a space):** Some commands require a value, like a dB
   number for volume or a name string.

### Complete Command Table

| Letter | Command | Parameter | Example | Effect |
|--------|---------|-----------|---------|--------|
| `v` | Volume trim (relative) | dB change | `v3 -6` | Reduce track 3 volume by 6 dB |
| `V` | Set volume (absolute) | dB value | `V*vox* -12` | Set all "vox" tracks to -12 dB |
| `p` | Pan trim (relative) | % change | `p1 -20` | Pan track 1 left by 20% |
| `P` | Set pan (absolute) | % (-100 to 100) | `P*drums* 0` | Center all "drums" tracks |
| `m` | Toggle mute | (none) | `m1-4` | Toggle mute on tracks 1-4 |
| `o` | Toggle solo | (none) | `o*bass*` | Toggle solo on tracks named "bass" |
| `a` | Toggle record arm | (none) | `a1` | Toggle arm on track 1 |
| `h` | Toggle phase/polarity | (none) | `h2` | Flip polarity on track 2 |
| `f` | Toggle FX enable | (none) | `f1-8` | Toggle FX bypass on tracks 1-8 |
| `n` | Set track name | new name | `n3 Synth Lead` | Rename track 3 to "Synth Lead" |
| `b` | Prefix track name | prefix text | `b1-4 BUS_` | Prefix tracks 1-4 names with "BUS_" |
| `z` | Suffix track name | suffix text | `z*vox* _dry` | Suffix all "vox" tracks with "_dry" |
| `x` | Add FX | FX name | `x1 ReaEQ` | Add ReaEQ to track 1 |
| `s` | Select tracks | (none) | `s1-4` | Select tracks 1-4 (deselects others) |
| `i` | Set record input | input # | `i1 1` | Set track 1 input to input 1 |
| `l` | Set channel count | 2-64 (even) | `l1 4` | Set track 1 to 4 channels |
| `c` | Set track color | color # or name | `c1 red` | Color track 1 red |

### Input Command Suffixes

When using the `i` (set record input) command, you can append suffixes:

- `s` suffix -- set stereo input. Example: `i1 1s` sets track 1 to stereo
  input 1-2.
- `m` suffix -- set MIDI input (all hardware MIDI). Example: `i1 0m` sets
  track 1 to MIDI input.
- `-` suffix -- set mono input and auto-increment for subsequent tracks.
  Example: `i1-4 1-` sets tracks 1-4 to mono inputs 1, 2, 3, 4 respectively.

### +/- Prefix for Toggle Commands

For `m`, `o`, `a`, `h`, and `f`:

- No prefix: **toggle** the current state
- `+` prefix: force **ON** (e.g., `+m3` mutes track 3 regardless of state)
- `-` prefix: force **OFF** (e.g., `-m3` unmutes track 3 regardless of state)

### ReaConsole Examples for Common Tasks

**Mute tracks 1-4:**
```
+m1-4
```

**Solo only the track named "lead":**
```
o*lead*
```

**Set volume of all vocal tracks to -6 dB:**
```
V*vox* -6
```

**Reduce volume of track 2 by 3 dB:**
```
v2 -3
```

**Rename track 5:**
```
n5 Rhythm Guitar
```

**Add ReaComp to all tracks named "drums":**
```
x*drums* ReaComp
```

**Arm tracks 1, 2, and 3 for recording:**
```
+a1-3
```

**Set tracks 1-8 to sequential mono inputs starting at input 1:**
```
i1-8 1-
```

**Center pan on all tracks:**
```
P* 0
```

**Unbypass FX on all tracks:**
```
-f*
```

### ReaConsole Accessibility Notes

- The dialog is a simple text field that NVDA reads normally.
- You can type multiple commands in sequence -- the dialog stays open until you
  press Escape.
- There is no command history or auto-complete. You must know the command syntax.
- If a command is invalid, nothing happens (no error message is spoken). Double
  check your syntax if a command seems to have no effect.
- ReaConsole operates on the currently focused REAPER project tab.

---

## Cycle Action Examples for Accessible Workflows

### Toggle Solo with Selection Preservation

A cycle action that solos the current track while preserving your track
selection:

1. `_SWS_SAVESEL` -- save track selection
2. (native) Solo selected track(s)
3. `_SWS_RESTORESEL` -- restore track selection

### Archive Unused Tracks

1. (native) Mute selected tracks
2. (native) Bypass FX on selected tracks
3. (native) Hide selected tracks in TCP

### Select Items and Their Tracks

1. `_SWS_SELTRKWITEM` -- select only tracks containing selected items
2. (proceed with track-level operations that should only affect those tracks)

---

## SWS/S&M Send and Receive Actions

| Action Name | Custom ID |
|-------------|-----------|
| SWS/S&M: Create send from selected tracks to last touched | `_S&M_SENDS4` |
| SWS/S&M: Remove sends from selected tracks | `_S&M_REMOVE_SENDS` |
| SWS/S&M: Remove receives from selected tracks | `_S&M_REMOVE_RECEIVES` |

---

## SWS Action ID Conventions

- **`_SWS_`** prefix: Core SWS actions by Tim Payne
- **`_SWS_AW`** prefix: Actions by Adam Wathan (gap fill, crossfade)
- **`_SWS_BR`** or `_BR_`** prefix: Actions by Dominik Martin Drzic (loudness,
  tempo, envelopes)
- **`_S&M_`** prefix: Actions by Jeffos (snapshots, cycle actions, sends,
  resources)
- **`_XENAKIOS_`** prefix: Actions by Xenakios (item nudge, naming, track
  selection)

**Important:** Always use the text Custom ID, never the numeric Command ID.
Numeric IDs change between SWS versions and are not portable.

---

## Quick Reference: "How Do I..." with SWS

| Task | How |
|------|-----|
| Close gaps between items | Select items, run `_SWS_AWFILLGAPSQUICK` |
| Close gaps and crossfade | Select items, run `_SWS_AWFILLGAPSQUICKXFADE` |
| Crossfade overlapping items | Select items, run `_SWS_AWXFADE` |
| Save/restore track selection | `_SWS_SAVESEL` then later `_SWS_RESTORESEL` |
| Solo one track exclusively | Select track, run `_SWS_SOLOEXCL` |
| Unsolo everything | Run `_SWS_UNSOLOALL` |
| Analyze loudness | Select items, run `_BR_ANALAYZE_LOUDNESS_DLG` |
| Rename a track without mouse | Open ReaConsole (Ctrl+Shift+`), type `n3 NewName` |
| Set volume without mouse | Open ReaConsole, type `V3 -12` (track 3 to -12 dB) |
| Batch mute tracks by name | Open ReaConsole, type `+m*drums*` |
| Create regions from items | Select items, run `_SWS_REGIONSFROMITEMS` |
| Add markers at item starts | Select items, run `_SWS_MARKERATITEMSTART` |
| A/B compare mixes | Use snapshots: `_SWSSNAPSHOT_NEW` then `_SWSSNAPSHOT_PREV`/`_SWSSNAPSHOT_NEXT` |
| Find all SWS actions | Action List (`?`), filter for `SWS` |
| Export full action list | Run `_S&M_DUMP_ACTION_LIST` from Action List |
| Add FX to track by name | Open ReaConsole, type `x1 ReaEQ` |
| Select tracks by name | Open ReaConsole, type `s*vocal*` |

---

## Documentation Sources

- SWS website: https://www.sws-extension.org/
- ReaConsole reference: https://sws-extension.org/reaconsole.php
- SWS source code: https://github.com/reaper-oss/sws
- User manual: "REAPER Plus! The Power of SWS Extensions" v1.7.1
- Reaper Accessibility Wiki:
  https://www.reaperaccessibility.com/wiki/Reaper_plus!_the_power_of_sws_extensions
