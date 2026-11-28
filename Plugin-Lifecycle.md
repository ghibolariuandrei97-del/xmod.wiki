# Plugin Lifecycle and Sandbox

## What a plugin is

- A plugin is one `.lua` file in `addons/xmod/plugins/` (subfolders allowed) listed in `configs/plugins.ini` or a `configs/plugins-*.ini`.
- A library is a `.lua` file in `addons/xmod/lib/` loaded with `require("name")` (it must `return` a table).
- `xmod` has the short alias `x`. Player ids are `1..xmod.maxplayers()` and are also their entity indices. Entities are plain
  integers (edict index), never pointers.

## Order of events

```
Metamod loads xmod
  └─ every plugin file runs top-to-bottom ONCE        (register events, commands, cvars — like AMXX plugin_init)
Per map:
  world spawn
  └─ precache                       (the ONLY place xmod.precache.* works)
  └─ ServerActivate → init(maxplayers)
  └─ 2 frames later, after xmod.cfg was executed → config   (read cvars here — like AMXX plugin_cfg)
  └─ gameplay events …
  └─ map_end                        (ServerDeactivate)
xmod unloads → shutdown
```

- **Timers survive map changes.**
- **`xmod reload`** re-creates the Lua state, re-runs every plugin file, then fires `init` and `config` (**not** `precache`:
  precache calls fail once the map has started). Async callbacks pending from before the reload are dropped.
- Top-level code runs **before** cvars from `xmod.cfg` are applied → read cvar values inside handlers or in `config`.
- **Extensions attach after the scripts were loaded.** Calling `xmod.query.*`, `xmod.codex.*`, `xmod.mc.*`, `xmod.bot.*`
  at the top level of a file fails. Use them from `init` / `config` / gameplay events / commands. Namespaces listed in
  `extensions*.ini` exist as stable tables at load time, so `local q = xmod.query` at the top is fine (functions fill in later).

| AMXX | xmod |
|---|---|
| `plugin_init` | top-level code |
| `plugin_precache` | `xmod.on("precache", fn)` |
| `plugin_cfg` | `xmod.on("config", fn)` |
| `plugin_end` | `xmod.on("map_end", fn)` / `xmod.on("shutdown", fn)` |

## The sandbox

Each plugin runs in **its own environment**: globals you assign are private to your plugin; reads fall back to the shared globals.

Available Lua: `base`, `table`, `string`, `math`, `utf8`, and `os.time`, `os.clock`, `os.date`. `print(...)` writes to the server log.
**Not available:** `io`, `os.execute`, `debug`, `package`, `dofile`, `loadfile`. Use `xmod.fs` for files, `xmod.vault` / `xmod.kv`
for data, `xmod.query` for network and SQL.

### Safety limits

| limit | value | |
|---|---|---|
| Script call timeout | `xmod_script_timeout` = **100 ms** (`0` = off) | A watchdog thread aborts any single script call (event handler, timer, command) that runs longer. Plugin loading gets 10× (min 1 s). Time spent inside an extension's synchronous native function does not count (0.4.2+). It costs nothing on the normal path. It cannot interrupt one long C function (e.g. a huge `string.rep`). |
| Lua memory | **96 MB** | for the whole Lua state |
| Errors | **25** | a plugin that raises 25 errors is disabled automatically; others keep running. `xmod plugins` shows why. |

### Errors

Errors are logged with a traceback to the server console (also on a listen server), the Metamod log and
`addons/xmod/data/xmod_errors.log`. A report shows the plugin + file, the message, **the source line with its neighbours**, a
plain-language **hint** and the call chain. Misspelled functions get *"did you mean xmod.msg.chat?"*.
At load time every `xmod.*` name in your file is checked:
```
plugins/x.lua:12: 'xmod.msg.chatt' does not exist - did you mean xmod.msg.chat ?
```
`xmod check` re-checks every file without running it.

### Ownership follows the code

A function of your plugin that a library calls back (a Nexus `on_click`, a `menu` `on_select`) still counts as **your**
plugin for `xmod.player.data`, timers, `xmod.on`, commands and logs (0.3.1+).

## Per-player state

`xmod.player.data(id)` returns a Lua table private to your plugin, cleared when the player connects or disconnects.
Alternatively keep your own `local state = {}` keyed by id and clear it in `client_disconnect`.

## Bots

**Bots are real players for xmod** (`xmod.player.is_bot(id)` is true). ReGameDLL/CS bots bypass Metamod's ClientConnect, so
xmod registers them from the engine's `CreateFakeClient`: `client_connect` fires with ip `127.0.0.1`, `client_putinserver`
fires at the bot's first think, and any client edict xmod missed is registered lazily. `xmod.player.all()` includes bots;
`xmod.msg.chat/hud(0, …)` skip them. Ham hooks on `player` are also installed into the bot vtable at the bot's first think
(the very first bot spawn can be missed).

## Message safety (why you never crash with "message already in progress")

GoldSrc allows only **one** open network message. xmod makes this safe:
- A game message that has `message:<Name>` listeners is captured; your handlers run while **no** message is open; then it is
  replayed (or dropped if a handler returned `true`). Inside any `message:*` handler you may call `xmod.msg.*`,
  `xmod.player.kill`, `give_item`, `set_team`, …
- `xmod.msg.begin() … finish()` is buffered and sent atomically at `finish()`; if the script errors in between, the half
  message is discarded.
- If Lua ever runs while a pass-through message is open, sending natives are queued and flushed right after that message
  ends (their return values are then assumed successful).

## Talking between plugins

```lua
-- plugin A
xmod.export("shop.add_money", function(id, amount) ... return true end)

-- plugin B
if xmod.has_export("shop.add_money") then
  local ok = xmod.call("shop.add_money", id, 500)
end

-- or custom events: any name that is not a built-in event
xmod.emit("shop_bought", id, "ak47")           -- plugin A
xmod.on("shop_bought", function(id, item) ... end)   -- plugin B
```

## Writing a library

Put `lib/<name>.lua`, end it with `return M`. Libraries are loaded once on the first `require`, shared by all plugins, and run
as their own pseudo-plugin (handlers a library registers belong to the library). This is why libraries like `codex` never
register `xmod.on` handlers for you — you write them in your plugin.

```lua
-- lib/mymath.lua
local M = {}
function M.lerp(a, b, t) return a + (b - a) * t end
return M
```
```lua
local mm = require("mymath")
```
