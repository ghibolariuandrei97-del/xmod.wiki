# Nexus Examples

All examples start with `local N = require("nexus")`. See [[Nexus]] and [[Nexus API Reference|Nexus-API]].

## Health / armor HUD with smooth bars

```lua
local N = require("nexus")

N.on_ready(function(id)
  N.rect(id, "hp.bg", { anchor = "bottomleft", px = 12, py = -12, pw = 240, ph = 54, color = { 0, 0, 0, 150 } })
  N.text(id, "hp.t",  { anchor = "bottomleft", px = 20, py = -44, text = "HP", color = "white", scale = 0.9, layer = 1 })
  N.bar(id,  "hp.b",  { anchor = "bottomleft", px = 60, py = -44, pw = 180, ph = 10, value = 1, color = "#E0443E", color2 = { 255, 255, 255, 30 }, layer = 1 })
  N.text(id, "ap.t",  { anchor = "bottomleft", px = 20, py = -22, text = "AP", color = "white", scale = 0.9, layer = 1 })
  N.bar(id,  "ap.b",  { anchor = "bottomleft", px = 60, py = -22, pw = 180, ph = 10, value = 0, color = "#3E8EE0", color2 = { 255, 255, 255, 30 }, layer = 1 })
end)

local last = {}
xmod.timer.every(0.25, function()
  for _, id in ipairs(N.players()) do
    if xmod.player.alive(id) then
      local hp, ap = xmod.player.health(id), xmod.player.armor(id)
      local k = hp .. ":" .. ap
      if last[id] ~= k then                                     -- send only changes
        last[id] = k
        N.anim(id, "hp.b", { value = math.min(hp, 100) / 100, time = 0.2 })
        N.anim(id, "ap.b", { value = math.min(ap, 100) / 100, time = 0.2 })
      end
    end
  end
end)
xmod.on("client_disconnect", function(id) last[id] = nil end)
```

## Name tags over every player

```lua
N.on_ready(function(viewer)
  for _, p in ipairs(xmod.player.all()) do
    if p ~= viewer then N.label3d(viewer, "tag." .. p, p, N.escape(xmod.player.name(p))) end
  end
end)
xmod.on("client_putinserver", function(p)
  for _, viewer in ipairs(N.players()) do
    if viewer ~= p then N.label3d(viewer, "tag." .. p, p, N.escape(xmod.player.name(p))) end
  end
end)
xmod.on("client_disconnect", function(p) N.remove(0, "tag." .. p) end)
```

## Damage numbers

```lua
xmod.on("ham:takedamage:player:post", function(victim, inflictor, attacker, damage)
  if attacker >= 1 and attacker <= xmod.maxplayers() and attacker ~= victim and N.has(attacker) then
    local x, y, z = xmod.player.origin(victim)
    N.float_text(attacker, { x, y, z + 40 }, string.format("%d", damage), { color = damage >= 50 and "red" or "yellow" })
  end
end)
```

## Mouse menu (falls back to a classic menu)

```lua
xmod.cmd.say("/shop", "", function(id)
  N.menu(id, { title = "Shop", cursor = true,
    items = { { "AK-47 ($2700)", "ak" }, { "Armor ($1000)", "armor" }, { "Sold out", "x", disabled = true } },
    on_select = function(p, label, value)
      if value == "ak" then xmod.player.give_item(p, "weapon_ak47")
      elseif value == "armor" then xmod.player.give_item(p, "item_assaultsuit") end
    end })
end)
```

## A key without `bind`

```lua
N.on_ready(function(id)
  N.bind(id, "F3", function(p, keynum, down)
    if down then N.toast(p, "F3 pressed") end
  end, true)                                 -- true = the game does not see F3
end)
```

## Clickable window with the cursor

```lua
local open = {}
local function close(id) open[id] = nil; N.clear(id, 40); N.cursor(id, false) end

xmod.cmd.say("/panel", "", function(id)
  if not N.has(id) then return xmod.msg.chat(id, "{g}Install Nexus to see the panel") end
  open[id] = true
  N.rect(id, "panel.bg", { anchor = "center", pw = 360, ph = 200, color = { 10, 10, 20, 220 }, color2 = "gold", outline = true, group = 40, layer = 50 })
  N.text(id, "panel.t",  { anchor = "center", py = -70, text = "Hello " .. N.escape(xmod.player.name(id)), color = "gold", scale = 1.4, group = 40, layer = 51 })
  N.text(id, "panel.ok", { anchor = "center", py = 60, text = "  CLOSE  ", color = "white", color2 = { 200, 40, 40, 200 }, group = 40, layer = 51,
    on_click = function(p) close(p) end })
  N.cursor(id, true)
end)
xmod.on("client_disconnect", function(id) open[id] = nil end)
```

## Effects (Nexus 2)

```lua
-- zoom while holding the right mouse button key, shake on explosions, drunk on flash
N.fov(id, 40, 0.2)                    -- zoom in
N.fov(id, 0)                          -- back
N.shake(id, 3, 15, 1.0)
N.drunk(id, 1.0) ; xmod.timer.after(5, function() N.drunk(id, 0) end)

-- freeze (client side) + enforce on the server
N.freeze(id, true); xmod.ent.set(id, "maxspeed", 1)

-- teammates glow through walls for this viewer only
for _, p in ipairs(xmod.player.all()) do
  if p ~= id and xmod.player.team(p) == xmod.player.team(id) then N.glow(id, p, "ct", 16) end
end

-- a capture zone drawn on the floor, visible through walls
N.shape(id, "zone.a", { type = "cylinder", center = { 512, 128, 0 }, radius = 128, height = 8, color = { 0, 200, 255, 160 }, xray = true, pulse = true })

-- a red light following the bomb carrier
N.light(0, "bomb.light", { ent = carrier, radius = 180, color = "red" })

-- sparks at a point, a beam between two points
N.effect(id, "sparks", { pos = { x, y, z }, count = 20 })
N.effect(id, "beam", { pos = { x1, y1, z1 }, to = { x2, y2, z2 }, color = "cyan", life = 0.5 })

-- red screen tint when hurt
N.tint(id, { 255, 0, 0, 80 }, 0.1, 0.2)
```

## Music and links

```lua
xmod.on("precache", function() xmod.precache.generic("sound/myplugin/theme.mp3") end)
N.music(id, "sound/myplugin/theme.mp3", true)        -- loop
N.music(id)                                          -- stop

N.open_url(id, "https://github.com/ghibolariuandrei97-del/xmod", "xmod on GitHub", function(p, result)
  xmod.msg.chat(p, "{g}Link: {y}" .. result)
end)
```
