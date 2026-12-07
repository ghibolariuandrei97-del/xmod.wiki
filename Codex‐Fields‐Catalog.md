# Codex 1.2 — Named Fields, Vtables and the Catalog

Pages: [[Codex]] · [[Functions & Types|Codex-Functions-Types]] · [[Hooks|Codex-Hooks]] · [[Finding Code|Codex-Finding-Code]] ·
[[Memory & Patches|Codex-Memory-Patches]] · [[Library & Console|Codex-Library-Console]] · [[Recipes & Porting|Codex-Recipes]] · **Fields & Catalog** (this)

Codex 1.2 answers three questions without any reverse engineering:
**what is in this object** (member variables by name), **what class is it** (vtables with class names, on Windows too),
and **what can I call or hook at all** (`codex_research`, the full catalog of the game DLL).

## Member variables by name (pdata)

`lib/codex_pdata.lua` ships with Codex: every member variable of the **ReGameDLL 5.30** classes — 322 classes, 1,805 fields — with
its **Linux and Windows** byte offset. It was generated from the exact ReGameDLL source of build 5.30.0.814 with clang record layouts
(Itanium ABI = Linux `cs.so`, MSVC ABI = Windows `mp.dll`) and checked against the real binaries.

```lua
local cx = require("codex")

cx.field(id, "m_iTeam")                       -- 1 = T, 2 = CT
cx.set_field(id, "m_iAccount", 16000)         -- money
cx.field(id, "m_rgAmmo", 2)                   -- arrays: 0-based index, bounds checked
cx.field(id, "m_pActiveItem")                 -- a CBaseEntity-derived pointer -> entity index (-1 = none)
cx.field(id, "m_hObserverTarget")             -- EHANDLE -> entity index (-1 = none or stale)
cx.field(id, "m_szAnimExtention")             -- char[] buffer -> Lua string
cx.field(id, "CBaseMonster.m_flNextAttack")   -- "Class.field": search that class (and its bases) only

local t = cx.field(bot, "m_hurryTimer")       -- a struct (CountdownTimer, IntervalTimer ...) in a CCSBot -> its address
cx.field(t, "CountdownTimer.m_timestamp")     -- ... read its members by "Struct.member"

cx.field_info(id, "m_iTeam")    -- { class = "CBasePlayer", name, type = "int", offset (this platform), linux = 476, windows = 456, count, ctype }
cx.field_list("CBasePlayer")    -- every field incl. inherited ones (base classes first); also field_list(id)
cx.class_of(id)                 -- "CBasePlayer", "CWeaponBox", "CCSBot", "CHalfLifeMultiplay" ...
```

- The entity's C++ class is found from its vtable; the lookup walks the base classes
  (`CBasePlayer` → `CBaseMonster` → `CBaseToggle` → `CBaseAnimating` → `CBaseDelay` → `CBaseEntity`).
- Field names are the ReGameDLL source names. Types: numbers, `bool`, vectors `{x, y, z}`, `string_t` → Lua string, entity pointers and
  EHANDLEs → entity index, `char[]` → Lua string, structs → address.
- Unknown class/field or an index out of range raises a Lua error with the reason (wrap in `pcall` when the name comes from users).
- **Prefer xmod's own player API** when it already has the value; use fields for everything else.
- The database is for ReGameDLL 5.30 (cstrike). For another version, regenerate it with `source/tools/pdata_gen/gen.py` from the package,
  or give your own offsets with `cx.fields{}` / `codex.get`.

**Verification:** 847 fields are identical to Zeus' cstrike gamedata on both platforms. The 69 that differ are bot fields
(`CCSBot::m_isStuck` …) where ReGameDLL changed the layout — checked in the real `cs.so`: `CCSBot::ResetStuckMonitor` writes
`m_isStuck` at `0x2BE3`, the value Codex has.

## Discovery natives

| function | result |
|---|---|
| `codex.vtables(module [, filter])` | `{ {class, raw?, addr, offset, count, slots = {addr...}}, ... }` — every vtable with its C++ class name. Linux: `_ZTV` symbols. **Windows: MSVC RTTI** — mp.dll's 754 vtables have names. `slots[i]` is vindex `i-1`; Codex's own vtable hooks are undone in the listing. |
| `codex.symbols(module [, {filter, funcs, objects, max}])` | every symbol, demangled: `{name, raw?, addr, offset, size, func}`. Windows: the exports (entity classnames). |
| `codex.class_of(ent_or_ptr)` | C++ class name from the vtable (symbol / RTTI) |

New memory types for `codex.read / write / get / set`: `string_t`, `entity` (CBaseEntity*), `edict`, `ehandle`.

## The catalog: `codex_research`

`codex_research.lua` ships with Codex (enabled in `configs/plugins-codex.ini`). Server console / rcon:

```
codex_research                 -> the whole catalog of the game DLL
codex_research CBasePlayer     -> only what contains "CBasePlayer" (a whole class when the class name matches)
codex_research +sigs CBot      -> with a unique signature for every function listed (use a filter: it is slower)
```

**Linux** → `addons/xmod/data/codex_gamedata.txt`: every vtable (the vindex of every virtual function), every non-virtual and free
function with an `xref` string that only that function uses (so the same `xref =` finds it on Windows), the entity classnames, the member
variables with both offsets, the engine function table and the game DLL API.

**Windows** → `addons/xmod/data/codex_gamedata_windows.txt`: mp.dll has no symbols, but it has RTTI: every vtable is found with its class
name. With the Linux `codex_gamedata.txt` in `data/`, every slot gets its Linux name and every xref function is found again in mp.dll.

**Both files for ReGameDLL 5.30.0.814 ship in the package** (`addons/xmod/data/`), also in the repo folder
[`codex_research/`](https://github.com/ghibolariuandrei97-del/xmod/tree/main/codex_research):

| | Linux `cs.so` | Windows `mp.dll` |
|---|---|---|
| classes with vtables | 652 | 754 (RTTI) |
| virtual slots | 22,321 | 21,589 — 20,217 named from Linux, each with a signature |
| non-virtual functions with a portable xref | 142 | 128 found (90%) |
| member variables | 1,805 (L + W offsets) | same database |

A class with a virtual destructor has **one vtable slot less on Windows**: GCC emits two destructor entries (complete + deleting),
MSVC one. The Windows catalog accounts for that — on Windows use the Windows file's index.

### From a catalog line to code

```
class CBasePlayer  (88 virtual functions, vtable +2C4EA0)
  [ 76] CBasePlayer::Jump()
```
```lua
cx.ready(function()
  cx.define({ Player_Jump = { conv = "thiscall", this = "entity", vindex = 76, args = {}, ret = "void" } })
  cx.hook("Player_Jump", { class = "player" })
end)
xmod.on("codex:Player_Jump", function(id) --[[ every jump ]] end)
```

```
  +146AC0  CBasePlayer::GiveNamedItem(char const*)   xref "NULL Ent in GiveNamedItem!"
```
```lua
cx.define({ GiveNamedItem = { conv = "thiscall", this = "entity", args = { "astring" }, ret = "void",
                              symbol = "CBasePlayer::GiveNamedItem",            -- Linux
                              xref = "NULL Ent in GiveNamedItem!" } })          -- Windows
```

A Windows line `[ 12] CBasePlayer::TakeDamage(...)   +075C30   sig "55 8B EC 6A FF ..."` gives `sig = { windows = "..." }` as an extra
resolver. Types: [[Functions & Types|Codex-Functions-Types]]. Tutorial with more examples:
[discussion #4](https://github.com/ghibolariuandrei97-del/xmod/discussions/4).

## Console

```
codex class <entity>                   C++ class of an entity
codex field <entity|class> [filter]    member variables, Linux/Windows offsets (+ current values for an entity)
codex vtables [filter]                 classes with a vtable
codex vtable <class|entity> [filter]   slots of a class: index, address, name
```

## Notes
- The catalog and the database describe **ReGameDLL 5.30.0.814**. After a ReGameDLL update run `codex_research` again (vtable indexes
  shift when a virtual function is added) and regenerate the field database for the new source.
- `codex.engfunc("PrecacheModel")` / `codex.dllfunc("Spawn")` now work without the `pfn` prefix (1.2 fix).
- Not yet tested on a real Windows server: the Windows parts were tested on the real mp.dll mapped on Linux.
