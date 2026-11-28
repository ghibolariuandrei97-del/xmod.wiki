# Codex — Workflows, Recipes and Porting

## Workflows

### A new function on Linux
1. Find its name: `nm -DC cs.so | grep Class::` or `codex sym game "CBasePlayer::RoundRespawn"`.
2. Define with `symbol = "Class::Method"`; conv/this/args/ret from the SDK / ReGameDLL source.
3. Test with `codex.call` (guarded) **before** hooking.
4. Codex generates and caches a signature; `codex sig <name>` or `cx.dump()` prints it.

### A new function on Windows (no symbols)
1. Best: a **string** the function uses (an error message, a classname, a cvar name): `codex xref game "text"` → `xref = "text"`.
2. Otherwise a **signature**: locate the function (IDA/Ghidra, or via a nearby function + `codex insn`) and run `codex sig game+<offset>`.
3. Or follow a call: find a caller by xref, locate the `E8` call in `codex insn` output, define with `sig = "<bytes around the call>"`, `adjust = <offset of E8>`, `follow = "call"`.
4. One definition for both: `symbol` (Linux) + `sig = { windows = … }` / `xref`.

### Cross-platform gamedata
Run `codex_gamedata` (or `cx.dump(names, true)`) on each platform and merge:
```lua
local GAMEDATA = {
  RoundRespawn = { conv = "thiscall", this = "entity", ret = "void",
                   symbol = "CBasePlayer::RoundRespawn",
                   sig = { windows = "<paste>", linux = "<paste>" } },
}
cx.ready(function() cx.define(GAMEDATA, { module = "game" }) end)
```
Gamedata can live in a library (`lib/gd_cstrike.lua` returning the table): `cx.define(require("gd_cstrike"))`.

### A function with no symbol, no string, no stable signature
1. Find a neighbour you *can* resolve (symbol on Linux, xref on Windows).
2. Look around: `codex callees <neighbour>`, `codex callers <neighbour>`, `codex tree <neighbour> 2`.
3. Define with `callee = { of = "Neighbour", index = n }` or `caller = "Neighbour"`; confirm with `codex info <name>`.
4. Save a treemap per platform (`cx.dump(nil, true, {treemap = true})`) as the fallback for the next update.

## Recipes

### Give an item (call a member function)
```lua
cx.ready(function()
  cx.define({ GiveNamedItem = { module = "game", conv = "thiscall", this = "entity", args = { "astring" }, ret = "void",
                                symbol = "CBasePlayer::GiveNamedItem", xref = "NULL Ent in GiveNamedItem!" } })
end)
local function give(id, item)
  if not xmod.player.alive(id) then return false end
  local ok, err = cx.try("GiveNamedItem", id, item)
  if not ok then xmod.log("give failed: " .. err) end
  return ok
end
```
(ReGameDLL's GiveNamedItem returns `CBaseEntity*` — `ret = "entity"` gives the item index there; `void` is safe everywhere.)

### Raise a hard-coded limit, reversible, controlled by a cvar
```lua
xmod.cvar.create("my_maxmoney", "0")
local h
local function apply()
  if h then h:restore(); h = nil end
  local max = xmod.cvar.int("my_maxmoney")
  if max <= 0 or not cx.has("AddAccount") then return end
  local err
  h, err = cx.limit("AddAccount", 16000, max, { near = true })
  if not h then xmod.log("limit unchanged: " .. err) end
end
cx.ready(function()
  cx.define({ AddAccount = { conv = "thiscall", this = "entity",
                             symbol = { "CBasePlayer::AddAccount_OrigFunc", "CBasePlayer::AddAccount" },
                             sig = { windows = "<signature for your mp.dll>" } } }, { module = "game" })
  apply()
  xmod.cvar.watch("my_maxmoney", function() apply() end)
end)
```
(No `args` needed: AddAccount is only used as an address here. Don't call or hook it without the exact prototype of that build: vanilla
`(int amount, bool bTrackChange)`, ReGameDLL `(int amount, RewardType type, bool bTrackChange)`.)

### Find a function through the call graph and keep it working after updates
```lua
local GAMEDATA = {
  GiveNamedItem = { conv = "thiscall", args = { "astring" }, ret = "void",
    symbol = "CBasePlayer::GiveNamedItem", xref = "NULL Ent in GiveNamedItem!" },
  Buy = { conv = "thiscall", args = { "int" }, ret = "void",            -- illustration: check on your build
    find = { strings = { "#Cstrike_Already_Own_Weapon" }, calls = { "GiveNamedItem" } } },
}
cx.ready(function(C)
  local n, failed = cx.define(GAMEDATA)
  for name, why in pairs(failed) do xmod.log("gamedata: " .. name .. ": " .. why) end
end)
xmod.cmd.server("mygamedata", function() cx.dump(nil, true, { treemap = true }) end)   -- run once per platform, paste the result
```

### Diagnose
```lua
xmod.log(cx.describe("GiveNamedItem"))     -- ... UNRESOLVED ... (symbol '...' not found in mp.dll; no function references "..."; )
cx.check()                                  -- warnings for every broken definition
```
Console: `codex info GiveNamedItem`, `codex list`, `codex report`.

More: [[Codex Hooks|Codex-Hooks]] (virtual hooks, argument changes), [[Codex Memory & Patches|Codex-Memory-Patches]] (pdata, patches, game rules).

## Porting Orpheu

| Orpheu | Codex |
|---|---|
| JSON `{ "name", "class", "library": "mod", "arguments": [{"type": "char *"}], "identifiers": [{"os": "windows", "value": [0x55, "*", …]}, {"os": "linux", "value": "_ZN11CBasePlayer14GiveNamedItemEPKc"}] }` | `{ module = "game", conv = "thiscall", this = "entity", args = {"astring"}, symbol = "_ZN11CBasePlayer14GiveNamedItemEPKc", sig = { windows = "55 ?? …" } }` (`"*"`/`"?"` → `??`) |
| `"library": "engine"` / `"mod"` | `module = "engine"` / `"game"` |
| `"class"` present | `conv = "thiscall", this = "entity"` (or `"ptr"`) |
| `OrpheuGetFunction("GiveNamedItem", "CBasePlayer")` | `codex.func{ name = "GiveNamedItem", … }` |
| `OrpheuCall(f, id, "weapon_ak47")` | `codex.call("GiveNamedItem", id, "weapon_ak47")` |
| `OrpheuRegisterHook(f, "Handler", OrpheuHookPre)` | `codex.hook("GiveNamedItem")` + `xmod.on("codex:GiveNamedItem", fn)` |
| `OrpheuHookPost` | `xmod.on("codex:GiveNamedItem:post", fn)` |
| `return OrpheuSupercede` / `OrpheuSetReturn(v)` | `return xmod.HC_SUPERCEDE, v` |
| `OrpheuSetParam(2, v)` | `codex.set_arg(1, v)` (Codex counts after `this`; Orpheu counted `this` as 1) |
| `OrpheuGetFunctionFromObject(id, "TakeDamage", "CBaseEntity")` | `vindex = 12` + `codex.hook(name, {entity = id})` |
| `OrpheuMemorySet` / memory files | `codex.patch(addr, "hex", "expected")`, `codex.write`, `codex.set_const` |
| `OrpheuGetEngineFunction("pfnX", "X")` | `codex.engfunc("pfnX")` + `address =` |
| types `CBaseEntity *`, `edict_s *`, `entvars_s *`, `char *`, `Vector *`, `float`, `bool`, `int` | `entity`, `edict`, `entvars`, `astring`/`string`, `vector`, `float`, `bool`, `int` |

## Porting Okapi

| Okapi | Codex |
|---|---|
| `okapi_mod_get_symbol_ptr("_Z…")` / `okapi_engine_get_symbol_ptr` | `codex.symbol("game", "…")` / `codex.symbol("engine", "…")` |
| `okapi_mod_find_sig(sig, len)` / `okapi_engine_find_sig` | `codex.find("game", "55 8B …")` |
| `okapi_get_treemap_ptr(map)` | `codex.treemap_find("game", map)[1].addr` or `treemap = map` in `codex.func` |
| `okapi_build_function(ptr, ret, args…)` | `codex.func{ name, address = ptr, ret, args }` |
| `okapi_build_method(ptr, ret, this, args…)` | `codex.func{ …, conv = "thiscall" }` |
| `okapi_build_vfunc_cbase / _class / _ptr(…, offset, …)` | `vindex = n, conv = "thiscall"` + `codex.hook(name, {entity = id} / {class = "player"} / {object = ptr})` |
| `okapi_add_hook(func, "cb", post)` | `codex.hook(name)` + `xmod.on("codex:name" / "codex:name:post", cb)` |
| `okapi_del_hook` / `okapi_del_current_hook` | `codex.unhook(name)` (from a handler: `xmod.timer.after(0, …)`) |
| `okapi_set_param(n, v)` / `okapi_set_return(v)` / `okapi_get_orig_return()` | `codex.set_arg(n, v)` / `codex.set_ret(v)` / `codex.ret()` |
| `okapi_ret_supercede` / `okapi_ret_ignore` | `return xmod.HC_SUPERCEDE [, value]` / nothing |
| `okapi_call(func, …)` / `okapi_call_ex` | `codex.call` / `codex.callh` |
| `okapi_get_library_ptr/size`, `okapi_find_library_by_ptr` | `codex.module(name).base/size`, `codex.module_of(addr)` |
| `okapi_cbase_to_id` / `okapi_id_to_cbase` | `codex.ent(ptr)` / `codex.pdata(id)` |
| `okapi_cbase_get_vfunc_ptr` | `codex.vfunc(obj, index)` |
| `okapi_get_ptr_symbol(ptr)` | `codex.symbol_at(ptr).name` |
| `okapi_get_engfunc_ptr` / `okapi_get_dllfunc_ptr` | `codex.engfunc(name)` / `codex.dllfunc(name)` |
| `okapi_mod_find_string/_int/_float/_array` | `codex.find_value("game", "str"\|"i32"\|"f32"\|"bytes", v)` |
| `okapi_mod_replace_*` | `codex.replace_value(…)` (reversible) |
| `okapi_get_ptr_*` / `okapi_set_ptr_*` | `codex.read` / `codex.write` |
| `okapi_alloc(size)` | `codex.alloc(size)` |
| `wl(win, lin)` | `cx.wl(win, lin)` |

## Porting AMXX memory code

| AMXX | xmod + Codex |
|---|---|
| `get_pdata_int(id, 115, 5)` / `set_pdata_int` | `cx.pdata(id, 115)` / `cx.set_pdata(id, 115, v)` (or `xmod.mem.*`, or ModCreator named pdata) |
| `get_pdata_float(id, 83, 5)` | `cx.pdata(id, 83, "f32")` |
| `get_pdata_cbase(id, 373, 5)` | `codex.ent(cx.pdata(id, 373, "ptr"))` |
| `ExecuteHam(Ham_TakeDamage, …)` | `xmod.mc.ham(...)` or Codex `vindex = 12` + `codex.call` |
| fakemeta `engfunc(EngFunc_X)` | xmod API first; else `codex.engfunc` + `codex.call` |

## Rules (checklist)

1. Call Codex only inside `cx.ready` (or after `init`); register `xmod.on("codex:…")` handlers in the plugin.
2. One definition for both platforms: `symbol` for Linux, `xref` and/or `sig = { windows = … }` for Windows. **Never invent signatures or offsets.**
3. `conv = "thiscall"` for every C++ member; `this = "entity"` for entities, `"ptr"` for other objects.
4. The argument list must match the real C++ prototype **of that build** — especially on Windows. If unsure, don't hook; use the address only.
5. `astring` for strings the game may keep; `string` otherwise.
6. Check results (`cx.has`), use `cx.try` / `pcall` around calls.
7. Test a new definition with `codex.call` before hooking it.
8. Always pass expected bytes to `codex.patch` on code; prefer `set_const` for constants.
9. Keep handlers light; don't hook per-frame-per-entity hot paths.
10. Prefer xmod events (`reapi:*`, `ham:*`) when they do the job.
11. Unique names; never the same name with different prototypes.
12. Give important functions several resolvers (symbol + sig + xref + callee/treemap).
13. Heavy analysis (`treemap_find`, `find_func`, `callers` on a whole module) at map start, not per frame.
14. Codex is for **your own server** — not for cheating against other players or attacking servers you don't own.

## Limits

- 32-bit x86 only; max 64 argument words; `xmod.hook.set_arg` covers the first 16 args (use `codex.set_arg` beyond).
- Not supported: returning structs by value, `vecval` returns, variadic *hooks*, member-function pointers, exceptions across Lua.
- Hooks run Lua only on the main thread; other threads run the original without handlers.
- Detours need ≥ 5 movable bytes; vtable hooks affect a whole class.
- Windows symbols: exports only. Stripped Linux binaries → signatures / xref.
- The guard protects calls through Codex only, and cannot undo side effects.
- Call graph: virtual and computed calls have no static target; some switch forms are not followed.
- Treemaps are per platform; matching across very different versions can fail — check `codex.info(name).how` (it shows the score).
