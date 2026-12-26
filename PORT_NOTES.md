# BetterEdit New (port to GD 2.2091 / Geode 6.1)

Fork of [HJfod/BetterEdit](https://github.com/HJfod/BetterEdit) (LGPL-3.0, see LICENSE) by Frozencove.
All original credit goes to HJfod and the BetterEdit contributors.

## Status
Work in progress. The source is not yet compiled against Geode 6. Build it with the GitHub Actions workflow
(Actions tab -> "Build BetterEdit New (Android)" -> Run workflow) and fix the reported compiler errors.

## Done so far
- mod.json: new id `frozencove.betteredit-new`, geode 6.1.0, GD 2.2091
- `gd::string` -> `std::string` (CopyParticleString, EditMixedValues, HSVPreview)
- Keybinds: create loop and select-all-left/right moved to `EditorUI`; Build Helper, Align X/Y no longer exist in 2.209 (show a notice)

## Known work left (from comparing bindings 2.2081 -> 2.2091 and the Geode 6 changelog)
- `geode::TextInput` was rewritten (15 files use it)
- `geode::MDTextArea` was rewritten (AboutBEPopup, ChangelogPopup)
- `geode::Button` / `Toggler` / `SliderNode` callbacks became events (13 files use Geode UI nodes)
- Geode keybind system reworked and integrated with RobTop's (Keybinds.cpp)
- Editor pause menu reworked; built-in autosave/backups in 2.209 may overlap BetterEdit's backups
- Dependencies (`geode.node-ids`, `hjfod.gmd-api`, `cvolton.level-id-api`, `alphalaneous.editortab_api`) need versions that support 2.2091: update in mod.json
