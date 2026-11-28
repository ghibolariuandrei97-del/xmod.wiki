# Your First Plugin

This tutorial builds a small but complete plugin step by step: a **kill reward** plugin with a cvar, a chat command, a HUD
message, a timer, saved player data and an admin command. Every step can be tested on its own with `xmod reload`.

You need: a server with xmod installed ([[Installation]]) and a text editor. No compiler.

---

## Step 1 — The file

Create `cstrike/addons/xmod/plugins/rewards.lua`:

```lua
xmod.register("Kill Rewards", "1.0", "YourName")
print("Kill Rewards loaded")
```

Add one line to `addons/xmod/configs/plugins.ini`:
```
rewards.lua
```

Server console:
```
xmod reload
xmod plugins
```
You see `Kill Rewards 1.0 YourName … running` and `Kill Rewards loaded` in the log. `print` writes to the server log.

> The whole file runs **once, top to bottom**, when xmod loads it. This is where you register everything (events, commands,
> cvars). Think of the top level as AMXX `plugin_init`.

---

## Step 2 — React to an event

Every kill sends the `DeathMsg` user message. xmod lets you observe any user message with `message:<Name>`:

```lua
xmod.on("message:DeathMsg", function(name, dest, ent, args)
  local killer, victim, headshot, weapon = args[1], args[2], args[3], args[4]
  if killer < 1 or killer == victim then return end              -- world / suicide
  if not xmod.player.connected(killer) then return end
  xmod.msg.chat(killer, "{g}[Rewards] {y}You killed {t}" .. xmod.player.name(victim))
end)
```

- `args` is a table of the values the game wrote into the message, in order.
- `{g}` green, `{y}` default yellow, `{t}` team colour — see [[Messages|API-Messages]].
- Inside `message:*` handlers you may freely send other messages; xmod replays the original message after your handler
  ([[User message hooks|Hooks-Messages]]).

---

## Step 3 — A cvar

```lua
xmod.cvar.create("rewards_money", "300")        -- create at load time
xmod.cvar.create("rewards_hs_bonus", "200")
```
Read values **inside handlers**, not at the top of the file (the top level runs before `xmod.cfg` is executed):

```lua
local money = xmod.cvar.int("rewards_money")
if headshot == 1 then money = money + xmod.cvar.int("rewards_hs_bonus") end
xmod.player.set_money(killer, math.min(16000, xmod.player.money(killer) + money))
```

Put `rewards_money 500` into `addons/xmod/configs/xmod.cfg` to change it permanently.

---

## Step 4 — A HUD message

```lua
xmod.msg.hud(killer, "+$" .. money, { r = 0, g = 255, b = 0, x = -1, y = 0.30, hold = 1.5, channel = 3 })
```
`x = -1` centres the text. Use different `channel` numbers (1–4) for messages that must not overwrite each other.

---

## Step 5 — Per-player data and a timer

Count a killing spree; reset it when the player dies. `xmod.player.data(id)` gives a table private to your plugin that is
cleared when the player connects/disconnects:

```lua
local d = xmod.player.data(killer)
d.spree = (d.spree or 0) + 1
if d.spree == 3 then
  xmod.msg.chat(0, "{g}[Rewards] {t}" .. xmod.player.name(killer) .. "{y} is on a killing spree!")
end
if xmod.player.connected(victim) then xmod.player.data(victim).spree = 0 end
```

Timers: show a tip 5 seconds after a player joins.

```lua
xmod.on("client_putinserver", function(id)
  xmod.timer.after(5.0, function(pid)
    if not xmod.player.connected(pid) then return end            -- he may have left meanwhile
    xmod.msg.chat(pid, "{g}[Rewards] {y}Type {g}/reward{y} to see your stats")
  end, id)                                                       -- extra args are passed to the callback
end)
```
> **Always re-check `xmod.player.connected(id)` inside timers and async callbacks.** Never loop or wait — use timers.

---

## Step 6 — Save data between maps and restarts

`xmod.vault` stores real Lua values (numbers, strings, tables) per key, with backups:

```lua
local vault = xmod.vault.open("rewards")

-- in the DeathMsg handler:
local key = xmod.player.steamid(killer)
local stats = vault:get(key, { kills = 0, hs = 0 })
stats.kills = stats.kills + 1
if headshot == 1 then stats.hs = stats.hs + 1 end
vault:set(key, stats)
```
The vault is saved on map end, shutdown, every 2 minutes when changed, or with `vault:save()`. See [[Storage|API-Storage]].

---

## Step 7 — A chat command

```lua
xmod.cmd.say("/reward", "", function(id, args)
  local s = vault:get(xmod.player.steamid(id), { kills = 0, hs = 0 })
  xmod.msg.chat(id, ("{g}[Rewards] {y}Kills: {t}%d{y}  Headshots: {t}%d"):format(s.kills, s.hs))
end, "show your reward stats")
```
`""` = no access flag needed. Returning nothing consumes the chat line; `return false` lets it appear in chat too.

---

## Step 8 — An admin command (console + server)

`require("util")` gives helpers. `U.cmd` registers `xmod_<name>` and `amx_<name>` for the client **and** server console
(`id == 0` = server console):

```lua
local U = require("util")

U.cmd("resetrewards", "h", function(id, args)
  local t, err = U.target1(id, args[1])                -- one target: name part, #userid or STEAM_…
  if not t then return U.reply(id, err) end
  vault:remove(xmod.player.steamid(t))
  U.activity(id, "reset the rewards of " .. xmod.player.name(t))
end, "<player> - reset a player's reward stats")
```
`"h"` = only admins with access flag `h` ([[Admin System|Admin-System]]).

---

## The complete plugin

```lua
xmod.register("Kill Rewards", "1.0", "YourName")
local U = require("util")
local vault = xmod.vault.open("rewards")

xmod.cvar.create("rewards_money", "300")
xmod.cvar.create("rewards_hs_bonus", "200")

xmod.on("message:DeathMsg", function(_, _, _, a)
  local killer, victim, headshot = a[1], a[2], a[3]
  if xmod.player.connected(victim) then xmod.player.data(victim).spree = 0 end
  if killer < 1 or killer == victim or not xmod.player.connected(killer) then return end

  local money = xmod.cvar.int("rewards_money")
  if headshot == 1 then money = money + xmod.cvar.int("rewards_hs_bonus") end
  xmod.player.set_money(killer, math.min(16000, xmod.player.money(killer) + money))
  xmod.msg.hud(killer, "+$" .. money, { r = 0, g = 255, b = 0, x = -1, y = 0.30, hold = 1.5, channel = 3 })

  local d = xmod.player.data(killer)
  d.spree = (d.spree or 0) + 1
  if d.spree == 3 then xmod.msg.chat(0, "{g}[Rewards] {t}" .. xmod.player.name(killer) .. "{y} is on a killing spree!") end

  if not xmod.player.is_bot(killer) then
    local key = xmod.player.steamid(killer)
    local s = vault:get(key, { kills = 0, hs = 0 })
    s.kills = s.kills + 1
    if headshot == 1 then s.hs = s.hs + 1 end
    vault:set(key, s)
  end
end)

xmod.on("client_putinserver", function(id)
  xmod.timer.after(5.0, function(pid)
    if xmod.player.connected(pid) then xmod.msg.chat(pid, "{g}[Rewards] {y}Type {g}/reward{y} to see your stats") end
  end, id)
end)

xmod.cmd.say("/reward", "", function(id)
  local s = vault:get(xmod.player.steamid(id), { kills = 0, hs = 0 })
  xmod.msg.chat(id, ("{g}[Rewards] {y}Kills: {t}%d{y}  Headshots: {t}%d"):format(s.kills, s.hs))
end, "show your reward stats")

U.cmd("resetrewards", "h", function(id, args)
  local t, err = U.target1(id, args[1])
  if not t then return U.reply(id, err) end
  vault:remove(xmod.player.steamid(t))
  U.activity(id, "reset the rewards of " .. xmod.player.name(t))
end, "<player> - reset a player's reward stats")
```

## Rules worth remembering

1. Register things at the top level; read cvars inside handlers or the `config` event.
2. Re-check `xmod.player.connected(id)` in every delayed callback.
3. Never loop/wait; use [[timers|API-Timers]]. A single call must finish within `xmod_script_timeout` (100 ms).
4. Keep hot handlers (`frame`, `prethink`, `postthink`, `cmd_start`, `touch`, `think`, `add_to_full_pack`) tiny.
5. Prefix cvars, vault names and exported functions with your plugin name.
6. Use [[metalog|Library-metalog]] for logging and [[translator|Library-translator]] for texts players see.
7. If a plugin breaks, read the error: it shows the line, a hint and the call chain ([[Troubleshooting]]).

Next: [[Plugin Lifecycle and Sandbox|Plugin-Lifecycle]] · [[Events]] · [[Cookbook]].
