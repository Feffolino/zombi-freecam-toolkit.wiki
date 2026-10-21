# Hooks

Every hook replaces whole instructions at a site with a `jmp`/`call` to code allocated in the
game, after checking that the site holds exactly the retail bytes. Installation and removal go
through `win32_process.Process.patch_batch` (see [Safety model](Safety-Model)).

## Player control (`zombi_runtime.install_player_controls`)

| Site | Stock bytes | Purpose |
|---|---|---|
| `0x5DC280` WorldManager::Update | `55 8B EC 83 EC 10 53 8B D9` | Runs tool requests on the game thread: teleport, stream, native call, raycast; keeps the frozen player in place |
| `0x4A9C56` camera copy | `F3 0F 7E 42 30 66 0F D6 41 30 8B 42 38 89 41 38` | When the destination is WORLD_MATRIX and FreeCam is on, copies the FreeCam basis and eye instead |
| `0x552BEA` keyboard GetDeviceState | `FF 52 24 0F B6 CB` | FreeCam on: clears the DirectInput key buffer (Esc kept for the pause menu) |
| `0x553D35` mouse GetDeviceState | `FF 52 24 0F B6 CB` | FreeCam on: moves the axes into the tool's accumulators, clears the buttons |
| dll `+0xE78C0` damage | `55 8B EC F3 0F 10 4D 08` | Fall guard: no fall damage while a tool teleport settles |
| dll `+0xE7B70` death | `56 8B F1 8B 06` | Fall guard: no death while a tool teleport settles |

## Rendering (`render_visibility.NativeClearView`, F2)

| Site | Stock | Purpose |
|---|---|---|
| `0x4758C0` environment loader | `55 8B EC 56 8B 75 08` | Main view only: private copy of the environment with white ambient and fog off |
| `0x4ACAD0` post-process | `53 8B DC 83 EC 08` | Empty optional-effect mask during the call, restored after |
| `0x4ACE60` final fade | `55 8B EC 8B 45 08` | Skipped |
| `0x58E659` call to `0x588E40` | `E8 rel32` | Lightmap constants: PS_LMScale = 0, PS_LMOffset = 0.08 |
| `0x58E5AA` call to `0x588E40` | `E8 rel32` | Dynamic-object SH light: uniform term 0.10, no directional terms |

The hooks read a mode written by the tool (0 off, 2 fullbright) for the current context.

## Crash protections (installed at attach, left on until the game exits)

| Site | Stock | Purpose |
|---|---|---|
| `0x59B619` after the source lookup | `8B F8 89 45 08` | Missing shader source: return NULL instead of reading it (retail crash `0x59B621`); logs the key |
| `0x593DA6` shader cache lookup | `8B 55 08 A1 58 F0 C4 00` | Replace a logged missing key with the nearest compiled one (table of up to 256 pairs) |
| `0x59CC27` texture lock | `FF 75 08 8B 0B` | `IDirect3DTexture9*` NULL: take the retail LockRect failure path (retail crash `0x59CC2A`) |
| `0xAA3E8A`, `0xAA3EF0` sorted-list removal | `8B 74 C6 2C C1 E2 04`, `8B 74 F0 30 C1 E3 04` | Object with no entry in an axis list (pointer 0): skip that block instead of `memmove(0, 0x10, ...)` (retail crash in MSVCR110 +0xE624, seen during the travel matrix) |
| dll `+0x2E0DE8` viewport | `8B 40 08 8B 48 30` | Null guard for prototype models |
| dll `+0x2AE812` / `+0x2AE820` | cutscene manager calls | Null object / vtable / slot guard |

## Streaming

| Site | Stock | Purpose |
|---|---|---|
| `0x680D60` group key vector | `55 8B EC 83 EC 20` | Scene keeper: append the kept wrapper WOG to host-group requests only |

## Diagnostics

The camera hook counts copies of the gameplay camera and the overridden ones; the mouse hook
counts polls (`+0x1F0..+0x1F8`). `camera_probe` logs them every 2 s in FreeCam.
