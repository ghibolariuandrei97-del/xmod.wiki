# Codex — Memory, Private Data, Patches, Vtables

## Raw memory

| function | |
|---|---|
| `codex.read(addr, type)` | one value or nil (`memory not readable`) |
| `codex.read(addr, type, n)` | array of n values (stops at the first unreadable; n ≤ 4096) |
| `codex.read(addr, "bytes", n)` | hex text (default 16, ≤ 65536) |
| `codex.read(addr, "str")` | NUL-terminated string |
| `codex.write(addr, type, value)` | `true` / nil — **data only** (code → `codex.patch`) |
| `codex.readable(addr [, n])`, `codex.writable(addr [, n])` | bool |

Types: `i8` (`char`), `u8` (`byte`, `bool`), `i16` (`short`), `u16`, `i32` (`int`), `u32` (`uint`), `i64`, `f32` (`float`), `f64` (`double`), `ptr`, `str`,
`vec` (`{x,y,z}`, 12 bytes), `bytes`. Unmapped memory never crashes: reads return nil, writes return nil + error.

## Entities and private data

| function | |
|---|---|
| `codex.pdata(id)` → `CBaseEntity*` \| nil | |
| `codex.ent(ptr)` → index \| -1 | |
| `codex.get(ent_or_ptr, byte_offset, type [, linux_byte_offset])` | |
| `codex.set(ent_or_ptr, byte_offset, type, value [, linux_byte_offset])` | |

Offsets are **bytes**; the optional last argument is the Linux offset. AMXX `get_pdata_int(id, 115, 5)` = `codex.get(id, 115*4, "i32", (115+5)*4)`, or with the
library `cx.pdata(id, 115, "i32", 5)`.

Common CS offsets (4-byte units, Windows; Linux +5 players, +4 weapons): `m_iAccount` 115 · `m_iTeam` 114 · `m_iKevlar` 112 · `m_flNextAttack` 83 (float) ·
`m_pActiveItem` 373 (ptr) · weapons `m_iClip` 51 · `m_iId` 43 · `m_flNextPrimaryAttack` 46 (float). Verify on your build.

```lua
local F = cx.fields{
  money       = { index = 115, linux_diff = 5 },
  armor_type  = { index = 112, linux_diff = 5 },
  next_attack = { index = 83, linux_diff = 5, type = "f32" },
}
local m = F.get(id, "money")
F.set(id, "next_attack", 0.0)
local active = codex.ent(cx.pdata(id, 373, "ptr"))     -- get_pdata_cbase
```
(Changing money this way does not update the HUD; `xmod.player.set_money` does both. For named members on every platform see
[[ModCreator's pdata|ModCreator-Native-API]].)

## Patches

- `codex.patch(addr, "hex bytes" [, "expected hex"])` → patch id | nil.
  With `expected`, refused unless the current bytes are exactly those: `patch: expected bytes [75 05] at 0805a1c3 but found [74 05] - wrong build or already patched`.
  **Always pass expected bytes for code.** Refused if it overlaps another patch (hooks are patches too).
- `codex.unpatch(id)` → restores the original bytes only if they are still what Codex wrote.
- `codex.patches()` → `{ {id, addr, orig, now, owner}, … }` (`owner` = `"codex.patch"`, `"codex.set_const"`, `"codex hook X"`, `"replace_value"` …).
- All patches are removed on unload.

```lua
local base = cx.has("SomeFunc") and C.addr("SomeFunc")
local h, err = cx.patch(base + 0x2C, "90 90", "74 0E")          -- je +0E  ->  nop nop
if not h then xmod.log("not patched: " .. err) end
```

## Allocations

`codex.alloc(size)` → zeroed memory (1..16 MB) · `codex.free(ptr)`. Use for out-parameters and buffers. Never freed automatically.

## Vtables

| function | |
|---|---|
| `codex.vtable(ent_or_ptr)` | vtable address |
| `codex.vfunc(ent_or_ptr, index)` | function in slot `index` |
| `codex.vindex(ent_or_ptr, func_addr)` | slot of that function (up to 1024 slots) |

```lua
print(C.vindex(1, C.symbol("game", "CBasePlayer::Jump")))     -- Linux: discover a vtable index (player 1 must exist)
```
CS 1.6 indices: `spawn` 0 · `precache` 1 · `keyvalue` 3 · `objectcaps` 6 · `classify` 9 · `traceattack` 11 · `takedamage` 12 · `takehealth` 13 · `killed` 14 ·
`addplayeritem` 23 · `think` 44 · `touch` 45 · `use` 46 · `respawn` 48 · `item_addtoplayer` 59 · `item_deploy` 64 · `player_jump` 76 · `player_prethink` 78 ·
`weapon_primaryattack` 87 (full list: [[Hooks-Ham]]).

## Engine and DLL function tables

- `codex.engfunc(name)` → address of an `enginefuncs_t` member (`"pfnPrecacheModel"` or `"PrecacheModel"`).
- `codex.dllfunc(name)` → address of a `DLL_FUNCTIONS` / `NEW_DLL_FUNCTIONS` export (`"pfnSpawn"`, `"pfnClientConnect"`, `"pfnShouldCollide"`…).

```lua
local a = C.engfunc("pfnPrecacheModel")
C.func{ name = "PrecacheModel", module = C.module_of(a).name, address = a, args = { "astring" }, ret = "int" }
```

## Game rules (a non-entity object)

```lua
-- Linux: g_pGameRules is a global CGameRules*; read it, call a member with this = "ptr"
local gr = C.read(C.symbol("game", "g_pGameRules"), "ptr")
C.func{ name = "GR_CheckWinConditions", module = "game", conv = "thiscall", this = "ptr",
        symbol = "CHalfLifeMultiplay::CheckWinConditions", ret = "void" }
C.call("GR_CheckWinConditions", gr)
```
([[ModCreator]] gives game rules on both platforms without gamedata: `xmod.mc.rules_get/rules_set`.)

## Misc

| function | |
|---|---|
| `codex.addr(name)` | resolved address or nil |
| `codex.info(name)` | `{name, module, resolved, addr, offset, vindex, how, why, sig, faulted, fault, calls, hooked_calls, hooks, proto, pre_event, post_event}` |
| `codex.list()` | all defined names |
| `codex.reset(name)` | clear the *faulted* mark |
| `codex.status()` | `{version, platform, sync_hooks, safe_calls, functions, resolved, hooks, patches}` |
| `codex.last_error()` | text of the last failure (read right after a failing call) |
| `codex.safe([bool])` | get/set the fault guard |
| `codex.cache_clear()` | empty the resolution cache |
