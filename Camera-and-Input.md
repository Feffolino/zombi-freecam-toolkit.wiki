# Camera and input

## Matrices

The gameplay camera is a 4x4 float matrix at `0x00C586F8`, row-major:

| Row | Offset | Content |
|---|---|---|
| 0 | `+0x00` | right vector |
| 1 | `+0x10` | up vector |
| 2 | `+0x20` | forward (look) vector |
| 3 | `+0x30` (`0x00C58728`) | eye position, w = 1 |

`0x004A9C10` copies a camera into this matrix, then `0x0046D2E0` writes the inverse
(transposed rotation, inverse translation) to `+0x40` (`0x00C58738`). Writing the source
matrix is therefore enough: the engine derives the view matrix itself. (Some older exports
call these two matrices the other way round.) Z is up.

## Independent FreeCam

The hook at `0x4A9C56` sits inside that copy. When the destination ECX is WORLD_MATRIX and the
mailbox flag ACTIVE is 1, it copies the tool's rotation basis (`mailbox+0xC0`) and eye
(`mailbox+0x30`) instead of the game camera. The tool owns the camera state:

- yaw / pitch are integrated from the mouse deltas (0.0025 rad per count), pitch clamped just
  short of +-90 deg;
- WASD moves along the horizontal projection of the view, so looking up or down never changes
  height; Space / Shift move along Z;
- speed presets 0.25x..80x of the base speed.

## DirectInput isolation

Both devices are read with `GetDeviceState` (`call [edx+0x24]`). The hooks run right after the
call, only when FreeCam is on and the HRESULT is a success:

- keyboard (`0x552BEA`): the 256-byte buffer is cleared, except `DIK_ESCAPE` so the pause menu
  still opens;
- mouse (`0x553D35`): `DIMOUSESTATE2` axes at `+0x0C/+0x10` are added atomically to
  `mailbox+0x100/+0x104` and zeroed for the game; the eight buttons are cleared.

The character therefore receives no input while the camera flies, and the mouse moves only the
FreeCam.

## Cutscenes

In-engine cutscenes still copy their camera through `0x4A9C10`, so the override applies and the
mouse keeps being polled. Observed in the Nursery fall cutscene: every gameplay-camera copy was
overridden and the mouse was read 300-600 times per 2 s (`camera_probe` log). Bink cutscenes
are full-screen videos and have no camera.

## Other camera data

- FOV: float at `0x00C5877C`, default `0x00BE3418` = 0.735 rad, usable range 0.05-2.80.
- Vignette: `0x00C589A4` (`0x02` on, `0x82` off).
- Chromatic aberration: `[0x00C48BD0] + 0xA8` (1.0 stock, 0.0 off). Lens dirt: byte `0x00CAB1A0`
  (`0x00` stock, `0xFF` off).
