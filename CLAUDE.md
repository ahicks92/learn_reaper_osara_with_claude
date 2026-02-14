# Reaper + OSARA Learning Project

The user is blind, uses NVDA screen reader, and runs Reaper DAW with the OSARA
accessibility extension. They are a programmer with a synthesis coding background.
They have the Sonniss GDC sound bundles and know about Zapsplat.

## Project Contents

- `reaper_audio_editing_tutorial.md` -- Tutorial we wrote covering splitting,
  looping, time stretching, fast auditioning, and efficient export workflows.
  All shortcuts assume the OSARA key map.
- `llm-reference/` -- Reference library for reconstructing "talk to the manual"
  context. See its CLAUDE.md for the full file index.
- `osara_repo/` -- Cloned OSARA git repository (source code + documentation).

## Key Facts

- The OSARA key map is active. F6 = Toggle Solo (not cycle panels).
- SWS/S&M extension is installed.
- Reaper config lives at `C:\Users\YOUR_USERNAME\AppData\Roaming\REAPER\`.
- The user's actual keymap is at `llm-reference/user-config/reaper-kb.ini`.
- Media Explorer must be undocked (Shift+D) for screen reader accessibility.
  Switch to it with Alt+Tab since there's no panel-cycle shortcut.

## How to Answer Reaper Questions

When the user asks about Reaper, load reference files from `llm-reference/` as
needed. Start with these based on the topic:

| Topic | Primary File(s) |
|-------|----------------|
| Keyboard shortcuts | `llm-reference/osara/osara-readme.md`, `llm-reference/reaper-accessibility-wiki/shortcut-key-list.md` |
| User's actual bindings | `llm-reference/user-config/reaper-kb.ini` |
| Basic editing workflows | `llm-reference/reaper-accessibility-wiki/basic-editing.md` |
| FX / plugins | `llm-reference/reaper-accessibility-wiki/working-with-fx.md` |
| Rendering / export | `llm-reference/reaper-official/render-options.md`, `llm-reference/reaper-official/batch-export-guide.md` |
| Time stretching | `llm-reference/reaper-official/time-stretch-modes.md` |
| Media Explorer | `llm-reference/reaper-official/media-explorer-guide.md` |
| Sound design workflow | `llm-reference/reaper-official/sound-design-workflow.md` |
| MIDI editing | `llm-reference/reaper-accessibility-wiki/midi-editor.md` |
| SWS actions | `llm-reference/sws/sws-actions.md`, `llm-reference/reaper-accessibility-wiki/sws-power.md` |
| Recording | `llm-reference/reaper-accessibility-wiki/recording.md` |
| Automation | `llm-reference/reaper-accessibility-wiki/automation.md` |
| Preferences / setup | `llm-reference/reaper-accessibility-wiki/reaper-preferences.md` |
