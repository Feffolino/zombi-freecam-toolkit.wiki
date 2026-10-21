# Safety model

The rules every hook in the suite follows.

## Never on disk

- `ZOMBI.exe`, the DLL and the retail archives are never modified. The tool works on the
  running process only (`ReadProcessMemory` / `WriteProcessMemory`).
- `check_freecam_environment.py` verifies the SHA-256 of both binaries before attaching;
  other builds are refused because every address would be wrong.
- The Wii U maps are added as new archives and removed by `uninstall`; an existing file name
  is never overwritten.
- Save files are copied before every zone trip.

## Patching a site (`win32_process.Process.patch_batch`)

1. Read the site and compare it with the exact retail bytes. Any difference (another tool, a
   different build) aborts the whole batch before anything is written.
2. Write and verify the new code in a fresh allocation, flush the instruction cache.
3. Suspend the process, read every thread's EIP, and write the jumps only if no thread is
   executing inside a site being changed (retry up to 2 s).
4. Write all sites; on any failure, roll back the ones already written.

Hooks replace complete instructions only, and the displaced instructions are replayed in a
trampoline.

## Running game code

The tool never creates remote threads. Every native call (teleport, stream, script command,
raycast, zone transition) is queued in the mailbox and executed by the Update hook on the game
thread, consumed atomically (`lock cmpxchg` on STATE) so a request runs exactly once.

## Removal

F10 restores the original bytes of every removable hook. Allocations are kept until the game
exits, because a native call may still have a return address into them.

Kept on purpose until the game exits:

- the shader guard, the shader remap and the texture guard: an imported or already-drawn mesh
  would crash on its next draw without them;
- cheats checked in the F11 panel (the user's choice), reapplied by the next session.

## What counts as verified

Unicorn tests run the game's own instructions around each hook, with only the called
subroutines stubbed. They prove the machine code and the ABI. Gameplay effects are claimed only
after being seen in game.
