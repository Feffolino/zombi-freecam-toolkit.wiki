# World streaming and travel

## LoadGroup

```c
int __thiscall WorldManager::LoadGroup(WorldManager *this /* [0xBE5770] */,
                                       uint32_t groupKey, uint32_t flags,
                                       uint32_t subWorld, uint32_t scriptCtx);  // ret 0x10
```

The script wrapper `WOR_LoadGroup` (`0x659330`) passes two VM values, 0, and the script context
`[0xC47184]`; the tool does the same from its Update hook (`KIND 2`). LoadGroup returns 0 when
the lock check `0x5E65B0` reports the manager busy.

## Keeping an extra scene: wrapper WOG + keeper

A scene that is not part of the current zone (the F9 test menu, an imported Wii U map) is loaded
next to the host world in three steps:

1. **Register a wrapper WOG** under a new key (e.g. `0x5800FFFE`) that lists one or two worlds.
   A native helper activates the world archives through the resource provider (`[0xC47188]`
   slot `+0x40`), builds the container with `0x6807A0` / `0x680CB0` and inserts it in the
   resource cache (`[0xC6C3D8]`, `0xA8BA80`). At most two worlds per wrapper.
2. **Keeper** (`scene_keeper.py`): the group-vector builder `0x680D60` is hooked so that every
   request for the host group also carries the wrapper. Without it the engine drops the scene at
   the next streaming update.
3. **Stream** the host group plus wrapper with `preserve_world`.

Switching to another kept scene removes the old keeper and omits its wrapper from the same
request (`drop_groups`): the engine unloads it in that request. This also lets F9 and the
imported maps replace each other.

## Native zone travel (F5)

The game's own map table lives at game manager `[dll+0x38D7E4] + 0x44` (config, vtable
`dll+0x348478`), `+0x3E8`: up to 20 destinations of 40 bytes (name, map id, type, routes of
`(start, end, wog)`). The transition helper (`zone_travel.build_transition`) runs on the game
thread and calls the retail sequence:

1. `dll+0x1B3550` finds the map item (or a private item for authored non-manhole routes);
2. `dll+0x1B21B0` picks the waypoint for the current story variant, as the original map does;
3. `dll+0x1C0400` captures inventory/story state (Universe `+0xA4`);
4. `dll+0x1A0EE0` requests the transition (waypoint, map, mode 3 = shortcut, fade 1).

No shortcut, discovery flag or mission variable is written. Save files are copied before every
trip. Arrival is confirmed when the expected WOG is resident (or after a 12 s fallback).
Destinations beyond the native table (spawn points, section centres, curated points) travel with
the nearest known route and then teleport to their point.

## Pause and time freeze (F7)

The engine has two pause types, both requested through the WorldManager:

| Request | Effect |
|---|---|
| `[WM+0x7608] = mask+1` | next Update calls `0x5DC960(mask)`: sets `[WM+8]` bit `0x1000` (mask 0) or `0x2000` (mask 1), flags the objects in `[WM+0x4180]` |
| `[WM+0x760C] = mask+1` | next Update calls `0x5DCF40(mask)`: clears it |

`WOR_PauseApply` / `WOR_UnPauseApply` write exactly these fields. The tool freezes time with
mask 0 and lifts the pause before any travel, load or exit. Mask 0 is also the game's own menu
and focus-loss pause: it flags every scene actor (`actor+0x18` bit `0x100000`), the player
included; only system objects (`_global`, `Mng_Dialog`, `Mng_AsyncDownload`, loading events)
carry the `0x4000` exemption at `+0x14`. F7 therefore stops the player too, by design. A paused
player accepts a teleport but moves only when time resumes, so T / U / F4 are refused while time
is frozen. (Clearing the player's flag during the freeze was tried on 22 Oct and dropped: it did
not let the character move.)

## Travel matrix

A verification tool, hidden by default: add `"show_travel_matrix": true` to
`05_Script_e_Mod_Sviluppo/tool_settings.json` to show the button. First full run (21 Oct):
100 of 100 trips in 31 minutes, no crash, every matrix cell OK.

"Run travel matrix" in the F5 panel (`travel_matrix.py`) travels automatically to every visible
manhole and area and back to the Safehouse, and loads each installed Wii U map 5 times with a
return in between. Each leg is an ordinary panel trip (save copy, native transition, arrival
check, arrival point, log); the next leg starts only after the previous one has finished and
settled. The run stops after the current trip when the button is pressed again, or by itself
after 3 failed trips in a row, then rewrites `travel_report.py`'s matrix report.

Measured on 21 Oct: the loading screen is the `[WM+8]` `0x1000` pause; the load itself ends
when `[WM+0x4034]` returns to 0 (about 9 s) and the screen then waits about 12 s more unless Esc
is pressed. The matrix presses Esc once in that window, and starts the next trip only after
the game has run unpaused with `[WM+0x4034]` at 0 for 2 s (a trip sent 4 s after an arrival,
during a post-arrival stream burst, crashed the game in `memcpy`). Bit `0x2000` makes the AI update at
`0x68ECF3` skip entities; the tool also sets it briefly around its own streams.
