# Codex — Hooks

## Installing a hook

| call | kind |
|---|---|
| `codex.hook(name)` | **detour**: the first ≥5 bytes of the function jump to a Codex stub; the original instructions move to a trampoline. Every caller (game, engine, other plugins) goes through it |
| `codex.hook(name, {class = "player"})` · `{entity = id}` · `{object = ptr}` | **vtable hook** for a `vindex` function: the slot in the class's vtable is replaced. A vtable is shared by **all objects of that C++ class**; `{entity = 5}` only says which class. `{class = "weapon_ak47"}` finds or temporarily creates an entity to read its vtable |
| `codex.unhook(name [, label])` → bool | remove all hooks of the function, or one vtable hook by its label (`codex.info(name).hooks`) |

Returns `true` (also when already hooked) or `nil` + reason. A hooked function cannot be redefined until unhooked.

### When a detour is refused
`function is shorter than 5 bytes` · `unconditional jump inside the first 5 bytes` · `loop/jecxz in the first bytes` · `16-bit relative branch` ·
`a later branch jumps into the first bytes` · `cannot decode the instruction`. These protect against corrupting the function — use a vtable hook (if
virtual) or hook a caller. Relative call/jmp/jcc, GCC PIC thunks and `call $+5; pop` in the first bytes are relocated correctly; a function already
detoured by another module is chained.

## Events

- Pre: **`codex:<name>`** — args: `this` (if any), then the arguments converted per type.
- Post: **`codex:<name>:post`** — the same arguments (as passed to the original) + the **return value** last (omitted for void).
- Register with `xmod.on` **in your plugin file**, not in a library.

## What a handler can do

| goal | pre-hook | post-hook |
|---|---|---|
| change a numeric / entity argument | `xmod.hook.set_arg(n, v)` or `codex.set_arg(n, v)` | — |
| change a string / vector argument | `codex.set_arg(n, "text")` / `codex.set_arg(n, {x=,y=,z=})` | — |
| skip the original, return v | `return xmod.HC_SUPERCEDE, v` | — |
| skip the original (void / keep `set_ret` value) | `return xmod.HC_SUPERCEDE` | — |
| replace the return value | (with supercede) | `return xmod.HC_SUPERCEDE, v` or `codex.set_ret(v)` |
| read an argument's current value | `codex.arg(n)`, `codex.this()` | `codex.arg(n)` |
| read the return value | — | `codex.ret()` or the last handler argument |
| stop later handlers of other plugins | `return xmod.HC_BREAK` | same |

Exact semantics:
- `n` counts arguments **after `this`**, from 1 (like Ham). `codex.arg(0)` = `codex.this()`. `this` cannot be changed.
- `xmod.hook.set_arg` works for numbers, bools and entity indices (first 16 args); `codex.set_arg` works for every type. Pre-hook only.
- All pre-handlers receive the **original** values as arguments; `codex.arg(n)` returns the current (possibly changed) value. Last `set_arg` wins.
- `HC_SUPERCEDE, value`: a number (entity index, 0/1 for bool/ptr…) or a string for string returns.
- `codex.set_ret(v)` takes any value matching `ret` (not a new table for `vector` returns). In a pre-hook it matters only with `HC_SUPERCEDE`.
- `codex.ret()` errors in a pre-hook (unless `set_ret` was used). Handler-only functions raise `codex: only valid inside a codex hook handler` elsewhere.

## Behaviour

- Handlers run only on the main thread and only if at least one Lua handler is registered (otherwise the hook costs almost nothing).
- Re-entrancy: a hooked function called inside its own handler (via `callh`) runs handlers again up to depth 8, then calls the original without Lua.
  `codex.call` never re-enters.
- Lua errors in handlers are caught (logged, counted against the plugin); the native call continues as if the handler returned nothing.
- A crash inside the *original* while the game calls it is the game's own crash (the guard protects calls *you* make).
- Each hooked call with handlers costs microseconds. Don't hook functions called thousands of times per frame (`AddToFullPack`, `PM_*`,
  `UTIL_TraceLine`) without need.
- Don't hook one virtual slot with both Ham and Codex. Codex refuses two Codex hooks on one slot.
- ReGameDLL: `Class::Function` is the hookchain wrapper; `Class::Function_OrigFunc` is the original body. Hook the wrapper to see every call — or
  simply use the `reapi:*` event.

## Examples

```lua
local cx = require("codex")

-- 1) detour: block or log items
cx.ready(function() cx.hook("GiveNamedItem") end)
xmod.on("codex:GiveNamedItem", function(id, item)
  if item == "weapon_awp" and xmod.player.team(id) == 1 then return xmod.HC_SUPERCEDE end
end)

-- 2) change a string argument: everyone who would get a glock gets a usp instead
xmod.on("codex:GiveNamedItem", function(id, item)
  if item == "weapon_glock18" then xmod.codex.set_arg(1, "weapon_usp") end
end)

-- 3) virtual hook (TakeDamage = vindex 12) for the whole player class
cx.ready(function()
  cx.define({ Player_TakeDamage = { conv = "thiscall", this = "entity", vindex = 12,
                                    args = { "entvars", "entvars", "float", "int" }, ret = "int" } })
  cx.hook("Player_TakeDamage", { class = "player" })
end)
xmod.on("codex:Player_TakeDamage", function(victim, inflictor, attacker, damage, bits)
  if attacker >= 1 and attacker <= xmod.maxplayers() and attacker ~= victim then
    xmod.hook.set_arg(3, damage * 2)
  end
end)

-- 4) post hook: replace the return value
xmod.on("codex:SomeCheck:post", function(this, a, b, ret)
  if ret == 0 then return xmod.HC_SUPERCEDE, 1 end
end)

-- 5) unhook from inside a handler: defer it
xmod.on("codex:Once", function()
  xmod.timer.after(0, function() xmod.codex.unhook("Once") end)
end)
```
(Example 3 is what `ham:takedamage:player` already does — the mechanism also works for virtual functions Ham doesn't list.)
