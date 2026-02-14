# LLM Reference: Reaper + OSARA Accessible Audio Editing

This directory contains reference material for answering questions about Reaper
DAW with OSARA screen reader accessibility. Load files as needed for context.

## Quick Lookup Guide

- **Keyboard shortcuts:** `osara/osara-readme.md` (definitive), `reaper-accessibility-wiki/shortcut-key-list.md`
- **User's actual bindings:** `user-config/reaper-kb.ini` (may differ from OSARA defaults)
- **Editing workflows:** `reaper-accessibility-wiki/basic-editing.md`
- **FX/plugins:** `reaper-accessibility-wiki/working-with-fx.md`
- **Export/render:** `reaper-official/render-options.md`, `reaper-official/batch-export-guide.md`
- **Time stretching:** `reaper-official/time-stretch-modes.md`
- **Media Explorer:** `reaper-official/media-explorer-guide.md`
- **Sound design:** `reaper-official/sound-design-workflow.md`

## File Inventory

### osara/ -- OSARA Extension (Screen Reader Accessibility)
| File | Description |
|------|-------------|
| `osara-readme.md` | Complete OSARA documentation: all shortcuts, features, configuration, parameter lists, peak watcher, MIDI editor, noncontiguous selection. Single most important reference file. |
| `osara-default-keymap.ini` | Raw OSARA default keymap for Windows (reaper-kb.ini format). |

### user-config/ -- User's Actual Reaper Configuration
| File | Description |
|------|-------------|
| `reaper-kb.ini` | User's actual keyboard shortcuts (~27k lines, may include custom bindings). |
| `reaper.ini` | User's Reaper preferences and settings. |
| `reaper-extstate.ini` | Extension state data (SWS, OSARA, other extensions). |
| `reaper-mouse.ini` | Mouse modifier configuration. |

### reaper-accessibility-wiki/ -- Reaper Accessibility Wiki Articles
| File | Description |
|------|-------------|
| `main-page.md` | Wiki main page: overview and getting started. |
| `all-pages-list.md` | Complete list of all wiki pages. |
| `basic-editing.md` | Navigation, splitting, trimming, takes, ripple editing, crossfading, groups. |
| `shortcut-key-list.md` | Comprehensive shortcut reference by category. |
| `recording.md` | First recording guide: input setup, arming, monitoring. |
| `rendering-and-exporting.md` | Render dialog and Consolidate/Export Tracks. |
| `working-with-fx.md` | All bundled Cockos plugins (ReaComp, ReaEQ, ReaFir, etc.). |
| `track-and-item-management.md` | Tracks, folders, creation, navigation. |
| `reaper-preferences.md` | Preferences organized by section. |
| `project-setup.md` | Project setup and settings. |
| `automation.md` | Accessible automation with OSARA. |
| `midi-editor.md` | MIDI editing with OSARA. |
| `sws-power.md` | SWS extension features for accessible workflows. |
| `osara-wiki-page.md` | Wiki's OSARA overview (supplements the readme). |
| `custom-actions.md` | Placeholder -- see sws-power.md for macro info. |

### reaper-official/ -- Reaper Official Docs and Community Guides
| File | Description |
|------|-------------|
| `render-options.md` | Full render dialog: sources, bounds, formats, wildcards, normalization. |
| `time-stretch-modes.md` | All stretch algorithms: Elastique 3, Rubber Band, SoundTouch, etc. |
| `media-explorer-guide.md` | Media Explorer: navigation, preview, search, metadata, databases. |
| `sound-design-workflow.md` | Project setup, folder hierarchy, regions for game audio, batch conversion. |
| `batch-export-guide.md` | Region rendering, render queue, batch converter, stem rendering. |

### sws/ -- SWS Extension
| File | Description |
|------|-------------|
| `sws-overview.md` | SWS extension feature overview. |
| `sws-actions.md` | SWS action IDs, top features, how to access the action list. |
| `BR.ini` | User's SWS BR extension config. |
| `sws-autocoloricon.ini` | User's SWS auto-color/icon config. |

## Context Notes

- User is blind, uses NVDA screen reader with OSARA.
- Programmer with synthesis coding background.
- Has Sonniss GDC bundles, knows Zapsplat.
- OSARA key map is active. All shortcuts assume OSARA key map.
- SWS/S&M extension is installed.
- Reaper config at `C:\Users\YOUR_USERNAME\AppData\Roaming\REAPER\`.
