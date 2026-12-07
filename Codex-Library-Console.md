# Codex — Helper Library, Console Tool, Error Messages

## `local cx = require("codex")`

Libraries run as their own pseudo-plugin and **event handlers belong to the file that calls `xmod.on`** — so the library never registers handlers for you:
always write `xmod.on("codex:<name>", fn)` in your plugin.

| function | |
|---|---|
| `cx.C` | `xmod.codex` through a proxy (works before the extension attaches; clear error if Codex is missing) |
| `cx.available()` | the extension is attached |
| `cx.platform()` | `"windows"` / `"linux"` |
| `cx.ready(fn)` | run `fn(codex)` now if attached, else at the next `init`; errors caught and logged |
| `cx.define(defs [, opts])` → `count_ok, failures` | define many: a map `{Name = {def}}` or an array of defs with `name`. `opts.module` default module, `opts.prefix` name prefix. Entries may have `find = {…}` |
| `cx.has(name)` | defined and resolved |
| `cx.need(name, ...)` → `true \| false, {missing}` | |
| `cx.describe(name)` | one line: proto, OK/UNRESOLVED, module+offset, how, why, hooks |
| `cx.try(name, ...)` → `true, result \| false, error` | never raises |
| `cx.call(name, ...)` → `result \| nil, error` | (void functions return nil on success too — use `try`) |
| `cx.callh(name, ...)` | through the hooks |
| `cx.hook(name [, opts])` → `true \| false, error` | |
| `cx.limit(func, old, new [, {near, size}])` → handle \| nil, err | `consts` + `set_const`; handle `{ids, sites, func, old, new, active, restore()}` |
| `cx.patch(addr, bytes [, expect])` → handle \| nil, err | handle `{ids, addr, active, restore()}` |
| `cx.pdata(id, index [, type = "i32", linux_diff = 5])` / `cx.set_pdata(id, index, value [, type, linux_diff])` | AMXX-style (4-byte units) |
| `cx.fields(spec)` → `F.get(id, name)`, `F.set(id, name, v)`, `F.offset(name)` | named fields |
| `cx.dump([names] [, print] [, {treemap = true}])` | gamedata text for this platform (`Name = { module, sig = { linux = "…" } }, -- proto, found by …`) |
| `cx.find_func{…}` | find by strings / calls / called_by / consts / size |
| `cx.tree(target [, {depth, dir}])` | call tree as indented lines |
| `cx.wl(win, lin)` | the value for this platform |
| `cx.report([logger] [, names])` | status + describe line of every function (to a metalog logger or the console) |
| `cx.check([logger] [, names])` → count | one warning per undefined / unresolved / faulted function |
| `cx.where(addr)` → `"cs.so+1A2B0"` · `cx.hex(n)` · `cx.vec(x, y, z)` | |

## Console tool `codex …` (`codex_tools.lua`, server console / rcon only)

```
codex status                                  version, platform, sync hooks, safe calls, counts
codex modules                                 loaded modules (name, base, size, path)
codex find <module> <signature...>            matches of a signature (max 16)
codex sym <module> <name>                     symbol lookup
codex xref <module> <text...>                 functions using a string ("\n" allowed)
codex sig <func|addr|module+offset>           unique signature for an address
codex insn <func|addr|module+offset> [n]      instruction bytes / targets / immediates
codex read <addr|module+offset> <type> [n]    memory
codex consts <func|addr> <value> [near]       instructions using a constant
codex callees <func|sym|addr>                 what a function calls
codex callers <func|sym|addr> [refs]          who calls it (refs: also vtables / callback pointers)
codex tree <func|sym|addr> [depth] [up]       call tree down or up
codex analyze <func|sym|addr>                 size, instructions, strings, constants
codex treemap <func|sym|addr> [depth]         treemap fingerprint
codex tmfind <module> <treemap>               best matches of a treemap
codex symat <addr|module+offset>              symbol at an address
codex findval <module> <type> <value>         where a value is stored
codex report                                  every function in one line + warnings
codex list                                    defined functions with status
codex info <func>                             everything about one function
codex patches                                 active patches
codex cache_clear
codex class <entity>                          (1.2) C++ class of an entity
codex field <entity|class> [filter]           (1.2) member variables with Linux/Windows offsets (+ current values for an entity)
codex vtables [filter]                        (1.2) classes with a vtable (Windows too, from RTTI)
codex vtable <class|entity> [filter]          (1.2) slots of a class: index, address, name
codex_research [+sigs] [filter]               (1.2, codex_research.lua) the whole catalog -> data/codex_gamedata*.txt
```
Named fields in the library (1.2): `cx.field(id, name [, index])`, `cx.set_field(id, name, value [, index])`, `cx.field_info`,
`cx.field_list`, `cx.class_of`, `cx.pdata_db` — see [[Fields & Catalog|Codex-Fields-Catalog]].
`module+offset` syntax: `game+1A2B0`, `engine+4F00`, `cs.so+8F3C0` (hex). The demo adds `codex_gamedata` (prints `cx.dump()`), `codex_give`, cvars
`codex_block_c4`, `codex_maxmoney`.

## Error messages

| message (start) | meaning / fix |
|---|---|
| `xmod.codex.X is not available` | called before the extension attached, or not loaded → `cx.ready`; check metamod `plugins.ini` and `extensions-codex.ini` |
| `module 'game' is not loaded` | wrong module name / too early |
| `codex: cannot resolve 'X' in M: ...` | every method failed; the list says why each failed |
| `symbol 'S' not found in M` / `... is not exported by M (Windows DLLs only have exports - use a signature)` | wrong name / Windows |
| `symbol 'S' is ambiguous (N overloads)` | use the demangled name with parameters |
| `signature not found` · `signature matches N places` | different build / not unique |
| `no function references "text"` | string not in this build |
| `resolved address is not executable code of M` | wrong module / adjust |
| `follow: no call/jmp at the match` | |
| `'X' is not resolved: ...` | call/hook of an unresolved function |
| `'X' expects N arguments (including this), got M` · `'X' argument #k: expected …` | argument count / type |
| `entity N has no private data (not a valid entity)` · `'X': 'this' is NULL / not a valid entity` | dead / free entity |
| `'X' crashed: ... - the call was aborted, the server keeps running` | the definition is wrong (conv, args, this, address) |
| `'X' crashed earlier (...) - fix the definition and call codex.reset("X")` | faulted state |
| `virtual call: vtable slot N is not code (wrong index?)` | wrong vindex |
| `'X' is virtual: hook it with {class = ...}, {entity = id} or {object = ptr}` | vtable hook needs an object |
| `that vtable slot is already hooked by 'Y'` | two Codex hooks on one slot |
| `cannot detour 'X': ...` | unsafe prologue |
| `codex.func: 'X' is hooked - unhook it before redefining` | |
| `patch: expected bytes [..] at A but found [..]` | wrong build or already patched |
| `patch: overlaps patch #n (owner) at A` | another patch/hook covers these bytes (also: re-applying after `xmod reload`) |
| `value N does not fit the K-byte field at A ...` | `set_const` value too large |
| `no constant site to change` / `no instruction of X uses N` | the constant isn't in that function (ReGameDLL cvar?) |
| `address is not writable memory (code? use codex.patch)` | |
| `codex: only valid inside a codex hook handler` · `set_arg only works in a pre-hook` · `the return value is only known in a post-hook` | handler-only functions |
| `cannot return a new Vector* from a hook ...` | |
| `hook 'X' is observe-only: xmod < 0.4.1 ...` | update xmod |
| `xmod.codex does not exist: install the Codex package ...` | library without the extension / namespace line |
| `'T' is not a Codex function, a symbol or an address` | bad call-graph target (other modules: `"module:symbol"`) |
| `callee: 'X' calls only N functions` / `caller: N functions call 'X' (set index)` / `caller: nothing in M calls 'X'` | call-graph resolvers |
| `treemap: no function in M is similar enough` / `two functions match equally well` | update changed it too much / clones |
| `value found N times in M (more than max = 64 ...)` | `replace_value` safety net |
| `script timeout: a single call ran longer than 100 ms` (xmod 0.4.1) | slow first `treemap_find` — update xmod or run it in its own timer |
