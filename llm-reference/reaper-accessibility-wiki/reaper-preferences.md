# Reaper Preferences -- Detailed Reference for Accessible Workflows

> Sources:
> - https://reaperaccessibility.com/wiki/Reaper_Preferences_General
> - https://wiki.cockos.com/wiki/index.php/Preferences (and sub-pages)

This document covers every section of Reaper's Preferences dialog with actual
setting labels, descriptions, and recommendations for screen reader users
running NVDA + OSARA.

---

## Opening and Navigating the Preferences Dialog

**Open Preferences:** Ctrl+P (or Options menu > Preferences).

### Screen Reader Navigation

The Preferences dialog has two main areas:

1. **Tree view on the left** -- lists all preference sections and sub-sections.
   Use Up/Down arrows to move between sections. Right arrow expands a section
   to show sub-sections; Left arrow collapses it. NVDA will announce each
   section name.

2. **Settings panel on the right** -- contains the checkboxes, dropdowns, and
   text fields for the selected section. Press Tab to move from the tree view
   into the settings panel, then Tab/Shift+Tab to cycle through controls.

**Tips for NVDA users:**
- After selecting a section in the tree, press Tab once to reach the first
  control in that section's settings panel.
- Use NVDA+Tab to hear the currently focused control.
- Checkboxes announce "checked" or "not checked" when focused.
- Dropdowns can be changed with Up/Down arrows once focused.
- Text fields can be read with standard NVDA reading commands.
- Press Enter or the "Apply" button to confirm changes. Press OK to apply and
  close, or Cancel to discard.
- Changes to preferences persist between Reaper sessions automatically.

**Important distinction:** Some settings (like metronome, sample rate, BPM) are
part of *Project Settings* (Alt+Enter), not Preferences. Project settings only
persist if you click "Save as Default" in the project settings dialog.

---

## General

Tree path: **General**

### Undo Settings

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Maximum undo memory use | Limits RAM for undo history. Default: 30 MB. | Leave at 30 MB or raise to 64 MB for complex projects |
| Create undo points for item/track selection | Saves selection changes to undo history. | Untick to reduce undo clutter |
| Create undo points for loop selection | Saves loop selection changes to undo history. | Untick to reduce undo clutter |
| When approaching full memory, keep newest undo states | Discards oldest undo points first. | Leave checked |
| Save undo history with project files (.RPP-UNDO file) | Writes undo history to disk alongside the project file. | Check if you want persistent undo across sessions |
| Allow load of undo history | Loads saved undo history when opening a project. | Check if using the above |
| Store multiple redo paths when possible | Keeps branching redo history. Uses more RAM. | Leave unchecked unless needed |

### Recent Projects

| Setting | Description |
|---------|-------------|
| Maximum projects in recent project list | Number of recent projects shown in File menu. |
| Clear list | Button to empty the recent projects list. |

### Startup

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Load last project on startup | Reopens whatever project was open when Reaper closed. | Personal preference |
| Automatically check for new versions of REAPER | Checks for updates daily. | Leave checked |
| Show splash screen on startup | Displays splash graphic during load. | Does not affect screen readers |
| Allow multiple instances of REAPER | Permits running more than one Reaper instance. | Leave unchecked unless needed |

### Default Render Path

A text field to set the default directory for rendered/exported files. Set this
so you always know where your bounced files end up.

---

## General > Paths

Tree path: **General > Paths**

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Default path to save new projects | Directory for new projects. | Set to a dedicated projects folder, e.g. D:\Projects\Reaper |
| Store peak caches (.reapeaks) in alternate path | Separate directory for peak files. | Set a dedicated folder and clear it periodically to save disk space |

Peak files are generated waveform caches. They can be regenerated at any time,
so deleting them is safe and reclaims disk space.

---

## General > Keyboard/Multitouch

Tree path: **General > Keyboard/Multitouch**

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Allow space key to be used for navigation in various windows | Lets Space act as a navigation key in dialogs and lists, not just play/stop. | **Check this** -- important for screen reader navigation |

This section also contains the full keyboard shortcut editor (same as the
Actions list, Shift+/ or ? key). It has:

- **Section dropdown** -- choose which context to edit shortcuts for (Main,
  MIDI Editor, Media Explorer, etc.).
- **Shortcut and Description columns** -- sortable lists of all bindings.
- **New / Edit / Remove buttons** -- for managing shortcuts.
- **Find button** -- press a key to find what action it is bound to.
- **Load / Save buttons** -- import/export .ReaperKeyMap files.
- **Reset to default** -- restores factory key map.

---

## General > Project

Tree path: **General > Project**

### Template and Startup

| Setting | Description | Recommended |
|---------|-------------|-------------|
| When creating new projects, use the following project file as a template | Text field + Browse button to select a .rpp template. | Set if you have a standard track layout |
| Load template project when starting up and not loading last project | Uses the template on fresh start. | Check if using a template |

### New Project Behavior

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Prompt to save on new project | Forces Save dialog when creating a new project. | **Check this** -- ensures you define a path and know where media is saved |
| Open properties on new project | Opens Project Settings dialog for every new project. | Optional, useful for reviewing sample rate/BPM |

### Project Loading

| Setting | Description |
|---------|-------------|
| Look for project media items in project directory before qualified path | Searches the project folder first when locating media files. |
| Prompt when files are not found on project load | Shows a dialog to locate missing media. Leave checked. |

### Project Saving

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Save project file references with relative pathnames | Stores media paths relative to the project, making projects portable. | Leave checked |
| When overwriting project file, rename old project to .bak | Keeps one backup of the previous save. | Leave checked |

### Automatic Backup / Autosave

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Save to timestamped file in project directory | Autosaves into the project folder with timestamps. | **Check this** |
| Autosave interval | How often to autosave. | Every 10-15 minutes |
| Backup subfolder name | Where backups are stored, e.g. "Backups". | Set to "Backups" |

If saving undo history, consider unchecking options for multiple backups and
timestamp backups to save disk space, or clear the backup folder periodically.

---

## General > Project Defaults

Tree path: **General > Project Defaults**

These set the defaults for *new* tracks and items.

### Items

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Default media item fade shape | Click to select a default fade curve shape. | Linear or equal power |
| Default media item fade length | Fade duration for new items and splits. Default: 10 ms. | 10 ms for general work; 3 ms to be less obtrusive; 0 ms for looping/splitting samples |
| Crossfade (overlap) items when splitting | Creates a crossfade at split points. | Uncheck for sample-accurate editing; check for music editing |

### Tracks

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Track volume fader default gain | Starting volume for new tracks. | 0 dB (default) |
| Show in mixer | Adds new tracks to the Mixer view. | Leave checked |
| Main (parent) send | Routes new tracks to the Master/parent bus. | Leave checked |
| Envelopes enabled by default | Auto-show specific envelopes on new tracks. | Leave all unchecked |
| Record Arm | Auto-arm new tracks for recording. | Leave unchecked |
| Record Input | Default input source for new tracks. | Set to your interface's primary input |
| Monitoring Mode | Default input monitoring. | Off or Tape Auto |
| Record Mode | Default recording behavior. | Normal |

### Sends / Hardware Outputs

| Setting | Description |
|---------|-------------|
| Send volume fader default gain | Default gain for new sends. |
| Hardware output volume fader default gain | Default gain for hardware outputs. |
| Send / hardware output default mode | Pre-fader, post-fader, etc. |
| Sends send MIDI by default | Enable MIDI on all sends. |
| Sends send Audio by default | Enable audio on all sends. |

---

## Audio

Tree path: **Audio**

### Device Behavior

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Close audio device when stopped and application is inactive | Releases the audio device for other apps when Reaper is idle and transport is stopped. | Leave checked |
| Close audio device when inactive even when tracks are record armed | Also releases device even with armed tracks. | Leave unchecked unless you need the device elsewhere |
| Close audio device when stopped and active | Releases device even when Reaper is in the foreground. | Leave unchecked |
| Warn when unable to open Audio/MIDI devices | Alerts if a device is already in use. | Leave checked |

### Processing

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Always run track FX | Runs FX even when transport is stopped, allowing VSTi preview. | Check if you preview instruments without playing |
| Do not process muted tracks | Skips FX and envelopes on muted tracks to save CPU. | Check for better performance |
| Solos default to "in-place" solo | Solo sends audio through the track's normal routing instead of direct to Master. | Personal preference |

### Tiny Fades

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Tiny fade in on playback start | Applies a very short fade when starting playback. | **Disable** -- recommended for accessibility. Prevents unexpected volume ramps. |
| Tiny fade out on playback stop | Applies a very short fade when stopping playback. | **Disable** |

### Recording Latency

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Auto adjust for recording latency | Automatically compensates for hardware latency. | Leave checked; works best with ASIO |
| Recording latency manual adjustment | Additional offset in samples if auto-adjust is insufficient. | Leave at 0 unless you hear timing issues |

### Rendering

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Block size to use when rendering | Custom buffer size for offline rendering. Leave blank for automatic. | Set to 1024 for faster renders |
| Allow FX render-ahead when rendering | Multi-threaded FX rendering. May cause issues with some plugins. | Leave checked |
| Limit rendering to realtime | Forces realtime render for plugins that need it. | Leave unchecked unless specific plugins require it |

### Channel Aliasing

| Setting | Description |
|---------|-------------|
| Input channel name aliasing | Assign custom names to audio input channels. |
| Output channel name aliasing | Assign custom names to audio output channels. |

---

## Audio > Device

Tree path: **Audio > Device**

### Audio System

Dropdown to select the audio driver type:

| Option | Description | Recommended |
|--------|-------------|-------------|
| ASIO | Lowest latency, best performance. Requires ASIO driver from your interface manufacturer. | **Use this if available** |
| WASAPI | Windows Audio Session API. Good performance, built into Windows. | Good alternative if no ASIO driver |
| DirectSound | Older Windows audio API. Higher latency. | Avoid if possible |
| WaveOut | Legacy audio API. Highest latency. | Avoid |
| Kernel Streaming | Direct kernel-level access. | Rarely needed |

After selecting ASIO:
- **ASIO driver dropdown** -- select your audio interface's ASIO driver.
- **Sample rate** -- set to match your project (typically 44100 or 48000 Hz).
- **Block size** -- set via the ASIO driver's control panel (lower = less
  latency but more CPU; 256 or 512 samples is typical).
- **Input/Output channel mapping** -- enable the channels you need.
- **ASIO Configuration button** -- opens your audio interface's control panel.

---

## Audio > MIDI Devices

Tree path: **Audio > MIDI Devices**

Lists all detected MIDI input and output devices. Double-click (or press Enter)
on a device to enable/disable it.

| Setting | Description |
|---------|-------------|
| MIDI inputs list | Shows all MIDI input ports. Enable the ones connected to your controllers. |
| MIDI outputs list | Shows all MIDI output ports. Enable for external hardware synths. |

To enable a MIDI device: select it in the list and press Enter to toggle.
NVDA will announce the device name and its enabled/disabled status.

---

## Audio > Buffering

Tree path: **Audio > Buffering**

### Threading

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Auto-detect the number of needed audio processing threads | Reads CPU count from the system and sets threads accordingly. | Leave checked |
| Audio reading/processing threads | Manual thread count. 0 = all processing in the audio thread. | Leave on auto-detect |
| Thread priority | Priority relative to other system threads. | Leave at default |
| Thread behavior | How aggressively threads keep buffers full. Higher = more CPU. | Leave at default |

### Buffer Sizes

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Source material buffer size (Media buffer) | Buffer for reading media from disk. Default: 600 ms (some sources say 1200 ms). | **Reduce to 100-200 ms** for more responsive playback and scrubbing |
| Wait until buffers are X% full to start playback | Percentage of buffer fullness before playback begins. Default: 100%. | Can lower on fast systems for quicker playback start |

### FX Render-Ahead

| Setting | Description | Recommended |
|---------|-------------|-------------|
| FX render-ahead | Pre-renders FX before the audio device needs them. | Leave enabled |
| Render-ahead size | Amount to pre-render. Default: 200 ms. | Leave at 200 ms |
| Render-ahead on non-FX tracks | Also pre-renders tracks without FX (applies envelopes, routing). | Leave enabled |
| Optimize track buffering for low latency hardware | Makes disk reads asynchronous so audio never waits on disk. | Leave enabled |

### Disk I/O

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Preferred disk read mode | Asynchronous unbuffered (default), asynchronous buffered, or synchronous. | Leave at default (async unbuffered) |
| Preferred disk write mode | Asynchronous (default), async write-through, or synchronous. | Leave at default |

---

## Audio > Playback

Tree path: **Audio > Playback**

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Playback resample mode | Sample rate conversion quality for mismatched files. Default: "Interpolation w/ Antialias". | Leave at default or set to Sinc (higher quality, more CPU) |
| Stop/loop playback at end of project | Stops or loops at the project end. | Leave checked |
| **Stop playback at end of loop if repeat is disabled** | Stops when reaching the end of the time/loop selection, even when repeat is off. | **Check this** -- very useful for auditioning selections |
| Flush FX when looping | Clears FX buffers (reverb tails, delays) at loop point. | Uncheck for VSTi; check if hearing artifacts at loop points |

### Seek Behavior

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Seek playback when clicking in top ruler | Clicking the timeline ruler moves the play position. | Not relevant for screen reader users |
| Scroll view to edit cursor on stop | Scrolls the view to the cursor when transport stops. | Leave checked |

---

## Audio > Recording

Tree path: **Audio > Recording**

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Scroll track view while recording | Scrolls the arrange view during recording. | Leave checked |
| **Show preview of recording items as they are recorded** | Creates live waveform preview during recording. | **Uncheck** -- reduces visual clutter, slight CPU savings |
| Peak file building mode | On the fly (default), After recording, or Manually. | Leave at "On the fly" |
| **Prompt to save or discard on stop** | Asks what to do with recorded material when stopping. | **Uncheck** -- easier to just Ctrl+Z to undo unwanted takes |
| Prompt to save or discard on punch-out/play | Same prompt but triggered at punch-out. | Uncheck |
| Define name for newly recorded items | Text field for custom naming of recorded media files. | Set a descriptive template if desired |
| Always show full track control panel on armed tracks | Forces full TCP display on armed tracks. | Leave checked |
| Start new files every X megabytes | Splits recordings at a file size limit. Default: 1024 MB. | Leave at default |
| Prevent recording from starting when no tracks are armed | Shows warning if you hit record with nothing armed. | Leave checked |
| Default recording path | Fallback directory for recordings when project is unsaved. | Set this so recordings are never lost |
| Looped recording behavior | "When recording is stopped" (default) or "At each loop" for layered takes. | Default for normal recording; "At each loop" for layered takes |

---

## Editing Behavior

Tree path: **Editing Behavior**

### Edit Cursor

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Move edit cursor when clicking media items | Clicking an item repositions the cursor. | Leave checked |
| **Move edit cursor to start of loop selection on loop selection change** | When you set a time selection, the cursor jumps to its start. | **Check this** -- so pressing ] to end a selection brings the cursor to the start, ready for playback |
| Move edit cursor when pasting/inserting media | Cursor moves to the end of pasted content. | Check if pasting multiple items in sequence; uncheck if you want to hear what you just pasted |
| Move edit cursor to end of recorded items on record stop | Cursor goes to end of newly recorded material. | Personal preference |

### Link Loop Points

| Setting | Description | Recommended |
|---------|-------------|-------------|
| **Link loop points to time selection** | Loop region and time selection are the same thing. | **Check this** -- makes the "stop at end of loop" playback setting work with time selections |

This can also be toggled from the Options menu during a session if you need to
temporarily unlink them.

### Zoom

| Setting | Description |
|---------|-------------|
| Vertical zoom center | Where vertical zoom focuses. |
| Horizontal zoom center | Where horizontal zoom focuses. |

These are primarily visual settings and less relevant for screen reader users.

### Envelopes

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Show envelopes in separate lanes if each lane will be at least X pixels | Minimum height for envelope lane separation. Default: 40 px. | Not relevant for screen reader users |
| Volume envelope range | Adjustable min/max for volume envelopes. | Leave at default (-inf to +12 dB) or widen if needed |
| Pitch envelope range | Adjustable range for pitch envelopes. | Widen if doing extreme pitch work |

---

## Appearance

Tree path: **Appearance**

Most appearance settings are irrelevant for screen reader users. Key ones:

| Setting | Description | Notes |
|---------|-------------|-------|
| VU meter update frequency (Hz) | How often meters refresh. | Does not affect OSARA peak reporting |
| VU meter decay (dB/sec) | How fast meters fall back. | Does not affect OSARA peak reporting |
| Reset VU peak indicators on play/seek | Clears peak hold on play/seek. | Leave checked |
| Enable OpenGL hardware graphic acceleration | GPU-accelerated rendering. | Leave unchecked unless needed; does not affect accessibility |

---

## Media

Tree path: **Media**

### Inserting Media

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Insert multiple items in one track | All dropped items go on one track. | |
| Insert multiple items across tracks | Each item gets its own track. | |
| Decide automatically | Reaper chooses based on context. Default. | Leave on automatic |

### Media Management

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Copy imported media to project directory | Copies media files into the project folder on import. | Check for self-contained projects |
| Set media items to offline when stopped and application is not active | Releases media files when Reaper is idle. | Leave checked |

### Item FX Tails

| Setting | Description | Recommended |
|---------|-------------|-------------|
| **Render tail length for item FX** | How long to render after an item ends to capture reverb/delay tails. Default is quite short. | **Set to 5000-10000 ms** -- default cuts off reverb/delay tails |

### Peak Files

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Auto-generate peak caches on import | Builds waveform caches when importing media. | Leave checked |
| Auto-generate peak caches on project load | Rebuilds peaks when loading a project. | Leave checked |
| **Show status window when generating peaks** | Displays a progress dialog during peak generation. | **Uncheck** -- this popup is annoying and interrupts screen reader focus |
| Store peak caches in alternate path | Redirect .reapeaks files to a separate folder. | Set if you want easy cleanup |

### MIDI

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Create new MIDI as MIDI events (in project) | MIDI data stored inside the .rpp file. | **Check this** (recommended) -- simpler, copies are independent |
| Create new MIDI as .MID files | Creates separate .mid files on disk. | Uncheck unless you need to share MIDI files |
| Ticks per beat for new MIDI items | Default: 960. Higher = more resolution. | Leave at 960 |
| Import existing MIDI files as events or .MID | Same choice for imported MIDI. | Match the above |

---

## Plugins

Tree path: **Plugins**

### FX Window Management

| Setting | Description | Recommended |
|---------|-------------|-------------|
| **Automatically resize VST/DX config windows** | Resizes the FX window to match the plugin's GUI size. | **Check this** |
| Also resize downward | Shrinks window when switching to a smaller plugin GUI. | Check |
| Set foreground to floating windows when selected | Brings floating FX windows to front when selected in the chain. | Leave checked |
| **Auto-float newly created FX windows** | Automatically opens FX in floating windows. | **Uncheck** -- floating windows scatter focus and are hard to track with a screen reader |
| Auto-dock new FX chain windows | Docks FX chains in the docker. | **Uncheck** -- docked panels are harder to navigate with screen readers |
| Auto-open FX add dialog when opening empty track FX chain | Opens the Add FX browser when the chain is empty. | Leave checked |
| **Only allow one FX chain window open at a time** | Closes other FX windows when opening a new one. | **Check this** -- reduces window clutter, though the wiki notes it does not always work perfectly |

### Performance

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Reduce denormalization from plugins | Adds small DC offset to prevent denormal CPU spikes. | Leave checked |

### Compatibility

| Setting | Description | Recommended |
|---------|-------------|-------------|
| Default behavior for 32-bit plugins | How to bridge 32-bit plugins. | Leave at default; can override per-plugin via context menu in the FX browser |

---

## Plugins > VST

Tree path: **Plugins > VST**

| Setting | Description | Recommended |
|---------|-------------|-------------|
| **VST plug-in paths** | Semicolon-separated list of directories Reaper scans for VST plugins. Use "Add" to browse. | Add all folders where your VST2/VST3 plugins are installed |
| Auto detect | Scans the system for VST paths. | Use once during initial setup |
| Rescan directory | Re-scans configured paths for new plugins. | Run after installing new plugins |
| Clear cache and rescan | Deletes the plugin cache and rebuilds from scratch. | Use if plugins are missing or misbehaving |
| Get VST plug-in names/types when scanning | Reads full plugin metadata during scan. Slower but identifies instruments vs. effects. | Leave checked |
| Save full VST plug-in state if supported | Saves complete plugin state in projects. | Leave checked (recommended) |
| Default VST configuration windows to generic UI | Shows sliders instead of plugin GUI. | Can be helpful for accessibility -- generic UI may be more screen-reader-friendly for some plugins |
| Inform plug-ins of offline rendering state | Tells plugins when doing offline render so they can use higher quality. | Leave checked |

---

## Plugins > External Editors

Tree path: **Plugins > External Editors**

Configure external audio or MIDI editors that Reaper can open items in.

| Setting | Description |
|---------|-------------|
| File extension | The file type to associate (e.g., "wav", "mid"). |
| Primary editor | Main external editor for that file type. |
| Secondary editor | Alternative editor. |

Use the Add button to create associations. Items can then be opened in the
external editor from Reaper's item context menu.

---

## Summary: Most Important Settings for Screen Reader Users

These are the settings that have the biggest impact on an accessible NVDA+OSARA
workflow. Priority order:

### Must Change

1. **Audio > Device > Audio system** -- Set to ASIO (or WASAPI if no ASIO
   driver). Without this, latency will be poor.
2. **General > Keyboard/Multitouch > "Allow space key to be used for navigation
   in various windows"** -- Check this. Essential for navigating dialogs.
3. **Editing Behavior > "Link loop points to time selection"** -- Check this.
   Required for time-selection-based auditioning.
4. **Audio > Playback > "Stop playback at end of loop if repeat is disabled"**
   -- Check this. Lets you audition a time selection by pressing Space.
5. **Audio > "Tiny fade in/out on playback start/stop"** -- Uncheck both.
   Prevents unexpected behavior at playback boundaries.

### Strongly Recommended

6. **General > Project > "Prompt to save on new project"** -- Check. Forces you
   to name and locate every project.
7. **General > Project > Autosave** -- Enable to a "Backups" subfolder every
   10-15 minutes.
8. **Audio > Recording > "Show preview of recording items"** -- Uncheck.
   Reduces clutter.
9. **Audio > Recording > "Prompt to save or discard on stop"** -- Uncheck.
   Use Ctrl+Z instead.
10. **Audio > Buffering > Media buffer size** -- Reduce from default to ~100-200
    ms for more responsive scrubbing and playback start.
11. **Plugins > "Auto-float newly created FX windows"** -- Uncheck. Prevents
    windows from stealing focus.
12. **Plugins > "Only allow one FX chain window at a time"** -- Check. Reduces
    window clutter.
13. **Media > "Show status window when generating peaks"** -- Uncheck. Prevents
    focus-stealing popups.
14. **Media > Item FX render tail length** -- Raise to 5000-10000 ms so reverb
    and delay tails are not cut off.
15. **Editing Behavior > "Move edit cursor to start of time selection on
    change"** -- Check. So after making a selection, cursor is at the start
    ready for playback.

### Worth Knowing

16. **General > Project Defaults > Default fade length** -- Adjust to taste
    (10 ms default; 0 ms for sample work; 3 ms for less obtrusive fades).
17. **Audio > Rendering > Block size** -- Set to 1024 for faster offline
    renders.
18. **Plugins > VST > "Default VST configuration windows to generic UI"** --
    Consider enabling if plugin GUIs are inaccessible; generic UI exposes
    parameters as simple sliders.
19. **General > Paths > Peak cache path** -- Set a dedicated folder and clear
    periodically to save disk space.
20. **Media > "Copy imported media to project directory"** -- Check for
    self-contained, portable projects.

---

## Quick Reference: Preference Tree Sections

For navigating the tree view in the Preferences dialog, here is the full list of
top-level sections and their sub-sections:

```
General
  Paths
  Keyboard/Multitouch
  Project
  Project Defaults
Audio
  Device
  MIDI Devices
  Buffering
  Playback
  Recording
Appearance
  Media
  Color Themes
Editing Behavior
  Mouse
Media
Plugins
  Compatibility
  VST
  Jesusonic
  ReaPlugs / Visualization
  ReaMote
Control Surfaces
External Editors
```

Use Up/Down arrows in the tree to move between these. Right arrow expands a
section to reveal sub-sections. The screen reader will announce each node name.
