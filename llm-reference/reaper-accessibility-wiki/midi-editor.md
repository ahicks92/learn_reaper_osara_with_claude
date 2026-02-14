# Editing MIDI in Reaper Using OSARA

## Introduction and Concept Explanation

MIDI works alongside or in conjunction with audio in digital audio workstations. Two primary approaches exist:

1. **External hardware**: Using a synth, keyboard, or MIDI module to produce sound, then recording the audio directly
2. **Virtual instruments**: Inserting effect-based instruments into tracks (requires MIDI device for input)

For system synthesizer playback, select the MIDI track, press Alt + Applications Key, arrow up once, and choose a MIDI output from the submenu.

### Recommended Settings

**Editing Behavior > MIDI Editor:**
- "Open items in built-in MIDI editor": Open the clicked MIDI item only
- Active MIDI item follows selection changes in arrange view: checked
- Avoid automatically setting MIDI items from other tracks editable: checked

**Within MIDI Editor (Alt + O):**
- Allow MIDI note edit to extend the media item: checked
- Sync editor transport to project transport: checked
- Note preview submenu: all options checked

### The Grid Concept

A grid represents timing visually through vertical bar lines corresponding to musical measures. Different grid divisions enable note movement, duration adjustment, and quantization to various rhythm values.

Common grid units include 1/2 (half note), 1/4 (quarter note), and 1/12 (triplet eighth note). Grid settings depend on time signature, not absolute values. Use the upper numeric row to adjust grid divisions in the MIDI editor.

---

## Editing MIDI Notes

### Piano Roll View

Access the built-in MIDI editor by selecting an item with Ctrl + Left/Right arrows, then invoking "Item: Open in built-in MIDI editor" (default: Ctrl + W).

**Navigation and editing:**
- Use arrow keys and Shift + arrow keys to move between notes or chords
- Notes preview during navigation through the instrument
- Delete, move, copy, and quantize selected notes (set grid size first)
- Press Escape to close the editor when finished

Use Page Up/Down to move forward or backward by measures. Press Ctrl + Shift + J to report the edit/play cursor position.

#### Changing Properties for One or More Notes

To modify a note's location, length, channel, pitch, or velocity precisely: select the note and press Ctrl + F2 to open the note properties dialog.

Select multiple notes using Shift + arrows, then open the properties dialog to adjust them collectively. Use multiplier values like "*2" to double lengths across all selected notes.

### Using the Event List

Press Alt + 3 within the MIDI editor to access the event list, which provides finer control for editing notes and parameters.

**Procedure:**
- Use Ctrl + F ("OSARA: Focus event nearest edit cursor") to jump to the current sounding note
- Navigate through the list using Page Up/Down for quick scrolling
- Press Applications Key on any item to access editing options
- Return to piano roll view by pressing Alt + 1

---

## MIDI Step Recording or Step Input

For entering complex rhythmic figures without real-time performance:

1. Make a time selection
2. Insert a MIDI item matching that selection on the desired track
3. Enter the MIDI Editor with Ctrl + Alt + E
4. Press Applications Key and select "Use All Inputs for Step Recording" (disable after completing step input)
5. Use the upper numeric row to set grid division and combine with Ctrl for note length
6. Play the desired notes or chords
7. Join notes by selecting them with Shift + arrows and pressing J

**For starting with a rest:**
1. Set both note length and grid division to the same value (e.g., eighth note)
2. Advance the cursor by pressing Ctrl + Shift + Right Arrow or Ctrl + Numpad 6
3. Confirm position with Ctrl + Shift + J
4. Adjust note length and grid division for subsequent notes

Copy, paste, and transpose notes or patterns as needed.

---

## Patch and Bank Changes

### Virtual Instruments

Change patches directly from your MIDI keyboard if the VST supports standard program and bank change messages.

### External Hardware or MIDI Control

Insert "reaControl" into the MIDI track or press Ctrl + Applications Key and select "Show/hide MIDI track controls." This adds the reaControlMIDI effect.

**Important:** Place reaControlMIDI first in the FX chain before any virtual instruments.

### reaControlMIDI Description

When reaControlMIDI is inserted, press F on the selected track to open the FX dialog. Enable checkboxes to send control messages, bank, and patch changes.

**Additional features:**
- Load patch lists or reaBank files using the "load file" button
- Select patch names from combo boxes instead of typing values
- Find reaBank files at the Reaper stash (https://stash.reaper.fm/tag/Bank-Patches)

Ensure your keyboard operates in multitimbral mode and responds to external MIDI messages on all channels. Select one MIDI channel per instrument.

---

## Editing Control Messages

### Using the CC Lane

Press F4 to bind these actions to keys:
- CC: Next/Previous CC lane
- Edit: Increase/Decrease value a little bit for CC events
- Edit: Move CC events left/right by grid
- Edit: Select all CC events under selected notes
- Edit: Select all CC events in time selection

**Accessing CC lanes:**
- Use Object Nav to locate an unlabeled combo box (first reported by NVDA)
- Click the combo box and use arrow keys to select a CC lane
- A bullet appears before the lane name if it contains data
- Use Previous/Next CC lane commands to navigate without Object Nav

For partial sustain events: use "Select CC events in time selection" or "Select CC events under selected notes," then move or modify values accordingly.

---

## Additional MIDI Tools

### MIDI Filter Window

Access via View menu > "Filter events..."

**If NVDA focus doesn't auto-change:**
- Move your mouse up and to the left to locate and click the filter window, or
- Use Object Nav: Press Numpad Shift 8 (desktop) or Shift + Up Arrow (laptop) twice to reach the parent object, then move to previous objects with Numpad 4 (desktop) or Shift + Left Arrow (laptop)

Make adjustments, then press Shift + Spacebar to activate the "Clear filter," "Add to selection," or "Set selection" buttons. Press Escape to close.

### Virtual MIDI Keyboard

Access with Alt + B or via View menu (outside the MIDI editor). Input notes using computer keyboard keys.

**Setting the range:**
1. Enable simple review (default)
2. With focus in the virtual keyboard, press NVDA's next object twice
3. Press NVDA's move focus to review command to focus the "Center note" text box
4. Delete existing content and type a note (e.g., "c4")
5. Press NVDA's previous object twice
6. Press NVDA's move focus to review command to return focus to the keyboard

---

*Last updated: June 5, 2023*
