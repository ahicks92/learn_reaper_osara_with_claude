# The Render and Consolidate/Export Tracks Dialogs

> Source: https://reaperaccessibility.com/wiki/The_render_and_Consolidate/Export_Tracks_Dialogs

## Overview

This guide covers Reaper's Render and Consolidate/Export Tracks dialogs for exporting audio projects. Access the Render dialog via **File menu** or **Ctrl+Alt+R** (Win) / **Cmd+Option+R** (Mac). The Consolidate dialog is available through the File menu.

## Rendering Projects and Tracks

The Render dialog allows you to configure:

- **File Name** and save location
- **Sample rate** and file type
- **Resample mode** for quality when mixing different sample rates
- **Render boundaries**: entire project (default), time selections, regions, or custom ranges
- **Source selection**: master track or selected tracks as stems

### Stem Rendering

To export individual tracks as stems: select desired tracks, open Render dialog, choose "Stems - selected tracks" under Source. This creates separate files per track with track effects applied.

### Quick Re-render

After initial render, use **Alt+R** (Win) / **Opt+R** (Mac) to render again with previous settings but a new filename, bypassing the full dialog.

## Consolidate/Export Tracks

This feature consolidates individual tracks rather than the master mix. Key differences from rendering:

- Excludes track effects and volume adjustments
- Creates single files per track from source media or active take
- **Optional**: ignore silent sections, creating separate files for audio portions only

The dialog helps clean up projects by replacing multiple file types with single consolidated files per track.

## Keyboard Shortcuts

| Action | Windows | Mac |
|--------|---------|-----|
| Render project | Ctrl+Alt+R | Cmd+Option+R |
| Re-render with new filename | Alt+R | Opt+R |
| Add to render queue | Ctrl+Alt+Shift+A | Cmd+Option+Shift+A |
| Open render queue | Ctrl+Alt+Q | Cmd+Option+Q |
