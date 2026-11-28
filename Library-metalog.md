# metalog — Logging and Debugging (`require("metalog")`)

`lib/metalog.lua` (ships with xmod since 0.4.1) is a complete logging system:

- Five levels `trace < debug < info < warn < error`, written to the **server console** and to **Markdown files**:
  `addons/xmod/data/logs/<logger>_<YYYY-MM-DD>.md` (one per logger per day) and `data/logs/errors_<date>.md` (warnings + errors of **all**
  loggers). Error lines also go to `xmod.error` → `data/xmod_errors.log`.
- **Master switch**: `CONFIG.enabled = false` (top of `lib/metalog.lua`, then `xmod reload`) turns every method into an **empty function**:
  no output, no files — and functions wrapped with `log:fn()` / `ML.debug_only()` become empty, so **their code never runs**. Raising
  `CONFIG.level` does the same per level (`level = "warn"` → `log:debug`, `log:dump`, `log:fn(f)` become empty).
- Every line carries the caller's `file.lua:line`.
- File writes are buffered (0.5 s); warn/error are written immediately; everything is flushed on `map_end` / `shutdown`.

## Quick start

```lua
xmod.register("My Plugin", "1.0", "Andrew")
local log = require("metalog").new("myplugin")

log:info("loaded, %d items", 12)

xmod.on("client_putinserver", function(id)
  log:player(id, "joined")                         -- Name <#userid> <STEAM_…> <T/CT/SPEC/-> hp=N
end)

xmod.on("ham:takedamage:player", log:wrap(function(victim, inflictor, attacker, dmg, bits)
  log:debug("dmg %.1f %d -> %d bits %d", dmg, attacker, victim, bits)
end, "takedamage"))
```
Console: `metalog status`, `metalog tail myplugin 20`.

## Creating loggers

```lua
local ML  = require("metalog")
local log = ML.new("myplugin")                                       -- name = console prefix + file name
local sql = ML.new("myplugin_sql", { level = "info", console = false, file = true, location = false })
```
`ML.new` with an existing name returns the same logger (opts applied again). **Use colon syntax** (`log:info`).

## Logger methods

| method | level | behaviour |
|---|---|---|
| `log:trace(fmt, ...)` `debug` `info` `warn` `error` | own | `fmt` like `string.format`; a bad format never raises (values are appended); tables are dumped |
| `log:dump(label, value [, depth = 4])` | debug | pretty-printed value in a code block (cycles marked) |
| `log:table(title, headers, rows)` | info | a real Markdown table in the file (`rows` = lists or maps keyed by header) |
| `log:section(title)` | info | `### title` heading |
| `log:once(level, fmt, ...)` | given | only the first time this exact text appears (reset every map) |
| `log:every(seconds, level, fmt, ...)` | given | rate limit per format; the next line says how many were suppressed |
| `log:time(label)` / `log:time_end(label)` → ms | debug | CPU time between the two |
| `log:count(label [, by])` → value · `log:counts([reset])` | debug | counters; `counts` writes them as a table |
| `log:bench(label, n, fn, ...)` → ms | debug | runs `fn` n times (mind the 100 ms script timeout) |
| `log:player(id [, text])` | debug | player description line |
| `log:assert(cond, fmt, ...)` → cond | error | logs "assertion failed: …"; **never raises** |
| `log:try(fn, ...)` → `ok, results…` | error | `pcall` that logs the error **with the arguments**; still runs when logging is off |
| `log:wrap(fn [, label])` → function | error | protected fn: on error logs and returns nil. When the logger is off it returns `fn` itself |
| `log:fn(fn [, level = "debug"])` → function | given | `fn` if that level is on, else an **empty function** (debug-only helpers) |
| `log:strip(tbl [, level])` → tbl | given | replaces every function in tbl by an empty function when the level is off |
| `log:trace_calls(tbl [, prefix])` → tbl | trace | logs every call of tbl's functions with args, results, ms |
| `log:is(level)` → bool | – | `if log:is("debug") then <expensive> end` |
| `log:set_level(l)` · `log:get_level()` · `log:path()` · `log:flush()` | – | |

Methods that become **empty** when their level is off: the five level methods, `dump`, `table`, `section`, `time`, `time_end`, `counts`,
`bench`, `player` (`once`/`every` do nothing). Methods that **keep working**: `assert`, `try`, `wrap`, `fn`, `strip`, `trace_calls`, `count`, `is`,
`set_level`, `path`, `flush`.

**Cost:** an empty method still evaluates its arguments. Write `log:debug("x=%d", x)` (formatting happens only when kept), not
`log:debug("x=" .. x)`; guard expensive argument building with `if log:is("debug") then … end`.

> `log:wrap` swallows the error and returns nil — don't wrap handlers whose return value matters (`HC_SUPERCEDE`, `true` to block)
> unless nil on error is fine. Errors swallowed by `wrap`/`try` do not count towards the 25-error auto-disable.

## Module functions

`ML.new(name, opts)` · `ML.get(name)` · `ML.list()` · `ML.flush_all()` · `ML.set_level(name | "*", level)` · `ML.enabled()` ·
`ML.set_enabled(bool)` · `ML.debug_only(fn)` · `ML.NOOP` · `ML.dump(v [, depth])` → string · `ML.format(fmt, ...)` (safe format) ·
`ML.md_table(headers, rows)` → Markdown · `ML.who(id)` → player description · `ML.where(depth)` → `"plugins/x.lua:12"` · `ML.CONFIG` ·
`ML.LEVELS` · `ML.VERSION` · `ML.log` (the library's own logger).

## CONFIG (top of `lib/metalog.lua`)

| key | default | |
|---|---|---|
| `enabled` | `true` | master switch |
| `level` | `"debug"` | `trace debug info warn error off` (a logger's own `level` overrides) |
| `console` | `true` | print to the server console |
| `file` | `true` | write the `.md` files |
| `dir` | `"data/logs/"` | must be below `data/` |
| `rotate` | `"day"` | `"day"` = `<name>_<date>.md`, `"none"` = `<name>.md` |
| `max_file_kb` | `2048` | a file stops growing at this size (`0` = no limit) |
| `flush_every` | `0.5` | seconds |
| `combined` | `true` | warn/error also into `errors_<date>.md` |
| `to_xmod` | `true` | error lines also to `xmod.error` |
| `location` | `true` | add `file.lua:line` |
| `admins` / `admin_flag` | `false` / `"l"` | also print warn/error to online admins with that flag |
| `console_min` | `"trace"` | lowest level printed in the console |

## Console commands (`metalog …`)

`metalog status` · `metalog level <logger|*> <level>` · `metalog on|off` · `metalog flush` · `metalog tail <logger|errors> [lines]` ·
`metalog errors [lines]` (tail of `data/xmod_errors.log`) · `metalog test`.

## What a log file looks like

```markdown
# metalog - myplugin - 2026-11-21

Server: My Server | xmod 0.4.4 | started 11:18:09

## 11:18:09 - map de_dust2

- `11:18:09` **INFO** `plugins/myplugin.lua:44` Tester joined
- `11:18:10` **ERROR** `plugins/myplugin.lua:55` attempt to index a nil value
  ```
  arguments: 3, "ak47"
  ```
```
Open these files on GitHub or any Markdown viewer — tables render as tables.

## Template

```lua
local log = require("metalog").new("myplugin")
local debug_beam = log:fn(function(id)   -- an empty function when debug is off
  -- draw debug beams
end)

xmod.on("config", function()
  local ok, db = log:try(open_database)
  if not log:assert(ok, "database not available") then return end
end)

xmod.cmd.server("myplugin_dump", function()
  local rows = {}
  for _, id in ipairs(xmod.player.all()) do rows[#rows + 1] = { id, xmod.player.name(id), xmod.player.frags(id) } end
  log:table("scoreboard", { "id", "name", "frags" }, rows)
end)
```
Example plugin: `plugins/examples/metalog_demo.lua` (say `/mlog`).
