# API — Core (`xmod.*`)

## Plugin registration

### `xmod.register(name, version, author)`
Names your plugin (shown by `xmod plugins`, in logs and errors). Optional but recommended, first line of the file.
```lua
xmod.register("Shop", "1.2", "Andrew")
```

Alternative: a global table anywhere in the file (read after the file ran):
```lua
plugin = { name = "Shop", version = "1.2", author = "Andrew" }
```
Without either, the plugin is named after its file.

### `xmod.plugins()` → list
`{ {name, version, author, file, enabled}, … }` of every loaded plugin.
```lua
for _, p in ipairs(xmod.plugins()) do print(p.name, p.version, p.enabled) end
```

## Events
`xmod.on(event, fn [, priority])` · `xmod.off(event, fn)` · `xmod.emit(event, ...)` — see [[Events]].

## Exports (calling other plugins)

| function | |
|---|---|
| `xmod.export(name, fn)` | publish a function under a global name (use `"plugin.func"`) |
| `xmod.call(name, ...)` | call it; returns its results. Error if it does not exist |
| `xmod.has_export(name)` → bool | check first |

```lua
-- ranks.lua
xmod.export("ranks.level", function(id) return levels[id] or 1 end)
-- hud.lua
local lvl = xmod.has_export("ranks.level") and xmod.call("ranks.level", id) or 1
```
Built-in exports from the admin plugins: `admin.kick`, `admin.ban`, `admin.slay`, `admin.slap`, `admin.team`, `admin.map`,
`maps.list`, `admin.reload` ([[Admin System|Admin-System]]); from xbots: `xbots.*` ([[xbots]]).

## Time

| function | |
|---|---|
| `xmod.time()` | seconds since map start (game time) |
| `xmod.gametime()` | the same (alias) |
| `os.time()`, `os.clock()`, `os.date(fmt)` | wall clock, CPU time, formatted date |

## Server

| function | |
|---|---|
| `xmod.exec(cmd)` | run a server console command (AMXX `server_cmd`): `xmod.exec("sv_restartround 1")` |
| `xmod.map()` → string | current map name |
| `xmod.map_valid(name)` → bool | the map exists on the server |
| `xmod.maxplayers()` | max players of this map |
| `xmod.maxentities()` | edict count |
| `xmod.is_dedicated()` → bool | dedicated server (false on a listen server) |
| `xmod.version` | xmod version string, e.g. `"0.4.4"` |
| `xmod.gamedir` | game directory name (`"cstrike"`) |

## Logging and output

| function | |
|---|---|
| `print(...)` | server log |
| `xmod.log(text)` | server log with your plugin's name |
| `xmod.error(text)` | error log: console, Metamod log, `data/xmod_errors.log` |
| `xmod.server_print(text)` | server console (also visible to rcon) |

For real logging use [[metalog|Library-metalog]].

## Access flags

### `xmod.flags("abc")` → bitmask
Converts access letters to the AMXX-style bitmask (`a` = 1, `b` = 2, `c` = 4, …).
```lua
if xmod.player.access(id) & xmod.flags("d") ~= 0 then ... end
-- simpler:
if xmod.player.has_access(id, "d") then ... end
```

## Hooks
`xmod.hook.set_arg(n, value)` · `xmod.ham.list()` · `xmod.reapi.available()` · `xmod.reapi.list()` — see [[Hooks-Ham]] and [[Hooks-ReAPI]].

## Extensions and async
| function | |
|---|---|
| `xmod.ext.available(ns [, fn])` → bool | e.g. `xmod.ext.available("query", "http_get")` |
| `xmod.ext.list()` | `{ {name, version, functions, loaded}, … }` |
| `xmod.async.cancel(job_id)` | drop the callback of an async call (the work itself is not interrupted) |
| `xmod.async.stats()` | `{threads, max_threads, idle, running, queued, pending, …}` |

See [[Writing Extensions|Writing-Extensions]] and [[xmod_query|xmod-Query]].

## Libraries
`require("name")` loads `addons/xmod/lib/name.lua` once and returns its table. See [[Libraries]].
