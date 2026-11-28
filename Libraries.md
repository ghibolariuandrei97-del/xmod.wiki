# Libraries (`require("name")`)

Libraries live in `addons/xmod/lib/`. `require("name")` loads `lib/name.lua` once and returns the same table to every plugin.

| library | what | page |
|---|---|---|
| `util` | helpers: flags, strings, targets, commands, activity, logs | below |
| `menu` | paged classic menus with callbacks | below |
| `vote` | votes | below |
| `json` | JSON encode / decode | below |
| `query` | helpers for the [[xmod_query|xmod-Query]] extension | [[xmod-Query]] |
| `metalog` | logging and debugging with Markdown log files | [[Library-metalog]] |
| `translator` | multi-language texts (AMXX dictionary format) | [[Library-translator]] |
| `nexus` | client-side HUD / input / effects | [[Nexus]] |
| `codex` | helper library for Codex | [[Codex-Library-Console]] |
| `modcreator` | the ModCreator framework | [[ModCreator]] |

---

## util — `local U = require("util")`

### Flags and strings
| function | |
|---|---|
| `U.flag(letter)` → bit | `U.flag("d")` = 8 |
| `U.flags_to_string(mask)` → `"abc"` | |
| `U.IMMUNITY` | the immunity bit (flag `a`) |
| `U.split(s, sep)` → list | |
| `U.trim(s)` | |
| `U.startswith(s, prefix)` | |
| `U.clamp(v, lo, hi)` | |
| `U.fmt_time(seconds)` → `"m:ss"` | |
| `U.shuffle(t)` → t | in place |

### Output
| function | |
|---|---|
| `U.name(id)` | player name, `"SERVER"` for 0 |
| `U.reply(id, text)` | console reply to a player, or to the server console for 0 |
| `U.say(text)` | coloured chat to everybody |
| `U.activity(admin, text)` | `ADMIN name: text` respecting `xmod_show_activity` (0 silent, 1 hide name, 2 show name) |
| `U.log(file, text)` | appends a timestamped line to `data/<file>` |

### Commands and targets
| function | |
|---|---|
| `U.cmd(name, flags, fn(id, args), desc)` | registers `xmod_<name>` and `amx_<name>` for client **and** server console (`id == 0` = server) |
| `U.target(caller, arg, opts)` → `list \| nil, err` | players matching `arg` (name part, `#userid`, `STEAM_…`); with `opts.multi`: `@all @t @ct @spec @alive @dead @bots @me`. opts: `multi, alive, dead, nobots, self` (allow the caller even if immune). Immune admins (flag `a`) are skipped |
| `U.target1(caller, arg, opts)` → `id \| nil, err` | exactly one player |

### Players and server
| function | |
|---|---|
| `U.each_player(fn)` | `fn(id)` for every in-game player |
| `U.count_humans()` | |
| `U.is_admin(id)` | has any admin flag |
| `U.admins()` → ids | online admins |
| `U.timeleft()` → seconds \| nil | nil when there is no time limit |

```lua
local U = require("util")
U.cmd("slapall", "e", function(id, args)
  local list, err = U.target(id, args[1] or "@alive", { multi = true, alive = true })
  if not list then return U.reply(id, err) end
  for _, t in ipairs(list) do xmod.player.set_health(t, math.max(1, xmod.player.health(t) - 10)) end
  U.activity(id, "slapped " .. #list .. " players")
  U.log("admin.log", U.name(id) .. " slapall " .. (args[1] or "@alive"))
end, "[target] - slap players for 10 HP")
```

---

## menu — `local menu = require("menu")`

| function | |
|---|---|
| `menu.show(id, def)` | open a menu |
| `menu.close(id)` | |
| `menu.is_open(id)` → bool | |

`def`: `title = "…"`, `items = { {"Label", value}, … }`, `on_select = function(id, label, value) end`, `timeout = -1` (seconds, −1 = until closed).
Auto-paged: 7 items per page, `8` next, `9` back, `0` exit. Labels may contain menu colour codes (`\y \r \w \d`).

```lua
local menu = require("menu")
local guns = { { "AK-47", "weapon_ak47" }, { "M4A1", "weapon_m4a1" }, { "AWP", "weapon_awp" }, { "Deagle", "weapon_deagle" } }

xmod.cmd.say("/guns", "", function(id)
  menu.show(id, { title = "\\yChoose a weapon", items = guns,
    on_select = function(pid, label, value)
      if not xmod.player.alive(pid) then return end
      xmod.player.give_item(pid, value)
      xmod.msg.chat(pid, "{g}[Guns] {y}You got the {t}" .. label)
    end })
end)
```
With [[Nexus]], `N.menu(id, …)` draws the same menu as a real (mouse-clickable) HUD window and falls back to this menu for players
without the client.

---

## vote — `local vote = require("vote")`

| function | |
|---|---|
| `vote.start{ title, options = {…}, time = 15, voters = function(id) return true end, on_done = function(winner_index \| nil, counts, total) end }` → `true \| false, reason` | one vote at a time |
| `vote.running()` → bool | |
| `vote.finish()` | end it now |

```lua
local vote = require("vote")
xmod.cmd.say("/votegravity", "j", function(id)
  local ok, why = vote.start{ title = "Low gravity?", options = { "Yes", "No" }, time = 15,
    on_done = function(winner, counts, total)
      if winner == 1 then xmod.cvar.set("sv_gravity", "400"); xmod.msg.chat(0, "{g}Low gravity ON")
      else xmod.msg.chat(0, "{g}Vote failed") end
    end }
  if not ok then xmod.msg.chat(id, "{g}" .. why) end
end)
```

---

## json — `local json = require("json")`

| function | |
|---|---|
| `json.encode(value [, pretty])` → string | tables with 1..n keys become arrays, others objects |
| `json.decode(str)` → `value \| nil, err` | |

```lua
local json = require("json")
local s = json.encode({ name = "Andrew", kills = 10, guns = { "ak47", "awp" } })
local t, err = json.decode('{"a":1,"b":[1,2,3]}')
```
Useful with `xmod.fs` and with HTTP bodies ([[xmod-Query]]).

---

## Writing your own library

```lua
-- lib/ranks.lua
local M = {}
local v = xmod.vault.open("ranks")
function M.level(id) return (v:get(xmod.player.steamid(id), { level = 1 })).level end
return M
```
A library runs once, as its own pseudo-plugin. Event handlers registered by a library belong to the library; callbacks you pass to
a library still count as your plugin ("ownership follows the code").
