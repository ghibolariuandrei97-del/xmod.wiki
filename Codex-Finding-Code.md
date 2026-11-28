# Codex — Finding Code

## Signatures

Two formats, auto-detected:
- **IDA style**: `"55 8B EC 83 EC ?? 53 56"` — wildcards `?`, `??`, `*`, `**`; separators space, comma, tab.
- **SourceMod/Orpheu `\x` style**: `"\x55\x8B\xEC\x2A\x53"` — `\x2A` is the wildcard (a literal 0x2A byte needs IDA style).
- **Anchor suffix**: `"8B 45 08 E8 ?? ?? ?? ?? 85 C0 @-12"` — the match minus 12 is the function start (`sig_make` produces this when the first bytes are shared).

A signature needs at least one fixed byte; only executable sections are scanned. Scans see code **as shipped** (bytes under Codex hooks/patches match
their original values).

| function | returns |
|---|---|
| `codex.find(module, sig [, {index = n, adjust = k}])` | address of the unique match, nil if none or several (`"signature matches 3 places … (make it longer or pass {index = n})"`) |
| `codex.find_all(module, sig [, max = 64])` | addresses (address order) |
| `codex.sig_make(func_or_addr [, maxlen = 160])` | `{sig, unique, len, matches, module, offset, adjust, error}` |

`sig_make` decodes instructions and wildcards everything that changes between builds or load addresses (rel32 targets, absolute addresses and every
relocated dword on Windows, PIC GOT offsets on Linux). It grows until unique; if the start is not unique it anchors further in (`@-k`).
`unique = false` + `error` for byte-identical functions → use `symbol`, `xref` or `index`.

## Symbols — `codex.symbol(module, name)` → address | nil

- **Linux:** `dlsym`, then the full ELF symbol tables (non-exported functions too), then **demangled** names: `"CBasePlayer::GiveNamedItem"` or with
  parameters `"CBasePlayer::GiveNamedItem(char const*)"` (GCC spelling). Overloads → `symbol '…' is ambiguous (2 overloads) - add the parameter list`.
  Mangled names work too (`"_ZN11CBasePlayer14GiveNamedItemEPKc"`). Variables too: `codex.symbol("game", "g_pGameRules")`.
- **Windows:** only exported names. Game DLLs export almost nothing → use `sig` or `xref`.

## String references — `codex.xref(module, text [, max = 16])` → `{ {ref, func}, … }`

Finds the string literal (exact, NUL-terminated), every instruction that references it (`push offset` / `mov reg, offset` on Windows, GOT-relative
`lea` on Linux PIC) and the start of the function containing each reference. If `text` does not end in `\n`, `text .. "\n"` is searched too.
In `codex.func`: `xref = "text"` (first reference) or `xref = {string = "text", index = 2}`. Very robust across updates. A string may be compiled out of
some builds (ReGameDLL's Linux cs.so lacks `"NULL Ent in GiveNamedItem!"` — its symbols work there).

## Disassembly helpers

- `codex.func_start(addr)` → start of the function containing addr.
- `codex.insn(addr [, n = 8])` → up to n (≤256) decoded instructions `{addr, len, hex, target?, ret?, imm?, imm_size?, disp?, disp_abs?}` — a *length*
  disassembler (no mnemonics). `target` = destination of relative call/jmp/jcc; `imm` = immediate; `disp_abs = true` = an absolute address (a global).

```lua
-- find globals used by a function
for _, i in ipairs(C.insn(C.addr("SomeFunc"), 64)) do
  if i.disp_abs then xmod.log(("global at %08X used by %s"):format(i.disp, cx.where(i.addr))) end
end
```

## Call graph (Codex 1.1, Okapi-style)

Find functions with no symbol, no string and no stable signature: "the 2nd function called by `CBasePlayer::Spawn`", "the only function that calls `X`".
Analysis reads code as shipped, stays inside the module's executable sections and never writes. Bodies are found by recursive descent (MSVC jump
tables and GCC PIC switch tables are read).

**Targets** accepted everywhere: an address, a Codex name, a symbol (searched in game then engine), or `"module:symbol"` (`"engine:SV_DropClient"`).

| function | returns |
|---|---|
| `codex.callees(target [, {direct, unique}])` | call sites in address order `{at, to, kind, name, vindex, slot}` |
| `codex.callers(target [, {max = 256, refs = false, unique = false, module}])` | `{at, func, name, kind, exact}` |
| `codex.calltree(target [, {depth = 2, dir = "down" \| "up", max = 300}])` | nested `{addr, name, children, cycle, truncated}` |
| `codex.analyze(target)` | `{start, size, insns, branches, calls, bounded, truncated, module, name, strings, consts, callees}` |
| `codex.treemap(target [, depth = 2])` | fingerprint `"cx1:2(...)"` |
| `codex.treemap_find(module, map [, {max = 5, min = 0.75}])` | `{ {addr, score, name}, … }` best first |
| `codex.symbol_at(addr)` | `{name, offset, module}` |

`kind`: `call` (rel32, same module) · `jmp` (tail call) · `import` (PLT/GOT/IAT; `to` = the real function, `name` = imported symbol) · `indirect` (unknown
target) · `virtual` (`call [reg+disp]`, `vindex = disp/4`) · with `refs = true` for callers: `ref` (the address used as a value: SetThink, hookchain
registration) and `ptr` (a pointer in data: vtables, function tables).

- A virtual function is never called directly; `callers(f, {refs = true})` shows the vtables containing it; `codex.vindex` gives the index.
- `analyze().strings` = strings the function uses; `consts` = immediates that are not addresses.

### Treemaps
A treemap encodes a function and (recursively, `depth` levels) the functions it calls: instruction/call/branch counts, string hashes, constant hashes,
callees in order — **no addresses**, so it survives rebuilds where code moved. `treemap_find` compares against every function of the module (the first
call indexes it: 0.1–1 s; later calls a few ms). **A treemap belongs to one platform.** Measured self-find: Linux cs.so 98 %, Windows mp.dll 98 %.
Make treemaps **before** an update breaks things: `cx.dump(names, true, {treemap = true})`.

### Call-graph resolvers in `codex.func`
```lua
codex.func{ name = "ResetMaxSpeed", callee = { of = "CBasePlayer::Spawn", index = 2 }, conv = "thiscall" }
codex.func{ name = "RoundEnd", caller = { of = "CHalfLifeMultiplay::CheckWinConditions" } }
codex.func{ name = "X", caller = "SomeOtherCodexName" }
codex.func{ name = "Y", treemap = { windows = "cx1:2(...)", linux = "cx1:2(...)" }, treemap_min = 0.8 }
-- platform tables: callee = { windows = { of = "A", index = 3 }, linux = { of = "B" } }
```

### Find a function by what it does — `cx.find_func{…}`
```lua
local cand = cx.find_func{ module = "game",
  strings   = { "NULL Ent in GiveNamedItem!" },      -- uses all these strings
  calls     = { "SomeKnownFunction" },              -- calls all these
  called_by = { "CBasePlayer::GiveDefaultItems" },  -- is called by all these
  consts    = { 16000 },                            -- uses these immediates
  min_insns = 20, max_insns = 400, max = 8 }
-- -> { {addr, name, insns}, … } | nil, why
```
In gamedata for `cx.define`, an entry may carry `find = {…}`: used when other resolvers fail, only if exactly one function matches.

## Values in memory (Okapi `find_*` / `replace_*`)

| function | |
|---|---|
| `codex.find_value(module, type, value [, {max = 256, code = false, data = true}])` | addresses where the value is stored |
| `codex.replace_value(module, type, old, new [, {max = 64, code = false, data = true}])` | `{count, patches, addrs}` — reversible patches |

`type`: `i8 u8 i16 u16 i32 (int) u32 f32 (float) f64 (double) str bytes`. `str` matches a whole C string; `bytes` is a signature text. `replace_value`
is all-or-nothing, refuses more than `max` hits, and a new string may not be longer than the old one.

## Hard-coded constants

Game code often has limits compiled into instructions (`if (money > 16000) money = 16000;` → `cmp eax, 3E80h`).

**`codex.consts(func_or_addr, value [, opts])`** → sites `{addr, insn, size = 1|2|4, value, delta?, hex, disp?}`
- walks the function by recursive descent (code after early returns is seen), does not enter callees, searches original bytes.
- `opts.near = true` also matches `value±1` (`x >= 16000` compiles to `cmp x, 15999`), with `delta = -1/+1`.
- `opts.disp = true` also matches displacements (structure offsets — rarely wanted). `opts.size` overrides the walk limit.

**`codex.set_const(sites | site | func, [old,] new)`** → patch ids | nil
- `set_const(sites, new)`: each site gets `new + delta`; `set_const(func, old, new)`: exact matches only.
- Refuses when a value doesn't fit its field (`value N does not fit the 1-byte field … - patch the instruction itself`). All or nothing.
- Undo: `codex.unpatch(id)` or the library handle's `:restore()`.

A limit can exist in several functions (buy code, round end, HUD messages, `WRITE_SHORT` truncation); client-side limits don't change. ReGameDLL replaced
many limits with cvars (`mp_maxmoney`…) — check cvars first.

```lua
local h, err = cx.limit("AddAccount", 16000, 50000, { near = true })
if not h then xmod.log(err) end
-- later: h:restore()
```
