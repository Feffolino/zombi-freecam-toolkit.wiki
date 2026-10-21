# ZOMBI FreeCam Toolkit - Wiki

Technical notes behind the FreeCam / travel / rendering tool for **ZOMBI (PC, 2015, LyN engine)**.
Everything here was found by reverse engineering the retail build and checked either by
running the original instructions in an x86 emulator (Unicorn tests) or live in game.
Each page says which.

> Names such as `WorldManager::LoadGroup` are reconstructed, not original symbols.
> Addresses are for the build identified on [Engine overview](Engine-Overview).

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | Requirements, launch, hotkeys, converting your own Wii U maps |
| [Engine overview](Engine-Overview) | Binaries, hashes, LyN concepts: BFZ archives, worlds, WOG groups, resources |
| [Memory map](Memory-Map) | Every global, offset and function used by the tool, in one table |
| [Hooks](Hooks) | Every patched site: stock bytes, purpose, how it is installed and removed |
| [Camera and input](Camera-and-Input) | Camera matrices, independent FreeCam, DirectInput isolation, cutscenes |
| [Player and teleport](Player-and-Teleport) | Player actor chains, puppet teleport, freeze, fall guard |
| [World streaming and travel](World-Streaming-and-Travel) | LoadGroup, scene wrappers and keeper, native zone travel, pause / time freeze |
| [Rendering](Rendering) | Environment loader, fullbright, shader cache, shader guard / remap, texture guard |
| [Script VM](Script-VM) | LyN script command table, VM argument stack, native command mailbox |
| [Cheats and survivor data](Cheats-and-Survivor) | Universe cheat flags, survivor and weapon fields |
| [Wii U import](WiiU-Import) | Converting Wii U environments to PC resources: headers, GX2 textures, checksums |
| [Safety model](Safety-Model) | RAM-only patching rules that keep the game files untouched |

## Code layout

| File | Role |
|---|---|
| `FreeCam.py` | Entry point; the `FreeCam` class: attach, persistent buffer, null guards, cleanup |
| `freecam_hotkeys.py` | Main loop: waits for the game, reads the hotkeys, dispatches them |
| `freecam_camera.py` | FreeCam on/off, flight, teleport, saved points, camera matrix |
| `freecam_scenes.py` | Streaming, F9 scene, imported Wii U maps, shader protections |
| `freecam_panels.py` | HUD, F5 / F11 panels, time freeze, health and camera probes |
| `freecam_win.py` | Virtual keys, engine addresses, Win32 setup, foreground checks |
| `zombi_runtime.py`, `lyn_hooks.py` | Native player control and the x86 hook builders |
| `render_visibility.py`, `shader_guard.py`, `texture_guard.py` | Fullbright and crash protections |
| `zone_travel.py`, `travel_menu.py`, `teleport_user.py` | F5 destinations, menu, per-player edits |
| `wiiu_scene_import.py` and friends | Wii U conversion pipeline |
| `game_paths.py` | Where the game and the Wii U data are |

## Ground rules of the project

- The game files on disk are never modified. Every change lives in the game's memory and is
  removed when the tool closes (F10), except the few protections that must outlive it
  (see [Safety model](Safety-Model)).
- No game data is distributed. The Wii U converter runs on your own dump.
- A result counts as working only when it was observed in game; passing tests prove the
  machine code, not the gameplay.
