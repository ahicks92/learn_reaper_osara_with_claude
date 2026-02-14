# Implementing Accessible Automation

## Understanding Automation

Automation allows DAW software to make parameter changes automatically, such as panning, volume adjustments, and effect modifications. For comprehensive details, consult the Reaper user guide Chapter 18 and available audio tutorials.

### Implementation Using OSARA and NVDA

**Recommended keyboard shortcuts to bind:**
- Track: Show track envelopes dialog
- Take: Show take envelopes dialog
- Envelope: Toggle show all envelopes for tracks
- View Envelopes for Current / Last Touched Track (default: Shift + L)

Use NVDA object navigation to arm/disarm parameters and set automation modes from the envelopes dialog. Alternatively, select a track, press Ctrl+Applications, and navigate to the envelopes submenu.

**Action for effect parameters:**
"Track: Set volume for last touched track" enables keyboard control of volume automation when properly configured.

#### Automation Modes

- **Read**: Playback follows existing automation without recording changes; prevents accidental modifications
- **Read/Trim**: Applies existing automation while allowing proportional level adjustments
- **Latch/Touch**: Adds new points during playback without fully rewriting existing automation
  - Touch: Stops adjusting when control movement ceases
  - Latch: Maintains final level; subsequent points are relative
- **Write**: Completely overwrites existing automation during playback
- **Latch Preview**: Tests automation without committing changes; preview mode allows refinement before permanent writing

### Drawing Manual Automation (Without External Device)

1. Arm volume and pan envelopes on desired track/item
2. Press Ctrl+L to navigate to next armed envelope (Ctrl+Shift+L for previous)
3. Set points using Ctrl+Shift+I
4. Navigate points with Alt+J (next) and Alt+K (previous)
5. Edit point values with Alt+Shift+E (includes curve and attack settings)

**Point Shapes:**
- **Linear**: Constant change between points
- **Slow start/end**: Rounded, smooth transitions
- **Fast start**: Abrupt change at point entry
- **Fast end**: Abrupt change after point exit
- **Square**: 90-degree angle for on/off parameters
- **Bezier**: Adjustable curve tension (higher tension = less smooth)

### Point Movement Controls

Use numeric keypad:
- Numpad 4/6: Move points left/right (timing)
- Numpad 8/2: Move points up/down (parameter value)

## Using Automation Items

Navigate automation items within envelopes:

1. Select envelope with Ctrl+L or Ctrl+Shift+L
2. Use Ctrl+RightArrow and Ctrl+LeftArrow to navigate items
3. Use Ctrl+Shift+RightArrow/LeftArrow for multiple selection
4. Access points within automation items using Alt+K/Alt+J
5. Press Applications key for context menu options

Focus shifts away from automation item navigation when moving between tracks; reselect the envelope to restore item navigation functionality.
