# xbots 1.0 — Human-like Bots for xmod

xbots has two parts, like a body and a brain:

| part | file | does |
|---|---|---|
| **body** (C++ extension) | `xmod_bots_mm_i386.so` / `xmod_bots_mm.dll` | creates fake clients; **every server frame**: human-like aim, walking the navigation graph (jump / crouch / ladder), strafing, stuck recovery, the fire controller; vision traces (FOV, smoke, walls); the navigation graph (A*, automatic map analyzer, learning from players, `.nav` files); fake client commands |
| **brain** (Lua) | `plugins/xbots/xbots.lua` | ~10 decisions per second per bot: team plans, objectives (plant / defuse / hostages), combat tactics, buying and economy, hearing, obeying human orders, long-term memory, chat (templates or an LLM), cvars, admin commands, API for other plugins |
| editor (Lua) | `plugins/xbots/xbots_editor.lua` | draws and edits the navigation graph in game (`say /botnav`) |

Nothing per frame runs in Lua ("decide in Lua at low frequency, apply natively").

## Install

1. Copy `addons/xmod/dlls/xmod_bots_mm_i386.so` (Linux, 32-bit, glibc 2.17+) or `xmod_bots_mm.dll` (Windows) next to `xmod_mm`.
2. `addons/metamod/plugins.ini` — **after** xmod:
   ```
   linux addons/xmod/dlls/xmod_mm_i386.so
   linux addons/xmod/dlls/xmod_bots_mm_i386.so
   ```
   Windows: `win32 addons/xmod/dlls/xmod_bots_mm.dll` after `xmod_mm.dll`.
3. `addons/xmod/configs/extensions.ini` — add a line `bot` (or an `extensions-xbots.ini` with `bot`).
4. Copy `addons/xmod/plugins/xbots/` and `configs/xbots.cfg`, `xbots.ini`, `xbots_chat.ini`.
5. `addons/xmod/configs/plugins.ini`:
   ```
   xbots/xbots.lua          ; the brain
   xbots/xbots_editor.lua   ; say /botnav - navigation editor
   ```
6. Restart. Set `xbots_quota` in `xbots.cfg` (default 10, mode `fill`).

Or: `xcmd install xbot` ([[xcmd]]).

## Cvars (`configs/xbots.cfg`)

| cvar | default | |
|---|---|---|
| `xbots_quota` | 10 | number of bots |
| `xbots_quota_mode` | fill | `fill` (bots + humans = quota) · `fixed` · `match` (quota bots per human) |
| `xbots_keep_slot` | 1 | slots always left free for humans |
| `xbots_join_team` | any | `any` / `t` / `ct` |
| `xbots_difficulty` | 2 | 0 newbie · 1 easy · 2 normal · 3 hard · 4 expert |
| `xbots_skill_min/max` | -1 | exact skill range 0..100 (overrides difficulty) |
| `xbots_reaction` | 1.0 | reaction time multiplier |
| `xbots_aim_head` | 1.0 | headshot preference multiplier |
| `xbots_fov` / `xbots_vision` | 100 / 4000 | field of view, sight distance |
| `xbots_think` | 0.1 | seconds between decisions |
| `xbots_buy` / `xbots_eco` / `xbots_grenades` | 1 | buying, team economy, HE grenades |
| `xbots_restrict` | "" | weapons never bought, e.g. `awp,g3sg1,sg550` |
| `xbots_knife_only` / `xbots_peaceful` / `xbots_frozen` / `xbots_ffa` | 0 | knife only · never attack · don't move · attack everybody |
| `xbots_radio` / `xbots_obey` | 1 | radio · obey human radio/chat orders |
| `xbots_chat` / `xbots_chat_rate` / `xbots_chat_lang` | 1 / 1.0 / ro | chat, frequency, language section in `xbots_chat.ini` |
| `xbots_ai` | 0 | 1 = replies through an LLM (`configs/xbots.ini [ai]`, needs [[xmod_query|xmod-Query]]) |
| `xbots_memory` | 1 | long-term memory (`data/vaults/xbots_memory.vault`) |
| `xbots_tag` | "" | name prefix, e.g. `[BOT] ` |
| `xbots_learn` / `xbots_auto_nav` / `xbots_nav_max` | 1 / 1 / 6000 | navigation learning · auto analyze · node limit |
| `xbots_admin_flag` | h | access letter for commands and menus |
| `xbots_debug` | 0 | decisions in the log |

## Commands

- `xbots add [t|ct|any] [skill] [name]` · `kick <name|all|t|ct>` · `quota <n> [mode]` · `difficulty <0-4>` · `skill <0-100> [name|all]`
- `xbots list` · `info <name>` (stats, nemesis, favourite victim, best weapon) · `forget <name|all>`
- `xbots say <name> <text>` · `order <name|all> <follow [player]|hold|rush|free>`
- `xbots nav <info|analyze [clear]|save|load|clear|learn 0/1>` · `xbots reload`
- `say /bots` — admin menu · `say /botnav` — navigation editor
- Editor console: `xbots_nav show | add [flags] | del | from | to [jump|crouch|ladder] [both] | unlink | flag <name> | radius <r> | info | path | go | bots_here`

## What the bots do

- **Aim like a person:** the view is a critically damped spring with a skill-based max turn speed, a reaction time on first sight, an aim error that is
  bigger on moving targets and settles while tracking, slight lag behind fast targets, skill-based recoil control; head or body per engagement, only
  visible parts are aimed at.
- **Shoot like a player:** pistols tap, rifles spray close / burst mid / tap far, SMGs spray, shotguns close only, AWP/Scout zoom and wait for the bolt.
  Fire only when the crosshair is on target, **never through a teammate**. Pistol switch or reload when empty; blinded → stop aiming.
- **See and hear fairly:** FOV cone + 3 traces (head, body, feet), smoke blocks vision, invisible players ignored. Hearing: footsteps (~900 units), gunshots
  (~2200), teammates' deaths; turn towards unseen attackers, watch where an enemy disappeared, pre-aim.
- **Move like a player:** A* with learned danger and some randomness; jump, crouch, ladder links; corner cutting; stuck recovery; strafing while shooting;
  pushing or holding; retreat at low HP; knife out on long runs.
- **Play as a team:** Ts pick a site and go together (with a lurker), escort the C4 carrier, pick up a dropped bomb, plant, guard the bomb; CTs split over
  sites, hold spots, defuse. cs_ maps: CTs lead hostages, Ts guard them. Radio messages.
- **Obey humans:** radio `followme / coverme / holdpos / regroup / stormfront / go / fallback / needbackup`; chat orders too (*"boti dupa mine"*, *"bots hold"*,
  *"Vulpea follow me"*, *"boti liberi"*).
- **Memory:** per bot name: kills, deaths, headshots, rounds, wins, kills per weapon (it buys what it does best with) and a relation with every player by
  SteamID. The player who killed it most becomes its **nemesis** (higher priority, special chat). Mood: tilts after deaths, happy after kills. Navigation
  remembers dangerous corridors per map.
- **Talk:** event chat in RO/EN (kills, headshots, revenge, ace, deaths, nemesis, round won/lost, bomb planted, greetings, banter) with typing delay and
  cooldowns, dead-chat rules respected. Replies when a player mentions a bot. With `xbots_ai 1`, replies come from an LLM (OpenAI-compatible endpoints incl. a
  local Ollama, or Anthropic) with the bot's personality and memory.

## Extension API — `xmod.bot.*` (synchronous)

Node indices are 1-based (0 = none). Teams: 1 T, 2 CT. Raises an error if `id` is not a bot of this extension.

| function | |
|---|---|
| `add(name)` → id or error text | create a bot (then send `jointeam`/`joinclass` with `cmd`) |
| `remove(id)` · `is_bot(id)` · `list()` · `count()` | |
| `cmd(id, "cmd args; cmd2 ...")` | fake client commands: `jointeam 2`, `ak47;vesthelm`, `weapon_knife`, `roger`, `drop` |
| `say(id, text [, team])` | real `say` / `say_team` |
| `set(id, {aim_speed, max_turn, aim_error, recoil, lag, fov, vision, frozen, speed})` | aim / sense profile |
| `go(id, x, y, z [, {speed = 1, walk = false, direct = false, fallback = true}])` → nodes \| -1 (direct) \| false | walk there |
| `stop(id)` · `strafe(id, -1\|0\|1, seconds)` | |
| `look(id, x, y, z)` · `look_ent(id, ent, "head"\|"body"\|"feet")` · `look_path(id)` · `look_none(id)` | where to aim |
| `press(id, mask)` · `hold(id, mask [, seconds])` · `release(id [, mask])` | buttons (`IN_*`) |
| `fire(id, mode [, hold, pause, max_angle])` | 0 off · 1 tap · 2 burst · 3 spray — only when aimed within `max_angle` |
| `state(id)` | `{move, moving, path_left, gx, gy, gz, aim_error, look, look_ent, fire, stuck, pitch, yaw, frozen}` |
| `scan(id [, all_teams])` → `{{id, dist, part}, …}` | visible enemies, closest first |
| `visible(viewer, ent [, ignore_fov])` → `"head"/"body"/"feet"` or false · `see_point(viewer, x, y, z)` | any player as viewer |
| `weapon(player)` → `{name, clip, wid, ent}` | active weapon of any player |
| `config({autolearn, max_nodes, danger_weight, path_random})` | navigation settings |
| `nav_info()` | `{nodes, links, analyzing, progress, dirty, autolearn, max_nodes}` |
| `nav_load()` · `nav_save()` · `nav_clear()` · `nav_analyze([clear, max_nodes])` | event `bot_nav_done(nodes, links)` |
| `nav_add(x, y, z [, flags])` → i · `nav_remove(i)` · `nav_link(a, b [, flags, both])` · `nav_unlink(a, b [, both = true])` | |
| `nav_flags(i [, flags])` · `nav_radius(i [, r])` · `nav_node(i)` | node `{x,y,z,flags,radius,danger_t,danger_ct,value_t,value_ct,links}` |
| `nav_nearest(x, y, z [, maxdist = 400, visible])` · `nav_near(x, y, z, r)` · `nav_find(flags)` · `nav_random([flags])` | |
| `nav_path(a, b [, team])` → list \| nil · `nav_best(x, y, z, r, team, "kill"\|"safe" [, need_flags])` | best camp / safest node |
| `nav_learn(x, y, z, team, "death"\|"kill" [, amount])` | experience |

Node flags: `CROUCH 1, LADDER 2, CAMP 4, GOAL 8, RESCUE 16, TSPAWN 32, CTSPAWN 64, SNIPER 128, HOSTAGE 256, AVOID 512, DOOR 1024, LEARNED 2048, JUMP 4096,
USER1..4 = 65536..524288`. Link flags: `JUMP 1, CROUCH 2, LADDER 4, DROP 8`.
Extension events: `bot_arrived(id)` · `bot_stuck(id)` · `bot_nav_done(nodes, links)`.

## Brain API (for other plugins)

```lua
local id = xmod.call("xbots.add", "Name"|nil, "t"|"ct"|nil, skill|nil, "aggressive"|"normal"|"careful"|"sniper"|"joker"|nil)
xmod.call("xbots.kick", id | "all")      xmod.call("xbots.list")      xmod.call("xbots.is_bot", id)
xmod.call("xbots.skill", id, 0..100)
xmod.call("xbots.order", id | 0, "follow", leader_id, nil, nil, seconds)   -- also "hold"/"goto" with x, y, z; "rush"; "free"
xmod.call("xbots.task", id, { kind = "go"|"camp"|"seek"|"wait", x = , y = , z = , time = 30 })
xmod.call("xbots.say", id, "text", team_only)     xmod.call("xbots.chat_event", id, "kill", { name = "Andrew" })
xmod.call("xbots.brain", id)    -- the live brain table (skill, pers, mood, task, order, enemy, last_enemy, heard, mem ...)
xmod.call("xbots.memory", id)   -- a copy of the long-term memory
```
Events: `xbots_added(id)` · `xbots_removed(id)` · `xbots_spawn(id)` · `xbots_kill(bot, victim)` · `xbots_death(bot, killer)` · `xbots_order(bot, kind, leader)`.
Hooks you can answer: `xbots_think(id, brain)` → `true` = your plugin drives this bot this tick (use `xmod.bot.*`) · `xbots_target(id, enemy)` → `true` = ignore
that enemy · `xbots_chat(id, text)` → `true` = block the message.

```lua
-- bodyguard bots for VIP players (flag t)
xmod.on("xbots_target", function(bot, enemy) if xmod.player.has_access(enemy, "t") then return true end end)
xmod.cmd.say("/guard", "t", function(id)
  local b = xmod.call("xbots.add", "Bodyguard", xmod.player.team(id) == 1 and "t" or "ct", 90, "careful")
  if b then xmod.timer.after(3, function() xmod.call("xbots.order", b, "follow", id, nil, nil, 600) end) end
end)

-- a "tame" mode: bots ignore players with less than 5 kills this map
xmod.on("xbots_target", function(bot, enemy) if xmod.player.frags(enemy) < 5 then return true end end)
```

## Limits

- The analyzer doesn't create ladder links by itself — they are learned when a human climbs, or placed with the editor.
- Doors / breakables: handled by stuck recovery and re-planning; mark problem spots `avoid` in the editor.
- as_ (VIP) maps have no special logic. Footsteps are estimated from speed. Smoke detection is a heuristic.
- Tested in a mock engine and against xmod's mock; watch team joining, buy aliases, ladders and CPU with 20+ bots on the first real test.
