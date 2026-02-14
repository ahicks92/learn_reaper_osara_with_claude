# Reaper + OSARA: Audio Editing Workflows for Sound Design

This tutorial assumes you have Reaper with OSARA installed and are using the OSARA key
map. All shortcuts listed here are from the OSARA key map. If a shortcut doesn't work,
press F12 to enter Shortcut Help mode (press any key to hear what it does without
executing it), then F12 again to leave.

You should also have the SWS/S&M extension installed. Many of the best workflow
shortcuts come from SWS. If you don't have it, grab it from https://www.sws-extension.org/

Throughout this guide, "cursor" means the edit cursor, not a mouse pointer.

---

## Part 0: Essential Orientation

Before diving into editing, here are the keys you'll use constantly:

### Moving Around

| Action | Key |
|---|---|
| Move cursor left/right one pixel | Left / Right arrow |
| Move one measure forward/back | PageDown / PageUp |
| Move one beat forward/back | Ctrl+PageDown / Ctrl+PageUp |
| Move to grid division | Alt+Shift+Right / Alt+Shift+Left |
| Go to start/end of project | Ctrl+Home / Ctrl+End |
| Go to start of current measure | Alt+Home |
| Move to next/prev zero crossing | Z / Shift+Z |

### Items (Audio Clips)

| Action | Key |
|---|---|
| Move to next/prev item | Ctrl+Right / Ctrl+Left |
| Move cursor to start of item | Ctrl+Shift+, |
| Move cursor to end of item | Ctrl+Shift+. |
| Play/Stop | Space |
| Play/Pause (cursor stays) | Ctrl+Space |

### Undo/Redo

| Action | Key |
|---|---|
| Undo | Ctrl+Z |
| Redo | Ctrl+Shift+Z |

### Getting Help

| Action | Key |
|---|---|
| Shortcut Help (toggle) | F12 |
| Actions list (search any action) | F4 |
| Report current position | (automatic with movement) |
| Report peak level ch 1/2 | J / K |

---

## Part 1: Splitting a Sound Out

**Goal:** You have a long audio file. You want to extract a specific portion of it.

### Method A: Time Selection + Trim (fastest for known boundaries)

This is the fastest approach when you can hear where the sound starts and ends.

1. **Insert your audio file** into the project:
   - Press Ctrl+I or Insert to open the Insert Media dialog.
   - Browse to and select your file, press Enter.
   - The file appears as an item on a track.

2. **Play and locate the start of the sound you want:**
   - Press Space to play. Listen for the start of the portion you want.
   - Press Ctrl+Space to pause (this leaves the cursor at the current playback
     position, unlike Space which returns to where you started).
   - Fine-tune with Left/Right arrows (pixel-level), or Alt+Shift+Left/Right
     (grid-level).

3. **Mark the start of your selection:**
   - Press `[` (left bracket) to set the time selection start point.

4. **Locate the end of the sound you want:**
   - Press Space to play again from the current position. Listen for the end.
   - Pause with Ctrl+Space.
   - Fine-tune position.

5. **Mark the end of your selection:**
   - Press `]` (right bracket) to set the time selection end point.

6. **Audition your selection** to make sure it sounds right:
   - Press Home to jump to the start of your time selection.
   - Press Ctrl+R to enable repeat/loop mode.
   - Press Space to play. The selection will loop so you can evaluate it.
   - Adjust the boundaries if needed:
     - Ctrl+[ / Ctrl+] nudge the left edge left/right.
     - Alt+[ / Alt+] nudge the right edge left/right.
   - Press Ctrl+R again to disable repeat when done.

7. **Trim the item to your selection:**
   - Press Ctrl+Shift+T to trim the selected item to the time selection.
   - Everything outside your selection is now gone from the item.

8. **Export it** (see Part 5 for detailed render workflows).

### Method B: Split at Cursor (surgical approach)

Use this when you want to split interactively.

1. Navigate to the point where you want the sound to begin.
   - Tip: Use Z to jump to the next zero crossing. This prevents clicks at the
     split point.

2. Press S to split at the cursor.
   - This creates two items. OSARA will report the split.

3. Navigate to where you want the sound to end:
   - Move the cursor to the end point.
   - Press Z to snap to zero crossing.

4. Press S again to split.
   - You now have three items: before, the part you want, and after.

5. Navigate to the items you don't want:
   - Ctrl+Left / Ctrl+Right to move between items.
   - Press Delete to remove unwanted items.

### Method C: Select-and-Split (OSARA custom action)

OSARA provides the A key which does "Select and split item under edit or play
cursor." This is a combo action that:
- Selects the item under the cursor
- Splits it at the cursor position

This is handy because it ensures you're working on the right item before splitting.

### Method D: Dynamic Split (automatic transient-based splitting)

If you have a file with multiple distinct sounds (like a drum sample pack or a
field recording with distinct events):

1. Select the item (Ctrl+Right/Left to navigate to it).
2. Press D to open the Dynamic Split dialog.
3. Configure the transient detection:
   - Adjust sensitivity with Alt+Shift+PageUp/PageDown
   - Adjust threshold with Ctrl+Shift+PageUp/PageDown
4. This will automatically split the item at detected transients.

### Tips for Clean Splits

- **Zero crossings matter.** A split at a non-zero crossing creates an audible
  click. Use Z and Shift+Z to jump to zero crossings before splitting.
- **Alt+Z** splits at the previous zero crossing directly (combining the
  navigation and split into one step).
- If you accidentally split, Ctrl+H heals (rejoins) splits.

---

## Part 2: Making a Sound Loop Cleanly

**Goal:** Take a sound and make it loop seamlessly, with no click or discontinuity
at the loop point.

### Understanding the Approach

A clean loop requires that the waveform at the end of the loop connects smoothly
to the waveform at the beginning. There are two main strategies:

1. **Zero-crossing matching:** Find points where the wave crosses zero at both the
   start and end, and trim to those points. Works for simple, periodic sounds.
2. **Crossfade looping:** Overlap the end with the beginning and crossfade between
   them. Works for everything, including complex textures and noise.

### Method A: Zero-Crossing Loop (for periodic/tonal sounds)

If your sound has a clear pitch (a synth pad, a sustained note, etc.), you can
often find zero crossings that line up well.

1. Navigate to the item start: Ctrl+Shift+,
2. Press Z to jump to the first zero crossing.
3. Press `[` to set time selection start.
4. Navigate toward the end of the region you want to loop.
5. Press Z repeatedly to land on zero crossings. Play (Space) after each to
   check if the loop sounds clean.
6. Press `]` to set time selection end.
7. Enable repeat: Ctrl+R
8. Press Home to go to selection start, then Space to play.
9. Listen for clicks at the loop boundary. Adjust with Z/Shift+Z and re-set
   `]` until it sounds clean.
10. When satisfied, press Ctrl+Shift+T to trim the item to the selection.

### Method B: Crossfade Loop (works for anything)

This is the more robust method and the one you'll use most often for textures,
ambiences, and anything non-periodic.

1. **Enable auto-crossfade:** Press Alt+Shift+X to toggle auto-crossfade on.

2. **Set up the source item:**
   - Have your audio item on a track.
   - Navigate to it with Ctrl+Right/Left.

3. **Decide on a loop region.** Play through and find a good section. Set a time
   selection with `[` and `]`, then trim with Ctrl+Shift+T.

4. **Duplicate the item:** Press Ctrl+D to duplicate. The duplicate appears right
   after the original.

5. **Create the crossfade overlap:**
   - Navigate to the second (duplicated) item: Ctrl+Right.
   - Move it left so it overlaps with the end of the first item:
     Press `,` (comma) repeatedly, or Alt+Shift+, for grid-sized moves.
   - With auto-crossfade on, the overlapping region automatically gets a
     crossfade applied.

6. **Audition the transition:**
   - Navigate to near the overlap point.
   - Press Space to play through it. Listen for smoothness.
   - Adjust the overlap amount if needed (move the second item with , and .).

7. **Glue the result:** Press Ctrl+U to glue the two items into one consolidated
   audio file. This renders the crossfade into the actual audio.

8. The resulting file is your loop-ready sound. The crossfaded region serves as
   the seamless transition point.

### Method C: Copy Loop of Selected Area (built-in action)

Reaper has a dedicated action for this:

1. Select the item.
2. Set a time selection over the area you want to loop (using `[` and `]`).
3. Press Ctrl+Win+L -- this is "Copy loop of selected area of audio items."
4. This creates a new item that's designed to loop cleanly from the selected area.

### Verifying Your Loop

After creating your loop:

1. Select the item.
2. Press Ctrl+R to enable repeat.
3. Set loop points around the item:
   - Ctrl+Shift+, to go to item start, then Alt+Shift+[ to set loop start.
   - Ctrl+Shift+. to go to item end, then Alt+Shift+] to set loop end.
4. Press Space to play. The loop will repeat. Listen for any click or
   discontinuity at the loop point.
5. Navigate to the loop boundary (Alt+Shift+End goes to end of loop) and
   listen carefully.

---

## Part 3: Changing Duration Without Changing Pitch (Time Stretching)

**Goal:** Make a sound longer or shorter while keeping its pitch the same.

### Setting Up Preserve Pitch

Before time-stretching, you need to ensure "Preserve pitch" is enabled on the
item, and that you're using a good stretch algorithm.

1. Select the item (Ctrl+Right/Left to navigate to it).
2. Press Shift+F2 to open Item Properties.
3. Tab through the dialog. Find and enable "Preserve pitch when changing rate."
4. Find the stretch algorithm selector. Choose one of:
   - **elastique Pro** -- Best general-purpose option. Handles polyphonic material
     (chords, complex sounds, ambiences) well.
   - **elastique Soloist** -- Better for monophonic material (solo voice, single
     instrument).
   - **elastique Efficient** -- Lower CPU, slightly lower quality.
5. Press Enter or OK to close the dialog.

Alternatively, you can set the default stretch mode for new items in
Preferences (Ctrl+P) under Media > Item defaults.

### Method A: Rate Shortcuts (interactive, by ear)

With preserve-pitch enabled, changing the item rate stretches time without
affecting pitch:

| Action | Key | Amount |
|---|---|---|
| Slow down (lengthen) ~0.6% | Shift+1 | 10 cents |
| Speed up (shorten) ~0.6% | Shift+2 | 10 cents |
| Reset rate to 1.0 | Ctrl+Alt+Backspace | -- |

These are small increments. Hold or press repeatedly to gradually stretch.
Play with Space to audition as you go.

**Important:** Shift+3 through Shift+6 also change rate but they CLEAR the
preserve-pitch flag. Avoid these if you want to keep pitch constant. Stick to
Shift+1 and Shift+2 which preserve whatever pitch setting you have.

### Method B: SWS Fine Time Stretch (more precise)

| Action | Key |
|---|---|
| Time compress selected items (fine) | Ctrl+Alt+- |
| Time stretch selected items (fine) | Ctrl+Alt+= |

These SWS actions give you fine-grained control over time stretching.

### Method C: Item Properties Dialog (exact values)

If you need an exact duration or rate:

1. Select the item.
2. Press Shift+F2 to open Item Properties.
3. Tab to the Rate field. Enter an exact value:
   - Rate 0.5 = half speed (double length)
   - Rate 2.0 = double speed (half length)
   - Rate 0.75 = 75% speed (4/3 length)
4. Make sure "Preserve pitch" is checked.
5. Press Enter.

### Method D: Stretch Markers (stretch specific segments)

Stretch markers let you stretch different parts of an item by different amounts.
For example, you could stretch only the attack or only the tail.

1. Navigate to the point in the item where you want a stretch boundary.
2. Open the Actions list (F4) and search for "Add stretch marker" -- or use the
   custom OSARA action if available. The default Reaper action is to add a
   stretch marker at the cursor.
3. Navigate stretch markers with Ctrl+' (next) and Ctrl+; (previous).
4. Move a stretch marker to a new position:
   - Navigate to the stretch marker with Ctrl+' or Ctrl+;
   - Move the cursor to the desired new position.
   - Press Ctrl+Alt+M to move the stretch marker to the cursor.
5. The segments between stretch markers will be independently time-stretched.

### Method E: Pitch-Independent Shortcuts (for reference)

If you want to change pitch WITHOUT changing duration (the inverse operation):

| Action | Key |
|---|---|
| Pitch down one cent | Shift+7 |
| Pitch up one cent | Shift+8 |
| Pitch down one semitone | Shift+9 |
| Pitch up one semitone | Shift+0 |
| Reset pitch | Ctrl+Backspace |

These work independently of rate changes when preserve-pitch is on.

### After Stretching: Glue It

Once you've stretched an item and are happy with the result, press Ctrl+U to
glue. This renders the stretched audio into a new file at the stretched length,
which is cleaner for export and further editing.

---

## Part 4: Fast Auditioning of Large Sound Libraries

**Goal:** You have the Sonniss GDC bundles (thousands of files across hundreds of
folders) or Zapsplat downloads. You want to quickly browse, audition, and pull
sounds into your project without tedium.

### The Media Explorer

The Media Explorer is your primary tool. It's a file browser built into Reaper
that can preview sounds without inserting them into the project.

**Open it:** Ctrl+Alt+X (or from the View menu).

**Critical first step -- undock it:** Press Shift+D once to remove it from the
Docker. The OSARA readme specifically notes: "For best screen reader accessibility,
you should run this action once to remove Media Explorer from the Docker." As a
standalone window it's much more accessible.

**Switching focus between Media Explorer and the main window:** OSARA does not
provide a "cycle panels" shortcut (F6 is used for Toggle Solo). Since the Media
Explorer is undocked as its own window, use **Alt+Tab** to switch between it and
the main Reaper arrange window. This is the most reliable method with a screen
reader. Ctrl+Alt+X opens and focuses the Media Explorer; if it's already open
you may need to close and reopen it (press twice) to force focus. To return to
the main window from Media Explorer, Alt+Tab or Escape may work.

### Media Explorer Key Shortcuts

| Action | Key |
|---|---|
| Play/Stop preview | Space |
| Toggle autoplay | Alt+A |
| Toggle repeat preview | Ctrl+R |
| Preserve pitch when tempo-matching | Alt+P |
| Toggle tempo match | Alt+T |
| Tempo match /2 | Alt+/ |
| Tempo match x2 | Alt+2 |
| Preview volume up 1 dB | Alt+Shift+Up |
| Preview volume down 1 dB | Alt+Shift+Down |
| Reset pitch | Ctrl+Backspace |
| Toggle start on bar | Alt+S |
| Dock/undock | Shift+D |
| Browser shortcut 1-10 | Ctrl+1 through Ctrl+0 |

### The Speed Auditioning Workflow

1. **Open Media Explorer** with Ctrl+Alt+X.

2. **Navigate to your sound library root folder** using the file browser area.
   Use arrow keys to navigate directories (Left to go up, Right or Enter to
   open a folder).

3. **Save browser shortcuts** for your most-used library folders:
   - Navigate to a folder (e.g., your Sonniss GDC 2023 folder).
   - In the Actions list (or via the Media Explorer context menu), you can
     assign Ctrl+1 through Ctrl+0 as browser shortcuts to jump directly to
     saved folders.
   - This means Ctrl+1 could go straight to Sonniss GDC, Ctrl+2 to Zapsplat
     downloads, etc.

4. **Enable autoplay** with Alt+A. This is the single biggest speed improvement.
   Now every time you arrow to a new file, it immediately starts playing.

5. **Browse with Up/Down arrows.** You'll hear each sound as you land on it.
   Move quickly -- you can arrow through dozens of sounds in seconds.

6. **When you find something you want:**
   - To insert on the currently selected track: use the insert action (check
     your key map -- often Enter or a custom shortcut).
   - The file gets inserted at the edit cursor position on the selected track.

7. **Keep browsing.** The Media Explorer stays open. You don't need to close it
   or switch windows. Just keep arrowing and inserting.

### Project Template for Sound Design Work

Rather than creating a new project for each editing session, set up a reusable
template:

1. Create a new project (Ctrl+N).
2. Set up a few tracks:
   - Track 1: "Source" -- where you insert raw sounds
   - Track 2: "Edit" -- where you move edited sounds
   - Track 3: "Render" -- final versions ready for export
3. Add any FX you commonly use (EQ, normalization, etc.) to the tracks.
4. Set your preferred sample rate and bit depth in Project Settings (Alt+Enter).
5. Save as a project template: File > Project Templates > Save project as template.

Now every time you start work, load this template. Your tracks, FX, and settings
are already there.

### Using Tabs to Work on Multiple Sounds

Reaper supports project tabs, so you can have multiple projects open at once:

| Action | Key |
|---|---|
| New project tab | Alt+Shift+N |
| Next project tab | Ctrl+Tab |
| Previous project tab | Ctrl+Shift+Tab |
| Close current tab | Ctrl+F4 |

You could have one tab with your Media Explorer open for browsing, and quickly
open new tabs for individual editing tasks.

But even better: just work in a single project. There's no need to make a new
project for each sound. See Part 5.

---

## Part 5: Getting Edited Sounds to Disk Quickly

**Goal:** Export your edited sounds as files without ceremony. You want to go from
"done editing" to "file on disk" as fast as possible.

### Method A: Region-Based Batch Render (best for multiple sounds)

This is the power-user workflow. You edit multiple sounds in a single project,
mark each one with a region, and render them all at once.

1. **Edit your sounds** in the project. Put each sound as a separate item
   (they can all be on the same track, or on different tracks).

2. **Create a region around each sound:**
   - Navigate to the first item: Ctrl+Right/Left.
   - Go to item start: Ctrl+Shift+,
   - Press `[` to set time selection start.
   - Go to item end: Ctrl+Shift+.
   - Press `]` to set time selection end.
   - Press Shift+R to insert a region from the time selection.
   - Name the region (Reaper will prompt you). This name becomes the filename.
   - Repeat for each sound.

3. **Open the Render dialog:** Ctrl+Alt+R.

4. **Configure render settings** (Tab through the dialog):
   - **Source:** Set to "Selected regions" (or use the Bounds dropdown).
   - **Output directory:** Set to your desired export folder.
   - **Filename:** Use `$region` as the wildcard. This names each file after
     its region.
   - **Format:** WAV is typical for sound design (24-bit, your project sample
     rate). Or choose whatever format you need.

5. **Render.** Each region becomes a separate file in your output folder.

6. **For subsequent renders** in the same session, just press Alt+R to render
   with the most recent settings, skipping the dialog entirely.

### Method B: Render Selected Items (quick, no regions needed)

If you just want to export specific items without setting up regions:

1. Select the items you want to export (Ctrl+Right/Left to navigate, then use
   Shift+Space for noncontiguous selection if needed).
2. Press Ctrl+Alt+R to open the Render dialog.
3. Set Source to "Selected media items."
4. Set the filename to use `$item` wildcard (names files after item names).
5. Render.

To name your items before export, select an item and press F2 to open the item
name dialog.

### Method C: Glue + Copy the File (simplest for one-offs)

If you just need one file quickly:

1. Select your edited item.
2. Press Ctrl+U to glue. This renders all edits, FX, stretching, etc. into a
   new audio file on disk.
3. The new file is in your project's media folder. You can find it by pressing
   Shift+F2 (Item Properties) and noting the source file path.

### Method D: Batch File/Item Converter

For processing multiple files with FX chains and exporting them:

1. Press Ctrl+Shift+F to open the Batch File/Item Converter.
2. Add files or use selected items.
3. Set output directory and format.
4. Optionally apply an FX chain.
5. Convert all.

### Render Queue for Big Jobs

If you have many items to render and want to queue them:

1. Set up a render in Ctrl+Alt+R.
2. Instead of clicking Render, add to the render queue.
3. Open the queue with Ctrl+Alt+Q.
4. Add more render jobs.
5. Process the entire queue at once.

### Speed Tips for Export

- **Name your items.** Before you start editing, press F2 on each item and give
  it a name. Then you can use `$item` in the render filename and everything is
  auto-named.
- **Use Alt+R** for repeat renders with the same settings. No dialog.
- **Save render presets** in the Render dialog. You can have presets for "WAV
  24-bit 48k" and "MP3 320k" and switch between them instantly.
- **Put your output folder on an SSD** for faster writes on large batches.

---

## Part 6: Putting It All Together -- A Complete Workflow

Here's a start-to-finish example: extracting, editing, and exporting a sound
effect from a Sonniss GDC bundle.

### Step 1: Open your template project

Load your sound design template (or just open Reaper; a default empty project
works fine).

### Step 2: Find the sound

1. Press Ctrl+Alt+X to open Media Explorer.
2. Press Shift+D if it's docked (undock it for accessibility).
3. Navigate to your Sonniss GDC folder.
4. Press Alt+A to enable autoplay.
5. Arrow through files. Each one plays as you land on it.
6. Found something promising? Press Enter or your insert key to drop it on a
   track.

### Step 3: Extract the portion you want

1. Press Ctrl+Right to navigate to the item you just inserted.
2. Play with Space, pause with Ctrl+Space at the start of the interesting part.
3. Press `[` to mark selection start.
4. Play to the end of the interesting part, pause with Ctrl+Space.
5. Press `]` to mark selection end.
6. Press Ctrl+Shift+T to trim to selection.

### Step 4: Clean up the edges

1. Navigate to item start: Ctrl+Shift+,
2. Press Z to jump to nearest zero crossing.
3. Press Win+Shift+, to trim left edge to cursor.
4. Navigate to item end: Ctrl+Shift+.
5. Press Shift+Z to jump to previous zero crossing.
6. Press Win+Shift+. to trim right edge to cursor.

### Step 5: Time-stretch if needed

1. Select the item.
2. Press Shift+F2, enable "Preserve pitch," set algorithm to elastique Pro.
3. Press Enter to close dialog.
4. Use Shift+1 / Shift+2 to slow down / speed up.
5. Play to check. Repeat until the duration feels right.

### Step 6: Apply any processing

- Add FX to the track: press F (or open the FX chain from the track context
  menu).
- Use P to access FX parameters accessibly via OSARA.
- Common processing: EQ, normalize (Ctrl+Shift+N), fade in/out
  (Ctrl+Alt+I for fade in to cursor, Ctrl+Alt+O for fade out from cursor).

### Step 7: Make it loop (if needed)

Follow the crossfade loop method from Part 2.

### Step 8: Export

1. Press F2 to name the item something descriptive.
2. Navigate to item start, press `[`. Navigate to item end, press `]`.
3. Press Shift+R to create a region. Name it.
4. Press Ctrl+Alt+R, set Source to regions, output folder, `$region` filename.
5. Render.
6. Your file is on disk. Move on to the next sound.

### Step 9: Repeat without a new project

Don't close the project. Just:
- Delete the old items (select, press Delete).
- Go back to Media Explorer (Ctrl+Alt+X) and browse for the next sound.
- Insert it and repeat from Step 3.

Or even better, don't delete anything. Just keep adding sounds on new tracks or
later in the timeline. Mark each with a region. At the end of your session, batch
render all regions at once. This is the fastest workflow for processing many sounds.

---

## Quick Reference Card

### Splitting
| Action | Key |
|---|---|
| Split at cursor | S |
| Select and split at cursor | A |
| Split at time selection | Shift+S |
| Split at previous zero crossing | Alt+Z |
| Heal split | Ctrl+H |
| Trim to time selection | Ctrl+Shift+T |
| Trim left edge to cursor | Win+Shift+, |
| Trim right edge to cursor | Win+Shift+. |

### Looping
| Action | Key |
|---|---|
| Toggle auto-crossfade | Alt+Shift+X |
| Duplicate item | Ctrl+D |
| Glue items | Ctrl+U |
| Toggle repeat playback | Ctrl+R |
| Set loop start | Alt+Shift+[ |
| Set loop end | Alt+Shift+] |
| Copy loop of selected area | Ctrl+Win+L |

### Time Stretch (Preserve Pitch)
| Action | Key |
|---|---|
| Slow down ~0.6% | Shift+1 |
| Speed up ~0.6% | Shift+2 |
| Reset rate to 1.0 | Ctrl+Alt+Backspace |
| Time compress fine (SWS) | Ctrl+Alt+- |
| Time stretch fine (SWS) | Ctrl+Alt+= |
| Item properties | Shift+F2 |

### Time Selection
| Action | Key |
|---|---|
| Set start | [ |
| Set end | ] |
| Go to start | Home |
| Go to end | End |
| Nudge left edge left/right | Ctrl+[ / Ctrl+] |
| Nudge right edge left/right | Alt+[ / Alt+] |
| Clear selection | Escape |

### Media Explorer
| Action | Key |
|---|---|
| Open Media Explorer | Ctrl+Alt+X |
| Toggle autoplay | Alt+A |
| Dock/undock | Shift+D |
| Preview volume +/- 1 dB | Alt+Shift+Up/Down |
| Browser shortcuts | Ctrl+1 through Ctrl+0 |

### Rendering
| Action | Key |
|---|---|
| Render dialog | Ctrl+Alt+R |
| Render with last settings | Alt+R |
| Render queue | Ctrl+Alt+Q |
| Insert region from time selection | Shift+R |
| Batch converter | Ctrl+Shift+F |
| Name item | F2 |

### Navigation
| Action | Key |
|---|---|
| Next/prev item | Ctrl+Right / Ctrl+Left |
| Cursor to item start/end | Ctrl+Shift+, / Ctrl+Shift+. |
| Next/prev zero crossing | Z / Shift+Z |
| Next/prev marker | ' / ; |
| Next/prev transient sel. edge | Ctrl+Shift+] / Ctrl+Shift+[ |
| Play selected items once | Ctrl+Alt+Space |

---

## Appendix: Useful Actions to Know About (assign via F4)

These don't have default OSARA key bindings but are worth assigning if you do
this work frequently. Press F4 to open the Actions list, search for them, and
assign a shortcut.

- **SWS: Save time selection, slot 1** -- Save your current time selection to
  recall later. Great when you're A/B comparing different loop points.
- **SWS: Restore time selection, slot 1** -- Recall the saved selection.
- **Markers: Insert separate regions for each selected item** -- If you have
  10 items on a track and want to batch export them all, this creates a region
  around each one automatically. Then just render by regions.
- **Item: Set item name from active take filename** -- Auto-names items based
  on their source files. Useful before batch rendering.
- **SWS/AW: Split selected items at edit cursor w/crossfade on left** --
  Splits and automatically applies a crossfade. Useful for loop creation.

---

## Appendix: OSARA Configuration

Press Ctrl+F12 to open OSARA's configuration. Useful settings:

- **Report position when scrubbing:** On (so you know where you are when using
  Left/Right arrows).
- **Move relative to play cursor during playback:** Consider turning this on
  if you want PageDown/PageUp etc. to move relative to where you're playing
  rather than relative to the edit cursor.
- **Report markers during playback:** On (so you hear marker names as playback
  passes them -- useful when auditioning regions).

---

## Appendix: Further Learning

- **Reaper Accessibility Wiki:** https://reaperaccessibility.com/ -- The primary
  resource for blind Reaper users. Has detailed articles on many workflows.
- **OSARA documentation:** The readme.md in the OSARA repo (now cloned at
  osara_repo/readme.md in this folder) is the definitive reference for all
  OSARA-specific shortcuts and features.
- **Reapers Without Peepers (RWP) mailing list:** A community of blind Reaper
  users sharing workflows, custom actions, and tips.
- **Reaping the Benefits (Brian Hartgen):** https://www.hartgen.org/reaper --
  Comprehensive audio course for screen reader users.
- **Reaper Made Easy (The Global Voice):** https://www.theglobalvoice.info/reaper
  -- Free training modules.
- **F12 Shortcut Help mode** is your best friend. When you forget a shortcut, just
  press F12, then press keys to hear what they do. Press F12 again to exit.
