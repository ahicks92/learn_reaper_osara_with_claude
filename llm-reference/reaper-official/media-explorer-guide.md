# REAPER Media Explorer Complete Guide

## Overview

The Media Explorer is REAPER's built-in file browser, audio previewer, and
sample management tool. It lets you browse your filesystem, maintain searchable
databases of sound libraries, preview audio before importing, edit metadata, and
insert media into your project -- all without leaving REAPER.

**Accessibility note:** The Media Explorer must be **undocked** for screen reader
accessibility. When first opened, press Shift+D to undock it from the Docker.
After undocking, switch to the Media Explorer window using Alt+Tab (there is no
panel-cycle shortcut for it). Once undocked, it behaves as its own top-level
window that NVDA can read.

---

## Opening and Closing

| Action | Shortcut |
|--------|----------|
| Toggle Media Explorer open/closed | Ctrl+Alt+X |
| Close Media Explorer window | Ctrl+F4 or Ctrl+W |
| Dock/Undock Media Explorer (toggle) | Shift+D |
| Show Media Explorer action list | F4 (while ME is focused) |

You can also open it from the menu: **View > Media Explorer**.

---

## Window Layout and Navigation

The Media Explorer window has several regions:

1. **Path/location bar** -- shows the current folder path. You can type a path
   directly or use the dropdown.
2. **Shortcut/database tree** (v6.16+) -- a tree view on the left listing your
   folder shortcuts and databases.
3. **File list** -- the main list of files in the current location. Standard
   list navigation: Up/Down arrows to move through files, typing a letter jumps
   to files starting with that letter.
4. **Search field** -- a text box for filtering the file list by name or
   metadata. Tab to reach it from the file list.
5. **Preview/transport controls** -- playback controls for the currently
   selected file.
6. **Waveform display** -- shows the waveform of the selected file (visual
   only, not screen-reader accessible, but the transport controls are).

### Navigating Between Folders

| Action | Shortcut |
|--------|----------|
| Go to previous folder in history | Alt+PageUp |
| Go to next folder in history | Alt+PageDown |
| Go to shortcut 1 through 10 | Ctrl+1 through Ctrl+0 |
| Go to previous shortcut in list | Ctrl+- (minus) |
| Go to next shortcut in list | Ctrl+= (equals) |

---

## Setting Up Folder Shortcuts

Folder shortcuts give you instant access to your most-used directories (sample
libraries, sound effect collections, recording folders, etc.).

### How to Add a Folder Shortcut

1. Open the Media Explorer (Ctrl+Alt+X).
2. Navigate to the folder you want to save as a shortcut. You can type a path
   in the path bar or browse through the filesystem.
3. Right-click (Applications key) in the file list or tree area to open the
   context menu.
4. Choose **"Add current folder to shortcuts list"**.
5. The folder now appears in the shortcut tree and can be accessed with
   Ctrl+1 through Ctrl+0 (for the first 10 shortcuts) or Ctrl+- / Ctrl+=
   to step through them.

### Managing Shortcuts

- Shortcuts appear in the tree view on the left side of the Media Explorer.
- You can reorder or remove them from the right-click context menu on the tree.
- The tree view (v6.16+) supports collapsing and expanding folder hierarchies.

---

## Setting Up and Managing Databases

Databases are the key to fast searching across large sound libraries. When you
add a folder as a database, REAPER indexes all the audio files in it (including
subfolders), so you can search across thousands of files instantly.

### Creating a Database

1. Open the Media Explorer (Ctrl+Alt+X).
2. Right-click (Applications key) in the shortcuts/tree area.
3. Choose **"Add path to database"** (or a similar option depending on version).
4. Browse to and select the root folder of your sample library (for example,
   `D:\Samples\Sonniss GDC 2019`).
5. REAPER will scan and index all audio files in that folder tree. This may take
   a while for large libraries (tens of thousands of files). A progress indicator
   appears during scanning.
6. Once indexed, the database appears in the tree view. Clicking it (or
   navigating to it with keyboard) shows all indexed files and makes them
   searchable.

### Database Tips

- **Add each major library as its own database.** For example, create separate
  databases for each Sonniss GDC bundle year, Zapsplat collections, your own
  recordings, etc.
- **Rescanning:** If you add or rename files, right-click the database and
  choose the rescan option (v6.16+ supports "rescan all databases" as a single
  action).
- **Database updates after moving/renaming files:** v6.16+ automatically
  updates databases when files are moved or renamed within the Media Explorer.
- Databases support audio files (WAV, FLAC, MP3, OGG, AIFF, etc.), REX files,
  and MIDI files.

### Searching Across Databases

When you select a database in the tree, the search field filters that database.
If you select **"All databases"** (or similar aggregate view), the search covers
every indexed database simultaneously. This is how you search your entire sound
library at once.

---

## Searching and Filtering

### Basic Search

1. Focus the Media Explorer window (Alt+Tab to it).
2. Tab to the search field (or click it).
3. Type your search term and press Enter.
4. The file list updates to show only matching files.

Search matches against file names and, if the files have metadata, against
metadata fields (title, description, artist, genre, etc.).

### Boolean Search Syntax

The Media Explorer supports boolean operators for precise filtering. Operators
must be typed in **UPPERCASE**.

| Syntax | Meaning | Example |
|--------|---------|---------|
| `term1 AND term2` | Both terms must match | `rain AND heavy` |
| `term1 OR term2` | Either term matches | `thunder OR lightning` |
| `term1 NOT term2` | First term but not second | `explosion NOT gun` |

#### Boolean Search Examples

- **`wind AND forest`** -- finds files matching both "wind" and "forest"
- **`footstep OR footsteps`** -- finds files matching either variant
- **`ambient NOT music`** -- finds ambient sounds that are not music
- **`door AND (open OR close)`** -- parentheses work for grouping (if supported
  by your REAPER version)
- **`whoosh NOT sword NOT swipe`** -- chain NOT to exclude multiple terms

### Search Behavior Details

- **Search persists when browsing** (v6.16+): Your search string stays active
  when you navigate to a different folder or database, so you do not lose your
  filter.
- **Recent searches** (v6.16+): The search field saves recent search strings.
  Click the dropdown on the search field to see previous searches.
- **Searching in folder view vs. database view:** In folder view, search filters
  the current directory. In database view, search filters the entire indexed
  library.

---

## Preview and Playback

The Media Explorer has its own independent transport for previewing files before
you import them.

### Basic Preview Controls

| Action | Shortcut |
|--------|----------|
| Play / Pause preview | Space |
| Rewind to start of file | Ctrl+Home |
| Rewind a little bit | Left arrow |
| Fast forward a little bit | Right arrow |
| Play file in reverse | Shift+Left arrow |
| Preview random file in folder/database | Ctrl+Shift+R |

### Auto-Play

| Action | Shortcut |
|--------|----------|
| Toggle Auto-play on/off | Alt+A |

When auto-play is enabled, selecting a file in the list immediately begins
previewing it. This is extremely useful for auditioning large numbers of sound
effects quickly: just arrow through the file list and each file plays
automatically.

**Workflow tip for fast auditioning:**
1. Enable auto-play (Alt+A).
2. Navigate to your database or folder.
3. Type a search term to filter.
4. Use Up/Down arrows in the file list. Each file plays as you land on it.
5. When you hear one you want, use an insert shortcut (see below).

### Volume Control

| Action | Shortcut |
|--------|----------|
| Increase preview volume by 1 dB | Alt+Shift+Up |
| Decrease preview volume by 1 dB | Alt+Shift+Down |

### Pitch Control

| Action | Shortcut |
|--------|----------|
| Adjust pitch down by 1 semitone | Shift+9 |
| Adjust pitch up by 1 semitone | Shift+0 |
| Reset pitch to original | Ctrl+Backspace |
| Preserve pitch when tempo-matching | Alt+P |

### Tempo Matching

Tempo matching adjusts the preview playback speed to match your project tempo.
Useful for previewing loops.

| Action | Shortcut |
|--------|----------|
| Toggle tempo match on/off | Alt+T |
| Tempo match half speed (/2) | Alt+/ |
| Tempo match double speed (x2) | Alt+2 |

When tempo match is on, the preview plays the file at a speed that aligns it
with the project's current BPM. This lets you hear how a loop will sound in
context before importing.

### Start on Bar

| Action | Shortcut |
|--------|----------|
| Toggle start-on-bar on/off | Alt+S |

When enabled, preview playback waits and starts at the next bar boundary,
syncing with project playback. This is useful for auditioning loops against
your arrangement.

### Repeat

| Action | Shortcut |
|--------|----------|
| Toggle repeat on/off | Ctrl+R |

Loops the preview playback continuously.

### Preview Output Routing

The Media Explorer has an I/O button that lets you route preview audio to a
specific output. By default it plays through your main monitoring output. You
can route it elsewhere if needed (for example, a separate headphone output for
cueing).

### Preview Display Features (v6.16+)

- The preview waveform display shows embedded transient markers.
- Chapter markers from MP3, FLAC, OGG, and Opus files display in the preview.
- Double-clicking the preview waveform selects the region between slices, cues,
  or chapter markers -- useful for previewing just a section of a file.
- Mouse wheel adjusts the waveform display zoom height.

---

## Inserting Media into Your Project

There are several ways to get files from the Media Explorer into your REAPER
project.

### Keyboard Insert Shortcuts

| Action | Shortcut |
|--------|----------|
| Insert on a new track | Alt+Enter |
| Insert as new take in selected items | Ctrl+Enter |
| Insert into sample player on a new track | Alt+Shift+Enter |
| Insert into active sample player | Shift+Enter |

#### Step-by-Step: Inserting a File on a New Track

1. In the Media Explorer, select the file you want (arrow to it in the file
   list).
2. Press **Alt+Enter**.
3. REAPER creates a new track after the last touched track and places the media
   item at the edit cursor position.
4. Focus returns to the arrange view.

#### Step-by-Step: Inserting as a New Take

1. In the arrange view, select the item(s) you want to add a take to.
2. Switch to the Media Explorer (Alt+Tab).
3. Select the file.
4. Press **Ctrl+Enter**.
5. The file is added as a new take within the selected item(s).

#### Step-by-Step: Loading into ReaSamplOmatic5000

1. Select the file in the Media Explorer.
2. Press **Alt+Shift+Enter** to insert into a sample player on a new track, or
   **Shift+Enter** to load into the currently active ReaSamplOmatic5000 instance.
3. When loaded via drag or these shortcuts, ReaSamplOmatic5000 automatically
   adjusts start/end points, volume, and pitch parameters to match the sample.

### Drag and Drop (Mouse)

You can drag files from the Media Explorer file list directly onto the timeline
in the arrange view. The file is inserted as a new item wherever you drop it.
You can also drag to:
- An existing track to insert on that track.
- Below all tracks to create a new track.
- A ReaSamplOmatic5000 FX window to load the sample.

**Note:** After dragging from the Media Explorer, focus automatically moves to
the arrange view (v6.16+ behavior).

### Inserting Partial Sections

You can insert only a portion of a file:
1. In the preview waveform, click and drag to select a region.
2. Then use any insert method (Alt+Enter, drag, etc.).
3. Only the selected portion is inserted into the project.

For screen reader users, the waveform selection is mouse-dependent. An
alternative is to insert the full file, then trim it in the arrange view using
standard editing shortcuts (split at cursor with S, delete unwanted portions).

### Insert Behavior Options

Right-clicking in the file list opens a context menu with additional insert
options:
- **Insert into project** -- inserts at the edit cursor on the selected track.
- **Insert into project as new track** -- same as Alt+Enter.
- **Insert as take in selected items** -- same as Ctrl+Enter.

When inserting multiple files (select multiple in the list with Shift+click or
Ctrl+click), behavior depends on your preferences: files may go on separate
tracks or stack as takes.

---

## Metadata System

### What Metadata Is

Metadata is information embedded in audio files beyond the audio itself:
title, artist, description, BPM, key, genre, and more. Good metadata makes
your files searchable. For example, if you tag explosion sounds with
"explosion debris concrete" in the description, searching for any of those
words will find them.

### Viewing Metadata

The Media Explorer file list can display metadata columns. By default you see
the file name, but you can add columns for any metadata field:
- Right-click the column header bar in the file list.
- Check/uncheck the metadata columns you want visible: Name, Type, Size, Date,
  Length, BPM, Artist, Title, Description, Genre, Key, Category, and more.
- v6.16+ supports showing metadata even in regular filesystem folder view (not
  just database view).

### Viewing File Properties

| Action | Shortcut |
|--------|----------|
| Show properties for current preview media | Ctrl+F2 |

This opens a properties dialog showing all embedded metadata for the selected
file.

### Supported Metadata Formats

REAPER reads and writes metadata in multiple schemes (v6.16+):
- **BWF (Broadcast Wave Format)** -- standard for professional WAV files.
  Includes description, originator, date, time, and more.
- **ID3** -- the MP3 metadata standard. v6.16+ supports embedding ID3 tags in
  WAV files as well.
- **XMP** -- Adobe's extensible metadata platform.
- **APEv2** -- used by some audio formats.
- **IFF** -- Interchange File Format metadata.
- **REX** -- for REX loop files.
- **REAPER-specific tags** -- custom metadata fields used by REAPER.
- **Chapter markers** -- MP3, FLAC, OGG, and Opus chapter markers are read
  and displayed.

### Editing Metadata Step by Step

#### Editing a Single File

1. Select the file in the Media Explorer file list.
2. Press **Ctrl+F2** to open the properties/metadata dialog.
3. The dialog shows metadata fields organized by scheme (BWF, ID3, XMP, etc.)
   and an "All schemes" section for convenience.
4. Tab through the fields: Title, Artist, Album, Genre, BPM, Key, Description,
   Category, Comments, etc.
5. Type or edit the values.
6. Press OK or Apply to write the metadata to the file.

#### In-Place Metadata Editing (v6.16+)

1. Make sure the metadata columns you want to edit are visible (right-click
   the column header to show them).
2. Click a metadata cell in the file list to begin editing it directly.
3. Type the new value.
4. Press **Up/Down arrows** to navigate to the previous/next file while
   staying in the same metadata column -- this lets you rapidly tag many files.
5. The metadata is written to the media file when you confirm the edit.

#### Metadata Options

- **"Always write title, date, and time fields"** -- an option (v6.16+) that
  automatically populates these fields when writing metadata.
- Metadata writes go directly into the media file itself, so the tags travel
  with the file if you move it.

### Custom Tags / Custom Columns

You can define custom metadata columns beyond the standard fields:
1. Right-click the column header in the file list.
2. Choose the option to add a custom column.
3. Give it a name (for example, "Mood", "Intensity", "Project").
4. The custom column appears in the file list and can be edited in-place.
5. Custom tags are stored using REAPER's own metadata scheme.

### Favorites System (v6.16+)

| Action | Shortcut |
|--------|----------|
| Toggle favorite on selected file | Ctrl+D |

Mark files as favorites for quick reference. There is an option to group all
favorites at the top of the file list, so your starred files are always easy
to find.

---

## File Management

The Media Explorer (v6.16+) includes basic file management operations so you
do not need to leave REAPER to organize your samples.

| Action | Shortcut |
|--------|----------|
| Rename file | F2 |
| Delete file (send to recycle bin) | Delete |
| Create new subfolder | Ctrl+Shift+N |

### Additional File Operations (via context menu)

- **Delete files immediately** (no confirmation/recycle) -- available as an
  option in the context menu. Use with caution.
- **Move files to trash/recycle bin** -- the default delete behavior.
- **Rename folders** in the tree view.
- **Open selected file in Windows Explorer** -- right-click context menu option
  to reveal the file in its folder.
- After renaming or moving files, databases are automatically updated (v6.16+).

---

## Complete Keyboard Shortcut Reference

All shortcuts below are for the Media Explorer section (the Media Explorer
window must be focused). These are based on the OSARA keymap.

### Transport / Preview

| Action | Shortcut |
|--------|----------|
| Play / Pause | Space |
| Rewind to start | Ctrl+Home |
| Rewind a little | Left |
| Fast forward a little | Right |
| Play in reverse | Shift+Left |
| Toggle repeat | Ctrl+R |
| Preview random file | Ctrl+Shift+R |

### Preview Adjustments

| Action | Shortcut |
|--------|----------|
| Volume up 1 dB | Alt+Shift+Up |
| Volume down 1 dB | Alt+Shift+Down |
| Pitch down 1 semitone | Shift+9 |
| Pitch up 1 semitone | Shift+0 |
| Reset pitch | Ctrl+Backspace |
| Preserve pitch when tempo-matching | Alt+P |

### Tempo / Sync

| Action | Shortcut |
|--------|----------|
| Toggle auto-play | Alt+A |
| Toggle start on bar | Alt+S |
| Toggle tempo match | Alt+T |
| Tempo match /2 | Alt+/ |
| Tempo match x2 | Alt+2 |

### Navigation

| Action | Shortcut |
|--------|----------|
| Previous folder in history | Alt+PageUp |
| Next folder in history | Alt+PageDown |
| Go to shortcut 1-10 | Ctrl+1 through Ctrl+0 |
| Previous shortcut in list | Ctrl+- |
| Next shortcut in list | Ctrl+= |

### Insertion

| Action | Shortcut |
|--------|----------|
| Insert on new track | Alt+Enter |
| Insert as new take in selected items | Ctrl+Enter |
| Insert into sample player (new track) | Alt+Shift+Enter |
| Insert into active sample player | Shift+Enter |

### File Management

| Action | Shortcut |
|--------|----------|
| Rename file | F2 |
| Delete (recycle) | Delete |
| Create new folder | Ctrl+Shift+N |
| Set as favorite | Ctrl+D |
| Show file properties/metadata | Ctrl+F2 |

### Window

| Action | Shortcut |
|--------|----------|
| Open/close Media Explorer | Ctrl+Alt+X (from main window) |
| Dock/Undock toggle | Shift+D |
| Show action list | F4 |
| Close Media Explorer | Ctrl+F4 or Ctrl+W |

---

## Screen Reader Workflow Recipes

### Recipe: Quickly Audition Sound Effects from a Database

1. Press Ctrl+Alt+X to open Media Explorer.
2. Alt+Tab to the Media Explorer window.
3. Press Shift+D if it is docked (you only need to do this once; it remembers).
4. Navigate to your database: press Ctrl+1 (or whichever shortcut number).
5. Tab to the search field. Type a keyword like `explosion` and press Enter.
6. Press Alt+A to enable auto-play if it is not already on.
7. Tab to the file list. Use Up/Down arrows to browse results. Each file plays
   automatically as you select it.
8. When you find the right sound, press Alt+Enter to insert it on a new track.
9. Alt+Tab back to the main REAPER window.

### Recipe: Search Across All Libraries

1. Open Media Explorer and switch to it (Ctrl+Alt+X, then Alt+Tab).
2. In the tree view, navigate to the "All databases" entry (or use the context
   menu to search all).
3. Tab to the search field.
4. Use boolean operators for precision: `rain AND heavy NOT loop`
5. Press Enter. Results from all your indexed databases appear.
6. Arrow through results with auto-play on.

### Recipe: Tag Your Samples with Metadata

1. Navigate to the folder or database containing the files to tag.
2. Select a file in the list.
3. Press Ctrl+F2 to open properties.
4. Tab to the Description field. Type a description (e.g., "large wooden door
   slam, reverberant hallway").
5. Tab to BPM, Key, Genre, etc. and fill in what applies.
6. Press OK to write.
7. Repeat for each file, or use in-place editing (click metadata cells
   directly if using a mouse) with Up/Down to move between files.

### Recipe: Insert a Loop Tempo-Matched to Your Project

1. In the Media Explorer, navigate to your loops folder or database.
2. Select a loop file.
3. Press Alt+T to enable tempo match. The preview now plays at your project's
   BPM.
4. Press Alt+S to enable "start on bar" so it syncs to the beat.
5. Press Ctrl+R to enable repeat so you can hear it loop.
6. Preview it (Space or auto-play) and listen in context.
7. If it sounds right, press Alt+Enter to insert it. REAPER will time-stretch
   it to match the project tempo.

### Recipe: Load Samples into ReaSamplOmatic5000

1. Set up a track with ReaSamplOmatic5000 as an FX.
2. Open the Media Explorer and find your sample.
3. Press Alt+Shift+Enter to insert into a new sample player track, or
   Shift+Enter to load into the currently focused ReaSamplOmatic5000.
4. The plugin automatically adjusts start/end, volume, and pitch to match
   the sample.

---

## Configuration and Preferences

### Preview Output

The I/O button in the Media Explorer transport area lets you choose which audio
output the preview plays through. By default it uses the master output. You can
route it to a different hardware output for cueing (e.g., headphones on a
separate output).

### Display Options (v6.16+)

- **Vertical layout** -- alternative layout with the tree and file list stacked
  vertically.
- **Hide path dropdown** -- remove the path bar if you prefer using shortcuts.
- **Hide folders in file list** -- show only media files, not subfolders.
- **Hide file extensions** -- when the file type column is visible, extensions
  can be hidden from the name column to reduce clutter.
- **Customizable floating toolbar** -- add your most-used actions to a toolbar.
- **Customizable menus** -- reorganize right-click context menus.

### Windows Explorer Integration

REAPER can optionally add a context menu entry to Windows Explorer, allowing you
to right-click audio files in Explorer and send them to REAPER's Media Explorer
or directly into the project.

---

## Sources

- [REAPER Blog - Media Explorer Beginner Tutorial](https://reaper.blog/2016/09/reaper-media-explorer-beginner-tutorial/)
- [REAPER Blog - REAPER v6.16 Media Explorer Updates](https://reaper.blog/2020/11/616_update/)
- [Untidy Music - Media Explorer Metadata](https://untidymusic.com/reaper-tutorials/reaper-media-explorer-metadata)
- [A Sound Effect - REAPER Media Explorer](https://www.asoundeffect.com/reaper-sound-design-workflow/4_reaper_media_explorer/)
- [Cockos Wiki - Media Explorer](https://wiki.cockos.com/wiki/index.php/Media_Explorer)
- [OSARA README](https://github.com/jcsteh/osara) (Media Explorer shortcuts section)
- User's actual keybindings from `reaper-kb.ini`
