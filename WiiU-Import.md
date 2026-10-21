# Wii U import

ZombiU on Wii U shipped five multiplayer maps that the PC version never received. The suite
converts their **environments** (geometry, materials, textures, static collision, lights,
lightmaps, particle effects) into PC resources and loads them as an extra scene
(see [World streaming](World-Streaming-and-Travel)). Multiplayer logic, network, second
player, commander, flags, rules, HUD and spawners are excluded on purpose.

| Map | Worlds |
|---|---|
| Subway, Bunker, MilitaryCamp, RoofTop, Stadium | `MP_<Map>_DAY.wog`: art world (`_LA`), level-design collisions (`_LD`), lights (`_LGT`), effects (`_VFX`) |

You need your own dump; see [Getting started](Getting-Started) for the commands.

## Pipeline

1. `extract_wiiu_assets.py`: indexes the Wii U archives (base + update patch) into
   `Extraction/manifest.sqlite`.
2. `compare_wiiu_versions.py`: pairs Wii U and PC resources by key into `comparison.sqlite`.
3. `wiiu_scene_import.py learn` / `validate`: learns the per-type layout differences from
   resources that exist with the same key on both platforms and checks every converter against
   them byte for byte.
4. `wiiu_scene_import.py build-map <Map>`: builds the map (worlds `_LA` + collisions, and
   `_LGT` with lightmap + `_VFX` objects merged into the light world) as new
   `Wor_<key>_0.lin.bfz` archives with a manifest of hashes and provenance.
5. `Installa_Mappe_WiiU.bat install`: copies only new, hash-verified archives into `Data`;
   `uninstall` removes exactly those.

## Format differences

The Wii U binarizer of this LyN build writes the same little-endian streams as PC but omits
the byte ranges that the PC reader skips, plus some editor-only fields. The converters put
those ranges back:

- **Resource header** (32 bytes: plain size, stored size, dependency size, layout 2, type).
  The Wii U header keeps the *PC* payload size, which checks converters for files with no
  PC counterpart. The dependency table moves from the front (Wii U) to the tail (PC).
- **Chunks**: PC `C0DE C0DE` chunk headers keep a u32 at `+14` (editor key or zero) that
  Wii U drops.
- Converted types: OBJ, VII, GEO, WOR, MAT, MDF, MTN, SKL, LIG, LNS, COI, RDP, CRV, TEX, MTA,
  IGR, PAR (particles). Not converted: `.pam` (variable second insert), `.son` (different
  audio codec).
- **Textures** (`gx2_textures.py`): GX2 surfaces inside the Wii U TDT are untiled
  (R600 addrlib layout, 1D/2D thin tiling, 2 pipes, 4 banks) for BC1/BC3/BC4/BC5, RGBA8 and cube
  maps, and written as single-level PC TDT. Large textures keep their top level in a separate
  `.mip0` resource.
- **Archives**: block checksum reimplemented (`bfz_checksum.py`), LZO1X blocks.

## Runtime notes

- One imported map at a time: all five use the same coordinate range.
- A wrapper holds at most two worlds, so the VFX objects are merged into the light world.
- Lightmapped surfaces with dynamic lights request permutations (`0x800` + lightmap bits) that the
  PC never compiled; dynamic light objects are left out of the light world, and the shader remap
  covers the rest ([Rendering](Rendering)).
- Some textures have no data on either platform; they get a same-role retail placeholder.
- Level-design placeholders (e.g. `DEC_LD_QueenStatue` in the Bunker) are kept: they show what
  the developers used.
