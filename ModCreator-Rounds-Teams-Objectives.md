# ModCreator — Rounds, Teams and Objectives

## `MC.round` — rounds

### Events — `MC.round.on(kind, fn)`
| kind | args | |
|---|---|---|
| `"new"` | n | new round: players respawned, freeze time begins (the first round of a map counts too) |
| `"start"` | n | freeze time over |
| `"end"` | winner_key, win_status, reason | reason: `"game"` (the game ended it), `"mod"`, `"objective:<id>"`, `"win_check"` |
| `"second"` | time_left | every second while live |

The same as xmod events `mc:round_new`, `mc:round_start`, `mc:round_end`.

### Functions
| function | |
|---|---|
| `finish(winner [, opts])` → bool | end the round **now**. `winner`: `"ct"`, `"t"`, `"draw"`, 1/2/3 (win status) or a team key. opts: `delay = 5`, `message` (default `"#CTs_Win"`… or `"<Team> win!"`; a `#Key` is a CS localized TextMsg, anything else a HUD text; `false` = none), `sound` (default the radio win sound; path or `false`), `score = true`, `reason = "mod"` |
| `draw(opts)` | `finish("draw")` |
| `block_end(true \| false)` → method | the game stops ending rounds by itself (eliminations, time, bomb, hostages) — ReGameDLL `mp_round_infinite`, else the `reapi:RoundEnd` hook; nil if impossible |
| `win_check(fn [, interval = 0.5])` | `fn()` → `winner [, opts]` or nil, checked while live |
| `time_left()` / `set_time(s)` / `add_time(s)` | round timer (HUD updated) |
| `scores()` → ct, t · `set_scores(ct, t)` | team round wins (TeamScore sent) |
| `number()` · `state()` (`warmup / freeze / live / ended`) · `is_live()` · `info()` · `rules_ok()` | |
| `restart_game(delay)` | sv_restart |

```lua
MC.round.on("new", function(n) xmod.msg.chat(0, "{g}Round " .. n) end)
MC.round.on("end", function(winner, status, reason) xmod.log("round won by " .. tostring(winner) .. " (" .. reason .. ")") end)

-- the last player standing wins for his team, check twice a second
MC.round.win_check(function()
  if MC.teams.alive("humans") == 0 then return "zombies", { message = "The zombies took over!" } end
end)

-- +30 seconds of round time for every NPC boss killed
xmod.on("mc:npc_killed", function(ent, name) if name == "boss" then MC.round.add_time(30) end end)
```

## `MC.teams` — teams

| function | |
|---|---|
| `define({ {key, name, cs = 1\|2\|nil, color = {r,g,b}}, … })` | your teams (several keys may share a CS team) |
| `list()` · `get(key)` · `name(key)` · `color(key)` → r, g, b · `cs(key)` | |
| `of(id_or_ent)` → key | explicit assignment, else by CS team (first defined team with that `cs`, else `"t"`/`"ct"`/`"spec"`); NPCs → their team |
| `assign(id, key [, {respawn = true, silent = true}])` | moves the CS team when `cs` is set |
| `on_change(fn(id, old, new))` | + event `mc:team_change` |
| `players(key [, alive_only])` · `count(key [, alive])` · `alive(key)` | |
| `relation(a, b)` → `"ally"` / `"enemy"` / `"neutral"` (spec) · `set_relation(a, b, rel [, one_way])` | |
| `friendly_fire(false \| true \| nil)` | false: allies cannot hurt each other (NPCs included); nil: follow `mp_friendlyfire` |
| `score(key)` · `add_score(key, n)` (+ `mc:team_score`) · `set_score` · `reset_scores` | |
| `balance([keys])` · `swap()` | |

```lua
MC.teams.define {
  { key = "red",  name = "Red Squad",  cs = 2, color = { 255, 60, 60 } },
  { key = "blue", name = "Blue Squad", cs = 2, color = { 60, 120, 255 } },
  { key = "zombies", name = "Zombies", cs = 1, color = { 80, 255, 80 } },
}
MC.teams.set_relation("red", "blue", "ally")
MC.teams.friendly_fire(false)
MC.teams.on_change(function(id, old, new) xmod.msg.chat(id, "{g}You joined " .. MC.teams.name(new)) end)
```

## `MC.objectives`

| function | |
|---|---|
| `add(def)` · `get(id)` · `list()` · `remove(id)` · `reset([id])` | |
| `complete(id [, team])` · `progress(id [, team])` · `status_text()` | |
| `hud_style = {r, g, b, x, y, channel}` | |

Common fields: `id`, `name`, `type`, `team` (who completes it; nil = any), `round_win` (default true when `team` is set), `reset_each_round = true`, `hud = true`
(1 Hz HUD list on channel 4), `always = false` (tick outside live rounds), `active = true`, `on_progress(obj, team, p)`, `on_complete(obj, team)`.

| type | fields |
|---|---|
| `capture` | `origin, radius = 128, time = 10, contested = true, decay = 0.5, recapture = true, initial_owner, hold_points` (team score/s while owned)`, beacon = true` (ring in team colour)`, single`. More capturers = faster (up to ×4) |
| `destroy` | `ent` (existing, e.g. a func_breakable) or `model, origin, health = 500, mins, maxs` (created as `mc_objective`) |
| `reach` | `origin` + `radius`, or `mins/maxs`; `count = 1 \| "all"` players of the team inside |
| `collect` | `items = {{x,y,z}, …}, model, glow = {r,g,b}, count = #items` |
| `kills` | `count`, `npc = "<name>"` (only that NPC), `count_npcs = true` |
| `survive` | `time` (the team must keep living players) |
| `custom` | `check(obj)` → progress 0..1 or true (+ optional team) |

Events: `mc:objective_progress(id, team, p)` · `mc:objective_complete(id, team)` · `mc:objective_captured(id, team)` · `mc:objective_collect(id, player)`.

```lua
-- King of the Hill
MC.round.on("new", function()
  local tx, ty, tz = MC.spawns.random("t"); local cx, cy, cz = MC.spawns.random("ct")
  if not tx or not cx then return end
  MC.objectives.remove("hill")
  MC.objectives.add { id = "hill", name = "The Hill", type = "capture",
    origin = { (tx + cx) / 2, (ty + cy) / 2, math.min(tz, cz) }, radius = 140, time = 12, round_win = true }
end)

-- collect 5 artifacts
MC.objectives.add { id = "relics", name = "Relics", type = "collect", team = "humans",
  items = { { 100, 0, 0 }, { 400, 200, 0 }, { -300, 500, 0 }, { 0, -600, 0 }, { 700, -100, 0 } },
  model = "models/mymod/relic.mdl", glow = { 255, 200, 0 } }

-- kill 20 drones
MC.objectives.add { id = "purge", name = "Destroy the drones", type = "kills", team = "humans", count = 20, npc = "drone" }

-- custom: hold more than 10000 money as a team
MC.objectives.add { id = "bank", name = "Rich team", type = "custom", team = "ct",
  check = function(obj)
    local sum = 0
    for _, id in ipairs(MC.teams.players("ct")) do sum = sum + xmod.player.money(id) end
    return math.min(1, sum / 10000)
  end }
```

## `MC.spawns` — spawn points

| function | |
|---|---|
| `get(kind)` → `{{x,y,z,yaw}, …}` | `"t"`, `"ct"`, `"any"`, or your own kinds |
| `random(kind [, free_radius = 48])` → x, y, z, yaw | a free one when possible |
| `teleport(id, kind)` | |
| `add(kind, x, y, z, yaw)` · `clear(kind)` | |
| `save()` | → `data/mc_spawns_<map>.txt`, loaded automatically |

```lua
-- admin command: add an NPC spawn where you stand
xmod.cmd.say("/addspawn", "h", function(id)
  local x, y, z = xmod.player.origin(id); local _, yaw = xmod.player.view_angles(id)
  MC.spawns.add("npc", x, y, z, yaw); MC.spawns.save()
end)
```
