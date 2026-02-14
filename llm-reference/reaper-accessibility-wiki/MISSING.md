# Missing Pages - Reaper Accessibility Wiki Fetch Log

## URL Mapping Notes

The originally requested URLs used the pattern `https://reaperaccessibility.com/index.php/Page_Name`
but the wiki actually uses the pattern `https://reaperaccessibility.com/wiki/Page_Name`.

Additionally, some requested topic names did not have exact matches on the wiki. The following
substitutions were made based on the actual pages available:

### Batch 1 (previous fetch)

| Requested Topic | Actual Wiki Page Used | Status |
|----------------|----------------------|--------|
| Rendering_and_exporting | The_render_and_Consolidate/Export_Tracks_Dialogs | Fetched OK |
| Working_with_FX | ReaEffects_guide | Fetched OK |
| Recording | Making_Your_First_Recording | Fetched OK |
| Track_and_item_management | Tracks_and_Track_Folders | Fetched OK |
| REAPER_Preferences | Reaper_Preferences_General | Fetched OK |

### Batch 2 (current fetch)

| Requested URL | Actual Wiki Page Used | File | Status |
|--------------|----------------------|------|--------|
| Reaper_plus!_the_power_of_sws_extensions | (same) | sws-power.md | Fetched OK |
| OSARA | OSARA_readme | osara-wiki-page.md | Fetched OK |
| Custom_actions | No dedicated page exists | custom-actions.md | Placeholder with references |
| Automation | Implementing_accessible_automation | automation.md | Fetched OK |
| The_MIDI_Editor | Editing_midi_in_reaper_using_osara | midi-editor.md | Fetched OK |
| Project_setup_and_settings | Reaper_Preferences_General | project-setup.md | Fetched OK (closest match) |
| Special:AllPages | (same) | all-pages-list.md | Fetched OK |

## Truly Missing Pages

### Custom_actions / Custom_Actions
- No dedicated page exists on the wiki for custom actions.
- The closest content is in the SWS extensions page ("Custom Action Macros" section).
- A placeholder file was created referencing that content.

### Project_setup_and_settings
- No page with this exact name exists.
- Content from `Reaper_Preferences_General` was used as the closest substitute.

### Batch 3 (2026-02-11 fetch)

| Requested URL | File | Status |
|--------------|------|--------|
| Basic_editing | basic-editing.md | Fetched OK (updated) |
| Reaper_shortcut_key_list_by_headings | shortcut-key-list.md | Fetched OK (updated) |
| The_Media_Explorer | media-explorer.md | NOT FETCHED - empty placeholder on wiki |
| Time_selection_and_looping | time-selection-and-looping.md | NOT FETCHED - empty placeholder on wiki |
| Markers_and_regions | markers-and-regions.md | NOT FETCHED - empty placeholder on wiki |

### The_Media_Explorer
- Requested URL: https://reaperaccessibility.com/index.php/The_Media_Explorer
- Status: Page exists on wiki but contains no content (empty placeholder page)
- Attempted alternates: `/wiki/Special:MyLanguage/The_Media_Explorer`, `/index.php/The_media_explorer`

### Time_selection_and_looping
- Requested URL: https://reaperaccessibility.com/index.php/Time_selection_and_looping
- Status: Page exists on wiki but contains no content (empty placeholder page)
- Attempted alternates: `/index.php/Time_Selection_and_Looping`, `/wiki/Special:MyLanguage/Time_selection_and_looping`

### Markers_and_regions
- Requested URL: https://reaperaccessibility.com/index.php/Markers_and_regions
- Status: Page exists on wiki but contains no content (empty placeholder page)
- Attempted alternates: `/index.php/Markers_and_Regions`, `/index.php/Markers_And_Regions`, `/wiki/Special:MyLanguage/Markers_and_regions`

**Note:** These three pages are planned but unwritten articles on the wiki. Relevant keyboard shortcuts for these topics can be found in `shortcut-key-list.md` (see sections: "Time Selection", "Loop Points", "Markers, Tempo/Time Signature Changes, Stretch Markers and Regions"). The `basic-editing.md` file also contains practical guidance on time selection, markers, and related workflows.
