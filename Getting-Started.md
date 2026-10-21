# Getting started

## Requirements

- ZOMBI for PC, retail build with the hashes listed in [Engine overview](Engine-Overview)
  (`check_freecam_environment.py` refuses other builds).
- Windows 10/11, Python 3.11 (64-bit is fine: the tool drives the 32-bit game from outside).
- Python packages for the tests only: `unicorn`, `capstone`. The HUD and texture tools use `Pillow`.
- [ffmpeg](https://ffmpeg.org/) for the Cutscenes section (on the PATH, in `C:\ffmpeg\bin`, or
  `"ffmpeg"` in `tool_settings.json`). Videos are converted into `videos/` (`"video_dir"`).
- Default game folder: `C:\Program Files\ZOMBI\ZOMBI`. Elsewhere, set the environment variable
  `ZOMBI_GAME_DIR`, or `"game_dir"` in `05_Script_e_Mod_Sviluppo/tool_settings.json`
  (read by `game_paths.py`, used by every script and test).
- Saves are copied before every trip from `Saved Games\Ubisoft\ZombiU`. If your copy keeps
  them elsewhere, list the folders in `"save_dirs"` in `tool_settings.json`
  (`~` and `%VARIABLES%` are expanded).

### HUD names (optional)

The F3 HUD shows resource names from a catalogue built from your own game archives:

```
py -3.11 -X utf8 05_Script_e_Mod_Sviluppo/audit_unused_content.py
```

Without it the HUD still works and shows "Name not in the catalogue".

## Launch

1. Start ZOMBI and load a save.
2. Run `Avvia_FreeCam.bat`. It checks Python, the game hashes and the required files,
   then attaches `05_Script_e_Mod_Sviluppo/FreeCam.py` to the running game.
   `Avvia_FreeCam.bat --check` runs the checks only.
3. Press F1 in game. F10 closes the tool and restores the original code.

## Hotkeys

| Key | Action |
|---|---|
| F1 | Independent FreeCam: the character stays frozen in place |
| Mouse / WASD / Space / Shift | Look, fly horizontally, up, down |
| 1-9, +/- | Speed presets and fine speed |
| T | Teleport the character to the camera (FreeCam only) |
| F2 | Fullbright on/off. Separate settings for FreeCam (on by default) and normal play |
| F3 | HUD: name, distance and collision of the pointed surface |
| F4 / R | Recall the point saved with F6 |
| F5 | Travel panel: native zone transitions, spawn points, imported maps, cutscene videos |
| F6 | Save the camera point (FreeCam) or a ground point |
| F7 | Freeze / resume time (native world pause; the character stops too, T is refused) |
| F8 | Automatic fall protection on/off |
| F9 | Load the developer test-menu VFX scene |
| F11 | Cheat panel; checked cheats are remembered across sessions |
| F12 / Print | Screenshot to `~\Desktop\ZOMBI_Screenshots` |
| Esc | Release camera and input to the pause menu |
| F10 | Close the tool |

F5 and F11 also work while the game is minimized or another tool window is in front.

## Wii U multiplayer environments (bring your own dump)

The tool can load the five Wii U multiplayer environments (Subway, Bunker, MilitaryCamp,
RoofTop, Stadium) as explorable areas. Only the environments are converted: no multiplayer,
network, second player or rules. You need your own legally obtained Wii U dump of ZombiU
(base + update). Nothing from it is shipped here.

Choose a work folder for the Wii U data (`ZOMBI_WIIU_DIR` or `"wiiu_dir"` in
`tool_settings.json`; default `artifacts/WiiU_Comparison_2026-10-15`) and place the decrypted
dump inside it:

```
<work>/base/content/lynfsatest/BinCafe/          (base game)
<work>/update_v32/content/lynfsatest/BinCafe/    (update, Patch.lin.bfz)
```

Converted maps go to `ZOMBI_WIIU_IMPORT_DIR` / `"wiiu_import_dir"`
(default `artifacts/WiiU_Map_Import_2026-10-16`).

then run:

```
py -3.11 -X utf8 05_Script_e_Mod_Sviluppo/extract_wiiu_assets.py
py -3.11 -X utf8 05_Script_e_Mod_Sviluppo/compare_wiiu_versions.py
py -3.11 -X utf8 05_Script_e_Mod_Sviluppo/wiiu_scene_import.py learn
py -3.11 -X utf8 05_Script_e_Mod_Sviluppo/wiiu_scene_import.py validate
py -3.11 -X utf8 05_Script_e_Mod_Sviluppo/wiiu_scene_import.py build-map Bunker
Installa_Mappe_WiiU.bat install
```

`build-map` builds the environment, the lighting world (lightmaps and effects) and updates the
map's entry in `imported_maps.json`, the catalogue read by the F5 panel; repeat it for each map
(Subway, Bunker, MilitaryCamp, RoofTop, Stadium).

`install` only adds new `Wor_<key>_0.lin.bfz` files (hash checked) to the game's `Data`
folder; `uninstall` removes exactly those. Restart ZOMBI after installing: the game lists
its archives at startup. Details: [Wii U import](WiiU-Import).

## Running the tests

```
py -3.11 -m unittest discover -s tests -t .
```

Many tests run the game's own instructions in Unicorn, so they need the retail
`ZOMBI.exe` / `rabbids.win32.f.dll` at the default path; they skip when it is missing.
