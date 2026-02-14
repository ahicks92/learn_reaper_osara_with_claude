# OSARA: Open Source Accessibility for REAPER

## Overview

OSARA is a REAPER extension enabling screen reader access. Created by James Teh and contributors (2014-2018), it's licensed under GNU GPL v2.

**Core Features:**
- Track navigation and reporting
- Item and envelope management
- Context menu access via keyboard
- Peak meter monitoring
- MIDI editor support with chord/note navigation
- Parameter adjustment for effects

## Requirements & Installation

- REAPER 5.50 or later
- SWS/S&M Extension recommended
- Tested with NVDA and VoiceOver screen readers

**Windows:** Run installer; optionally replace existing keymap
**Mac:** Execute command files from disk image for extension and keymap installation

## Key Navigation Commands

**Track Movement:**
- Next/Previous: Down/Up Arrow
- With selection: Shift+Down/Up Arrow
- Folder toggle: Shift+Enter (state), Enter (collapsed state)

**Track Parameters:**
- Mute/Solo: F5/F6
- Record arm: F7
- Monitor: F8
- Phase invert: F9
- Volume adjust: Alt+Arrow keys
- Pan adjust: Alt+Left/Right Arrow

**Edit Cursor:**
- Pixel movement: Left/Right Arrow
- Measure navigation: PageUp/PageDown
- Beat navigation: Control+PageUp/PageDown
- Project start/end: Control+Home/End

**Items:**
- Next/Previous: Control+Right/Left Arrow
- Split at cursor: S
- Move edges: Alt+Comma/Period or Alt+NumPad4/6

**Markers & Regions:**
- Previous/Next: Semicolon/Apostrophe
- Jump to marker 1-10: Number keys 1-0
- Region seek: Alt+Number keys

## Parameter Lists & Effects

Access via Control+Shift+P (track/item) or P (FX parameters). Includes:
- Adjustable sliders with text entry
- Filter field for parameter search
- Support for automation parameters

## Peak Watcher

Control+Shift+W opens dialog for:
- Monitoring up to two tracks
- Automatic notification at threshold levels
- Peak hold options (disabled/until reset/timed)

## MIDI Editor Features

Navigate chords and notes:
- Move between chords: Left/Right Arrow
- Move within chord: Up/Down Arrow
- Multiple selection: Shift+Arrow keys
- Noncontiguous selection: Shift+Space toggle

## Additional Features

- **Shortcut Help:** F12 toggle -- press shortcuts to learn actions without executing
- **Noncontiguous Selection:** Shift+Space to toggle selection while navigating
- **Stretch Markers:** Alt+M to move marker to edit cursor position
- **FX Windows:** F6 attempts to focus plugin window
- **Automation Items:** Use normal item navigation (Control+Arrows) within envelopes

## Configuration

Control+Alt+Shift+P opens settings for:
- Scrubbing position reporting
- FX reporting on track/take movement
- Transport state announcements

## Support & Reporting

**Help:** Subscribe to "Reapers Without Peepers" mailing list
**Issues:** Report on GitHub at github.com/jcsteh/osara/issues

## Building from Source

Repository: `https://github.com/jcsteh/osara.git`

Clone with: `git clone --recursive [repository-url]`

**Dependencies:**
- Visual Studio 2015 (Windows) or Xcode/CLI tools (Mac)
- SCons 2.3.2+

Run `scons` from checkout directory; installer appears in installer/ directory.
