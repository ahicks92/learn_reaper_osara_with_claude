# REAPER Batch Export & Region Rendering Guide

This is a self-contained reference for all batch export methods in REAPER. It
assumes the OSARA key map is active and the user navigates with NVDA. Every
procedure is written as numbered steps so an LLM can reproduce exact
instructions without outside lookup.

---

## Quick-Reference: Keyboard Shortcuts Used in This Guide

| Action | Shortcut |
|--------|----------|
| Open Render dialog | Ctrl+Alt+R (default; not bound in user keymap -- use File > Render) |
| Quick re-render (previous settings, new filename) | Alt+R |
| Add current settings to render queue | Ctrl+Alt+Shift+A |
| Open render queue window | Ctrl+Alt+Q |
| Insert region from time selection | Shift+R |
| Edit region near cursor | Alt+Shift+R |
| Open Region/Marker Manager | Ctrl+Alt+Shift+R |
| Open Actions list | F4 (OSARA default) or ? (some configs) |
| Open Batch File/Item Converter | Ctrl+Shift+F (not in user keymap -- use File menu) |
| Report regions/markers at cursor | Ctrl+Shift+R (OSARA) |
| Report cursor position, markers, regions | Ctrl+Shift+J (OSARA) |
| Navigate to next region | Alt+Period (OSARA) |
| Navigate to previous region | Alt+Comma (OSARA) |

**Note on missing keybindings:** Ctrl+Alt+R (Render dialog) and Ctrl+Shift+F
(Batch converter) do not appear in the user's reaper-kb.ini. These actions are
still accessible from the File menu. To add a keybinding, open Actions (F4),
search for the action name, select it, and press Add.

---

## 1. Understanding Regions and Why They Matter

A **region** is a named span of time on the timeline. When you tell REAPER to
render "Project regions," each region becomes a separate output file whose
name is derived from the region name plus any wildcard tokens you configure.
This is the core mechanism behind batch export.

Regions are distinct from markers (single points in time) and from items
(actual audio clips). You can have overlapping regions, nested regions, or
gaps between regions.

---

## 2. Creating Regions

### Method A: Create a Region from a Time Selection

1. Make a time selection that covers the audio you want to export. With OSARA:
   - Move the edit cursor to the start point.
   - Press Shift+Right to extend a time selection to the right, or hold Shift
     and press Right repeatedly to extend by grid increments.
   - Alternatively, press Home to go to project start or use a marker to jump,
     then Shift+click or Shift+arrow to select.
2. Press **Shift+R**. A dialog opens.
3. Type the region name. This name becomes part of the output filename.
4. Press Enter. The region is created.
5. Repeat for each section you want to export.

### Method B: Create Regions Automatically from Items

This is the fastest method when each item on the timeline should become its
own exported file.

1. Select the items you want to convert to regions:
   - To select all items on a track: click the track to focus it, then
     press Ctrl+A (selects all items on all tracks) or use
     SWS: Select all items on selected tracks (search Actions for it).
   - To select specific items: use Ctrl+Click or Shift+Click.
2. Open the Actions dialog: press **F4** (or go to Actions > Show actions list).
3. In the Filter field, type: `insert separate regions`
4. The action that appears is:
   **"Markers/Regions: Insert separate regions for each selected item"**
   (Action ID: 40348 in some builds, but always findable by name.)
5. Press Enter or click Run to execute it.
6. Each selected item now has a region whose name matches the item/take name
   and whose boundaries match the item start/end.

### Method C: Create a Single Region Spanning All Selected Items

1. Select the desired items.
2. Open Actions (F4) and search for:
   **"Markers/Regions: Insert region from selected items"**
3. Run it. One region is created spanning from the earliest item start to the
   latest item end.

### Renaming Regions

- Press **Alt+Shift+R** to edit the region nearest the cursor. A dialog opens
  where you can change the name, start time, and end time.
- Or open the **Region/Marker Manager** with **Ctrl+Alt+Shift+R**. This is a
  list view. Tab through the columns to find region names and edit them. This
  manager is accessible with NVDA -- each row shows the region number, name,
  start, end, and length.

### Deleting Regions

- Move the edit cursor inside the region you want to delete.
- Open Actions (F4) and search for:
  **"Markers: Delete region near cursor"**
- Run it. The region is removed without affecting any audio.

---

## 3. Setting Up Region Rendering from Scratch

This is the standard procedure for exporting many files at once.

### Step 1: Create Your Regions

Follow Section 2 above. Every region you want to export must exist and be
named with the desired output filename (or a base name you will combine with
wildcard tokens).

### Step 2: Open the Render Dialog

- Go to **File > Render** from the menu bar, or press **Ctrl+Alt+R** if bound.
- The Render dialog is a standard Windows dialog. NVDA reads the controls
  when you Tab through them.

### Step 3: Configure the Source

- Tab to the **Source** dropdown (it may be labeled "Source" or be the first
  combo box).
- Select one of:
  - **Master mix** -- renders whatever plays through the master bus for each
    region. This is the most common choice.
  - **Stems (selected tracks)** -- renders each selected track as a separate
    file per region. Track FX are included.
  - **Region render matrix** -- advanced; lets you choose exactly which
    tracks render for which regions (see Section 5).
  - **Selected media items** -- ignores regions; renders each selected item.

### Step 4: Configure the Bounds

- Tab to the **Bounds** dropdown.
- Select one of:
  - **Project regions** -- renders every region in the project as a separate
    file. This is the standard batch export choice.
  - **Selected regions** -- renders only regions you have selected in the
    Region/Marker Manager. To select regions there, open the manager with
    Ctrl+Alt+Shift+R, navigate to the desired regions, and use Ctrl+Click
    or Shift+Click.
  - **Time selection** -- renders only the current time selection as one file.
  - **Entire project** -- one file for the whole project.
  - **Custom time range** -- manually entered start/end.

For batch export, choose **Project regions** or **Selected regions**.

### Step 5: Set the Output Directory

- Tab to the **Directory** field (or the Browse button).
- Type or browse to the folder where you want the exported files to land.
- REAPER creates the directory if it does not exist.

### Step 6: Set the Filename Pattern with Wildcards

- Tab to the **File name** field.
- Type a pattern using wildcard tokens. For example:
  - `$region` -- each file is named after its region.
  - `$project-$region` -- project name, dash, region name.
  - `$region-$track` -- region name, dash, track name (useful with stems).
- See Section 7 for the complete wildcard token reference.

### Step 7: Choose the Output Format

- Tab to the format controls. The first dropdown selects the container
  (WAV, AIFF, FLAC, MP3, OGG Vorbis, WavPack, etc.).
- Additional controls appear depending on the format:
  - **WAV:** bit depth dropdown (16-bit, 24-bit, 32-bit float).
  - **MP3:** encoding mode (CBR/VBR/ABR), bitrate, stereo mode.
  - **FLAC:** compression level.
- Set the **sample rate** if you need something other than the project rate.
  Check the "Resample" checkbox and pick from the dropdown.
- Set **Channels** to Mono or Stereo as needed.

### Step 8: Optional Settings

- **Normalize:** dropdown for LUFS loudness normalization (off by default).
- **Tail length:** add render tail for reverb/delay trails (in ms or beats).
- **Limit to 1x realtime:** check if using real-time-dependent plugins.
- **BWF chunk:** check to embed Broadcast Wave metadata in WAV files.

### Step 9: Render

- Tab to the **Render** button (not "Add to render queue") and press Enter.
- REAPER renders each region as a separate file. A progress dialog appears.
- When finished, the dialog reports how many files were rendered.
- The files appear in your output directory.

### Quick Re-Render

After your first render, press **Alt+R** to immediately re-render with the
same settings but a new timestamped filename. Useful for iterating.

---

## 4. The Region/Marker Manager and Render Checkboxes

### Opening the Manager

Press **Ctrl+Alt+Shift+R** or go to **View > Region/Marker Manager**.

### Layout

The manager is a list/table with columns:
- **#** -- region/marker number
- **Name** -- the name you gave it
- **Start** -- start time
- **End** -- end time (blank for markers)
- **Length** -- duration

In newer REAPER versions (6.59+), there is also a **Render** checkbox column
for each region. When the Source is set to "Region render matrix," only regions
with the Render box ticked will be rendered.

### Navigating with NVDA

- Use Tab to move between controls in the manager window.
- The region list behaves like a standard list view. Use Up/Down arrows to
  move between regions. NVDA reads each row.
- Double-click (or press Enter on) a region to jump the edit cursor there.
- Right-click a region for a context menu with options to rename, delete,
  or edit.

---

## 5. The Region Render Matrix

The Region Render Matrix lets you define exactly which track (or tracks)
should be rendered for each region. This is essential when different regions
need different track combinations -- for example, a sound design project where
Region A should export only Track 1 and Region B should export Tracks 2 and 3.

### How to Access It

1. Open the Region/Marker Manager: **Ctrl+Alt+Shift+R**.
2. In the manager window, look for the **Region Render Matrix** section. In
   REAPER 6.59+, this appears as a grid of checkboxes within the manager, or
   as a button/tab that expands it.
3. Alternatively, set the **Source** dropdown in the Render dialog to
   **"Region render matrix"** -- this tells REAPER to use the matrix settings
   when rendering.

### How to Configure It

The matrix is a grid: rows are regions, columns are tracks (plus the Master).

1. In the Region/Marker Manager, make sure you can see the matrix grid.
   Each cell represents one region-track combination.
2. **To tick a cell** (meaning "render this track for this region"):
   - Navigate to the cell for the desired region/track intersection.
   - Click or press Space to toggle the checkbox.
3. **To render the Master output for a region:** tick the Master column for
   that region. (Master column support was added in REAPER 6.59.)
4. **To render a specific track solo'd for a region:** tick only that track's
   column for that region.
5. You can tick multiple tracks for one region -- each ticked track will
   produce a separate file for that region.

### Rendering with the Matrix

1. Open the Render dialog (File > Render).
2. Set **Source** to **"Region render matrix."**
3. Set **Bounds** to **"Project regions"** (or "Selected regions" to limit).
4. Set filename to include both `$region` and `$track` so the files are
   distinguishable (e.g., `$region-$track`).
5. Click Render.
6. REAPER creates one file per ticked region-track combination.

### Accessibility Note

The matrix grid may be challenging with a screen reader because it is a
custom control rather than a standard list. If you have trouble navigating it:
- Use NVDA's object navigation (NVDA+Numpad arrows) to explore the grid.
- Try NVDA browse mode (NVDA+Space to toggle) to read the grid content.
- As a workaround, you can skip the matrix entirely by using the simpler
  "Master mix" source with "Project regions" bounds, which renders everything
  through the master for each region.

---

## 6. The Render Queue

The render queue lets you line up multiple render jobs with different settings
and process them all at once -- like a batch print queue.

### Why Use It

- Render the same project in multiple formats (e.g., 48kHz WAV + 44.1kHz MP3).
- Render different region subsets with different settings.
- Queue up renders from multiple projects and process overnight.
- Each queue entry preserves its own independent Source, Bounds, format,
  filename pattern, and output directory.

### Step-by-Step: Adding Items to the Queue

1. Open the Render dialog: File > Render (or Ctrl+Alt+R if bound).
2. Configure all settings for your first render job (source, bounds, format,
   filename, output directory) exactly as described in Section 3.
3. Instead of clicking "Render," press **Ctrl+Alt+Shift+A** or Tab to the
   **"Add to render queue"** button and press Enter.
4. The current settings are saved as a queue entry. The dialog stays open.
5. Now change the settings for your next job. For example:
   - Change the format from WAV to MP3.
   - Change the output directory.
   - Change the bounds to a different set of regions.
6. Press **Ctrl+Alt+Shift+A** again to add this second configuration.
7. Repeat as many times as needed.

### Step-by-Step: Managing and Processing the Queue

1. Open the render queue window: press **Ctrl+Alt+Q** or go to
   File > Open render queue.
2. The queue window shows a list of all queued jobs. NVDA reads each entry.
   Each entry shows the project name, output path, format, and settings.
3. To **remove** an entry: select it and press Delete, or use the Remove
   button.
4. To **process all jobs:** Tab to the **"Render all"** button and press
   Enter, or simply press Enter when the queue window is focused (in some
   REAPER versions).
5. REAPER processes each job sequentially. A progress bar appears for each.
6. When finished, all output files are in their respective directories.

### Queue Persistence

- The render queue is saved with the project. If you save and close, the
  queue entries persist.
- Queue entries from different projects can coexist if you add them while
  each project is open.
- The queue file is stored alongside the project as `projectname.rpp.renderq`.

### Practical Example: Export WAV and MP3 of All Regions

1. Open Render dialog.
2. Source: Master mix. Bounds: Project regions.
3. Format: WAV, 24-bit, 48kHz. Filename: `$region`. Directory: `D:\exports\wav\`.
4. Press Ctrl+Alt+Shift+A (adds to queue).
5. Change format to MP3, 320kbps CBR. Directory: `D:\exports\mp3\`.
6. Press Ctrl+Alt+Shift+A (adds to queue).
7. Press Ctrl+Alt+Q to open the queue.
8. Press "Render all."
9. Result: every region is exported as both WAV and MP3.

---

## 7. Wildcard Tokens: Complete Reference

Use these tokens in the **File name** field of the Render dialog. REAPER
replaces them with actual values when rendering.

### Core Tokens

| Token | Expands To | Example Output |
|-------|-----------|----------------|
| `$project` | Project file name (without .rpp) | `MySession` |
| `$track` | Track name (for stem renders) | `Vocals` |
| `$region` | Region name | `Explosion_Close` |
| `$marker` | Marker name at the region start | `Scene5` |
| `$regionindex` | Region number/index (zero-padded) | `003` |
| `$tracknumber` | Track number in the track list | `02` |

### Date and Time Tokens

| Token | Expands To | Example Output |
|-------|-----------|----------------|
| `$date` | Date in YYYYMMDD format | `20260214` |
| `$year` | Four-digit year | `2026` |
| `$month` | Two-digit month | `02` |
| `$day` | Two-digit day | `14` |
| `$hour` | Hour (24h) | `15` |
| `$minute` | Minute | `30` |
| `$second` | Second | `45` |
| `$time` | Time as HHMMSS | `153045` |

### Technical Tokens

| Token | Expands To | Example Output |
|-------|-----------|----------------|
| `$samplerate` | Sample rate | `48000` |
| `$tempo` | Project tempo (BPM) | `120` |
| `$timesig` | Time signature | `4-4` |
| `$channels` | Channel count | `2` |
| `$namecount` | Auto-incrementing number if filename exists | `002` |

### Format Tokens

| Token | Expands To | Example Output |
|-------|-----------|----------------|
| `$format` | Output format extension | `wav` |
| `$bitdepth` | Bit depth | `24` |

### Padding and Formatting

- `$regionindex` is zero-padded to 3 digits by default (001, 002, ...).
- `$namecount` is zero-padded similarly.
- To force specific padding on numeric tokens, use standard C printf-style
  format specifiers where REAPER supports them.

### Combined Wildcard Examples

| Pattern | Result | Use Case |
|---------|--------|----------|
| `$region` | `Explosion_Close.wav` | Simple region export |
| `$project-$region` | `GameSFX-Explosion_Close.wav` | Project prefix |
| `$project/$region` | Subfolder per project | Organized output |
| `$track-$region` | `Foley-Explosion_Close.wav` | Stem + region |
| `$region-$date` | `Explosion_Close-20260214.wav` | Date-stamped |
| `$regionindex-$region` | `003-Explosion_Close.wav` | Numbered + named |
| `$project/$track/$region` | Nested folders: project/track/region | Deep organization |
| `$region_$samplerate` | `Explosion_Close_48000.wav` | Sample-rate suffix |

### Subfolder Creation with Slashes

If you include a forward slash `/` in the filename pattern, REAPER creates
subdirectories automatically. For example:
- Pattern: `$project/$region`
- Output dir: `D:\exports\`
- Result: `D:\exports\GameSFX\Explosion_Close.wav`

This works on Windows despite the forward slash.

---

## 8. The Batch File/Item Converter

The Batch File/Item Converter is a separate tool for converting audio files
in bulk. It is independent of the Render dialog and works with either
selected items in the project or external files you add manually.

### How to Open It

- Menu: **File > Batch file/item converter**
- Shortcut: **Ctrl+Shift+F** (default; not in user keymap -- use File menu)

### Step-by-Step: Converting Selected Items

1. In the arrange view, select the items you want to convert:
   - Click an item to select it.
   - Ctrl+Click to add more items.
   - Or select all items on selected tracks via Actions.
2. Open **File > Batch file/item converter**.
3. The dialog opens. It has two main sections:
   - A file list showing the items/files to convert.
   - Output settings at the bottom.
4. If you selected items before opening, they should appear in the list.
   If not, click **"Add from project: selected media items"** to add them.
5. You can also click **"Add..."** to add external files from disk.
6. Set the **Output directory** (Tab to the directory field or Browse button).
7. Set the **Output format** (WAV, MP3, FLAC, etc.) and its parameters.
8. Optionally, set an **FX chain** to apply during conversion:
   - There is an FX button or field where you can load an FX chain file
     (.rfxchain).
   - This applies the effect chain to every file during conversion.
9. Click **"Convert all"** to start.
10. REAPER converts all files and places them in the output directory.

### Features

- Convert between any supported formats (WAV to MP3, FLAC to WAV, etc.).
- Apply FX chains during conversion (batch processing with effects).
- Preserve or strip metadata.
- Process files that are not in the current project (add from disk).
- In REAPER 6.59+, the converter displays properties of converted files
  after completion.

### When to Use It Instead of Region Rendering

- When you want to convert existing files without setting up regions.
- When you need to apply an FX chain to many files at once.
- When working with external files not in the project.
- When you want a quick format conversion without render dialog complexity.

---

## 9. Stem Rendering

Stem rendering exports each track as its own file, with that track's FX chain
applied.

### Step-by-Step

1. Select the tracks you want to export as stems:
   - Click a track in the track list.
   - Ctrl+Click to add more tracks.
2. Open the Render dialog (File > Render).
3. Set **Source** to one of:
   - **"Stems (selected tracks)"** -- only the selected tracks, each as a
     separate file.
   - **"Master mix + stems"** -- the master mixdown plus each selected track
     separately.
4. Set Bounds (Entire project, Time selection, or Project regions).
5. Set the filename pattern. Include `$track` so each stem gets a unique name:
   - `$track` produces `Vocals.wav`, `Drums.wav`, etc.
   - `$region-$track` produces `Verse1-Vocals.wav`, etc. (when using regions).
6. Choose format and output directory.
7. Click Render.

### What Is Included in Stems

- Track volume and pan settings: **included**.
- Track FX (EQ, compression, etc.): **included**.
- Send effects (reverb returns, etc.): **not included** unless you render
  the return track as a separate stem.
- Master FX: **not included** in individual stems.

---

## 10. Consolidate/Export Tracks

This is a different feature from rendering. It creates raw audio files from
tracks **without** applying track FX or volume automation.

### How to Access It

- Menu: **File > Consolidate/Export Tracks**

### Key Differences from Render

| Feature | Render | Consolidate/Export |
|---------|--------|--------------------|
| Track FX applied | Yes | No |
| Volume/pan automation | Yes | No |
| Creates stems | Yes | Yes |
| Removes silent sections | No | Optional |
| Updates project references | No | Optional |

### When to Use It

- **Project cleanup:** consolidate dozens of small clips into one file per
  track.
- **Preparing stems without FX** for external mixing (e.g., sending to
  another engineer who wants dry stems).
- **Format standardization:** convert all tracks to the same format.

### Step-by-Step

1. Go to **File > Consolidate/Export Tracks**.
2. The dialog shows options for:
   - Output directory.
   - Output format and bit depth.
   - Whether to ignore silent sections (produces multiple files per track,
     one per non-silent segment).
   - Whether to update the project to reference the new files.
3. Select the tracks to consolidate (or choose "All tracks").
4. Click OK to process.

---

## 11. Common Pitfalls and Troubleshooting

### "I rendered but got only one file"

- **Cause:** Bounds was set to "Entire project" instead of "Project regions."
- **Fix:** Change Bounds to "Project regions" in the Render dialog.

### "All my files are named the same and overwrite each other"

- **Cause:** The filename field does not include `$region` or `$track` tokens.
- **Fix:** Add `$region` to the filename pattern so each region produces a
  uniquely named file.

### "Some regions did not render"

- **Cause 1:** Bounds is set to "Selected regions" but those regions are not
  selected in the Region/Marker Manager.
- **Cause 2:** Source is set to "Region render matrix" but the matrix
  checkboxes are not ticked for those regions.
- **Fix:** Switch to "Project regions" to render all, or check your matrix
  and selection.

### "The rendered files have silence at the start"

- **Cause:** The region starts before the audio item. Regions define the
  exact time span that is rendered.
- **Fix:** Edit the region boundaries (Alt+Shift+R) to match the audio.

### "The rendered files are clipping or distorted"

- **Cause:** Master or track levels are too hot.
- **Fix:** Check levels before rendering. Use the Normalize option in the
  Render dialog to target a specific LUFS level.

### "I cannot find the render queue"

- **Shortcut:** Ctrl+Alt+Q opens the render queue window.
- **Menu:** File > Show render queue (or File > Open render queue, depending
  on REAPER version).

### "My FX are not included in the export"

- **If using Consolidate/Export Tracks:** this feature intentionally excludes
  FX. Use the Render dialog instead.
- **If using the Batch File/Item Converter:** you must explicitly load an FX
  chain in the converter dialog; it does not use track FX automatically.

### "Region names have invalid filename characters"

- REAPER strips characters that are illegal in filenames (like `/`, `\`, `:`,
  `*`, `?`, `"`, `<`, `>`, `|`).
- If your region name is "Impact: Heavy" the colon will be removed or
  replaced.
- Best practice: use only alphanumeric characters, hyphens, and underscores
  in region names.

### "The Region Render Matrix grid is hard to navigate with a screen reader"

- This is a known accessibility challenge. The matrix is a custom grid
  control.
- **Workaround:** Use "Master mix" source with "Project regions" bounds for
  simple batch exports. This avoids the matrix entirely and renders everything
  through the master for each region.
- If you must use the matrix, try NVDA object navigation (NVDA+Numpad
  arrows).

---

## 12. Practical End-to-End Workflows

### Workflow A: Voice-Over Session (Multiple Takes, One File Per Line)

**Scenario:** You have recorded a voice-over session with 50 lines. Each line
is a separate item on the timeline. You need one WAV file per line, named
with the line identifier.

1. **Prepare items:** Edit each item so it starts and ends cleanly (trim
   silence, apply fades). Each item should be one deliverable line.

2. **Name items:** Double-click each item (or press F2) to open Item
   Properties. Set the Take Name to the desired output name (e.g.,
   `VO_Greeting_01`, `VO_Farewell_03`). With many items, consider using
   SWS actions to batch-rename from a list.

3. **Create regions from items:**
   - Select all items: Ctrl+A.
   - Open Actions (F4), search for
     **"Markers/Regions: Insert separate regions for each selected item"**.
   - Run it. Each item now has a region with the item/take name.

4. **Verify regions:** Press Ctrl+Alt+Shift+R to open the Region/Marker
   Manager. Arrow through the list to confirm all regions exist and are
   correctly named. Edit any names as needed.

5. **Open the Render dialog:** File > Render.

6. **Configure:**
   - Source: **Master mix**
   - Bounds: **Project regions**
   - Directory: your delivery folder
   - File name: `$region`
   - Format: WAV, 24-bit, 48000 Hz (or per client spec)
   - Channels: Mono (typical for VO)

7. **Render:** Tab to Render and press Enter.

8. **Result:** 50 individual WAV files in the delivery folder, one per line,
   named exactly as specified.

9. **If also needed as MP3:** After the WAV render, change format to MP3
   320kbps, change directory to an MP3 subfolder, press Ctrl+Alt+Shift+A
   to add to queue. Then press Ctrl+Alt+Q and render the queue.

### Workflow B: Sound Design Library (Multiple Variations, Categorized)

**Scenario:** You have designed 30 sound effects across 5 categories (impacts,
whooshes, risers, drones, UI beeps). Each sound is an item on its own track,
and tracks are named by category. You want files organized in subfolders by
category.

1. **Organize tracks:** Create one track per category:
   - `Impact`
   - `Whoosh`
   - `Riser`
   - `Drone`
   - `UI`

2. **Name items:** Each item's take name should be the specific sound name
   (e.g., `Metal_Hit_Hard_01`).

3. **Create regions from all items:**
   - Select all items (Ctrl+A).
   - Actions > **"Markers/Regions: Insert separate regions for each selected
     item."**

4. **Open Render dialog:** File > Render.

5. **Configure:**
   - Source: **Master mix**
   - Bounds: **Project regions**
   - Directory: `D:\SFX_Library\`
   - File name: `$track/$region`
     (This creates subfolders by track name: `Impact/Metal_Hit_Hard_01.wav`)
   - Format: WAV, 24-bit, 48000 Hz

6. **Render.** Result: files organized as:
   ```
   D:\SFX_Library\Impact\Metal_Hit_Hard_01.wav
   D:\SFX_Library\Impact\Metal_Hit_Soft_01.wav
   D:\SFX_Library\Whoosh\Fast_Whoosh_01.wav
   D:\SFX_Library\Drone\Low_Hum_01.wav
   ...
   ```

7. **Alternative with Region Render Matrix** (if some sounds use layered
   tracks): Set Source to "Region render matrix," open the matrix, and tick
   only the relevant tracks for each region. Use `$region-$track` as the
   filename pattern.

### Workflow C: Game Audio Delivery (Multiple Formats, Strict Naming)

**Scenario:** A game project requires all sounds as both 48kHz WAV and
44.1kHz OGG, with filenames matching a naming convention like
`projectname_categoryname_soundname`.

1. **Set up regions** as in Workflow B.

2. **Name regions** according to the convention:
   `MYGAME_Impact_MetalHitHard01`, etc.

3. **Render WAV:**
   - Source: Master mix. Bounds: Project regions.
   - File name: `$region`. Format: WAV, 24-bit, 48000 Hz.
   - Press **Ctrl+Alt+Shift+A** to add to render queue (do not click Render).

4. **Render OGG:**
   - Change format to OGG Vorbis, quality 6.
   - Change sample rate to 44100 Hz.
   - Change output directory if needed.
   - Press **Ctrl+Alt+Shift+A** to add to render queue.

5. **Process the queue:**
   - Press **Ctrl+Alt+Q** to open the render queue.
   - Tab to "Render all" and press Enter.
   - Both formats are rendered for every region.

---

## 13. Summary of Export Methods

| Method | Best For | Access |
|--------|----------|--------|
| Region rendering | Batch exporting many sections as separate files | File > Render, Bounds = Project regions |
| Region render matrix | Exporting specific track/region combos | File > Render, Source = Region render matrix |
| Render queue | Multiple format/setting combinations | Ctrl+Alt+Shift+A to queue, Ctrl+Alt+Q to process |
| Stem rendering | Separate file per track with FX | File > Render, Source = Stems |
| Batch file/item converter | Quick format conversion, external files | File > Batch file/item converter |
| Consolidate/export tracks | Raw tracks without FX | File > Consolidate/Export Tracks |

---

## Sources

- [Cockos Forums - Region Batch Exporting](https://forum.cockos.com/showthread.php?t=192163)
- [Sound Design Media - Region Rendering Tutorial](https://digital.eca.ed.ac.uk/sounddesignmedia/2017/09/29/tutorial-region-rendering-and-speeding-up-editing-in-reaper/)
- [The REAPER Blog - Region Render Matrix (v6.59)](https://reaper.blog/2022/06/659-update/)
- [Jake Duffie Audio - REAPER Render Queue](https://jakeduffieaudio.com/articles/reaper-renderqueue/)
- [Reaper Accessibility Wiki - Render Dialog](https://reaperaccessibility.com/wiki/The_render_and_Consolidate/Export_Tracks_Dialogs)
- [A Sound Effect - REAPER Sound Design Workflow](https://www.asoundeffect.com/reaper-sound-design-workflow/)
- [REAPER User Guide - Render Dialog](https://www.reaper.fm/userguide.php)
