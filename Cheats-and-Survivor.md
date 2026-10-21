# Cheats and survivor data

## Universe cheat flags

`rabbids::Universe` at `[dll+0x379EBC]` (vtable `dll+0x335278`) holds the engine's cheat flags,
one byte each (0 or 1). The F11 panel writes them only after checking the Universe type and that
the current value is a boolean. Checked boxes are stored in `tool_settings.json` and rewritten
every 2 s when the game has lost them (new Universe after a load); "Turn everything off"
restores the original values and forgets the choices.

| Offset | Flag | Notes |
|---|---|---|
| `+0x106B` | God | no damage |
| `+0x106C` | Buddha | damage, never dies |
| `+0x106D` | Invisible | enemies ignore the player |
| `+0x106E` | SwitchWeapon | |
| `+0x106F` | Fly | inert on PC, see below |
| `+0x1070` | AmmoUnlimited | |
| `+0x1071` | ForcePerk | |
| `+0x1072` | AdrenalinUnlimited | |
| `+0x1073` | DoubleSpeed | |
| `+0x1074` | StaminaUnlimited | |
| `+0x1078` | WeaponXPLevel (int) | read only in the panel |
| `+0x107C` | DRCUpgradeLevel (int) | read only in the panel |

**Fly**: the getter `dll+0x124290` is called only at `dll+0xDD28B` and `dll+0xE246E`, and both
first query an input action of the player controller; when the action id is -1 (not bound, as on
PC) the flag is never read. Setting the byte alone therefore does nothing. FreeCam plus T covers
the same need.

`dll+0x124C4B` and neighbours return "ON"/"OFF" strings for these flags: remains of a developer
menu. A flag being present does not prove that the shipped game still uses it.

## Survivor fields

`rabbids::Actor` (RTTI hash `0xf3dccf95`): `+0x1B4` health, `+0x1B8` head health,
`+0x1BC` use head health, `+0x1C0` headshot multiplier.

`rabbids::PlayableActor` (RTTI hash `0x6afba810`, 0x1038 bytes):

| Offset | Field |
|---|---|
| `+0x37C` / `+0x380` | max health (story / survival) |
| `+0x7E0..+0x7FC` | stamina thresholds, drain (run, bash, push), refill speed and delay |
| `+0x8FC` | vaccine quantity per second |
| `+0x950` | flashlight on (1/0) |
| `+0x974` | flashlight blend |
| `+0xA5C / +0xA68 / +0xA6C` | battery drain, refill speed, timeout |
| `+0xBAC / +0xBB0` | low-ammo and low-health HUD thresholds |

`rabbids::Weapon_Entity`: `+0x254` clip capacity, `+0x258` clip with perk, `+0x25C` reserve,
`+0x26C` rate of fire.
