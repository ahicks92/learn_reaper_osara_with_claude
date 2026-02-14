# REAPER Time Stretching and Pitch Shifting -- Complete Reference

This file is a self-contained reference for answering questions about time
stretching, pitch shifting, stretch markers, and related workflows in REAPER.
All keyboard shortcuts assume the OSARA key map is active.

---

## 1. How to Stretch an Item (Step by Step)

There are several ways to change the playback rate (length) of an audio item.

### Method A: Alt+Drag the Item Edge

1. Select the item.
2. Move your mouse to the right edge of the item.
3. Hold Alt and drag left or right.
   - Dragging right makes the item longer (rate goes below 1.0 -- slower).
   - Dragging left makes the item shorter (rate goes above 1.0 -- faster).
4. A tooltip shows the current rate as you drag.

This is the fastest mouse-based method. It applies uniform stretching across
the entire item.

### Method B: Item Properties Rate Field

1. Select the item.
2. Press F2 to open Item Properties (or Shift+F2 for the OSARA properties
   view).
3. Tab to the "Playback Rate" field.
4. Type a new rate value:
   - 1.0 = original speed.
   - 0.5 = half speed (item is twice as long).
   - 2.0 = double speed (item is half as long).
5. Press Enter or click Apply.

To reset rate to original: press Control+Alt+Backspace (Item properties: Set
item rate to 1.0).

### Method C: Keyboard Rate Adjustment Shortcuts

These work on selected items without opening any dialog:

| Shortcut | Effect |
|----------|--------|
| Shift+1 | Decrease rate by ~0.6% (10 cents) |
| Shift+2 | Increase rate by ~0.6% (10 cents) |
| Shift+3 | Decrease rate by ~0.6% (10 cents), clear preserve pitch |
| Shift+4 | Increase rate by ~0.6% (10 cents), clear preserve pitch |
| Shift+5 | Decrease rate by ~6% (one semitone), clear preserve pitch |
| Shift+6 | Increase rate by ~6% (one semitone), clear preserve pitch |
| Control+Alt+Backspace | Reset item rate to 1.0 |

The "clear preserve pitch" variants cause the pitch to shift along with the
rate change (tape-speed behavior).

### Method D: SWS Fine Time Stretch

Press Control+Alt+= to use the SWS/FNG fine time stretch action on selected
items. This opens a dialog for precise stretch amounts.

---

## 2. How to Change the Stretch Algorithm for an Item

The stretch algorithm determines the quality and character of the
time-stretching. Choosing the wrong one produces audible artifacts.

### Per-Item (Most Common)

1. Select the item.
2. Press F2 to open Item Properties.
3. Tab to the algorithm dropdown. It may be labeled "Pitch shift / time
   stretch mode" or similar. In some REAPER versions, it is near the Playback
   Rate field.
4. Use the dropdown to select an algorithm (see Section 4 for the full list).
5. After selecting the main algorithm, a second dropdown appears to the right
   with sub-options (operation mode, formant settings, etc.).
6. Press Enter or click Apply.

### Project Default

1. Open File > Project Settings (Alt+Enter).
2. Find the default pitch/time stretch mode dropdown.
3. Select the algorithm that will be used for all new items.
4. Click OK.

Setting a project default saves you from changing every item individually.
Per-item settings override the project default.

---

## 3. Preserve Pitch: What It Does and When to Toggle It

### What It Does

When "Preserve pitch when changing playrate" is checked (the default), REAPER
uses the selected stretch algorithm to keep the pitch constant as the item
plays faster or slower. This is standard time-stretching behavior.

When unchecked, changing the rate also changes the pitch proportionally, exactly
like speeding up or slowing down a tape machine or vinyl record:
- Rate 2.0 with preserve pitch off = one octave higher.
- Rate 0.5 with preserve pitch off = one octave lower.

### When to Use Each Setting

**Keep preserve pitch ON (default) when:**
- Matching audio to a different tempo.
- Stretching dialogue or vocals to fit a scene.
- Correcting timing of a musical performance.
- Any situation where you want the content to sound "the same, just
  faster/slower."

**Turn preserve pitch OFF when:**
- You want classic tape-speed effects (DJ slowdowns, tape stop).
- You are doing sound design and want pitch to track with rate.
- You are speeding up a sound effect and want it to go higher in pitch
  naturally.
- You want zero algorithm artifacts (tape-speed has none because no DSP
  processing is applied -- it is pure sample rate conversion).

### Keyboard Shortcuts

| Shortcut | Effect |
|----------|--------|
| Shift+1 / Shift+2 | Adjust rate, preserve pitch stays as-is |
| Shift+3 / Shift+4 | Adjust rate by 10 cents AND clear preserve pitch |
| Shift+5 / Shift+6 | Adjust rate by 1 semitone AND clear preserve pitch |

There are also unbound actions in the Action List:
- Item properties: Toggle take preserve pitch
- Item properties: Set take preserve pitch
- Item properties: Clear take preserve pitch

You can bind these to custom shortcuts via the Action List (Shift+/ or ? key
in OSARA).

### In the Media Explorer

When previewing files in the Media Explorer, Alt+P toggles "Preserve pitch
when tempo-matching or changing play rate."

---

## 4. Stretch Algorithms: Full Details

### 4.1 Elastique 3.3.3 Pro (Recommended Default)

**Best for:** Polyphonic sources -- guitars, keyboards, drum loops, full mixes,
anything with multiple simultaneous pitches.

**How it works:** Phase-vocoder-based algorithm from zplane. It analyzes the
frequency content in overlapping windows and resynthesizes at the new rate
while maintaining pitch.

**What happens if you use it on the wrong source:** Works acceptably on
monophonic sources too, but Soloist will sound cleaner on solo vocals or solo
instruments because Pro's polyphonic analysis adds unnecessary complexity.

**Sub-options (second dropdown):**

Operation modes:
- **Time** -- Favors timing accuracy. Transients stay where they should be,
  but pitch may have slight artifacts. Best for rhythmic material.
- **Pitch** -- Favors pitch accuracy over timing. Notes sustain more cleanly,
  but transients may smear slightly. Best for melodic/harmonic content.
- **Tape** -- Locks pitch shift to time stretch. Behaves like tape speed
  change but through the Elastique engine. Not commonly needed.

Processing options:
- **Balanced** -- General purpose. Use this when you are unsure.
- **Tonal** -- Optimized for sustained tonal/melodic content. Reduces
  metallic artifacts on held notes.
- **Optimised Transient** -- Better preservation of drum hits, plucks, and
  other sharp attacks. Use this for drum loops or percussive material.
- **Optimised No Pre-echo Reduction** -- Some stretching algorithms introduce
  a faint "pre-echo" (ghost of a transient appearing just before the actual
  transient). This option disables the pre-echo filter. Use it if the
  pre-echo reduction is causing other artifacts, or for non-percussive
  material where pre-echo is not a concern.

Channel options:
- **Mid/Side** -- Processes mid and side channels separately. Can improve
  stereo imaging on stereo sources.
- **Synchronised** -- Ensures left and right channels stay phase-aligned.
  Important for material that will be summed to mono.

### 4.2 Elastique 3.3.3 Efficient

**Best for:** Complex polyphonic material (full mixes, dense arrangements)
where CPU usage matters.

**How it differs from Pro:** Slightly lower quality but noticeably better CPU
performance. At moderate stretch amounts (within +/- 20% of original tempo),
the difference is hard to hear. At extreme stretches, Pro pulls ahead.

**When to use it:** Real-time playback of many stretched items simultaneously,
or when working on an older/slower machine.

### 4.3 Elastique 3.3.3 Soloist

**Best for:** Monophonic sources -- solo vocals, solo instruments, dialogue,
any single-pitch-at-a-time content.

**How it works:** Uses a monophonic pitch-tracking algorithm instead of the
polyphonic phase vocoder. This gives cleaner results on single voices because
it does not have to resolve the ambiguity of overlapping pitches.

**What happens if you use it on polyphonic material:** It will try to track a
single pitch and mangle everything else. Chords will sound warped and
artifacts will be severe. Never use Soloist on a drum loop, a chord
progression, or a full mix.

**When to use it over Pro:** Any time you have a single voice, a single
instrument playing one note at a time, narration, or a monophonic synth line.
The improvement over Pro is most audible on sustained notes and slow passages.

### 4.4 Elastique 2.2.8 Variants

Older versions of the Elastique engine. Still available for compatibility:
- **Elastique 2.2.8 Pro** -- Polyphonic.
- **Elastique 2.2.8 Efficient** -- Lower CPU.
- **Elastique 2.2.8 Soloist** -- Monophonic.

Generally, prefer the 3.3.3 versions. The 2.2.8 variants may sound slightly
different, so if you have a project that was mixed with 2.2.8, keep it for
consistency.

### 4.5 Formant Preservation (Elastique Option)

**What formants are:** Formants are the resonant frequency peaks created by
the shape of a vocal tract (or instrument body). They are what make an "ah"
sound different from an "ee" sound, and what makes one person's voice
recognizable from another's.

**The problem formant preservation solves:** When you pitch-shift audio up
without formant preservation, the formants shift up too, creating the
"chipmunk effect" -- the voice sounds like a small cartoon character. Shifting
down without formant preservation creates a "giant" or "demon" effect.

**How to enable it:** In the Elastique sub-options dropdown (second dropdown
in Item Properties), select one of the formant preservation levels.

**Available levels and what they do:**

| Level | What It Preserves | When to Use It |
|-------|-------------------|----------------|
| Lowest Pitches | Formants of low-frequency content | Bass vocals, kick drums, bass instruments |
| Lower Pitches | Low-to-mid formant range | Male vocals in lower registers |
| Low Pitches | Mid-low range | General male vocals |
| Most Pitches | Broad formant preservation | **Default choice for most vocal work** |
| High Pitches | Mid-high range | Female vocals, tenor range |
| Higher Pitches | High formant range | Soprano vocals, bright instruments |
| Highest Pitches | Top of the formant range | Very high-pitched sources, children's voices |

**Practical guidance:**
- For pitch shifts of 1-2 semitones, formant preservation is barely noticeable.
- For shifts of 3-6 semitones, formant preservation makes a significant
  difference on vocals and speech.
- For shifts of an octave or more, formant preservation is essential but may
  still sound unnatural. No algorithm perfectly preserves formants at extreme
  shifts.
- Start with "Most Pitches" and only change it if the result sounds wrong. If
  the low end of the voice sounds hollow, try a lower setting. If sibilants
  or high harmonics sound artificial, try a higher setting.
- Formant preservation adds CPU load. Do not enable it on non-vocal material
  where it provides no benefit (drums, noise, pads).

### 4.6 Rubber Band Library

**Best for:** An open-source alternative to Elastique, added in REAPER v5.60.

**Character:** Generally clean on moderate stretches. Different artifact
profile from Elastique -- some users prefer it on certain material.

**When to use it:** If you find Elastique produces an artifact on a specific
item that Rubber Band does not, or if you prefer its sound character. Also
useful if you are working on a project that might be opened in other DAWs that
use Rubber Band.

### 4.7 SoundTouch High Quality

**Best for:** Moderate time stretching where low CPU is important.

**Limitations:** Lower quality than Elastique at extreme settings. Produces
more audible "phasing" artifacts on sustained notes. Reasonable for
non-critical applications.

### 4.8 Simple Windowed

**Best for:** Creative/lo-fi effects, or understanding how time-stretching
works at a fundamental level.

**How it works:** Cuts the audio into overlapping windows of a fixed size
(e.g., 50ms) and crossfades between them. This is the simplest possible
time-stretch algorithm.

**Parameters:**
- **Window size** (e.g., 50ms): Larger windows preserve more tonal quality
  but smear transients. Smaller windows preserve transients but create more
  tonal artifacts.
- **Fade percentage** (e.g., 50%): How much each window overlaps with the
  next. Higher values = smoother crossfades but more "chorus-like" doubling.

**What it sounds like:** At moderate stretches, a slight "granular" or
"chorus" quality. At extreme stretches, obvious repeating/stuttering artifacts.
Useful for deliberately lo-fi or glitchy sound design.

### 4.9 Rrreeeaaa

**Best for:** Extreme time stretching for sound design. Creating ambient pads,
drones, and textures from any source audio.

**What it does:** Rrreeeaaa is a REAPER-native spectral stretching algorithm
introduced in REAPER v6.57. Unlike Elastique, which tries to preserve the
original character of the audio, Rrreeeaaa deliberately transforms the audio
into something new. It does NOT preserve transients -- instead, it smears
everything into a continuous, evolving texture.

**What it sounds like:** Spacey, reverberant, ethereal. A 2-second drum hit
stretched to 30 seconds with Rrreeeaaa becomes a slowly evolving ambient pad.
Vocals become ghostly, choir-like washes. Even percussive material becomes
smooth and atmospheric.

**How to set it up and use it (step by step):**

1. Import or select the audio item you want to stretch.
2. Press F2 to open Item Properties.
3. Tab to the stretch algorithm dropdown.
4. Select "Rrreeeaaa" from the list.
5. In the sub-options dropdown to the right, you will find options to adjust:
   - **FFT size** -- Controls the spectral resolution. Larger FFT = smoother,
     more "washed out" result. Smaller FFT = more granular, more of the
     original texture preserved. Start with the default.
   - **Analysis and synthesis options** -- These control how the spectral data
     is analyzed and resynthesized. Different combinations produce different
     textures from the same source. Experiment with these.
6. Click Apply or OK.
7. Now stretch the item: hold Alt and drag the right edge far to the right.
   Rrreeeaaa is designed for extreme stretches -- try 400%, 800%, or even
   longer.
8. Play back and listen. Adjust the sub-options and re-render if needed.

**Practical tips for Rrreeeaaa:**
- Source material with rich harmonic content (orchestral hits, vocal phrases,
  textured synths) produces the most interesting results.
- Short, bright source material (a cymbal crash, a vocal syllable) can be
  stretched into minutes-long evolving textures.
- It is NOT suitable for general-purpose stretching. If you use it to match
  audio to tempo, it will sound like an ambient pad, not like the original
  audio played slower.
- Layer multiple Rrreeeaaa-stretched items from different sources for rich
  ambient soundscapes.
- Try automating the playback rate for evolving speed changes within a single
  stretched item.

### 4.10 CDP Extension (Stretch Time Mode)

An external extension providing additional time-stretch capabilities. Must be
installed separately. See reaperblog.net for tutorials.

---

## 5. Pitch Shifting (Without Changing Length)

Pitch shifting changes the pitch while keeping the item the same length. This
is the inverse of time stretching with preserve pitch off.

### Keyboard Shortcuts for Pitch Shifting Selected Items

| Shortcut | Effect |
|----------|--------|
| Shift+7 | Pitch down one cent |
| Shift+8 | Pitch up one cent |
| Shift+9 | Pitch down one semitone |
| Shift+0 | Pitch up one semitone |
| Control+Backspace | Reset item pitch to zero |

There are also unbound actions for pitch up/down one octave.

### Via Item Properties

1. Press F2 to open Item Properties.
2. Tab to the "Pitch adjust (semitones)" field.
3. Enter a value (positive = up, negative = down).
4. The stretch algorithm and formant settings control the quality.
5. Press Enter or Apply.

### Pitch Envelope

For pitch changes that vary over time, use the pitch envelope:
- Control+Alt+Shift+P toggles the take pitch envelope visibility (OSARA).
- Add envelope points to create gradual pitch bends.

---

## 6. Stretch Markers: Detailed Procedures

Stretch markers let you stretch different sections of an item by different
amounts. Instead of the entire item playing at one rate, each segment between
markers can have its own stretch ratio. This is essential for:
- Tightening timing of a live performance to the grid.
- Aligning a vocal to a backing track.
- Correcting individual note timing without affecting surrounding notes.

### 6.1 Placing Stretch Markers Manually

1. Select the item you want to work with.
2. Position the edit cursor at the point where you want a stretch marker.
   (Navigate using arrow keys, or use Tab/Shift+Tab to move between
   transients.)
3. Press Control+M to add a stretch marker at the current cursor position.
4. Repeat for each point you want to mark -- typically at the beginning of
   each note or beat that needs adjustment.

Alternatively, with a mouse: hold Control+Alt and click on the item at the
desired position. A diamond-shaped marker appears on the item.

### 6.2 Placing Stretch Markers Automatically (Dynamic Split)

This is the fastest method for rhythmic material. Dynamic Split detects
transients and places stretch markers at each one.

**Full procedure:**

1. Select the item (or items) you want to process.
2. Press D to open the Dynamic Split dialog. (In the OSARA keymap, D is
   bound to "Edit: Dynamic split items...")
3. In the Dynamic Split dialog:
   a. Under "Split action" or similar, make sure "At transients" is selected
      (checked). Deselect any gating options unless you also want silence
      removal.
   b. Under "Action to perform," select "Replace stretch markers in selected
      items" (NOT "Split selected items"). This is critical -- if you select
      "Split," it will cut the item into pieces instead of placing markers.
   c. Adjust "Transient sensitivity" using the "Set Transient Sensitivity"
      button at the bottom of the dialog. Higher sensitivity and lower
      threshold = more markers detected. You will see dashed vertical lines on
      the waveform showing where markers will be placed.
   d. Preview the marker placement visually (sighted users) or by the count
      of detected transients.
4. Press Split (or the equivalent apply button) to create the markers.
5. The dashed preview lines are replaced by actual stretch markers that you
   can now move.

**Tips for sensitivity:**
- For a drum track, high sensitivity works well because transients are sharp.
- For a vocal, lower sensitivity avoids placing markers on every breath and
  consonant.
- If too many markers are placed, you can remove individual ones later
  (Alt+click on a marker, or position cursor and use the remove action).

### 6.3 Moving Stretch Markers

**With the mouse:**
- Click and drag a stretch marker left or right. Audio before the marker
  compresses or expands; audio after the marker does the opposite.
- Shift+drag: Ignores snap settings (free movement).
- Shift+Alt+drag: Moves a pair of adjacent markers simultaneously, preserving
  the relative stretch between them.
- Alt+drag on the audio between markers: Repositions the underlying audio
  beneath the markers without moving the markers themselves (slip editing
  within the stretched region).

**With the keyboard (accessible method using OSARA):**
1. Select the item.
2. Press Control+' (apostrophe) to go to the next stretch marker, or
   Control+; (semicolon) to go to the previous stretch marker. OSARA will
   announce the stretch marker position.
3. Once focused on a stretch marker, move the edit cursor to the desired new
   position for that marker.
4. Press Control+Alt+M (OSARA: Move last focused stretch marker to current
   edit cursor position).

This keyboard method is the primary accessible workflow for adjusting stretch
markers.

### 6.4 Snapping Stretch Markers to the Grid

This is the quickest way to quantize audio timing:

1. Place stretch markers at each transient (manually or via Dynamic Split).
2. Right-click the item.
3. Navigate to "Stretch markers" in the context menu.
4. Select "Snap to grid."

REAPER will move each stretch marker to the nearest grid line, automatically
stretching or compressing the audio between markers to align beats to the grid.

**When this works well:** Drum tracks, rhythmic guitar parts, bass lines --
any material with clear transients that should land on grid lines.

**When this does NOT work well:** Rubato passages, legato vocals, ambient
material -- anything where beats should NOT be on the grid.

### 6.5 Removing Stretch Markers

- **Remove one marker:** Alt+click on the marker (mouse), or position cursor
  at the marker and use the action "Item: remove stretch marker at current
  position" (can be bound to a key via Action List).
- **Remove all markers from an item:** Right-click the item > Stretch markers
  > Remove all stretch markers.

### 6.6 Grouping Items for Stretch Marker Phase Coherence

When you have multi-microphone recordings of the same source (e.g., drums
recorded with multiple mics), you must group the items before adjusting
stretch markers. Otherwise, moving a marker on one item will shift its timing
relative to the others, causing phase cancellation and comb filtering.

1. Select all items that were recorded simultaneously (e.g., all drum mic
   items at the same time position).
2. Press G to group them.
3. Now when you adjust a stretch marker on any one item in the group, the
   corresponding markers on all grouped items move together.

---

## 7. Elastique Operation Modes Explained

All Elastique variants (Pro, Efficient, Soloist) offer these operation modes:

### Time Mode
Prioritizes keeping events at the correct point in time. Rhythmic attacks and
transients stay anchored to their original positions. Pitch accuracy may
suffer very slightly on sustained notes. **Use this for:** drums, percussion,
rhythmic material, anything where groove matters most.

### Pitch Mode
Prioritizes clean pitch reproduction. Sustained notes and harmonics sound
cleaner, but transients may shift slightly in time or lose some sharpness.
**Use this for:** sustained vocals, pads, string sections, anything where
tonal purity matters most.

### Tape Mode
Links pitch and time together, like a tape machine running at a different
speed, but processed through the Elastique engine. Differs from simply turning
off "preserve pitch" because the Elastique processing chain is still active.
**Rarely needed** -- in most cases, just uncheck "preserve pitch" instead.

---

## 8. Algorithm Selection Quick Reference

| Source Material | Recommended Algorithm | Sub-option |
|----------------|----------------------|------------|
| Full mix / master | Elastique 3.3.3 Pro | Time, Balanced |
| Drum loop | Elastique 3.3.3 Pro | Time, Optimised Transient |
| Solo vocal | Elastique 3.3.3 Soloist | Pitch |
| Solo instrument (monophonic) | Elastique 3.3.3 Soloist | Pitch |
| Dialogue / narration | Elastique 3.3.3 Soloist | Time |
| Chord instrument (guitar, piano) | Elastique 3.3.3 Pro | Time, Tonal |
| Dense mix, many items, CPU limited | Elastique 3.3.3 Efficient | Time, Balanced |
| Sound design: extreme stretch | Rrreeeaaa | Experiment with FFT/analysis |
| Sound design: lo-fi/glitch | Simple Windowed | Adjust window size and fade |
| Pitch shift vocals > 3 semitones | Elastique 3.3.3 Soloist | + Formant: Most Pitches |
| Pitch shift vocals > octave | Elastique 3.3.3 Soloist | + Formant: match source range |

---

## 9. Common Problems and Solutions

### "Chipmunk" or "giant" voice after pitch shift
Enable formant preservation. Use Soloist mode for solo vocals. Start with
"Most Pitches" formant level.

### Metallic or "robotic" artifacts on stretched audio
Try switching from Pro to Soloist (if monophonic) or from Balanced to Tonal
processing mode. Reduce the stretch amount if possible.

### Pre-echo (ghost of a transient before the actual hit)
Switch to "Optimised No Pre-echo Reduction" -- confusingly named, this option
disables the pre-echo reduction filter which can sometimes cause artifacts
worse than the pre-echo itself. Or try "Optimised Transient."

### Flamming / doubled transients after stretching drums
Use stretch markers at each hit instead of uniform stretching. Switch to
"Optimised Transient" processing mode.

### Stretched audio sounds "warbly" or "phasey"
The stretch amount may be too extreme for the algorithm. Try Rrreeeaaa for
extreme stretches (if you want a texture), or try a different algorithm. For
moderate stretches, switch between Pro and Rubber Band to see which handles
your specific material better.

### Audio sounds wrong after changing project tempo
Check if "Preserve pitch" is set correctly on your items. If items were
imported at a specific tempo and the project tempo changed, REAPER may be
auto-stretching them. Open Item Properties (F2) and check the playback rate.
Reset to 1.0 with Control+Alt+Backspace if needed.

---

## 10. Transport Playrate vs. Item Rate

These are two different things:

**Transport playrate** changes the speed of the entire project during
playback. It does not modify items. Useful for practicing along with a track
at a slower speed.

| Shortcut | Effect |
|----------|--------|
| Shift+= | Increase playrate by ~0.6% (10 cents) |
| Shift+- | Decrease playrate by ~0.6% (10 cents) |
| Control+Shift+= | Increase playrate by ~6% (1 semitone) |
| Control+Shift+- | Decrease playrate by ~6% (1 semitone) |
| Control+Shift+Backspace | Reset playrate to 1.0 |

There is also an unbound action: "Transport: Toggle preserve pitch in audio
items when changing master playrate."

**Item rate** changes the speed of a single item permanently (until you change
it back). This is what all the stretching algorithms act on.

---

## Sources

- [Sound On Sound -- Stretch In Time](https://www.soundonsound.com/techniques/stretch-time) -- Detailed article on stretch markers, Dynamic Split, and Elastique modes in REAPER.
- [The REAPER Blog -- Extreme Time Stretching](https://reaper.blog/2017/10/extreme-time-stretching/) -- Comparative test of all stretch algorithms at extreme (4x) settings.
- [Envato Tuts+ -- How to Stretch Audio in Reaper](https://music.tutsplus.com/how-to-stretch-audio-in-reaper--cms-107670t) -- Step-by-step tutorial covering Alt+drag, item properties, stretch markers, and snap-to-grid.
- [ReaperTips -- Rrreeeaaa Stretching Mode](https://www.reapertips.com/post/rrrreeeaaaa-new-stretching-mode-in-reaper) -- Overview of the Rrreeeaaa mode for extreme sound design stretching.
- [The REAPER Blog -- What's New in v6.57](https://reaper.blog/2022/05/6-57-update/) -- Release notes for Rrreeeaaa introduction.
- [OSARA README](../osara/osara-readme.md) -- Stretch marker navigation and movement shortcuts (Control+', Control+;, Control+Alt+M).
- [Shortcut Key List](../reaper-accessibility-wiki/shortcut-key-list.md) -- Full keyboard shortcut reference including pitch and rate adjustments.
