# Cookbook

Copy-paste recipes. Each is a complete plugin or a block you can drop into one. Add the file to `configs/plugins.ini` and `xmod reload`.

## Players

### Welcome message + spawn protection
```lua
xmod.register("Welcome", "1.0", "me")
xmod.on("client_putinserver", function(id)
  xmod.timer.after(3, function(p)
    if xmod.player.connected(p) then xmod.msg.chat(p, "{g}Welcome {t}" .. xmod.player.name(p) .. "{y}! Type {g}/help") end
  end, id)
end)
xmod.on("ham:spawn:player:post", function(id)
  if not xmod.player.alive(id) then return end
  xmod.ent.set(id, "takedamage", 0)
  xmod.ent.set(id, "renderfx", xmod.FX_GLOWSHELL); xmod.ent.set(id, "rendercolor", 0, 255, 0); xmod.ent.set(id, "renderamt", 10)
  xmod.timer.after(3, function(p)
    if xmod.player.connected(p) and xmod.player.alive(p) then
      xmod.ent.set(p, "takedamage", 2); xmod.ent.set(p, "renderfx", xmod.FX_NONE)
    end
  end, id)
end)
```

### Reset score `/rs`
```lua
xmod.cmd.say("/rs", "", function(id)
  xmod.player.set_frags(id, 0)
  xmod.mem.set_int(id, 444, 0, 5)                   -- m_iDeaths
  xmod.msg.chat(id, "{g}[RS] {y}Your score was reset")
end)
```
(The scoreboard updates on the next ScoreInfo; [[ModCreator]]: `xmod.mc.pdata_set(id, "m_iDeaths", 0)` is the safe named version.)

### VIP: extra HP, armor and money every round (flag `t`)
```lua
xmod.on("ham:spawn:player:post", function(id)
  if not xmod.player.alive(id) or not xmod.player.has_access(id, "t") then return end
  xmod.player.set_health(id, 120)
  xmod.player.give_item(id, "item_assaultsuit")
  xmod.player.set_money(id, math.min(16000, xmod.player.money(id) + 500))
end)
```

### Double jump
```lua
local jumps, was_down = {}, {}
xmod.on("cmd_start", function(id, buttons)
  local down = buttons & xmod.IN_JUMP ~= 0
  local flags = xmod.ent.get(id, "flags")
  if flags & xmod.FL_ONGROUND ~= 0 then jumps[id] = 0
  elseif down and not was_down[id] and (jumps[id] or 0) < 1 and xmod.player.alive(id) then
    jumps[id] = (jumps[id] or 0) + 1
    local vx, vy = xmod.player.velocity(id)
    xmod.player.set_velocity(id, vx, vy, 300)
  end
  was_down[id] = down
end)
xmod.on("client_disconnect", function(id) jumps[id], was_down[id] = nil, nil end)
```

### Headshot-only mode (cvar)
```lua
-- needs ModCreator for the hit group (m_LastHitGroup is set by TraceAttack just before TakeDamage; 1 = head)
xmod.cvar.create("hs_only", "0")
xmod.on("ham:takedamage:player", function(victim, inflictor, attacker, damage, bits)
  if xmod.cvar.int("hs_only") == 1 and attacker >= 1 and attacker <= xmod.maxplayers() and attacker == inflictor then
    if xmod.ext.available("mc") and xmod.mc.pdata_get(victim, "m_LastHitGroup") ~= 1 then
      return xmod.HC_SUPERCEDE, 0
    end
  end
end)
```

## Chat and HUD

### Chat tags for admins
```lua
xmod.on("chat", function(id, text, team_only)
  if not xmod.player.has_access(id, "c") or text:sub(1, 1) == "/" or text:sub(1, 1) == "@" then return end
  local alive = xmod.player.alive(id) and "" or "*DEAD* "
  for _, p in ipairs(xmod.player.all()) do
    if not team_only or xmod.player.team(p) == xmod.player.team(id) then
      xmod.msg.chat(p, alive .. "{g}[ADMIN] {t}" .. xmod.player.name(id) .. "{y}: " .. text, id)
    end
  end
  return true                                     -- block the original line
end)
```

### Timeleft / next map on the HUD every 30 s
```lua
local U = require("util")
xmod.timer.every(30, function()
  local left = U.timeleft()
  if left then xmod.msg.hud(0, "Time left: " .. U.fmt_time(left), { x = 0.01, y = 0.18, hold = 5, channel = 4, r = 255, g = 200, b = 0 }) end
end)
```

### Kill streak announcer
```lua
local streak = {}
xmod.on("message:DeathMsg", function(_, _, _, a)
  local k, v = a[1], a[2]
  streak[v] = 0
  if k < 1 or k == v or not xmod.player.connected(k) then return end
  streak[k] = (streak[k] or 0) + 1
  local names = { [3] = "TRIPLE KILL", [5] = "RAMPAGE", [7] = "UNSTOPPABLE", [10] = "GODLIKE" }
  if names[streak[k]] then
    xmod.msg.hud(0, xmod.player.name(k) .. ": " .. names[streak[k]], { r = 255, g = 60, b = 60, y = 0.2, hold = 3, channel = 2 })
  end
end)
xmod.on("client_disconnect", function(id) streak[id] = nil end)
```

## Rounds and maps

### Knife round on the first round of the map
```lua
local knife_round = false
xmod.on("init", function() knife_round = true end)
xmod.on("ham:spawn:player:post", function(id)
  if knife_round and xmod.player.alive(id) then
    xmod.player.strip_weapons(id); xmod.player.give_item(id, "weapon_knife")
  end
end)
xmod.on("message:TextMsg", function(_, _, _, a)
  if knife_round and (a[2] == "#Terrorists_Win" or a[2] == "#CTs_Win") then
    knife_round = false
    xmod.msg.chat(0, "{g}Knife round over, " .. (a[2] == "#CTs_Win" and "CT" or "T") .. " won!")
  end
end)
```

### Block buying certain weapons (ReGameDLL)
```lua
local blocked = { [18] = true, [24] = true }      -- CSW_AWP, CSW_G3SG1
xmod.on("reapi:BuyWeaponByWeaponID", function(id, wid)
  if blocked[wid] then xmod.msg.print(id, "center", "This weapon is restricted"); return xmod.HC_SUPERCEDE, 0 end
end)
```

### Change map when the server is empty for 10 minutes
```lua
local U = require("util")
local empty_since
xmod.timer.every(30, function()
  if U.count_humans() > 0 then empty_since = nil return end
  empty_since = empty_since or os.time()
  if os.time() - empty_since > 600 and xmod.map() ~= "de_dust2" then xmod.exec("changelevel de_dust2") end
end)
```

## Entities

### Remove all buyzones / hostages / bomb targets
```lua
xmod.on("init", function()
  for _, cls in ipairs({ "func_buyzone", "hostage_entity", "func_bomb_target", "info_bomb_target" }) do
    local e = 0
    repeat e = xmod.ent.find(e, cls); if e ~= 0 then xmod.ent.remove(e) end until e == 0
  end
end)
```

### A health kit that respawns
```lua
xmod.on("precache", function() xmod.precache.model("models/w_medkit.mdl"); xmod.precache.sound("items/smallmedkit1.wav") end)
local function make_kit(x, y, z)
  local e = xmod.ent.create("info_target")
  xmod.ent.set(e, "classname", "my_medkit")
  xmod.ent.set_model(e, "models/w_medkit.mdl")
  xmod.ent.set_size(e, -8, -8, 0, 8, 8, 8)
  xmod.ent.set_origin(e, x, y, z)
  xmod.ent.set(e, "solid", xmod.SOLID_TRIGGER)
  xmod.ent.set(e, "movetype", xmod.MOVETYPE_TOSS)
end
xmod.on("touch:my_medkit", function(e, p)
  if p < 1 or p > xmod.maxplayers() or not xmod.player.alive(p) or xmod.player.health(p) >= 100 then return end
  xmod.player.set_health(p, 100)
  xmod.sound.emit(p, xmod.sound.CHAN_ITEM, "items/smallmedkit1.wav")
  local x, y, z = xmod.ent.get(e, "origin")
  xmod.ent.remove(e)
  xmod.timer.after(20, function() make_kit(x, y, z) end)
end)
xmod.cmd.say("/medkit", "h", function(id) local x, y, z = xmod.player.origin(id); make_kit(x, y, z) end)
```

## Data

### Top 10 with a vault
```lua
local v = xmod.vault.open("kills")
xmod.on("message:DeathMsg", function(_, _, _, a)
  local k = a[1]
  if k >= 1 and k ~= a[2] and xmod.player.connected(k) and not xmod.player.is_bot(k) then
    local key = xmod.player.steamid(k)
    local rec = v:get(key, { name = "", kills = 0 })
    rec.name, rec.kills = xmod.player.name(k), rec.kills + 1
    v:set(key, rec)
  end
end)
xmod.cmd.say("/top10", "", function(id)
  local list = {}
  v:each(function(_, rec) list[#list + 1] = rec end)
  table.sort(list, function(a, b) return a.kills > b.kills end)
  for i = 1, math.min(10, #list) do xmod.msg.print(id, "console", ("%2d. %-32s %d"):format(i, list[i].name, list[i].kills)) end
  xmod.msg.chat(id, "{g}[Top] {y}See your console")
end)
```

### Ban list in SQLite — see [[xmod-Query]]. Discord webhook — see [[xmod-Query]] → HTTP.

## Mods

Complete mods (zombie, NPC waves, King of the Hill, custom weapons): [[ModCreator]] and its pages.
Native hooks / limits (max money, hard-coded constants): [[Codex Recipes|Codex-Recipes]].
Client HUDs and effects: [[Nexus Examples|Nexus-Examples]].
