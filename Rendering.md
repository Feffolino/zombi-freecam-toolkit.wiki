# Rendering

ZOMBI renders with Direct3D 9. Lighting comes mostly from baked lightmaps; dynamic objects
receive spherical-harmonic (SH) light; real-time lights and the sun add on top.

## Environment of a view

`0x00475990` resolves the environment of view *i* as `[[0xC47820] + 0x450 + i*4]`;
`0x004758C0` uploads it every frame:

| Field | Setter | Meaning |
|---|---|---|
| `+0x9C`, `+0xA0` | `0x46BF30`, `0x46BEF0` | ambient colours (renderer `+0x290`, `+0x294/+0x298`) |
| `+0xFC` | `0x4A0DD0` | fog block (bit 0 = fog on) |
| `+0xC8`, `+0xCC`, `+0x200` | `0x47AC10`, `0x47ABF0`, `0x47AC30` | renderer `[0xC47AD4] + 0x2E68 / +0x2E6C / +0x2E64` |
| `+0xE4` | `0x46BED0` | renderer `+0x358` (100000 in the Safehouse) |

In the campaign maps checked the ambient colours are black: interiors are lit by their
lightmaps, so a white ambient alone leaves dark areas dark. Changing `+0xC8/+0xCC/+0x200/+0xE4`
live showed no visible difference.

## Pixel shader constants

All pixel constants go through one function, `0x588E40`
(thiscall `(start register, float4 *data, count)`, `ret 0xC`), which keeps a cache of the
registers at `[0xC4F03C] + 0x4040` and uploads only changed values with
`IDirect3DDevice9::SetPixelShaderConstantF` (vtable `+0x1B4`, call at `0x588EEF`).

The constant tables (CTAB) of the compiled shaders in `Cache\fxlist_PC.fxl` give fixed
registers:

| Constant | Register | Shaders |
|---|---|---|
| `PS_LMScale` | c19 | 140 lightmapped shaders |
| `PS_LMOffset` | c20 | 140 lightmapped shaders |
| `PS_SHData` | c19..c22 | 202 shaders of dynamic objects (c19.rgb = constant term) |
| `ps_GlobalLighting` | c24.. | most shaders |

Callers, found with a temporary logging hook on `0x588E40`: the call at `0x58E659` uploads
c19+c20 for each lightmapped object (scale and offset multiplied by an intensity; about 68,000
calls in 3 s), the call at `0x58E5AA` uploads the 4 SH registers built in
`[0xC4F03C] + 0x5E80`.

## Fullbright (F2)

Fullbright combines:

- the environment override: private copy of the environment with white ambient and fog off,
  post-process effect mask cleared, final fade skipped, main view only;
- lightmaps: at `0x58E659`, PS_LMScale = 0 and PS_LMOffset = 0.08, so every lightmap reads as
  a uniform 0.08 (0.02 stayed dark, 0.25 burned out);
- dynamic objects: at `0x58E5AA`, SH constant term 0.10 and directional terms 0.

Checked live in the Safehouse and the London Underground: walls, floor, weapon and hands evenly
lit. Writing a per-channel layout into the SH registers tinted everything red, which is how the
c19.rgb layout was confirmed.

## Shader cache and missing permutations

A shader is identified by a 16-byte key (byte 0 technique, low nibble of byte 1 stage, flag
`0x800`, bytes 6-7 lightmap bits, bytes 8-15 dynamic lights). The PC ships only the compiled
permutations listed in `Cache\keyList_PC.kl` (1,836 keys) and no HLSL sources.

- `0x593DA0` looks the key up in the precompiled cache; on a miss the getter `0x593480`
  compiles, and `0x59B5F0` reads the HLSL source from `0x599360`. For a permutation that was
  never compiled the source is NULL and retail crashes at `0x59B621`.
- **Shader guard** (`0x59B619`): returns NULL in that case (both callers test it), so the draw
  uses the magenta error shader instead of crashing, and logs the key and shader type.
- **Shader remap** (`0x593DA6`): replaces a logged key with the nearest compiled one before the
  lookup. Rule: same technique, stage and `0x800` flag, keep lightmap bytes 6-7 when possible,
  then fewest differing bits. Crossing the `0x800` flag crashed the NVIDIA driver, so it is never
  crossed. Pairs are learned during play and stored in `shader-remap.json`.
- Only 86 of the 516 lightmapped permutations have a compiled twin without lightmap, so
  "fullbright by swapping shaders" would turn most surfaces magenta; fullbright works on the
  constants instead.

Some campaign areas also request missing permutations (Nursery exterior, Buckingham park):
the guard and the remap are installed at attach, not only for imported maps.

## Texture lock guard

`0x59CBD0` locks one level of a texture; `[this+4]` is the `IDirect3DTexture9*` and its vtable
`+0x4C` is `LockRect`. When the texture object was never created (or was released) the pointer
is NULL and retail crashes at `0x59CC2A`. The guard takes the retail failure path at `0x59CC3E`
(output cleared, return 0), which callers already handle.

## Debug renderer

`DBG_RenderCapsule` `0x60EAD0`, `DBG_RenderBox` `0x60EA30`, `DBG_RenderAABBox` `0x60E8F0`,
`DBG_RenderCone` `0x60EB70`, `DBG_DisplayStr` `0x60E7F0`, `DBG_TraceFloat` `0x60EEE0` are script
commands gated by bit 0 of `[0xC5B1D8] + 0x24010`. They are debug primitives, not render modes.
