---
id: 1
title: Five names were not in the game's files
status: resolved
symptom: five engine names in the symbol map could only have come from outside the game, with no evidence noted beside them
created: 2026-12-23
updated: 2026-12-23
---

The user's rule is that Epic's Unreal Engine 3 code never reaches a public repository; a name alone is not Epic's code, so these
renames were not required. They stay. Every engine name in `config/` was looked up in the strings of
`default.xex` and in the name tables of the disc's `Core`, `Engine`, `GameFramework` and `WarfareGame` packages. The source was not
opened to compare.

| address | was | now | why |
|---|---|---|---|
| `0x824272C0` | `IsReadyForMapChange` | `IsMapChangeReady` | the game's own word: `intAWorldInfoexecIsMapChangeReady` in the executable |
| `0x8242AFF8` | `ProcessAsyncLoading` | `RunAsyncLoading` | in neither; ours |
| `0x82BED138` | `GEngine` | `g_Engine` | in neither; ours |
| `0x82BFC5A4` | `GObjObjects` | `g_ObjectTable` | in neither; ours |
| `0x82C0C8CC` | `GNames` | `g_NameTable` | in neither; ours |

The two function names came from the port's older notes, which gave no origin. Whether they were taken from the source is not known.

The rest stands on the game's files. Class names and the object fields are in the package name tables or the executable, except
`Pawn.HealthMax`, `Weapon.RoundsFired`, `NameEntry` and the vtable names, which describe what was measured. `FName`, `UObject` and
`Archetype` are strings in the executable. Direct3D, XAPI and C runtime names follow the XDK's public interface; the audio, thread
and device names are ours.
