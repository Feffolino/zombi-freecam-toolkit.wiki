# Memory map

Addresses in `ZOMBI.exe` are absolute (image base `0x400000`). Addresses in
`rabbids.win32.f.dll` are RVAs: add the DLL base of the running process.
"Verified" means the tool relies on it and it was observed working in game;
"emulated" means the original instructions were run under Unicorn in the tests.

## ZOMBI.exe globals

| Address | Name used here | Meaning | Status |
|---|---|---|---|
| `0x00BE5770` | WorldManager | `WorldManager*` singleton | verified |
| `0x00C586F8` | WORLD_MATRIX | Source camera matrix, 4x4 float row-major (right, up, forward, position) | verified |
| `0x00C58728` | WORLD_POSITION | Camera eye = WORLD_MATRIX + 0x30 | verified |
| `0x00C58738` | VIEW_MATRIX | Derived (inverse) matrix computed by the engine from WORLD_MATRIX | emulated |
| `0x00C5877C` | Camera FOV | float, radians; default at `0x00BE3418` (0.735) | verified |
| `0x00C589A4` | Vignette flag | `0x02` on, `0x82` off | verified |
| `0x00C5ADF8` | Main actor table | read by `0x0062D9F0`; index 0 is not proven to be player 1 | partial |
| `0x00C47820` | Renderer (views) | `+0x450 + view*4` = environment of view; `+0x12FC` = current view | verified |
| `0x00C4F03C` | Renderer (D3D) | `+0x4040` = cache of pixel shader constants (float4 per register) | verified |
| `0x00C4F058` | Shader cache | used by the cache lookup at `0x593DA0` | verified |
| `0x00C47184` | Script context | 4th argument of the script `WOR_LoadGroup` wrapper | verified |
| `0x00C60134..40` | Script VM stack | data arena, pointer table, top offset, argument count ([Script VM](Script-VM)) | verified |
| `0x00C5B1D8` | Debug context | `+0x24010` bit 0 gates the `DBG_Render*` primitives | verified |
| `0x00C6C3D8` | Resource cache | used to register a WOG wrapper (`+0x28` find, `+0x38`...) | verified |
| `0x00C47188` | Resource provider | `+0x40` activates an archive by world key | verified |

## WorldManager fields

| Offset | Meaning |
|---|---|
| `+0x08` | Flags. `0x1000` = pause type 0, `0x2000` = pause type 1 (skips entity AI update at `0x68ECF3`) |
| `+0x406C / +0x4070` | Host group key vector / count (current zone groups) |
| `+0x4180 / +0x4184` | Object list / count flagged by pause and unpause |
| `+0x7608` | Deferred pause request: `mask + 1`, applied next frame by Update (`0x5DDE50`) |
| `+0x760C` | Deferred unpause request: `mask + 1` |

## ZOMBI.exe functions

| Address | Name used here | Contract |
|---|---|---|
| `0x005DC280` | WorldManager::Update | thiscall; once per frame; the tool's main hook |
| `0x005E7BB0` | WorldManager::LoadGroup | thiscall (key, flags, subworld, script context), `ret 0x10` |
| `0x005E65B0` | lock-state check | non-zero = busy; LoadGroup returns 0 |
| `0x005DC960` / `0x005DCF40` | pause / unpause | thiscall (mask); set/clear the flag bit and flag the object list |
| `0x00659460` / `0x00659A90` | `WOR_PauseApply` / `WOR_UnPauseApply` | script commands writing `+0x7608` / `+0x760C` |
| `0x005FBA70` | Actor::SetPosition | thiscall (Vector3*, int, int), `ret 0xC`; alone it does not hold a player teleport |
| `0x004A9C10` | camera copy | copies a matrix into ECX, then derives the inverse at ECX+0x40 (`0x46D2E0`) |
| `0x004758C0` | environment loader | thiscall (environment*): ambient colours `+0x9C/+0xA0`, fog block `+0xFC` |
| `0x004ACAD0` | post-process composite | effect mask at `this+0x2F8` |
| `0x004ACE60` | final fade | |
| `0x00588E40` | SetPixelShaderConstantF | thiscall (start, float4*, count), `ret 0xC`; skips unchanged registers |
| `0x00593DA0` | shader cache lookup | key pointer at `[ebp+8]`; the getter `0x593480` always compiles |
| `0x0059B5F0` | shader compile | reads the HLSL source from `0x599360` (NULL for missing permutations) |
| `0x0059CBD0` | texture LockRect | thiscall (request); `[this+4]` = `IDirect3DTexture9*` |
| `0x00680D60` | group key vector builder | cdecl (vector, count); keeper hook site |
| `0x006807A0` / `0x00680CB0` / `0x00A8BA80` | WOG container create / init / cache insert | wrapper registration |
| `0x0060E7F0..0x0060EEE0` | `DBG_DisplayStr`, `DBG_Render*`, `DBG_TraceFloat` | script commands |

## rabbids.win32.f.dll (RVA)

| RVA | Meaning |
|---|---|
| `+0x396014` | Viewport chain: `+0x6C, +0x08, +0x30, +0x8C, +0x1C` = player actor (in ZOMBI.exe) |
| `+0x395324` | PlayerManager: `+0x10C8` active entry, `+0x44` ActorPuppet; puppet `+0x1C` PlayableActor, `+0xBC` physical delegate |
| `+0x25CCC0` | Puppet teleport (thiscall, 7 arguments): position, rotation and physics delegate together |
| `+0x379EBC` | `rabbids::Universe*` (vtable `+0x335278`): cheat flags, loader `+0x10CC` |
| `+0x38D7E4` | Game manager: `+0x44` config (vtable `+0x348478`), `+0x3E8` destination table |
| `+0x1B3550`, `+0x1B21B0`, `+0x1C0400`, `+0x1A0EE0` | Map item lookup, waypoint for story variant, state capture, transition request |
| `+0x39A0E8` | Physics world (vtable `0xB4E938` in ZOMBI.exe) used by the raycast |
| `+0xE78C0` / `+0xE7B70` | Player damage / death entry (fall guard sites) |
| `+0x3292F8` | PlayableActor vtable |
| `+0x2E0DE8`, `+0x2AE812`, `+0x2AE820` | Null guards: viewport, cutscene manager slots 75 and 51 |

## Tool mailbox (8 KB allocated in the game)

| Offset | Field |
|---|---|
| `+0x00 .. +0x0C` | STATE (0 idle, 1 queued, 2 running, 3 returned, 4 rejected), KIND (1 teleport, 2 stream, 3 native call), RESULT, GROUP |
| `+0x10` | TARGET Vector3 |
| `+0x1C` | ACTIVE (FreeCam on) |
| `+0x20 / +0x24` | ACTOR / FREEZE position |
| `+0x30` | EYE (FreeCam camera position) |
| `+0x3C` | HEARTBEAT (incremented by Update) |
| `+0xC0` | CAMERA_BASIS (3 rows) |
| `+0x100 / +0x104` | MOUSE_DX / MOUSE_DY (atomic accumulators) |
| `+0x110 .. +0x13C` | Raycast request |
| `+0x140 .. +0x16C` | Native call: function, argument count, 8 arguments, saved VM stack |
| `+0x170 .. +0x17C` | Fall guard |
| `+0x180 / +0x184` | Zone travel waypoint / destination |
| `+0x1F0 / +0x1F4 / +0x1F8` | Diagnostics: camera copies, copies overridden, mouse polls |
| `+0x200 ..` | Hook code (Update, camera, keys, mouse, raycast, zone travel, native call) |
