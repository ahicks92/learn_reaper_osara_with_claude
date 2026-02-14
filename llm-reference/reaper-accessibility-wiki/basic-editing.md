# Basic Editing - Reaper Accessibility Wiki

## Contents

1. Basic recording and editing tasks
   - Basic and quick fundamentals
   - Reaper's takes system
   - Recording tracks section by section
   - Recording more tracks (layered recording or overdubbing)
   - Item manipulation
   - Final thoughts

---

## Basic Recording and Editing Tasks

The guide covers approaches for re-recording verses, recording sections progressively, stacking multiple instruments, overdubbing with backing tracks, and fixing timing issues. "Remember, there are many ways to accomplish the same thing in Reaper."

---

## Basic and Quick Fundamentals

### Essential Terms

- **Track**: Container for recorded or imported media (audio, MIDI, video)
- **Item**: Flexible container holding media content within tracks
- **Take**: A version or pass of a recording belonging to items
- **Timeline**: Represents elapsed project time across the REAPER window
- **Zoom**: Vertical (track visibility) and horizontal (audio detail)
- **Audio Jogging/Scrubbing**: Techniques for moving within projects to audition sections
- **Pre-roll**: Metronome plays specified measures before recording/playback begins

### Critical Navigation Commands

| Command | Shortcut |
|---------|----------|
| Pause/resume playback | Ctrl+Space |
| Stop playback | Space |
| Previous/next track | Up/Down arrows |
| Previous/next item | Ctrl+Left/Right arrows |
| Start of project | W or Home |
| End of project | End |
| Move by bars | Page Up/Down |
| Move by beats | Ctrl+Page Up/Down |
| Start of current measure | Alt+Home |
| Start of next measure | Alt+End |
| Jump dialog | Ctrl+J |
| Scrub audio | Hold Left/Right arrows |
| Set time selection start/end | Left/Right brackets |
| Select from cursor to start/end | Shift+Home/End |
| Move to selection start/end | Alt+Shift+Home/End |
| Clear time selection | Escape |
| Toggle repeat | Ctrl+R |
| Report cursor position | Ctrl+Shift+J |
| Toggle noncontiguous selection | Shift+Space |

### Time Selection and Bracket Modifiers

- **Ctrl+Brackets**: Move selection start only
- **Alt+Brackets**: Move selection end only
- **Alt+Ctrl+Brackets**: Move start and end together

### Marker Commands

| Action | Shortcut |
|--------|----------|
| Insert/edit marker | Shift+M |
| Go to markers 1-10 | Number keys (1-0) |
| Previous/next marker | Semicolon/Apostrophe |

### Context-Sensitive Deletion

The delete key behavior depends on current focus:
- Focus track -> deletes track and contents
- Focus item -> deletes item only
- Focus marker -> deletes marker
- Focus time selection -> "deletes whatever content is in that time selection"

Check selection with **Ctrl+Shift+Space**.

---

## Reaper's Takes System

Takes allow recording multiple versions of the same material and selecting the preferred one.

### Recording Multiple Takes

1. Disable repeat: Ctrl+R
2. Open metronome/pre-roll settings: Alt+Shift+M
3. Enable pre-roll and set measure count
4. Set time selection around verse
5. Open Options menu, select "Record mode: time selection auto punch"
6. Arm track, move to selection start, press R
7. Record (audio before verse plays, then silence for recording)
8. Press Space to finish
9. Repeat as needed

### Managing Takes

- Navigate items to see "takes" count
- Press T and Shift+T to move between takes
- Selected take becomes definitive version
- Delete all but active take: Ctrl+Shift+T
- Or assign "Take: Crop to active take in items"

---

## Recording Tracks Section by Section

1. Find verse ending using navigation or playback
2. Locate desired recording start point
3. Open metronome/pre-roll settings: Alt+Shift+M
4. Enable pre-roll with measure count
5. Press R and record
6. Repeat for additional sections

---

## Recording More Tracks (Layered Recording/Overdubbing)

Similar to first recording: create new track, assign input, arm, and record while hearing previous material.

### Multi-Track Recording (Full Band/Duet)

1. Create multiple tracks
2. Use Shift+Arrows to select tracks
3. Check selection: Ctrl+Shift+Space
4. Press Applications key (Windows) or access menu (Mac)
5. Select "assign track inputs sequentially"
6. Choose mono or stereo assignment
7. Press F7 to arm all tracks
8. Press R to record, Space to stop

### Non-Contiguous Track Selection

1. Move to first track with Up arrow
2. Press Shift+Space for noncontiguous selection mode
3. Use Shift+Down arrow to skip tracks
4. Press Shift+Space on desired track to select
5. Verify with Ctrl+Shift+Space

### Recording Over Backing Tracks

**Setting Tempo:**

1. Open project properties: Alt+Enter
2. Ensure "project settings" tab selected
3. Tab ~6 times to BPM field
4. Adjust BPM and time signature as needed
5. Press Enter to save

**Importing Backing Track:**

1. Position at project start or preferred location
2. Double-tap Insert or use Insert menu -> Media file
3. Locate and select audio file (MP3, WAV, etc.)
4. Press Enter
5. Track created automatically with file as item
6. Create new tracks and record as described above

---

## Item Manipulation

Items are non-destructive containers for media. Source files never change; editing only modifies how items are played.

### Splitting Items

- **S (no items selected)**: Split all tracks at edit cursor
- **S (items selected)**: Split selected items at edit cursor
- **A**: Select and split item under cursor (preserves position)
- **Shift+S (time selection active)**: Split selected items at selection start and end

### Deleting Items

When deleting specific content within a track:

1. Make time selection with Left/Right brackets
2. Select track and item (Up/Down arrows, then Ctrl+Left/Right)
3. Press Shift+S to split at selection boundaries
4. Select middle item (the unwanted portion)
5. Press Delete

### Copying, Cutting, and Pasting Items

1. Make time selection around desired content
2. Navigate to and select the item
3. Split with Shift+S
4. Select newly created item
5. Copy with Ctrl+C
6. Navigate to paste location
7. Paste with Ctrl+V

### Moving and Nudging Items

After splitting items at specific points:

**Numpad Navigation** (when enabled):
- Numpad 4/6: Move items left/right
- Numpad 8/2: Move items up/down one track

Movement amount depends on horizontal zoom level. Tighter zoom = smaller movements; looser zoom = larger movements.

### Ripple Editing Modes

Cycle through modes with **Alt+P**:

- **Ripple Off**: Leaves gaps when deleting; doesn't move items
- **Ripple Per Track**: Fills gaps between items on same track
- **Ripple On**: Moves all items in entire project

### Smoothing Out Gaps and Punch Issues

#### Shrinking and Growing Item Edges

For missing audio at verse end:

1. Select item with missing content
2. Move to right edge: Ctrl+Numpad 9 or Ctrl+Shift+Full Stop
3. (Optional) Set marker
4. Grow right edge: Alt+Full Stop or Alt+Numpad 6
5. Audition with Space
6. Shrink if overgrown: Alt+Comma or Alt+Numpad 4

For missing attack at beginning:

1. Select item with missing content
2. Move to left edge: Ctrl+Numpad 7 or Ctrl+Shift+Comma
3. (Optional) Set marker
4. Grow left edge: Ctrl+Comma or Ctrl+Numpad 4
5. Move to previous item: Ctrl+Left arrow
6. Audition with Space
7. Shrink if overgrown: Ctrl+Full Stop or Ctrl+Numpad 6

**Key Principles**:
- Movement depends on horizontal zoom
- Ctrl+Comma/Numpad 4: Grow left
- Ctrl+Full Stop/Numpad 6: Shrink left
- Alt+Full Stop/Numpad 6: Grow right
- Alt+Comma/Numpad 4: Shrink right

#### Fixing Pops and Clicks by Crossfading

Since the crossfade editor lacks accessibility, use these actions (assign to keys):

- Item: Crossfade any overlapping items
- SWS/AW: Fill gaps between selected items (quick, crossfade)
- SWS/AW: Fill gaps between selected items (advanced)
- SWS/AW: Fill gaps between selected items (advanced, use last settings)

**Process**:
1. Select problematic items
2. Apply chosen action
3. Audition and adjust until satisfactory

---

## Working with Item Groups and Block Operations

For copying entire sections across multiple tracks:

1. Bind action "Item: Select all items in current time selection" (example: Ctrl+Shift+A)
2. Make time selection (e.g., bar 5 to bar 9)
3. Ensure at top of track list
4. Press Ctrl+Shift+A to select all items in selection
5. Press Shift+S to split items
6. Immediately press Ctrl+G to group new items
7. Immediately press Ctrl+C to copy
8. Navigate to paste location
9. Press Ctrl+V to paste

**Group Management**:
- Select one item from group, move it -> replicates to all grouped items
- Remove one item: Ctrl+Shift+G
- Select entire group: Shift+G (when any group member selected)
- Enable auto-grouping for multi-track recordings via SWS extension

---

## Item Properties Dialog

Access with **Shift+F2** (any item selected).

Change position, duration, playback rate, fades. Access nudge/set dialog here for larger movements.

### Batch Property Changes

Select multiple items, then use multipliers/dividers in length box:

- `10.0.00`: Set all to 10 bars
- `*2`: Double current lengths
- `/2`: Halve current lengths

---

## Final Thoughts

"Editing audio takes practice and patience." Extensive resources and community support available for further learning.
