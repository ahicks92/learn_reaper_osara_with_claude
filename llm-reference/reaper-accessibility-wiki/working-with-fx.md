# ReaEffects Guide

> Source: https://reaperaccessibility.com/wiki/ReaEffects_guide

## Overview

A comprehensive guide to COCKOS plug-ins supplied with REAPER (version 2.00, March 2016). Covers audio effects, their parameters, and operation methods.

## Core FX Plugin Interface Elements

| Element | Function |
|---------|----------|
| **Preset dropdown** | Lists presets and user-added settings |
| **+ menu** | Manage presets, patches, banks, compatibility settings |
| **Pin to top toggle** | Keeps window on top of others |
| **FX bypass toggle** | Engages/disengages plugin |
| **Wet/dry mix** | Balances processed vs. unprocessed signal (0-100%) |
| **UI toggle** | Switch between custom and vanilla GUI |
| **Plug-in pin connector** | Routes audio/MIDI across channels |
| **Parameter menu** | Creates automation envelopes, control surfaces, aliases |

## ReaComp (Compressor)

Smooths volume variations between loud and quiet sections. Key parameters:

- **Threshold**: Volume level where compression begins
- **Attack**: Response speed to threshold reaching
- **Release**: Speed returning to normal after threshold drops
- **Ratio**: Compression amount (2:1 = 2dB input = 1dB output)
- **Knee size**: Range for gradual ratio application
- **Auto make up**: Compensates output volume loss

## ReaControlMIDI

Creates and sends MIDI control messages in real-time for MIDI tracks/items.

- Bank/program selection
- Transpose notes by semitones
- Scale snapping (Major, Minor, Pentatonic, etc.)
- Up to 5 simultaneous control change parameters
- System exclusive message editing
- Automation envelope support

## ReaDelay

Multi-tap delay effect with independent pages for each tap.

- **Length**: Time (ms) or musical note fractions
- **Feedback**: Returns delay into original signal
- **Filters**: High/low pass frequency limits
- **Resolution**: Bit depth reduction (emulates vintage gear)
- **Stereo width**: Narrows delayed signal image
- **Pan/Volume**: Per-tap control

## ReaEQ (Parametric Equalizer)

Adjusts frequency spectrum using up to 4+ bands (customizable).

Band types:
- Low/High shelf
- Band (centered on frequency)
- Low/High pass, All pass
- Notch, Band pass

Parameters per band:
- **Frequency (Hz)**: Target frequency
- **Gain (dB)**: Boost/cut amount
- **Bandwidth (oct)**: Range width in octaves
- **Type**: Filter classification

Additional: Log-scale automation, phase display, flip all bands option

## ReaFir (Multi-Purpose Processor)

Five independent modes; use separate instances for combined functions.

### Shared Controls
- Graph display window (red=user curve, yellow=analysis)
- FFT size (larger=more precise, higher CPU)
- Edit modes: Points (flat/smooth), Precise
- Output gain adjustment
- Reduce artifacts toggle

### Modes

**EQ Mode**: Gain/attenuation at different frequencies

**Gate Mode**: Filters audio below threshold; gates specific frequency ranges

**Compressor Mode**: Multi-band compression with custom per-band thresholds; ratio range 1.01:1 to 100:1

**Convolve L/R Mode**: Filters left channel with right channel; shows frequency balance in mix

**Subtract Mode**: Noise reduction via profile building
- Enable "Automatically build noise profile" during noise-only section
- Save preset after building profile

## ReaGate (Noise Gate)

Filters sound below threshold level. Eliminates unwanted noise.

- **Threshold**: Input level below which gate engages
- **Pre-open**: Look-ahead milliseconds
- **Attack**: Gate reopening speed
- **Hold**: Duration gate stays open after signal falls
- **Release**: Gate closing speed
- **Hysteresis**: Flexibility margin preventing chatter
- **RMS Size**: Calculation period
- **Send MIDI on open/close**: Trigger MIDI messages
- **Invert gate (duck)**: Phase cancellation for sidechain ducking

## ReaInsert

Routes audio/MIDI to external hardware devices.

- Send/return volume controls
- Hardware output/input selection
- MIDI device and channel routing
- Delay compensation (auto-detect or manual)

## ReaPitch

Raises/lowers pitch or adjusts formants (spectral peaks defining sound character).

- Multiple shifters (default: one page)
- **Shift controls**: Full range, cents (1/100th semitone), semitones, octaves
- **Formant shift**: Adjust spectral characteristics
- Volume/pan per shifter
- Pitch shift algorithm selection (Sound Touch, Dirac, Elastique variants)

## ReaTune

Three modes for pitch processing.

### Tuning Mode
- Analyzes incoming audio pitch in real-time
- Window size/overlap settings
- Reference note selection
- MIDI event triggering on pitch changes

### Automatic Correction Mode
- Key/mode selection (Major, Minor, Chromatic, modes, scales)
- Note filtering (enable/disable individual notes)
- Attack time before correction
- Algorithm selection

### Manual Correction Mode
- Draw horizontal pitch correction bars
- Drag bars left/right or up/down
- Delete via selection + Delete key
- Prevent octave shifts toggle
- Prevent overlapping segments option

## ReaVerb (Advanced Reverb)

Modular reverb builder combining: Echo Generator, Reverb Generator, Convolution File, Filters, Normalize, Reverse, Time/Gain/Stretch.

### Overall Controls
- Wet/dry mix
- Module management (add/remove/reorder)
- Stereo width, pan, pre-reverb delay
- Performance options: Max FFT, Zero Latency (ZL), Low Latency (LL)

### Echo Generator
- Start position, length, spacing
- Feedback variation (error, error distribution)
- Start/end volume ramping

### Reverb Generator
- Room size simulation
- Decay length, dampening
- Stereo width

### File (Convolution)
- Load impulse response files
- Normalize/attenuate options
- Test tone generation, deconvolution

### Filter Module
- High/low pass filtering on reverb signal

### Normalize/Reverse Modules
- Gain adjustment, reversed reverb mixing

### Time/Gain/Stretch
- Length modification, gain adjustment
- Impulse stretching/shrinking, width/pan control

## ReaVerbate (Simple Reverb)

Simpler alternative to ReaVerb.

- Room size/dampening
- Stereo width
- Initial delay (creates space sensation)
- High/low pass filters

## ReaVocode (Vocoder)

Creates robotic/synthetic tones by modulating one track with another.

### Setup
1. Record vocal on Track A
2. Record synthesizer on Track B (bland sound preferred)
3. Set both tracks to 4 channels, disable master sends
4. Create new track, insert ReaVocode
5. Send Track A (detector) to channels 1/2
6. Send Track B (modulator/carrier) to channels 3/4

### Controls
- Wet/dry/mod dry mix
- Band quantity (frequency bands)
- Invert signal inputs toggle
- Stereo mode

## ReaVoice (MIDI-Controlled Pitch Shifter)

Creates vocal harmonies from MIDI input.

### Setup
1. Record vocal track
2. Create new track below vocal
3. Send vocal (pre-FX) to new track
4. Insert ReaVoice
5. Arm for MIDI recording, enable input monitoring
6. Play keyboard while track plays

### Parameters
- Wet/dry mix, gain
- Max voices (1-8 harmonies)
- Attack/sustain/release envelope
- MIDI channel selection
- Center note (semitone offset)
- Pitch shift algorithm selection
- Stereo mode

## ReaXcomp (Multiband Compressor)

ReaComp functionality split across frequency bands (default: 4 bands).

Per-band controls:
- **Top frequency**: Band upper limit
- **Threshold**: Compression engagement level (draggable on graph)
- **Ratio**: Compression amount
- **Knee**: Smooth threshold transition range
- **Attack/Release**: Response timing
- **Auto make up gain**: Compensate level loss
- **Program dependent release**: Adjust response by frequency/amplitude

Graph editing:
- Drag vertical blue lines to adjust band frequency boundaries
- Drag band number up/down for threshold adjustment

## ReaSamplomatic5000 (Sample Player)

MIDI-triggered sample playback with velocity sensitivity.

Modes: Freely configurable, Sample (ignores MIDI note), Note (semitone shifted)

- Import from arrange window or file browser
- Volume/pan with velocity mapping
- Pitch offset and pitch bend
- ADSR envelope (attack/decay/sustain/release)
- Loop support with crossfade
- Round-robin (alternate samples on repeat)
- Max concurrent voices
- Resample quality options
- Sample caching settings

## ReaSynth (Synthesizer)

MIDI-playable subtractive synthesizer.

- Volume, tuning controls
- ADSR envelope (attack/decay/sustain/release)
- Wave shape mixing: Square, pulse width, sawtooth, triangle, sine
- Extra sine tune adjustment

## ReaNINJAM

Collaborative Internet music software. Connects to NINJAM server for "fake time" remote sessions with session recording capability.

## ReaStream

Audio/MIDI streaming over LAN. Requires common identifier on both systems; enable send on one machine, receive on other.

## Frequency Spectrum Analyzer

Displays signal frequencies (horizontal axis) vs. bandwidth (vertical).

Controls:
- **Phase**: Show/hide phase noise
- **Integrate**: Smoothing factor (0ms default)
- **Floor**: Quietest graph extent (-120dB default)
- **Windowing**: Blackman-Harris, Blackman, Rectangular, Hamming
- **FFT Size**: Larger=better frequency resolution, slower update, more CPU

FFT sizes at 48kHz:
- 1024 samples = 512 points, ~47Hz minimum, 21ms update
- 2048 samples = 1024 points, ~23Hz minimum, 43ms update
- 4096 samples = 2048 points, ~12Hz minimum, 85ms update

## General Dynamics (Flexible Dynamics Processor)

Compressor/expander/gate with user-drawn curves (no preset thresholds/ratios).

Mouse operations:
- **Click + drag**: Draw straight line
- **Ctrl + click + drag**: Freehand drawing
- **Shift + drag**: Blur tool (smooth sharp angles)
- **Alt + drag**: Erase
- **Shift + right-click + drag**: Zoom
- **Right-click + drag**: Move graph

Detector input options:
- **Main**: Track's own signal
- **Aux**: Sidechain from different track (requires send via channels 3/4)
- **Feedback**: Output fed back to input (use with caution)

Fader controls:
- Detector gain/RMS size
- Input look-ahead, attack, release
- Gain attack/release (rate gain is applied/released)
- Wet/dry mix

## Oscilloscope Meter

Displays waveform voltage over time.

Controls:
- **Retrig**: Trigger on ascending/descending flank, instantly, or any
- **Range**: dB display limits (default 0.0dB)
- **Length**: Time span (default 10Hz)
- **Hold**: Freeze display; drag down for earlier samples

## Spectral Hold (JS Plugin)

Snapshot and hold sound using phase vocoder until release.

Trigger buttons (0-3):
- 0: Update and hold
- 1: Toggle hold (no update)
- 2: Update only
- 3: Stop hold

Parameters:
- **FFT size**: 512-32768 (larger=better tone, more latency/CPU)
- **Analysis/Output overlap**: Sampling frequency
- **Hold volume**: Output level when held
- **Dry mix**: Pre-FX signal levels (during/not holding)
- **Phase increase**: Phase shift effect when holding

## Spectrograph Meter (JS Plugin)

Spectrogram using color to represent frequencies over time.

- **Scroll**: Enable/disable right-to-left display movement
- **FFT Size**: Higher=better frequency resolution (low frequencies); lower=better time resolution (high frequencies/transients)
- **Windowing**: Blackman-Harris, Blackman, Rectangular, Hamming
- **Curve**: Linear (0) or allocate more pixels to low frequencies
- **Gate**: Noise floor; amplitudes below displayed as black

## Super8 (8-Channel Loop Sampler)

MIDI-controlled synchronous looper with 8 independent channels + monitoring output.

Operation:
- First recorded channel sets loop length for all channels
- Recording on empty channel = define loop length simultaneously
- Re-engage record = end loop and start playback or overdub

Per-channel controls (MIDI-mappable or mouse-clickable):
- **Monitoring**: Auto-monitor (record/focused only), always on, always off
- **Reverse**: Reverses sample
- **Record**: Start recording (clear if not playing/recording) or overdub
- **Play**: Start playback or stop if already playing
