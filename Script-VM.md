# Script VM

LyN levels are driven by script commands registered in `ZOMBI.exe`: 1,356 unique commands
(2,228 registration calls through `0xA86D80`). The dispatcher singleton is at `0x00C5AFE0`;
`0x00602AC0` takes the entry for a command id and calls its native function (`+0x04`).

## Command descriptor

| Offset | Field |
|---|---|
| `+0x00` | command id (e.g. `0x271DFFFF` for `WOR_PauseApply`) |
| `+0x04` | native implementation |
| `+0x14` | name string (`"WOR_PauseApply"`) |

## Argument stack

Native commands take **no CPU stack arguments**. They pop their arguments from the VM stack:

| Address | Field |
|---|---|
| `0x00C60134` | data arena (raw argument bytes) |
| `0x00C60138` | table of pointers into the arena |
| `0x00C6013C` | top offset in the arena |
| `0x00C60140` | argument count |

The caller pushes left to right; the command pops right to left, decrementing count and top.
EAX returns a value or status. Count and top are the same before and after a call.

## Calling a command from the tool

The tool never calls into the game from another thread. A request in the mailbox
(`KIND 3`: function at `+0x140`, count at `+0x144`, up to 8 arguments at `+0x148`) is run by
the Update hook: it saves count and top, pushes the arguments into the VM stack, calls the
command, stores EAX and restores the stack if the command left it unbalanced.

## Commands used or documented

| Command | Address | Arguments |
|---|---|---|
| `WOR_LoadGroup` | `0x659330` | group key, flags (the wrapper adds 0 and the script context) |
| `WOR_PauseApply` | `0x659460` | state, mask: state 1 pauses now, state 0 queues `mask+1` at `WM+0x7608` |
| `WOR_UnPauseApply` | `0x659A90` | state, mask: same, with `0x5DCF40` / `WM+0x760C` |
| `WOR_AmbiantSet` | `0x658780` | colour RGBA |
| `CAM_Shake` | `0x60CCC0` | camera index, amplitude, duration |
| `DBG_Render*`, `DBG_DisplayStr`, `DBG_TraceFloat` | `0x60E7F0..0x60EEE0` | see [Rendering](Rendering) |
