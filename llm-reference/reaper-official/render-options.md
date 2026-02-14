# REAPER Render Dialog -- Complete Reference

This is a self-contained reference for the REAPER Render to File dialog.
Everything a blind user (NVDA + OSARA) needs to render audio is documented here.

---

## Opening the Render Dialog

| Action | Windows | Mac |
|--------|---------|-----|
| Open Render dialog | Ctrl+Alt+R | Cmd+Opt+R |
| Quick re-render (same settings, new filename) | Alt+R | Opt+R |
| Add current settings to render queue | Ctrl+Alt+Shift+A | Cmd+Opt+Shift+A |
| Open render queue window | Ctrl+Alt+Q | Cmd+Opt+Q |

You can also reach the dialog from **File > Render**.

The dialog is a standard Windows dialog. Tab through the controls. NVDA reads
each control label. The dialog remembers its last-used settings per project.

---

## Dialog Layout (Tab Order for Screen Readers)

When you Tab through the Render dialog, you encounter controls roughly in this
order:

1. **Source** dropdown (what to render)
2. **Bounds** dropdown (time range)
3. **Channels** dropdown (mono / stereo / multichannel)
4. **Sample rate** checkbox and dropdown
5. **Resample mode** dropdown
6. **Tail** checkbox and length field
7. **Output filename** edit field
8. **Directory** (Browse button)
9. **Secondary output format** checkbox
10. **Output format** dropdown and format-specific options
11. **Normalize** checkbox and options
12. **Limit to realtime** checkbox
13. **Render button**, **Add to queue** button, **Cancel** button

Note: The exact control order can vary slightly between REAPER versions.
Use NVDA's object navigation (NVDA+Numpad arrows) if Tab skips a control.

---

## Source (What to Render)

The **Source** dropdown determines what audio content is rendered.

| Source Option | What It Renders |
|---------------|----------------|
| **Master mix** | Final stereo mixdown of all tracks routed to the master bus. This is the default and what you use for a finished mix. |
| **Master mix + stems** | Renders the master mixdown AND each selected track as a separate file. You get both the full mix and individual stems in one pass. |
| **Stems (selected tracks)** | Each selected track renders as its own file. Track FX (insert effects) are included. Sends are NOT included unless you check the option. Useful for delivering stems to a mixing engineer. |
| **Region render matrix** | Renders specific track/region combinations defined in the Region Render Matrix. For advanced batch workflows. Available since REAPER 6.59. |
| **Selected media items** | Renders only the currently selected items. Each item becomes its own file. Items render dry (no track FX, no master FX). |
| **Selected media items via master** | Like above, but routes the selected items through the full signal chain including track FX, sends, and master FX. |

### Stems: Important Details

- Select tracks before opening the Render dialog.
- Track FX are baked into each stem.
- The filename uses `$track` to give each stem the track's name.
- Check **"Add rendered items to new tracks in project"** to create a pseudo-freeze: the rendered stems appear on new tracks.
- If you want stems WITHOUT effects, use File > Consolidate/Export Tracks instead.

---

## Bounds (Time Range)

The **Bounds** dropdown determines the time range that gets rendered.

| Bounds Option | What It Covers |
|---------------|---------------|
| **Entire project** | From the very start of the project to the end of the last media item or time selection, whichever is later. Default. |
| **Time selection** | Only the time range currently selected in the arrange view. Make the selection before opening the dialog. |
| **Loop selection** | Same as time selection when loop points are set. |
| **Project regions** | Each region in the project becomes a separate rendered file. The `$region` wildcard in the filename gives each file the region's name. |
| **Selected regions** | Only regions you have selected in the Region/Marker Manager. |
| **Custom time range** | Manually type start and end times in the dialog. Useful for precise trimming. |

### Region-Based Rendering Workflow

1. Create regions (Shift+R over a time selection) and name them.
2. Open Region/Marker Manager (Alt+Shift+R or View > Region/Marker Manager).
3. In the manager, make sure the regions you want are present.
4. Open Render dialog (Ctrl+Alt+R).
5. Set Bounds to "Project regions" or "Selected regions."
6. Set the filename to include `$region` so each file gets the region name.
7. Render. Each region becomes a separate file.

---

## Output Format

### Format Dropdown

| Format | Key Options |
|--------|-------------|
| **WAV** | Bit depth: 16-bit integer, 24-bit integer, 32-bit floating point, 64-bit floating point. Default is 24-bit. |
| **AIFF** | Bit depth: 16-bit, 24-bit, 32-bit float. Standard Mac interchange format. |
| **FLAC** | Lossless compression. Bit depth up to 24-bit. Compression level 0 (fastest) to 8 (smallest file). |
| **MP3 (LAME)** | Encoding mode: CBR (constant bitrate), VBR (variable bitrate), ABR (average bitrate). Bitrate: 8--320 kbps for CBR. VBR quality: 0 (best) to 9 (worst). Channel mode: stereo, joint stereo, mono. |
| **OGG Vorbis** | VBR, CBR, or ABR. Quality scale from low to high. Good open-source lossy format. |
| **WavPack** | Lossless compression. Supports 16, 24, and 32-bit float. Smaller than WAV, larger than FLAC, faster to encode. |
| **Audio CD Image** | CUE/BIN format for burning CDs. 16-bit 44.1 kHz stereo only. |
| **Video (various codecs)** | For video projects. Codec selection depends on installed encoders. |

### Secondary Output Format

Check the **"Secondary output"** checkbox to render a second copy in a
different format simultaneously. For example, render a 24-bit WAV master and a
320 kbps MP3 in one pass. The secondary output goes to the same directory (or a
subdirectory if you configure the path) and uses the `$format` wildcard to
distinguish filenames if needed.

### WAV Sub-Options

- **Write BWF (Broadcast Wave Format) chunk**: Embeds timestamp and project
  position data. Enable this if your files need to snap to the correct timeline
  position when imported into another DAW. Recommended for post-production.
- **Write WAV64**: Uses the RF64/Wave64 container that supports files larger
  than 4 GB. Enable only if your renders might exceed that size.
- **Do not write WAV header**: Creates raw headerless PCM. Almost never needed.

---

## Sample Rate

- **Checkbox + dropdown**: Check the box to override the project sample rate.
  Dropdown options include standard rates: 22050, 44100, 48000, 88200, 96000,
  176400, 192000 Hz, and others.
- If unchecked, the render uses the project's sample rate.
- Common choices: 44100 Hz for CD/streaming, 48000 Hz for video/broadcast.
- If you render at a different rate than your project, REAPER resamples
  automatically using the Resample Mode setting.

---

## Channels

- **Mono**: Sums to a single channel.
- **Stereo**: Default for most music.
- **Multichannel**: For surround (5.1, 7.1, etc.). The channel count matches
  your master track channel count.

---

## Resample Mode

When files or the project sample rate do not match the render sample rate, or
when playback-rate automation is present, REAPER must resample. This dropdown
controls the algorithm quality.

| Mode | Description |
|------|-------------|
| **Point (Zero Order Hold)** | Nearest-sample. No interpolation. Lowest quality but fastest. Produces aliasing artifacts. Only useful for intentional lo-fi effects. |
| **Linear (First Order)** | Straight-line interpolation between samples. Low quality. Very fast. Slight high-frequency roll-off and aliasing. |
| **Sinc Interpolation, 64 point** | Windowed sinc filter using 64 points on each side of every sample. Good quality. Fast. Suitable for real-time playback. |
| **Sinc Interpolation, 192 point** | 192-point windowed sinc. Very good quality. Lower noise floor and distortion than 64-point. This is REAPER's default for rendering. |
| **Sinc Interpolation, 512 point** | 512-point windowed sinc. Excellent quality. Extremely low noise and distortion. Slower to render. |
| **r8brain** | Third-party high-quality resampling library (by Voxengo). Among the highest quality available. Efficient for offline rendering. Added in later REAPER versions. |

**Recommendation**: Leave it at the default (Sinc 192pt or higher) for
rendering. Only use Point/Linear if you specifically want degraded quality as a
creative effect.

If all your source files already match the render sample rate and you have no
playback-rate automation, the resample mode has no effect.

---

## Normalize

The Normalize section lets REAPER adjust the rendered file's loudness after
rendering. Check the **Normalize** checkbox to enable it.

### Normalize Modes

| Mode | What It Does |
|------|-------------|
| **LUFS-I (Integrated)** | Measures perceived loudness over the entire file using the EBU R128 algorithm. The standard for broadcast and streaming loudness. Set a target like -14 LUFS for Spotify/YouTube, -16 LUFS for Apple, or -23 LUFS for EBU broadcast. |
| **LUFS-M max (Momentary max)** | Normalizes based on the loudest 400 ms window in the file. Prevents momentary peaks from exceeding a threshold. |
| **LUFS-S max (Short-term max)** | Normalizes based on the loudest 3-second window. Prevents short-term loudness spikes. |
| **RMS-I (Integrated RMS)** | Traditional RMS loudness over the whole file. Does not account for human loudness perception the way LUFS does, but useful for legacy workflows. |
| **Peak** | Normalizes to a peak sample level in dBFS. For example, -1 dBFS peak. Does not account for inter-sample peaks. |
| **True Peak** | Normalizes to the estimated true peak after 2x or 4x oversampling. Accounts for inter-sample peaks that occur during D/A conversion. Use this when a delivery spec requires a true-peak ceiling (e.g., -1 dBTP for Apple Music, -2 dBTP for broadcast). |

### True Peak Limiter

When Normalize is set to LUFS-I, you can also specify a **true peak ceiling**.
This means: "normalize to -14 LUFS integrated, but never allow the true peak to
exceed -1 dBTP." This is exactly what streaming platforms require.

### Target Values by Platform

| Platform | LUFS-I Target | True Peak Ceiling |
|----------|--------------|-------------------|
| Spotify | -14 LUFS | -1 dBTP |
| YouTube | -14 LUFS | -1 dBTP |
| Apple Music / iTunes | -16 LUFS | -1 dBTP |
| Amazon Music | -14 LUFS | -2 dBTP |
| EBU R128 Broadcast | -23 LUFS | -1 dBTP |
| Podcast (Apple/Spotify) | -16 LUFS | -1 dBTP |
| Game Audio | Varies | -1 to -3 dBTP |

### Dry Run

REAPER supports a **dry run** render that measures loudness without writing a
file. This lets you preview what the LUFS value would be before committing to a
render. Use this to verify your mix loudness before final export.

### Normalize and Stems

When rendering stems with normalize enabled, each stem is normalized
independently. This is useful when delivering stems that should all sit at
similar loudness levels.

---

## Tail Settings

The **Tail** checkbox and length field add silence after the end of the rendered
region to capture FX tails (reverb decay, delay feedback, etc.).

### How It Works

- Check the **Tail** checkbox.
- Enter a length in **milliseconds** (ms).
- REAPER continues rendering past the end of the bounds by that amount, letting
  reverb and delay tails ring out naturally.
- The default tail length in Preferences > Audio > Rendering is 1000 ms (1
  second). You can override it per-render in the dialog.

### When You Need Tail

- **Reverb on the master bus or individual tracks**: Without a tail, the reverb
  cuts off abruptly at the end of the rendered region.
- **Delay effects with feedback**: Long delay tails need extra time.
- **Synthesizers with long release envelopes**: Pad sounds that ring out after
  note-off.
- **Region-based rendering for sound design**: Each region needs its own tail to
  capture any FX applied to the items within it.

### When You Do NOT Need Tail

- **Rendering a full project with silence at the end**: If your project already
  has empty space after the last sound, the tail is captured naturally.
- **Rendering dry stems (no FX)**: No effects means no tails.

### Recommended Values

| Use Case | Tail Length |
|----------|------------|
| Short reverb / slap delay | 500--1000 ms |
| Medium reverb | 1000--2000 ms |
| Long reverb / ambient effects | 2000--5000 ms |
| Extreme delay feedback | 5000--10000 ms |

### Preferences Default

You can set the global default tail in **Options > Preferences > Audio >
Rendering** under "Tail length when rendering project or stems, or freezing
tracks." This also affects Apply Track FX to Items, Freeze, and similar
operations.

---

## Limit to Realtime

Checking this box forces REAPER to render at 1x playback speed instead of as
fast as possible.

### When You Need This

- **Hardware synths or external gear via ReaInsert**: The audio must play in
  real time to pass through the external hardware.
- **Plugins that behave differently offline**: Some plugins detect offline
  rendering and may produce different results.
- **Tempo-synced effects that misbehave in fast render**: Rare, but possible.

For normal mixing and mastering, leave this unchecked. Offline rendering is
significantly faster.

---

## Wildcard Tokens for Filenames

Type wildcards in the **Output filename** field. REAPER substitutes them with
actual values when rendering. Wildcards start with `$`.

### Project and File Tokens

| Wildcard | Description |
|----------|-------------|
| `$project` | Project filename (without extension). |
| `$author` | Author metadata from the project settings. |
| `$format` | Output format name (e.g. "wav", "mp3"). Useful with secondary output. |
| `$samplerate` | Render sample rate (e.g. "44100"). |
| `$tempo` | Project tempo in BPM. |
| `$timesig` | Project time signature (e.g. "4-4"). |

### Track Tokens

| Wildcard | Description |
|----------|-------------|
| `$track` | Track name. Essential for stem rendering. |
| `$tracknumber` | Track number (position in track list). |
| `$tracknumber[N]` | Track number zero-padded to N digits (e.g. `$tracknumber[00]` gives "01"). |
| `$parenttrack` | Parent folder track name. Useful for nested folder hierarchies. |

### Region and Marker Tokens

| Wildcard | Description |
|----------|-------------|
| `$region` | Region name. Essential for region-based rendering. |
| `$regionnumber` | Region index number. |
| `$regioncount` | Total number of rendered regions. |
| `$marker` | Name of the first marker at or after the rendered region's start. |
| `$marker(name)` | Name of a specific named marker. |
| `$markernumber` | Marker index number. |

### Item and Take Tokens

| Wildcard | Description |
|----------|-------------|
| `$item` | Media item name (for "Selected media items" source). |
| `$itemnumber` | Media item index. |
| `$itemnotes` | Item notes text. |
| `$itemnotes(name)` | Specific named item note. |
| `$take` | Active take name. |

### Numbering and Ordering Tokens

| Wildcard | Description |
|----------|-------------|
| `$filenumber` | Auto-incrementing number across all rendered files (starts at 1). |
| `$filenumber[N]` | Zero-padded file number (e.g. `$filenumber[000]` gives "001"). |
| `$namecount` | Counter for files sharing the same base name (disambiguates duplicates). |
| `$timelineorder` | Number based on timeline position of each rendered file. |
| `$timelineorder[N]` | Zero-padded timeline order. |

### Date and Time Tokens

| Wildcard | Description |
|----------|-------------|
| `$date` | Current date in YYMMDD format. |
| `$year` | Four-digit year (e.g. "2026"). |
| `$month` | Two-digit month. |
| `$day` | Two-digit day. |
| `$hour` | Two-digit hour (24-hour). |
| `$minute` | Two-digit minute. |
| `$second` | Two-digit second. |

### Other Tokens

| Wildcard | Description |
|----------|-------------|
| `$output` | Output number when using secondary output (1 or 2). |
| `$outputnum` | Same as `$output`. |
| `$uniqueid` | Unique hexadecimal identifier. Guarantees no filename collisions. |
| `$lane` | Lane name, when rendering selected tracks with a single playing lane. |
| `$regionpos` | Time position within the current region (for marker-relative naming). |
| `$markerpos` | Time since the last marker. |
| `$bitdepth` | Render bit depth (e.g. "24"). |
| `$channels` | Number of output channels. |

### Padding Syntax

Many numeric wildcards support zero-padding by adding digits in brackets:
- `$tracknumber[00]` pads to 2 digits: 01, 02, ... 99
- `$filenumber[000]` pads to 3 digits: 001, 002, ... 999
- `$regionnumber[0000]` pads to 4 digits: 0001, 0002, ...

### Subdirectories in Filenames

You can use forward slashes or backslashes in the filename field to create
subdirectories automatically:
- `$track/$region` creates a subfolder per track with region-named files inside.
- `stems/$track` puts all stems in a "stems" subfolder.

---

## Practical Wildcard Examples

### Simple Mixdown

Filename: `$project`

Result: `My Song.wav`

### Dated Mixdown with Version

Filename: `$project_$year-$month-$day`

Result: `My Song_2026-02-14.wav`

### Stems into Subfolder

Filename: `stems/$track`

Result: `stems/Drums.wav`, `stems/Bass.wav`, `stems/Vocals.wav`

### Stems with Track Numbers

Filename: `$tracknumber[00]_$track`

Result: `01_Drums.wav`, `02_Bass.wav`, `03_Vocals.wav`

### Region Rendering for Sound Design

Filename: `$project/$region`

Result: `Explosion_Lib/Explosion_Close.wav`, `Explosion_Lib/Explosion_Distant.wav`

### Region + Track Stems

Filename: `$region/$track`

Result: `Verse 1/Drums.wav`, `Verse 1/Bass.wav`, `Chorus/Drums.wav`, etc.

### Numbered Region Exports for Game Audio

Filename: `$project_$regionnumber[000]_$region`

Result: `Footsteps_001_Concrete_Walk.wav`, `Footsteps_002_Concrete_Run.wav`

### Master + Secondary Format

Filename: `$project_$format`

Result: `My Song_wav.wav` and `My Song_mp3.mp3`

---

## Step-by-Step: Render a Simple Project to WAV

1. Finish your mix. Play it back and confirm levels are good.
2. Press **Ctrl+Alt+R** to open the Render dialog.
3. Tab to **Source**. It should say "Master mix." If not, arrow to select it.
4. Tab to **Bounds**. Select "Entire project" (default).
5. Tab to **Channels**. Select "Stereo."
6. Tab to **Sample rate**. Check the checkbox and select 44100 (for CD/streaming)
   or 48000 (for video).
7. Tab to the **filename** field. Type your desired name, or use `$project` to
   auto-use the project name.
8. Tab to the **Directory / Browse** button. Press Enter and navigate to your
   desired output folder. Press Enter to confirm.
9. Tab to the **Output format** dropdown. Select "WAV."
10. Tab to bit depth options. Select "24 bit PCM" (recommended) or "16 bit PCM"
    (for CD).
11. Optionally check **Write BWF chunk** if you need timeline position data.
12. Tab past any other options you do not need.
13. Tab to the **Render** button and press Enter.
14. REAPER renders and opens a confirmation dialog. The rendered file plays back
    automatically if that option is enabled.

---

## Step-by-Step: Render to MP3

1. Press **Ctrl+Alt+R** to open the Render dialog.
2. Set Source to "Master mix" and Bounds to "Entire project."
3. Set sample rate to 44100.
4. Tab to **Output format** and select "MP3 (encoder by LAME project)."
5. In the MP3 options:
   - **Mode**: CBR (constant bitrate) is simplest. VBR gives better quality per
     file size.
   - **Bitrate**: 320 kbps for highest quality CBR. 192 kbps is acceptable. For
     VBR, quality 0--2 is best.
   - **Channel mode**: "Joint stereo" is standard and recommended.
6. Set filename (e.g. `$project`).
7. Browse to your output folder.
8. Tab to **Render** and press Enter.

---

## Step-by-Step: Render Stems

1. In the arrange view, **select the tracks** you want as stems. Click each
   track header, or use Ctrl+Click to add tracks to the selection. With OSARA,
   navigate to each track and use the track selection shortcuts.
2. Press **Ctrl+Alt+R** to open the Render dialog.
3. Tab to **Source** and select **"Stems (selected tracks)"**.
   - If you also want a full mixdown, select "Master mix + stems" instead.
4. Tab to **Bounds** and select "Entire project" (or "Time selection" if you
   only want a portion).
5. Set sample rate and bit depth as desired.
6. Tab to the **filename** field. Type: `$track`
   - This names each file after its track.
   - For numbered stems: `$tracknumber[00]_$track`
7. Browse to your output folder. Consider creating a "stems" subfolder first,
   or use `stems/$track` in the filename.
8. Set Output format to WAV 24-bit (standard for stems).
9. Tab to **Render** and press Enter.
10. REAPER renders each selected track as a separate file.

---

## Step-by-Step: Render Regions as Separate Files

This is the standard workflow for sound design, voice over, and game audio batch
export.

1. **Create regions** over each section you want to export:
   - Make a time selection over the first section.
   - Press **Shift+R** to create a region. Name it (this becomes the filename).
   - Repeat for all sections.
   - Alternatively, select all items and run the action "Marker: insert separate
     regions for each selected items" from the Action List.
2. **Verify regions** in the Region/Marker Manager (View > Region/Marker
   Manager, or Alt+Shift+R).
3. Press **Ctrl+Alt+R** to open the Render dialog.
4. Tab to **Source** and select "Master mix."
5. Tab to **Bounds** and select **"Project regions"** (all regions) or
   **"Selected regions"** (only chosen ones).
6. Tab to the **filename** field and type: `$region`
   - Each file gets the region's name.
   - For numbered files: `$regionnumber[00]_$region`
7. Set Output format, sample rate, and bit depth as desired.
8. If your tracks have reverb or delay, check **Tail** and set an appropriate
   length (e.g. 1000 ms).
9. Tab to **Render** and press Enter.
10. Each region renders as a separate file.

---

## Step-by-Step: Use the Render Queue

The render queue lets you batch multiple render jobs with different settings.

1. Press **Ctrl+Alt+R** to open the Render dialog.
2. Configure your first render job (source, bounds, format, filename, folder).
3. Instead of clicking Render, press **Ctrl+Alt+Shift+A** (or Tab to the
   "Add to render queue" button and press Enter).
4. The settings are saved to the queue.
5. Change the settings for your next job. For example:
   - Change format from WAV to MP3.
   - Change bounds from "Entire project" to "Project regions."
   - Change the output folder.
6. Press **Ctrl+Alt+Shift+A** again to add this second job.
7. Repeat for as many jobs as needed.
8. Press **Ctrl+Alt+Q** to open the Render Queue window.
9. The queue lists all jobs. You can remove or reorder items.
10. Click **Render All** (or Tab to the button and press Enter).
11. REAPER processes every job in sequence.

### Queue Tips

- Each queue item is independent: different formats, different folders,
  different source tracks, different bounds.
- The queue persists until you clear it.
- Use the queue when you need to render WAV + MP3 + FLAC of the same project,
  or render stems in one pass and a mixdown in another.
- You can add jobs from different projects to the same queue by opening each
  project and adding to queue.

---

## Region Render Matrix

Available since REAPER 6.59, the Region Render Matrix lets you define which
tracks render for which regions. This is powerful for game audio, where
different regions might need different track combinations.

### Access

1. Open the Region/Marker Manager (View > Region/Marker Manager).
2. The matrix shows regions as rows and tracks as columns.
3. Check the intersections to define which tracks render for each region.
4. In the Render dialog, set Source to **"Region render matrix"** and Bounds
   to a region option.

### Use Case Example

You have 10 sound effect regions and 3 microphone tracks (close, mid, far). You
can render each region through each microphone track separately, getting 30
files total, all named automatically with `$region_$track`.

---

## Consolidate/Export Tracks (Separate Feature)

This is NOT the Render dialog but a related export tool. Access via **File >
Consolidate/Export Tracks**.

### Key Differences from Render

- Creates one file per track from the source media or active take.
- **Excludes** track effects and volume/pan automation.
- Can ignore silent sections, creating separate files for each non-silent
  portion.
- Can update the project to reference the consolidated files.

### When to Use

- Project cleanup: replace scattered source files with single consolidated
  files per track.
- Delivering raw stems WITHOUT effects to another engineer.
- Converting a multi-format project to a single standardized format.

---

## Tips for Screen Reader Users (NVDA + OSARA)

- **The filename field** is a standard edit box. NVDA reads it normally. Type
  wildcards directly.
- **Dropdown controls** (Source, Bounds, Format) respond to Up/Down arrows.
  NVDA announces the current selection.
- **Checkboxes** (Normalize, Tail, BWF, etc.) toggle with Space. NVDA
  announces checked/unchecked state.
- **The Browse button** opens a standard folder picker. Navigate as usual.
- **After rendering**, REAPER may open the output folder or play back the file
  depending on your preferences. You can configure this in Options >
  Preferences > Audio > Rendering.
- **Quick re-render (Alt+R)** opens a small dialog where you can change only the
  filename. All other settings carry over from the last render. This is very
  fast for iterative workflows.
- If a control is not reading properly, try NVDA+Numpad5 to read the current
  object, or NVDA+Tab to read the focused control.

---

## Keyboard Shortcuts Summary

| Action | Windows | Mac |
|--------|---------|-----|
| Open Render dialog | Ctrl+Alt+R | Cmd+Opt+R |
| Quick re-render | Alt+R | Opt+R |
| Add to render queue | Ctrl+Alt+Shift+A | Cmd+Opt+Shift+A |
| Open render queue | Ctrl+Alt+Q | Cmd+Opt+Q |
| Batch file/item converter | Ctrl+Shift+F | Cmd+Shift+F |
| Create region from time selection | Shift+R | Shift+R |
| Open Region/Marker Manager | Alt+Shift+R | Alt+Shift+R |
| Navigate to next region | Alt+. (period) | Alt+. |
| Navigate to previous region | Alt+, (comma) | Alt+, |

---

## Common Render Presets / Recipes

### CD-Quality Master

- Source: Master mix
- Format: WAV, 16-bit PCM
- Sample rate: 44100 Hz
- Normalize: off (master should already be at final level)

### High-Quality Archive Master

- Source: Master mix
- Format: WAV, 32-bit float
- Sample rate: 48000 Hz or project rate
- Normalize: off

### Streaming-Ready Master (Spotify / YouTube)

- Source: Master mix
- Format: WAV, 24-bit (the distributor will transcode)
- Sample rate: 44100 Hz
- Normalize: LUFS-I at -14 LUFS, True Peak ceiling -1 dBTP

### Podcast Episode

- Source: Master mix
- Format: MP3, CBR 128 kbps, Joint Stereo (or Mono at 96 kbps)
- Sample rate: 44100 Hz
- Normalize: LUFS-I at -16 LUFS, True Peak ceiling -1 dBTP

### Stems for Mixing Engineer

- Source: Stems (selected tracks)
- Format: WAV, 24-bit
- Sample rate: project rate (do not resample)
- Filename: `$tracknumber[00]_$track`
- Normalize: off (let the engineer control levels)

### Sound Design Batch Export

- Source: Master mix
- Bounds: Project regions
- Format: WAV, 24-bit (or 16-bit per client spec)
- Sample rate: 48000 Hz
- Filename: `$region`
- Tail: 1000--2000 ms (if FX are present)

### Game Audio One-Shots

- Source: Selected media items
- Format: WAV, 16-bit PCM
- Sample rate: 48000 Hz (or per engine spec)
- Filename: `$item`
- Normalize: Peak at -1 dBFS (or per project spec)

---

## Sources

- [CockosWiki -- Render Documentation](https://wiki.cockos.com/wiki/index.php/Render)
- [Reaper Accessibility Wiki -- The Render and Consolidate/Export Tracks Dialogs](https://reaperaccessibility.com/wiki/The_render_and_Consolidate/Export_Tracks_Dialogs)
- [Cockos Forums -- Render Options Discussion](https://forums.cockos.com/showthread.php?t=144252)
- [The REAPER Blog -- REAPER 5.979 Update (wildcards)](https://reaper.blog/2019/06/reaper-5979-update/)
- [The REAPER Blog -- REAPER 6.30 Update (render normalizing)](https://reaper.blog/2021/07/630-update/)
- [The REAPER Blog -- REAPER 6.59 Update (region render matrix)](https://reaper.blog/2022/06/659-update/)
- [Cockos Forums -- Wildcard Reference Thread](https://forum.cockos.com/showthread.php?t=231329)
- [Cockos Forums -- User Guide Wildcard List Request](https://forums.cockos.com/showthread.php?p=2893075)
- [Marco Zoppi -- File Batch Converter Wildcards Explained](https://mz2250.com/2021/01/26/file-batch-converter-reaper-wild-cards-explained/)
