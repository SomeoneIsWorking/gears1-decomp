# Engine objects

Unreal Engine 3 objects as the retail image holds them, read in the running title in `sp_prison_p` through the port's
memory channel. Offsets are in `config/layouts/gears1.txt`. The cooked packages (`WarGame/CookedXenon/*.xxx`) carry
package file version 374, licensee version 0.

- `g_Engine` `0x82BED138` points to the game engine. Its `GamePlayers` array holds the local players; a player's `Actor`
  is its player controller.
- `g_NameTable` `0x82C0C8CC` is the name table, an array of pointers to name entries (33,754 in `sp_prison_p`); an entry
  holds its index and its text in big-endian UTF-16. An object's own name is the pair (index, number) at `+0x2C`.
  `FName_FName` `0x82364678` makes a name from text.
- `g_ObjectTable` `0x82BFC5A4` is an array of 100,644 pointers there, used from 66 functions: probably the object table.
- A level's `Actors` held 412 actors, among them a `WarDroppedPickup` where each drone died. Walking onto one and
  pressing X refills ammunition.

## Players and pawns

- The controller's `Pawn` is null while the player is dead; the pawn's `Controller` points back.
- Location is three floats. Rotation is pitch, yaw, roll with 65,536 units to a turn, and accumulates past a turn. The
  world is left-handed: a quarter turn to the right of +x is +y.
- The camera actor's location is where the view is from: about 40 units right, 70 behind and 66 above the pawn while
  aiming. Aim computed from the pawn misses by that.
- Holding Y turns the camera actor, not the controller, toward the point of interest.
- `Pawn.Health` is a signed integer: 301 for Marcus and 250 for a drone when full, 0 or less once dead (-750 after some
  kills). `Pawn.HealthMax` holds the same full values and does not fall. A downed squad mate reads 0 while still
  revivable.
- `Pawn.Team` is the first byte of its word: 0 for COG, 1 for every drone seen.
- `CogPawn_vtable` `0x820ABC18` was both COG pawns', `LocustDronePawn_vtable` `0x820AB558` every drone's.
- `Weapon.RoundsFired` rises by one a round and falls when a reload refills the magazine. The word at weapon `+0x450` is
  not the magazine size (it read 26 while a Hammerburst fired 78 rounds). `+0x498` fell from 36 to 35 when the pistol
  was reloaded; its meaning is not known. The HUD's ammunition totals were not found.
- `WorldInfo.TimeSeconds` and `RealTimeSeconds` each advance one second a second, also while a tutorial prompt holds the
  player. `WorldInfo` heads the lists of pawns, controllers and navigation points; each object links the next.

## Navigation

- `sp_prison_p` lists 1,150 navigation points. A point's `PathList` holds pointers to reach specs, each with its length
  in world units and its two ends; an end can be null when that level is not loaded.
- Reach specs by vtable, of 2,940 with 645 points loaded: `ReachSpec_vtable` `0x820DF328` plain walks (2,772);
  `MantleReachSpec_vtable` `0x820DF898` joins the cover slots either side of low cover (52); `0x820DF980` (104) and
  `0x820DF5E0` (12) start at cover slots and are not understood.
- Points by vtable: `PathNode_vtable` `0x820952E8`; `CoverSlot_vtable` `0x820955C0` (432).
- A cover slot's yaw is the way its cover faces: each of the 140 slots beside a mantle faced within 16 degrees of the
  heading across it.

## Changing the map

`PrepareMapChange` `0x82426D98`, `IsMapChangeReady` `0x824272C0` and `RunAsyncLoading` `0x8242AFF8`, with
`FName_FName` for the names, are called in that order at `0x821B4F0C..0x821B4F48` by the function at `0x821B4620`. The
step that commits the change is not identified.

## The pad

The right stick turns the view only past a magnitude of about 11,000 of 32,767.
