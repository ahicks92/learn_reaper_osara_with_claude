# REAPER Sound Design Workflow Guide

A self-contained procedural reference for sound design in REAPER, oriented
toward accessible workflows with NVDA and OSARA. Covers project setup, session
organization, regions, batch export, subprojects, templates, key scripts, and
practical FX chain configuration.

---

## Part 1: Project Setup -- Step by Step

### 1A. Create a New Project with Clean Structure

1. File > New Project (Ctrl+N).
2. Immediately File > Save Project As (Ctrl+Shift+S).
3. In the Save dialog:
   - Check **"Create subdirectory for project"**.
   - Check **"Copy all media into project directory"**.
   - Give the project a descriptive name using underscores, no spaces
     (e.g., `Footsteps_Stone_V1`).
4. This creates a self-contained folder. All imported media is copied in, so
   the project never depends on external file locations.

### 1B. Configure Project Settings (Alt+Enter)

Open File > Project Settings (Alt+Enter) and set:

| Setting | Value | Reason |
|---------|-------|--------|
| Sample Rate | 48000 Hz | Industry standard for game/film |
| BPM | 120 | Reasonable default; irrelevant for most SFX work |
| Timebase for items/envelopes/markers | Time | Keeps audio items anchored to absolute time, not beats |
| Media format (Project Settings > Media tab) | WAV, 24-bit PCM | Lossless working format with headroom |

After configuring, click **"Save as default project settings"** so every new
project inherits these values.

### 1C. Set Per-Track Timebase to Time

For sound design, you almost always want items locked to clock time rather than
beat position. Right-click a track header > **Set track timebase > Time**. Do
this for every track, or set it in your project template so it is automatic.

### 1D. Preferences Worth Changing (Ctrl+P)

| Preference Path | Setting | Why |
|-----------------|---------|-----|
| General > Paths | Store all peak caches in alternate path | Keeps .reapeaks files out of your project folder |
| Project > Save | Prompt to save on new project | Forces you to name and locate the project immediately |
| Audio > Device | Select your ASIO driver | Low-latency monitoring |
| Plug-ins > VST | Add your VST folders | So REAPER can find third-party plug-ins |
| Project > Track/Send defaults | Set default track timebase to Time | Every new track uses time-based positioning |

### 1E. Sharing Source Audio Between Variations

When you need multiple project files that reference the same raw recordings
(e.g., V1, V2, V3 of a sound effect):

1. Save the first project normally with "Create subdirectory" checked.
2. For subsequent versions, File > Save Project As.
3. **Uncheck** "Create subdirectory for project".
4. Save into the **same parent folder** as the first project.
5. All project files now share one pool of source audio, avoiding duplication.

---

## Part 2: Session Organization

### 2A. Recommended Folder Hierarchy

Use REAPER's folder tracks (parent/child nesting) to organize your session.
A practical layout for a sound effect design session:

```
[1] MIXBUS (folder parent -- acts as pseudo-master)
  [2] SRC_RAW (folder parent -- unprocessed source recordings)
    [3] SRC_Field_01
    [4] SRC_Field_02
    [5] SRC_Foley_01
  [6] DESIGN (folder parent -- processed / layered design)
    [7] Layer_Low
    [8] Layer_Mid
    [9] Layer_High
    [10] Layer_Transient
  [11] FX_RETURNS (folder parent -- reverb/delay sends)
    [12] Reverb_Short
    [13] Reverb_Long
    [14] Delay_Slap
```

#### How to Create This Structure

1. Insert a new track (Ctrl+T). Name it `MIXBUS`.
2. In the track's folder button area (accessible via OSARA: press Enter on the
   track, then use the track properties dialog), set it as a **folder parent**.
   Alternatively, use the action **"Track: Set as folder parent"**.
3. Insert the next track (`SRC_RAW`). It automatically becomes a child of
   `MIXBUS`. Set `SRC_RAW` as a folder parent for its own children.
4. Continue inserting tracks. Adjust folder depth with:
   - **Track: Set parent folder track** (Shift+Left on folder depth control)
   - **Track: Set last track in folder** to close a folder level.
5. Repeat until the hierarchy is complete.

#### Why a Pseudo-Master (MIXBUS) Track?

Never put limiters or processing directly on the actual master track. If you
do, every new track you add will route through that processing unexpectedly.
Instead, make all content tracks children of a MIXBUS folder. Put your final
limiter/compressor on MIXBUS. The real master stays clean.

### 2B. Naming Conventions

For game audio delivery, follow a structured naming convention from the start:

```
[Project]_[Category]_[Descriptor]_[Variation]
```

Examples:
- `Weapon_Shotgun_Fire_A`
- `Weapon_Shotgun_Fire_B`
- `UI_Button_Click_01`
- `Ambience_Forest_Day_Loop`

Name your **tracks** to match the category and descriptor, and name your
**regions** to match the full asset name including variation. This allows
REAPER's wildcard system to generate correct filenames automatically at render
time.

---

## Part 3: Regions for Game Audio Export -- Step by Step

Regions define the boundaries of individual sound files for export. Each region
becomes one rendered file.

### 3A. Creating Regions Manually

1. Set a time selection over the audio you want to export. With OSARA, use
   Shift+Left/Right to extend the time selection, or place the cursor and use
   the time selection actions.
2. Press **Shift+R** to insert a region.
3. REAPER prompts for a name. Type the asset name (e.g.,
   `Weapon_Shotgun_Fire_A`).
4. Press Enter. The region is created.
5. Repeat for every asset.

### 3B. Creating Regions from Items Automatically

If each item on a track corresponds to one export file:

1. Select all items on the track (click track, Ctrl+A to select all items).
2. Run the action: **"Markers/Regions: Insert separate regions for each
   selected item"** (find it in the Actions list with Ctrl+Shift+A, then
   search).
3. Each item gets its own region. The region inherits the item name.

### 3C. Managing Regions

- Open the Region/Marker Manager: **View > Region/Marker Manager** (accessible
  with OSARA -- use Alt to open the menu, then navigate).
- In the manager you can rename, delete, reorder, and adjust region boundaries.
- The "Render" checkbox column controls which regions are included in a batch
  render.

### 3D. Region Render Matrix

The Region Render Matrix (REAPER 6.59+) lets you specify which tracks render
through which regions. This is essential when you have multiple track layers
that should render together for some assets but separately for others.

1. Open View > Region/Marker Manager.
2. The matrix appears as a grid: rows are regions, columns are tracks.
3. Click cells to enable/disable a track for a given region.
4. There is also a **"Master mix"** column -- check it if you want the full
   mixdown for that region.

When you render with Source set to **"Region render matrix"**, REAPER uses this
grid to determine output.

### 3E. Rendering Regions

1. Open Render dialog: **Ctrl+Alt+R**.
2. Set **Source** to one of:
   - **"Project regions"** -- renders all regions with the Render checkbox
     enabled.
   - **"Selected regions"** -- renders only regions you have selected in the
     manager.
   - **"Region render matrix"** -- uses the matrix grid described above.
3. Set **Output Directory** to your delivery folder.
4. Set **File name** using wildcards (see below).
5. Set format to **WAV, 16-bit or 24-bit** (per your delivery spec), sample
   rate **48000 Hz** (or 44100 if required).
6. Click **Render**.

### 3F. Wildcard Naming for Rendered Files

Wildcards let REAPER auto-generate filenames from project metadata. Put these
in the "File name" field of the Render dialog:

| Wildcard | Expands To |
|----------|-----------|
| `$project` | Project file name |
| `$region` | Region name |
| `$track` | Track name |
| `$parenttrack` | Parent folder track name |
| `$marker` | Name of first marker within render bounds |
| `$filenumber` | Incremental number |
| `$filenumber[000]` | Zero-padded incremental number |
| `$timelineorder_track` | Track number in timeline order |
| `$regionpos` | Time position within current region |
| `$markerpos` | Time since last marker |
| `$chid` | Channel ID (for multichannel-to-mono renders) |
| `$format` | Secondary format identifier |

**Practical example for game audio:**

File name field: `$region`

If your regions are named `Weapon_Shotgun_Fire_A`, `Weapon_Shotgun_Fire_B`,
etc., this produces files with exactly those names.

**Multi-track stem example:**

File name field: `$region_$track`

This produces `Weapon_Shotgun_Fire_A_Layer_Low.wav`,
`Weapon_Shotgun_Fire_A_Layer_Mid.wav`, etc.

**Creating subdirectories automatically:**

Use backslashes in the wildcard string to create folders:

File name field: `$parenttrack\$region`

This creates a subfolder per parent track, with region-named files inside.

**Full naming formula example:**

File name field: `$project_$parenttrack_$track_$region`

With project "AwesomeEnemy", parent track "Cannon", child track "Impacts",
and region "A", this produces: `AwesomeEnemy_Cannon_Impacts_A.wav`.

---

## Part 4: Batch File/Item Converter -- Step by Step

The Batch File/Item Converter is separate from region rendering. It converts
files or items to a different format, optionally applying an FX chain. Use it
for tasks like: convert a folder of 96kHz WAVs to 48kHz, apply normalization
to a batch of files, or transcode WAV to FLAC.

### 4A. Opening the Converter

- **Menu:** File > Batch File/Item Converter
- **Keyboard:** Ctrl+Shift+F

### 4B. Adding Files

Click the **Add** button. Choose one of:

- **Add files** -- browse to a folder of files on disk.
- **Add selected media items** -- uses items currently selected in the arrange
  view.
- **Add all project media** -- adds every media file in the current project.

### 4C. Configuring Output

1. **Output directory:** Click Browse or check "Use source file directory" to
   overwrite in place (careful with this).
2. **Output file name:** Use wildcards like `$filename` (original name),
   `$trackname`, etc.
3. **Output format:** Select WAV, FLAC, MP3, OGG, etc. Set bit depth and
   sample rate.
4. **Resample mode:** Choose quality level for sample rate conversion.

### 4D. Applying FX During Conversion

1. Check the **"Use FX"** checkbox.
2. Click the **"FX Chain"** button.
3. Add plug-ins to the chain (e.g., ReaEQ for filtering, JS: Loudness Meter
   for analysis, a limiter for normalization).
4. Configure the plug-ins.
5. Close the FX window.
6. Click **Convert All**.

Every file in the list is processed through the FX chain and written to the
output directory.

### 4E. Practical Use Cases

- **Format conversion:** Convert a Sonniss GDC bundle folder from 96kHz/24-bit
  to 48kHz/16-bit for game engine import.
- **Loudness normalization:** Add JS: Loudness Meter Peak/RMS and a limiter to
  normalize a batch of SFX to -1 dBTP.
- **Filtering:** Add ReaEQ with a high-pass at 40 Hz to remove subsonic rumble
  from an entire library folder.

---

## Part 5: Subprojects -- Step by Step

Subprojects let you nest one REAPER project inside another as if it were a
media item. The child project renders to audio automatically, and the parent
project references that render. Edit the subproject, save it, and the parent
updates.

### 5A. Why Use Subprojects for Sound Design

- Keep your master session clean. Instead of 50 muted variations cluttering the
  timeline, each variation lives in its own subproject.
- Reduce CPU load. The parent only plays a rendered bounce, not all the
  processing in the child.
- Iterate freely. Open the subproject, tweak, save, and the parent reflects the
  change.

### 5B. Creating a Subproject from Scratch

1. In your parent project, go to **Insert > New subproject**.
2. REAPER prompts you to save the new subproject. Give it a name and location.
3. The subproject appears as an item on the current track in the parent.
4. Double-click the item (or right-click > Open subproject) to open it in a
   new tab.
5. Design your sound inside the subproject: import source audio, add FX, etc.
6. Save the subproject (Ctrl+S). REAPER renders it to an RPP-PROX file (the
   audio proxy).
7. Switch back to the parent tab. The item now plays the rendered audio.

### 5C. Moving Existing Items to a Subproject

1. Select items on the timeline that you want to encapsulate.
2. Run the action: **"Item: Move items to subproject"** (find via Actions list).
3. REAPER moves those items into a new subproject and replaces them with a
   single subproject item on the parent timeline.

### 5D. Moving Tracks to a Subproject

1. Select the tracks you want to move.
2. Run the action: **"Track: Move tracks to subproject"**.
3. The entire track contents (items, FX, automation) move into a new
   subproject. A single subproject item appears on a track in the parent.

### 5E. Nesting Subprojects

You can place subprojects inside other subprojects. For example:

- Parent project: final mix session for a game level.
- Subproject per sound category (weapons, footsteps, UI).
- Sub-subproject per individual asset with multiple design iterations.

Each save at any nesting level triggers a re-render of the proxy, propagating
upward.

### 5F. Subproject File Structure

When you save a subproject, REAPER creates two files side by side:

- `MySFX.rpp` -- the editable project file.
- `MySFX.rpp-prox` -- the rendered audio proxy used by the parent.

Keep these together. If you move or rename them, update the parent's reference.

---

## Part 6: Practical Template Setup

A good template saves 10-15 minutes of setup per session. Save templates via
File > Project Templates > Save project as template.

### 6A. Sound Design Project Template

#### Track Layout

| # | Track Name | Type | Purpose |
|---|-----------|------|---------|
| 1 | MIXBUS | Folder parent | Pseudo-master; all tracks route here |
| 2 | SRC | Folder parent | Raw source material |
| 3 | SRC_01 | Audio | First source layer |
| 4 | SRC_02 | Audio | Second source layer |
| 5 | SRC_03 | Audio | Third source layer |
| 6 | DESIGN | Folder parent | Processed / layered design |
| 7 | DES_Low | Audio | Sub/low-frequency layer |
| 8 | DES_Mid | Audio | Body/mid-frequency layer |
| 9 | DES_High | Audio | Air/high-frequency layer |
| 10 | DES_Trans | Audio | Transient/attack layer |
| 11 | SENDS | Folder parent | FX return tracks |
| 12 | Verb_Short | Audio | Short reverb return |
| 13 | Verb_Long | Audio | Long reverb return |
| 14 | Delay | Audio | Delay return |

#### FX on Key Tracks

**MIXBUS track FX chain:**
1. ReaEQ -- gentle high-pass at 20 Hz to remove DC offset and subsonic energy.
2. ReaXcomp -- multiband compressor for overall dynamic control. Use 3 bands:
   low (below 200 Hz), mid (200-4000 Hz), high (above 4000 Hz). Light ratios
   (2:1 to 3:1).
3. JS: Loudness Meter Peak/RMS -- monitoring only, no processing.
4. ReaLimit -- final peak limiter at -1 dBTP.

**Verb_Short return FX chain:**
1. ReaVerbate or a convolution reverb (ReaVerb) with a short impulse (0.3-0.8
   seconds). Set mix to 100% wet since this is a send/return.

**Verb_Long return FX chain:**
1. ReaVerbate or ReaVerb with a longer impulse (1.5-3.0 seconds). 100% wet.

**Delay return FX chain:**
1. ReaDelay -- set to a short slap delay (50-150 ms), feedback around 20-30%.
   100% wet.

#### Routing

- All source and design tracks: sends to Verb_Short and Verb_Long at -inf by
  default (turn up per-track as needed).
- All tracks route to MIXBUS folder (automatic via folder structure).
- SENDS folder is a child of MIXBUS so returns also sum through the
  pseudo-master.

### 6B. Saving and Loading Templates

**Save as template:**
1. Set up the template session as described above.
2. File > Project Templates > Save project as template.
3. Name it (e.g., `SFX_Design_Template`).

**Create new project from template:**
1. File > Project Templates > select your template.
2. REAPER opens a new unsaved project with all the template tracks, routing,
   and FX pre-loaded.

### 6C. Track Templates

For reusable track setups (e.g., a pre-built "reverb return" track with FX):

1. Set up the track with all FX, routing, and settings.
2. Right-click the track header > **Save tracks as track template**.
3. Name it.
4. To insert later: right-click in the track area > **Insert track from
   template** > select the template.

### 6D. FX Chain Presets

Save frequently used plug-in combinations:

1. Open the FX chain on a track (press F on the track with OSARA).
2. Add and configure your plug-ins.
3. In the FX chain window, use the FX menu > **Save FX chain**.
4. Name it (e.g., `SFX_Cleanup_Chain`).
5. To load later: FX menu > **Load FX chain** in any track's FX window.

---

## Part 7: LKC Variator

### What It Does

LKC Variator is a free dockable REAPER script that randomizes item parameters
to create sound effect variations quickly. Instead of manually tweaking pitch,
volume, pan, position, and length for each variation, you set randomization
ranges and click a button.

Parameters it can randomize:
- **Pitch** (semitones up/down)
- **Volume** (dB range)
- **Pan** (left/right spread)
- **Playback rate / stretch**
- **Fade in / fade out** lengths
- **Item position** on the timeline
- **Item length** (trimming)
- **Reverse** (random chance to reverse items)

You can save up to 5 "formulas" (parameter presets) for different types of
variation work.

### How to Install

1. Make sure ReaPack is installed. If not:
   - Download from https://reapack.com/
   - Place the DLL/dylib in your REAPER resource directory under UserPlugins.
   - Restart REAPER. Extensions > ReaPack should now appear.

2. Import the LKC Tools repository:
   - Extensions > ReaPack > Import repositories.
   - Paste this URL:
     `https://raw.githubusercontent.com/nikolalkc/LKC-Tools/master/index.xml`
   - Click OK.

3. Install the scripts:
   - Extensions > ReaPack > Browse packages.
   - Search for "LKC Variator".
   - Right-click > Install.
   - Click Apply.

4. Restart REAPER or run **Extensions > ReaPack > Synchronize packages**.

### How to Use

1. Open the Variator: Actions list (Ctrl+Shift+A) > search for "LKC Variator"
   > Run.
2. The Variator opens as a dockable window with sliders for each parameter.
3. Select one or more items on the timeline.
4. Adjust the **strength sliders** to control how much each parameter can vary.
   For example, set Pitch to +/- 2 semitones, Volume to +/- 3 dB.
5. Click **Variate** (or use the assigned shortcut).
6. The selected items are randomized within your ranges.
7. Undo (Ctrl+Z) if the result is not useful; click Variate again for a
   different random outcome.

### Practical Workflow: Creating 10 Variations

1. Design your base sound effect on a track.
2. Duplicate the item 9 times (Ctrl+D to duplicate, or select and
   Ctrl+C/Ctrl+V).
3. Spread the copies across the timeline (or stack them; position does not
   matter if you will render via regions).
4. Select all 10 items.
5. Open LKC Variator, set your ranges, click Variate.
6. Preview each item. Re-variate any you dislike (select individually).
7. Create a region for each item (see Part 3B) and batch render.

---

## Part 8: Essential ReaScripts for Sound Designers

All scripts below are installed via ReaPack (Extensions > ReaPack). For each
script, you import the repository URL, browse packages, find the script,
install, and then run it from the Actions list.

### 8A. nvk_CREATE (by nvk.tools)

**What it does:** An integrated sound search and creation tool. It searches
your sound libraries (Media Explorer databases) from within the REAPER arrange
view, lets you audition and insert sounds instantly, and has a "multi-layer
mode" that automatically creates layered sound effects from multiple sources
based on your search terms.

**Install:**
1. Extensions > ReaPack > Import repositories.
2. Paste: `https://raw.githubusercontent.com/NickvonKaenel/nvk-ReaScripts/main/index.xml`
3. Browse packages > search "nvk_CREATE" > Install.

**Use:**
1. Run nvk_CREATE from the Actions list.
2. Type a search term (e.g., "explosion").
3. Results from your databases appear instantly.
4. Click to preview; double-click or drag to insert.
5. For multi-layer mode: enable it in the script's settings, then search.
   The script creates a layered composite automatically from matching results,
   with configurable options for length, pitch randomization, reverse, and
   insertion mode.

**Note:** nvk_CREATE has a free tier and a paid tier. The free version covers
basic search and insertion. Multi-layer mode and some advanced features require
the paid version.

### 8B. BirdBird Global Sampler

**What it does:** Retrospective recording for your entire REAPER session. It
constantly captures the last 60 seconds of all audio passing through your DAW.
Hear something interesting while experimenting? Grab it from the sampler
without needing to have been recording.

**Install:**
1. Extensions > ReaPack > Import repositories.
2. Paste: `https://raw.githubusercontent.com/Bird-Bird/ReaScript_Testing/main/index.xml`
3. Browse packages > search "Global Sampler" > Install.

**Setup:**
1. Run **"BirdBird_Global Sampler.lua"** from the Actions list. A GUI opens.
2. Insert the accompanying JSFX plug-in called **"Global Sampler"** on any
   track or the master/monitor FX chain to capture audio from that point in
   the signal flow.
3. The script records continuously in the background.

**Use:**
1. Play your session or experiment with FX in real time.
2. When you hear something you want to keep, open the Global Sampler window.
3. The last 60 seconds of audio are shown. Select a portion.
4. Drag it into your arrange view as a new item.

### 8C. X-Raym Region Render Matrix Scripts

**What they do:** Extend REAPER's region render matrix functionality with
scripts to quickly set up, save, load, and manipulate the render matrix.
Useful when you have complex export requirements (e.g., 50 regions across 12
tracks, and each region needs a different track combination).

**Install:**
- X-Raym's free scripts are in the default ReaPack repository (ReaTeam).
  Extensions > ReaPack > Browse packages > search "X-Raym render" or "X-Raym
  region".
- Premium packs: visit https://www.extremraym.com/en/downloads/reascripts-render-region-matrix/

**Key scripts:**
- "X-Raym_Add all regions to render queue individually" -- queues every region
  for rendering without manual selection.
- Various matrix preset scripts for saving/loading render matrix configurations.

### 8D. RenderBuddy (by Leon Beilmann)

**What it does:** A one-button, context-sensitive render solution for SFX and
library creation. It automatically detects and clusters SFX variations, renders
based on selected items/tracks/folders, and supports sequential batch rendering
of multiple track folders. No specific project preparation required.

**Install:**
1. Import the repository via ReaPack (URL available at
   https://leonbeilmann.gumroad.com/l/RenderBuddy).
2. A 14-day free trial is available; paid license after that.

**Use:**
1. Select items, tracks, or a folder.
2. Run RenderBuddy from the Actions list.
3. It automatically detects what you want to render, applies your naming
   convention, and exports.

### 8E. LKC Render Blocks

**What it does:** Another rendering workflow script from the LKC Tools suite.
Lets you define "render blocks" -- visual regions on the timeline that
automatically batch-render with pre-configured settings.

**Install:** Already available in the LKC Tools repository (see Part 7
install instructions). Search for "LKC Render Blocks" in ReaPack.

### 8F. General ReaPack Installation Process

For any script:

1. **Extensions > ReaPack > Import repositories** -- paste the repository URL.
2. **Extensions > ReaPack > Browse packages** -- search for the script name.
3. Right-click the result > **Install**.
4. Click **Apply** at the bottom of the package browser.
5. The script now appears in the **Actions list** (Ctrl+Shift+A). Search for
   it by name.
6. Assign a keyboard shortcut if you use it frequently: select the action >
   click **Add** > press the desired key combination.

---

## Part 9: Additional Workflow Tips

### 9A. Lock Items to Prevent Accidental Movement

1. Select items you have placed precisely.
2. Right-click the lock icon in the toolbar > customize lock options.
3. Enable **"Items (prevent left/right movement)"**.
4. Assign a shortcut (e.g., L) via the Actions list for quick toggling.

This prevents accidentally nudging items out of sync with video or other
layers.

### 9B. Snap/Grid for Sound Design

1. Right-click the snap/grid icon in the toolbar.
2. Set snap mode to **"Snap both start/end"**.
3. This ensures items align precisely to grid points when trimming.
4. Toggle snap on/off: **Alt+S**.

For sound design, you may want snap off most of the time and only enable it
for specific alignment tasks.

### 9C. Nudge Settings for Frame-Accurate Sync

1. Press **N** to open the Nudge/Set dialog.
2. Configure units to **frames** (for video work) or **milliseconds** (for
   pure audio work).
3. Assign left/right arrow keys to "Item edit: Nudge left/right" for
   frame-accurate positioning.

### 9D. Media Explorer for Library Browsing

- Open with **Ctrl+Alt+X** (note: undock with Shift+D for screen reader
  accessibility, then switch to it with Alt+Tab).
- Add your Sonniss GDC library folders as database paths.
- Use boolean search: `impact AND metal NOT light` to filter results.
- Preview with auto-play enabled.
- Drag results directly into the arrange view.

### 9E. Version Tracking

- Use File > Save As for major iterations (V1, V2, V3).
- Keep a consistent naming scheme: `ProjectName_V01.rpp`,
  `ProjectName_V02.rpp`.
- Configure AutoBackup in Preferences > Project > Backup: set interval to
  5-6 minutes with timestamped filenames for safety.

### 9F. Custom Actions for Repetitive Tasks

Combine multiple actions into one shortcut:

1. Open Actions list (Ctrl+Shift+A).
2. Click **New action** > **New custom action**.
3. Search for and add each step in sequence. For example, a "Prepare item for
   export" custom action might combine:
   - Item: Normalize items to -1 dBTP
   - Item: Trim items to selected area
   - Markers/Regions: Insert region from selected items
4. Name the custom action and assign a shortcut.

---

## Sources

- [A Sound Effect -- REAPER for Sound Design Part 1: Getting Started](https://www.asoundeffect.com/reaper-for-sound-design/)
- [A Sound Effect -- REAPER for Sound Design Part 2: Workflow](https://www.asoundeffect.com/reaper-sound-design-workflow/)
- [A Sound Effect -- Reaper for Game Audio Part III: Subprojects](https://www.asoundeffect.com/reaper-for-game-audio-project-scopes-subprojects/)
- [A Sound Effect -- REAPER for Game Audio: Getting Started and Rendering](https://www.asoundeffect.com/reaper-for-game-audio-getting-started-rendering/)
- [Beverly Boy -- Reaper Workflow Hacks for Indie Sound Designers](https://beverlyboy.com/film-technology/reapers-workflow-hacks-every-indie-sound-designer-should-know/)
- [David Dumais -- Quick Reaper Workflow for SFX](https://www.daviddumaisaudio.com/quick-reaper-workflow-for-creating-sound-effects/)
- [David Dumais -- 6 Must-Have Reaper Scripts for Sound Designers](https://www.daviddumaisaudio.com/6-must-have-reaper-scripts-for-sound-designers-who-create-sfx/)
- [Sound on Sound -- Reaper Subprojects](https://www.soundonsound.com/techniques/reaper-subprojects)
- [X-Raym -- Region Render Matrix Scripts](https://www.extremraym.com/en/downloads/reascripts-render-region-matrix/)
- [RenderBuddy by Leon Beilmann](https://leonbeilmann.gumroad.com/l/RenderBuddy)
- [Marco Zoppi -- File Batch Converter Wildcards Explained](https://mz2250.com/2021/01/26/file-batch-converter-reaper-wild-cards-explained/)
- [Space Bear Audio -- Reaper Render Matrix](https://www.spacebearaudio.com/blog/reaper-render-matrix)
