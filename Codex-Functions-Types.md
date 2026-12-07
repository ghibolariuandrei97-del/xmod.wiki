# Codex — Defining and Calling Functions, Types

## `codex.func{…}` → `true` | `nil`

```lua
codex.func{
  name   = "GiveNamedItem",          -- required; events: codex:GiveNamedItem, codex:GiveNamedItem:post
  module = "game",                   -- default "game"
  conv   = "thiscall",               -- "cdecl" (default) | "stdcall" | "thiscall" (alias "method") | "fastcall"
  this   = "entity",                 -- "entity" | "ptr" | true | false   (thiscall implies "entity")
  args   = { "astring" },            -- argument types after 'this'
  ret    = "void",                   -- return type (default "void")
  -- where it is: any combination, first that works wins
  symbol = "CBasePlayer::GiveNamedItem",
  sig    = "55 8B EC 83 EC ?? 53 56 57",
  xref   = "NULL Ent in GiveNamedItem!",
  -- callee = { of = "CBasePlayer::Spawn", index = 2 }, caller = { of = "X" }, treemap = "cx1:2(...)",
  -- address = 0x..., offset = 0x1234, vindex = 12,
  -- adjust = 0, follow = "call", index = 1, replace = false,
}
```

| field | meaning |
|---|---|
| `name` | your name, global across plugins |
| `module` | module to search; the result must be executable code **of this module** (engine functions need `module = "engine"`) |
| `conv` | calling convention (below) |
| `this` | the function has a `this` pointer, passed as the **first** Lua argument. `"entity"`: Lua passes an entity index (CBaseEntity* ⇄ index). `"ptr"`: a raw pointer number |
| `args` | argument types after `this` |
| `ret` | return type (`vecval` not allowed) |
| `symbol` | symbol name(s) to try in order |
| `sig` / `signature` | signature(s) to try in order |
| `xref` | `"text"` or `{string = "…", index = n}`: the function that references that string literal |
| `callee` | `{of = target, index = n}`: the n-th different function that `of` calls (first-call order) |
| `caller` | `{of = target, index = n}`: the function that calls `of` (must be the only one, or give `index`) |
| `treemap` / `treemap_min` | treemap fingerprint(s), minimum score (default 0.8) |
| `address` / `offset` | absolute address / offset from the module base |
| `vindex` | virtual: vtable index (needs `this`). Read from the object's vtable at each call |
| `adjust` | bytes added to what was found (not applied to cached results) |
| `follow` | `"call"`, `"jmp"`: the match is a call/jmp — take its target; `"rel32"`: the match is a rel32 field |
| `index` | a signature matching several places: take the n-th (1-based, address order) |
| `replace` | redefine an existing resolved name (unhook first) |

**Platform-specific values** — any field can be `{ windows = …, linux = … }`:
```lua
sig    = { windows = "55 8B EC 83 E4 F8 ...", linux = "55 89 E5 57 56 53 ..." },
vindex = { windows = 12, linux = 12 },
symbol = { linux = { "A", "B" } },
```

### Resolution order (first success wins)
1. **cache** (`data/codex/cache.ini`, per module *build*; verified: still code and the stored auto-signature still matches)
2. `address`, then `offset`
3. `symbol` names
4. `sig` strings (unique unless `index`)
5. **learned signatures** Codex generated on other builds of the same file (survives updates that only moved code)
6. `xref`
7. `callee`
8. `caller`
9. `treemap` (slow the first time: indexes the module)

Then `adjust`/`follow`, the executable-code check, and Codex stores `module|build|name|offset|auto-signature` in the cache.

### Results
- `true`: resolved. `codex.info(name).how` = `"cache"`, `"symbol <s>"`, `"signature"`, `"learned signature"`, `"xref …"`, `"callee #n of X"`, `"caller of X"`,
  `"treemap (score 0.97)"`, `"vtable[n]"`…; `.sig` = the signature used / generated.
- `nil`: not resolved, but the definition **stays registered**; `codex.info(name).why` lists what was tried and why each failed. Calls raise
  `'X' is not resolved: …`.
- Defining an existing **resolved** name returns `true` without changes (first definition wins) unless `replace = true`.

## Calling conventions

| conv | used for | `this` | who pops args |
|---|---|---|---|
| `cdecl` | C functions, statics, engine API, GCC non-members | first stack arg | caller |
| `stdcall` | Win32 API, some MSVC exports | — | **callee** |
| `thiscall` | **C++ member functions** (virtual or not) | Windows: ECX · Linux: first stack arg | Windows: callee, Linux: caller |
| `fastcall` | rare | — | first two ≤32-bit non-float args in ECX, EDX; callee |

- C++ methods → **always `conv = "thiscall"`** on both platforms; Codex places `this` correctly per platform.
- On Windows a wrong argument count with `stdcall`/`thiscall` corrupts the caller's stack. Codex catches crashes inside `codex.call` but not stack
  damage that shows up later — get the prototype right.
- Game rules (`CHalfLifeMultiplay*`) is not an entity: `this = "ptr"` and pass the pointer.
- `float` = one stack word; `double`, `i64` = two. Returns in EAX / EDX:EAX / ST(0) — all handled.
- Functions returning a struct **by value** (hidden pointer) are not supported directly.

## Types

| type (aliases) | native | Lua → native | native → Lua |
|---|---|---|---|
| `void` | — | — | `nil` |
| `bool` | bool | `true/false`, number ≠ 0 | `true/false` |
| `i8` (`char`), `u8` (`byte`) | 8-bit | number | number |
| `i16` (`short`), `u16` (`ushort`) | 16-bit | number | number |
| `int` (`i32`, `long`) | 32-bit signed | number, bool, nil → 0 | number |
| `uint` (`u32`, `unsigned`) | 32-bit unsigned | number | 0..4294967295 |
| `i64` (`u64`) | 64-bit | number | number |
| `float` (`f32`) · `double` (`f64`) | | number | number |
| `ptr` (`pointer`, `void*`) | pointer | address | address (0 = NULL) |
| `string` (`str`, `char*`) | `char*` | **temporary copy valid only during the call**; nil → NULL | Lua string |
| `astring` (`pstring`) | `char*` in the **engine string pool** | `AllocString` → valid until the map changes | Lua string |
| `string_t` | `int` pool offset (`pev->classname`…) | `AllocString` index | Lua string (`""` for 0) |
| `entity` (`cbase`, `CBaseEntity*`) | private data | entity index → pdata (error if none); -1/nil → NULL; > 0x10000 = raw pointer | index, -1 if NULL |
| `edict` (`edict_t*`) | | index → edict | index or -1 |
| `entvars` (`entvars_t*`) | `pev` | index → `&edict->v` | index or -1 |
| `vector` (`vec`, `Vector*`, `Vector&`) | pointer to 3 floats | `{x=,y=,z=}` or `{1,2,3}` (temporary copy) | `{x=,y=,z=}` |
| `vecval` (`Vector`) | Vector by value (3 words) | `{x=,y=,z=}` | (argument only) |

**String lifetime rule:** `string` is right when the function only *reads* the text during the call (prints, lookups). If the function **keeps the
pointer** — entity class names (`GiveNamedItem`, `CREATE_NAMED_ENTITY`), `pev->classname/model/targetname`, precache — use **`astring`**, otherwise
the game later reads freed memory. For `string_t` parameters use `string_t`.

**Memory types (1.2):** `codex.read/write/get/set` also take `string_t` (pool offset ⇄ Lua string), `entity` (CBaseEntity* ⇄ index),
`edict` (edict_t* ⇄ index) and `ehandle` (EHANDLE ⇄ index, -1 when empty or stale). Named fields: [[Fields & Catalog|Codex-Fields-Catalog]].

**Entity rule:** `entity` needs an entity with private data. A free slot or freed entity → `entity N has no private data (not a valid entity)`.

## Calling

- **`codex.call(name, …)`** → the return value. Calls the original code — **your own Codex hooks on it are skipped**, so calling a function from
  its own handler does not recurse.
- **`codex.callh(name, …)`** → the same through the hooks (Lua handlers run), as if the game called it.
- The argument count must be exactly `#args` (+1 with `this`): `'X' expects N arguments (including this), got M`.
- Virtual functions (`vindex`): the target is read from the `this` object's vtable at each call.

### The fault guard
Every `call`/`callh` (and `read`/`write`) runs inside a fault guard:
- Linux: SIGSEGV/SIGBUS/SIGILL/SIGFPE on an alternate signal stack (stack overflow / endless recursion is caught too).
- Windows: an SEH frame: access violations, illegal instructions, divide by zero, stack overflow (guard page re-armed), any `0xC000xxxx`, uncaught C++ exceptions.
- On a fault the call is abandoned (stack and FPU restored), logged and raised:
  `'X' crashed: SIGSEGV (bad memory access) at f7a1c387 (cs.so+1387) touching 00000000 - the call was aborted, the server keeps running. Check the definition (args, conv, this).`
  The function is marked **faulted**; further calls are refused until `codex.reset(name)`.
- The guard cannot undo side effects done before the crash. A crash means the definition is wrong — fix it, do not retry in a loop.
- `codex.safe(false)` disables the guard (a crash then kills the server). Leave it on.

```lua
C.func{ name = "VecLength", module = "game", symbol = "UTIL_VecLength", args = { "vector" }, ret = "float" }   -- hypothetical
local len = C.call("VecLength", { x = 3, y = 4, z = 0 })        -- 5.0

-- out-parameters
local buf = C.alloc(4)
C.call("GetSomething", id, buf)                                 -- args = { "ptr" }: the function writes an int
local value = C.read(buf, "i32")
C.free(buf)
```
