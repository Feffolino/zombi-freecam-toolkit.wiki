# Engine overview

## Supported build

| Item | Value |
|---|---|
| Executable | `ZOMBI.exe`, 32-bit x86 PE, image base `0x00400000` (no ASLR), Large Address Aware |
| `ZOMBI.exe` SHA-256 | `b068e8616db61097f8ec1b0c557368c518e056ff94ac713efd0e5f6013e31cbd` |
| Gameplay DLL | `AInative\bin\dll\rabbids.win32.f.dll`, relocated at load (use base + RVA) |
| DLL SHA-256 | `2fd6a22446c148015b16d485271ffff02f4e02c827990a1c484c4f460a7ef144` |
| Graphics | Direct3D 9 (`d3d9.dll`, `d3dx9_43.dll`), Bink video (`binkw32.dll`) |
| Compiler | MSVC 2012 (v110), x86 |
| Origin | Port of the Wii U game ZombiU (PowerPC, big-endian) |

`ZOMBI.exe` holds the LyN engine (world, rendering, physics glue, script VM). The DLL holds
the gameplay layer ("rabbids" namespace): player, survivor stats, AI, cutscene managers.

Being Large Address Aware, the game gets 4 GB of address space on 64-bit Windows. Long
sessions with many trips approach that limit; the tool logs the free space and the largest
free block every 30 s (`tool_health`).

## Archives: BigFile `.lin.bfz`

All game data lives in `Data\*.lin.bfz`. Resources are addressed by a 32-bit key; the
archive name of a world is `Wor_<key>_0.lin.bfz`. Blocks are LZO1X compressed and carry a
block checksum (reimplemented in `bfz_checksum.py`). The game lists the archives in `Data`
at startup: a new archive is visible only after a restart.

## Resources

A resource has a 32-byte header: plain size, stored size, dependency-table size (a multiple
of 12), layout (2), type FOURCC at +20. PC resources keep the dependency table at the tail;
Wii U ones may keep it at the front. Common types:

| Extension / FOURCC | Content |
|---|---|
| `.wor` WOR_ | World: a list of placed objects |
| `.wog` | World group: the worlds streamed together |
| `.obj` OBJ_ | Placed object; points to its visual, physics, AI... |
| `.PC.geo` / VISU | Geometry |
| `.mat` / `.mta` | Material / material instance |
| `.tex` TEX_ + `.PC.tdt` | Texture header + texture data (the data key is the header's own key + 1) |
| `.lml` | Lightmap layer list |
| `.bik` | Bink video (endings, rebirth, CCTV screens) |

Texture data (`.PC.tdt`, after the resource header): u32 version (2), u8 format
(0x09 DXT1, 0x0B DXT5, 0x20 BC5/ATI2, 0x00 BGRA8), u8 mip count, u16, u8 format,
u8 faces, u16 width, u16 height, then the levels from the largest. Rows are stored bottom-up.

## Worlds, groups and sections

A playable zone is a set of WOG groups. The WorldManager streams groups in and out as the
player moves; `LoadGroup` requests one by key. Worlds come in layers by suffix:
`_LA` (art), `_LD` (level design: spawns, triggers, blockouts, usually not drawn),
`_LGT` (lights and lightmaps), `_VFX`, `_CINE` (in-engine cutscenes). The editor kits
(`_kit_*`) hold templates in local coordinates.

## Cutscenes

- In-engine cutscenes (`*_RTC_CINE.wor`, `*_CINE.wor`): skeletons, animations, events and
  camera, rendered in the real map. FreeCam works during them (checked in the Nursery fall).
- Bink videos: 20 `.bik` files, e.g. the endings (`FinalEvac`, `FailedEvac_*`,
  `PREPPER END2a`), `REBIRTH`, `Doc-Piqure`, and the `*_CCTV_tex` videos shown on in-game
  monitors. A `CineEVT_BK_*` event object plays them full screen; the places they show
  have no geometry (the Prepper monitor room exists only in its video). The F5 "Cutscenes"
  section lists all 20: `cutscenes.py` reads them by name from `Video_Common_0..2.lin.bfz`
  (resource header, then the `BIK` stream) and converts them with ffmpeg on first open.
