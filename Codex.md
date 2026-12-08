# Codex 1.2.1 — Native Code Access for xmod

**Codex** is an xmod extension (C++ Metamod plugin) that lets Lua **call, hook and patch any native function** of the game DLL, the engine or any
loaded module — non-virtual functions, engine internals, functions without hookchains, hard-coded limits, raw memory. It is the successor of
Orpheu and Okapi, with automatic signatures, a resolution cache, a fault guard (a wrong definition does not crash the server), call graphs and
treemaps.

> **Use xmod's own events first** (`reapi:*`, `ham:*`, engine events): they are maintained by the game DLL and need no gamedata. Use Codex for
> everything they don't cover.

Pages: **Codex** (this) · [[Functions & Types|Codex-Functions-Types]] · [[Hooks|Codex-Hooks]] · [[Finding Code|Codex-Finding-Code]] ·
[[Memory & Patches|Codex-Memory-Patches]] · [[Library & Console|Codex-Library-Console]] · [[Recipes & Porting|Codex-Recipes]] ·
[[Fields & Catalog (1.2)|Codex-Fields-Catalog]]

> **New in 1.2** — every ReGameDLL member variable by name on both platforms (`cx.field(id, "m_iTeam")`), every vtable with its class
> name (Linux symbols and **Windows RTTI**), `codex.symbols` / `codex.class_of`, and **`codex_research`**: the full catalog of the game
> DLL in one file, shipped ready for ReGameDLL 5.30 (Linux and Windows, with signatures for mp.dll). See [[Fields & Catalog|Codex-Fields-Catalog]].

## Mental model

- Codex registers Lua functions in **`xmod.codex`**. All are **synchronous**, used from the game thread (where every xmod callback runs).
- You **define** a native function once by name: *where* it is (symbol, signature, string reference, offset, vtable index, call graph…) and
  *what it looks like* (calling convention, `this`, argument types, return type). Codex resolves it to an address and remembers it.
- Then you **call** it (`codex.call("X", …)`), **hook** it (`codex.hook("X")` + `xmod.on("codex:X", fn)`), or use its address
  (`codex.addr("X")`, `codex.consts("X", 16000)`).
- Everything is keyed by **name**, global across plugins: two plugins that define the same name share it (the first resolved definition wins).
- 32-bit x86 only (GoldSrc servers are 32-bit).

```lua
local C  = xmod.codex             -- raw API (this wiki writes codex.* / C.*)
local cx = require("codex")       -- helper library — recommended
```

## Installation

| file | |
|---|---|
| `addons/xmod/dlls/xmod_codex_mm.dll` / `xmod_codex_mm_i386.so` | the extension |
| `addons/xmod/lib/codex.lua` | helper library |
| `addons/xmod/plugins/codex_tools.lua` | server console command `codex …` |
| `addons/xmod/plugins/examples/codex_demo.lua` | demo (GiveNamedItem call + hook, money limit) |
| `addons/xmod/data/codex/cache.ini` | resolution cache (generated, safe to delete) |
| `addons/xmod/configs/extensions-codex.ini` | one line `codex` (declares the namespace) |
| `addons/xmod/configs/plugins-codex.ini` | loads `codex_tools.lua` (demo commented) |

The only manual step — the Metamod line **after** xmod:
```
linux addons/xmod/dlls/xmod_mm_i386.so
linux addons/xmod/dlls/xmod_codex_mm_i386.so
```
Windows: `win32 addons/xmod/dlls/xmod_mm.dll` then `win32 addons/xmod/dlls/xmod_codex_mm.dll`. Or simply `xcmd install codex` ([[xcmd]]).

### Version requirements
- **xmod 0.4.2+** (recommended): reads `*-codex.ini`; time inside Codex calls doesn't count towards `xmod_script_timeout`.
- xmod 0.4.1: full hooks; a slow first `treemap_find` can trip the 100 ms timeout — run it at map start in its own timer.
- xmod 0.4.0: loads, calls/memory/signatures work, but hooks are **observe-only** (only `:post`, next frame, nothing can be changed).

## The most important rule: load order

**xmod loads Lua plugins before extensions attach.** At the top level of a plugin `xmod.codex` exists (a stable table) but its functions don't yet:
calling `xmod.codex.func(…)` there raises `xmod.codex.func is not available`. Even reading `C.status` raises, so use
`pcall(function() return C.status() end)`.

```lua
local cx = require("codex")
cx.ready(function(C)                 -- now if Codex is attached (e.g. after xmod reload), else at the next "init"
  cx.define(GAMEDATA)
  cx.hook("SomeFunction")
end)
xmod.on("codex:SomeFunction", handler)   -- handlers CAN (and should) be registered at load time, in YOUR plugin
```
Without the library:
```lua
local function setup() ... end
if pcall(function() return xmod.codex.status() end) then setup() else xmod.on("init", setup) end
```
Defining an existing name again and hooking an already hooked function are harmless no-ops, so running setup on every map is fine.

## A complete first example

```lua
xmod.register("Codex demo", "1.0", "Andrew")
local cx = require("codex")

cx.ready(function()
  cx.define({ GiveNamedItem = {
    module = "game", conv = "thiscall", this = "entity", args = { "astring" }, ret = "void",
    symbol = "CBasePlayer::GiveNamedItem",          -- Linux: symbol tables
    xref   = "NULL Ent in GiveNamedItem!",          -- Windows: a string the function uses
  } })
  cx.hook("GiveNamedItem")
end)

-- block AWPs for Terrorists, log every item
xmod.on("codex:GiveNamedItem", function(id, item)
  if item == "weapon_awp" and xmod.player.team(id) == 1 then return xmod.HC_SUPERCEDE end
end)
xmod.on("codex:GiveNamedItem:post", function(id, item)
  xmod.log(("%s got %s"):format(xmod.player.name(id), item))
end)

-- call it ourselves
xmod.cmd.say("/scout", "", function(id)
  local ok, err = cx.try("GiveNamedItem", id, "weapon_scout")
  if not ok then xmod.log("give failed: " .. err) end
end)
```

## API conventions

- **Lookups** (`find`, `symbol`, `module`, `addr`, `info`, `read`, `patch`, `consts`, `set_const`, `func`, `hook`…) return **`nil`** (or `false`) on
  failure; **`codex.last_error()`** gives the reason. `func` and `hook` also log it.
- **Misuse** (wrong types, missing args, undefined names, handler-only functions outside a handler) raises a Lua error starting with `codex…`.
- **`codex.call` / `codex.callh` raise on every failure** (unresolved, wrong args, invalid entity, crash inside the call) — wrap in `pcall` or use `cx.try`.
- Addresses are Lua integers (`0xF7A12340`). Entities are indices. Integer args may be numeric strings (`"0x1234"`).
- Hex byte strings: `"55 8B EC"`, case-insensitive, separated by spaces/commas/tabs.

## Modules

| name | module |
|---|---|
| `"game"` (default), `"mod"`, `"gamedll"` | the game DLL whatever its name (`cs.so` / `mp.dll`, ReGameDLL too) |
| `"engine"` | `engine_i486.so` / `engine_i686.so` / `engine_amd.so`, `swds.dll` (dedicated), `hw.dll` / `sw.dll` (listen) |
| `"metamod"` · `"xmod"` · `"codex"` / `"self"` | |
| anything else | exact file name (`"libc.so.6"`, `"filesystem_stdio.dll"`), else the first module whose name contains it |

`codex.module(name)` → `{name, path, base, size, build}` (`build` = fingerprint of the exact build) · `codex.modules()` → all · `codex.module_of(addr)` →
module + `offset`.

## Lifecycle

- **Map change:** definitions, hooks and patches persist. Never cache entity pointers. `astring` / `string_t` strings are freed by the engine at map change.
- **`xmod reload`:** Lua is rebuilt; Codex keeps definitions, hooks and patches (they live in C++). Your handlers are registered again by your code.
  Patch ids you stored are lost — re-applying the same `set_const` then fails with `patch: overlaps patch #n`: tolerate it, or find it with
  `codex.patches()` (field `owner`).
- **Unload / shutdown:** every hook and patch is removed in reverse order and the cache is saved. A patch whose bytes were changed by someone else
  meanwhile is left alone.

## Function index

`xmod.codex`: `module modules module_of` · `find find_all symbol xref func_start sig_make insn` · `consts set_const` · `callees callers calltree analyze
treemap treemap_find symbol_at` · `find_value replace_value` · `read write readable writable` · `patch unpatch patches` · `alloc free` · `pdata ent get set` ·
`vtable vfunc vindex` · `engfunc dllfunc` · `func call callh addr info list reset` · `hook unhook` · `arg this set_arg ret set_ret` · `last_error safe
cache_clear status`

`require("codex")`: `C available platform ready define has need describe try call callh hook limit patch pdata set_pdata fields dump where hex vec find_func
tree wl report check VERSION`

Events: `codex:<name>` (pre: this?, args…) · `codex:<name>:post` (this?, args…, ret?)
