# Player and teleport

## Finding the player

Two chains point at the same character and must agree before anything is written:

```
viewport:  [dll+0x396014] +0x6C +0x08 +0x30 +0x8C +0x1C  ->  Actor* (ZOMBI.exe)
puppet:    [dll+0x395324] +0x10C8 (active entry) +0x44  ->  rabbids::ActorPuppet
               puppet +0x1C  -> rabbids::PlayableActor (size 0x1038, vtable dll+0x3292F8)
               puppet +0xBC  -> physical delegate, +0x1C -> Actor* (must equal the viewport actor)
```

Menus and loading screens invalidate these pointers: every step is checked, and the actor is
re-validated (`mailbox+0x40` EXPECTED_ACTOR) inside the game thread before a request runs.

Actor layout used: `+0x00` vtable (slot 14 `Actor::Update` = `0x0068ECC0`), `+0x38` archetype key,
`+0x3C` transform slot, `+0x74` body controller (position at body `+0x80/+0x84/+0x88`).

## Teleport

`Actor::SetPosition` (`0x5FBA70`, thiscall `(Vector3*, syncController, syncCapsule)`, `ret 0xC`)
writes the body position but the player springs back: the gameplay layer keeps its own copy.
The tool calls the routine the game itself uses for scripted teleports, `dll+0x25CCC0`
(called by `Exec_Teleporter`): it updates position, rotation/scale, the physics delegate and
the final callback together. It runs inside the Update hook, consumed atomically from the
mailbox (`KIND 1`), and the result is read back before success is reported.

## Freeze while flying

With FreeCam on, Update re-applies the captured transform (position and rotation, read from
actor slot `+0x3C` at activation) every frame through the same routine, so the character stays
exactly where it was. T teleports it to the camera eye minus the eye offset measured at
activation (no fixed eye height).

## Fall guard and ground recall

- After a tool teleport the fall guard (`teleport_fall_guard.py`) skips fall damage
  (`dll+0xE78C0`) and lethal falls (`dll+0xE7B70`) for the captured PlayableActor only,
  until the player stands on stable ground.
- `exploration_safety.py` tracks grounded positions; when a fall would end below any known
  floor it queues a recovery teleport to the last safe point. F6 / F4 save and recall a point.
- Arrival points after zone travel are applied 1 s after arrival, checked within 3 m, and retried
  up to 4 times, because the game can move the player back right after a transition.
