# xmod Core — Overview

xmod core is one Metamod plugin (`xmod_mm_i386.so` / `xmod_mm.dll`, C++17 + embedded Lua 5.4). Everything it offers to Lua lives
in the global table `xmod` (alias `x`).

## Namespaces

| namespace | what | page |
|---|---|---|
| `xmod` | register, events, exports, time, exec, log, map, constants | [[API-Core]] |
| `xmod.player` | players: name, team, health, money, origin, access, give items … | [[API-Player]] |
| `xmod.ent` | entities: create, find, get/set every entvars field | [[API-Entity]] |
| `xmod.mem` | raw private data (AMXX `get_pdata_*`) | [[API-Entity]] |
| `xmod.trace` | traces (line, hull, contents) | [[API-Entity]] |
| `xmod.msg` | chat, HUD, center, fade, shake, menus, raw messages, block messages | [[API-Messages]] |
| `xmod.cmd` | client, chat and server commands | [[API-Commands]] |
| `xmod.cvar` | create / read / write / watch cvars, query client cvars | [[API-Cvars]] |
| `xmod.timer` | after / every / times / cancel | [[API-Timers]] |
| `xmod.kv`, `xmod.fs`, `xmod.vault` | key-value stores, files, typed vaults | [[API-Storage]] |
| `xmod.sound`, `xmod.precache` | emit sounds, precache | [[API-Sound-Precache]] |
| `xmod.fullpack`, `xmod.stats` | AddToFullPack control, profiling | [[API-Fullpack-Performance]] |
| `xmod.hook`, `xmod.ham`, `xmod.reapi` | native hooks | [[Hooks-Ham]] · [[Hooks-ReAPI]] |
| `xmod.ext`, `xmod.async` | extensions and async jobs | [[Writing-Extensions]] · [[xmod-Query]] |
| `xmod.nexus` | Nexus raw API (use `require("nexus")`) | [[Nexus]] |

Extension namespaces: `xmod.query` ([[xmod-Query]]), `xmod.codex` ([[Codex]]), `xmod.mc` ([[ModCreator]]), `xmod.bot` ([[xbots]]).

## Conventions used in this wiki

- `id` = a player id `1..maxplayers`; `0` usually means *all players* (messages) or *the server console* (commands).
- `e` / `ent` = an entity index. Players are entities too.
- `[ , x]` = optional argument; `x = 5` in a signature = its default.
- `→` = what the function returns.
- Most `xmod.player.*` functions **raise an error** for an invalid or disconnected id: check `xmod.player.connected(id)` first in delayed code.

## Vectors

Functions that take a vector take **three numbers** (`x, y, z`); functions that return one return **three values**:

```lua
local x, y, z = xmod.player.origin(id)
xmod.ent.set(e, "velocity", 0, 0, 300)
```
(ModCreator and Codex use tables `{x, y, z}` — see their pages.)

## Constants on `xmod`

Flags, movetypes, solids, buttons, traces, teams, render modes and effects are directly on `xmod`:

| group | constants |
|---|---|
| `FL_*` | `FL_ONGROUND=512` `FL_DUCKING=16384` `FL_FROZEN=4096` `FL_GODMODE=64` `FL_NOTARGET=128` `FL_FAKECLIENT=8192` `FL_SPECTATOR=67108864` `FL_CLIENT=8` |
| `MOVETYPE_*` | `NONE=0` `WALK=3` `TOSS=6` `FLY=5` `NOCLIP=8` |
| `SOLID_*` | `NOT=0` `TRIGGER=1` `BBOX=2` |
| `IN_*` | `ATTACK=1` `JUMP=2` `DUCK=4` `FORWARD=8` `BACK=16` `USE=32` `MOVELEFT=512` `MOVERIGHT=1024` `ATTACK2=2048` `RELOAD=8192` |
| `TRACE_*` | `NORMAL=0` `IGNORE_MONSTERS=1` `IGNORE_GLASS=256` |
| `TEAM_*` | `UNASSIGNED=0` `T=1` `CT=2` `SPEC=3` |
| `RENDER_*` | `NORMAL=0` `TRANSCOLOR=1` `TRANSTEXTURE=2` `GLOW=3` `TRANSALPHA=4` `TRANSADD=5` |
| `FX_*` | `NONE=0` `PULSE_SLOW=1` `PULSE_FAST=2` `DISTORT=15` `GLOWSHELL=19` |
| `EF_*` | `BRIGHTLIGHT=2` `DIMLIGHT=8` `NODRAW=128` |
| `HC_*` | `CONTINUE=0` `SUPERCEDE=1` `BREAK=2` |

Other constant tables: `xmod.cvar.ARCHIVE/SERVER/PROTECTED/SPONLY`, `xmod.msg.BROADCAST/ONE/ALL/INIT/PVS/PAS/ONE_UNRELIABLE/TEMPENTITY`,
`xmod.sound.CHAN_AUTO/WEAPON/VOICE/ITEM`, `xmod.mem.LINUX_PLAYER` (=5). Values: [[Function Index|Function-Index]].

## Known limits of the core

- `team` / `money` use CS private-data offsets (team 114, money 115, +5 on Linux) — right for CS 1.6 / ReGameDLL, other mods differ.
- `reapi:*` needs ReGameDLL (`xmod.reapi.available()`). There are no `rg_*` helper functions in the core; use [[ModCreator]] (`MC.round.finish` etc.) or `xmod.exec("sv_restartround 1")`.
- Ham functions that pass/return `Vector` by value (traceattack, eyeposition…) are not hookable — use the matching ReAPI hook.
- `message:*` hooks observe / block but cannot modify values. `xmod.msg.*` writers bypass other Metamod plugins' hooks.
- Plugins cannot define new C++ entity classes; `xmod.ent.create` creates existing classes (custom behaviour: `info_target` + events, or [[ModCreator]] `MC.ent.class`).
- No listening (server) sockets. Blocking work needs an extension.
