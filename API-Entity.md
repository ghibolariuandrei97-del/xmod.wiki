# API — Entities, Private Data and Traces

Entities are plain integers (edict indices). `0` is worldspawn, `1..maxplayers` are players.

## `xmod.ent.*`

| function | |
|---|---|
| `valid(e)` → bool | the edict exists and is in use |
| `create(classname)` → ent \| 0 | creates an existing engine/game class (not spawned yet) |
| `spawn(e)` | DispatchSpawn |
| `remove(e)` | remove an entity (**not players**) |
| `classname(e)` → string | |
| `find(start_ent, value [, field = "classname"])` → next ent \| 0 | iterate with `start = 0` |
| `find_sphere(x, y, z, radius)` → `{ents}` | |
| `set_origin(e, x, y, z)` | SET_ORIGIN (relinks) |
| `set_model(e, path)` | SET_MODEL (the model must be precached) |
| `set_size(e, minx, miny, minz, maxx, maxy, maxz)` | |
| `get(e, field)` | a value, or 3 numbers for vectors |
| `set(e, field, value [, y, z])` | vectors take 3 numbers |

```lua
-- iterate all hostages
local e = 0
while true do
  e = xmod.ent.find(e, "hostage_entity")
  if e == 0 then break end
  xmod.ent.set(e, "health", 500)
end

-- find by targetname
local door = xmod.ent.find(0, "vip_door", "targetname")

-- everything within 300 units of a player
local x, y, z = xmod.player.origin(id)
for _, e in ipairs(xmod.ent.find_sphere(x, y, z, 300)) do print(xmod.ent.classname(e)) end
```

### Creating an entity

```lua
xmod.on("precache", function() xmod.precache.model("models/mymod/crate.mdl") end)

local function make_crate(x, y, z)
  local e = xmod.ent.create("info_target")
  if e == 0 then return end
  xmod.ent.set(e, "classname", "my_crate")
  xmod.ent.set_model(e, "models/mymod/crate.mdl")
  xmod.ent.set_size(e, -16, -16, 0, 16, 16, 32)
  xmod.ent.set_origin(e, x, y, z)
  xmod.ent.set(e, "solid", xmod.SOLID_BBOX)
  xmod.ent.set(e, "movetype", xmod.MOVETYPE_TOSS)
  xmod.ent.set(e, "nextthink", xmod.time() + 1.0)
  return e
end

xmod.on("think:my_crate", function(e)
  -- runs every second
  xmod.ent.set(e, "nextthink", xmod.time() + 1.0)
end)

xmod.on("touch:my_crate", function(e, other)
  if other >= 1 and other <= xmod.maxplayers() then
    xmod.player.give_item(other, "weapon_hegrenade")
    xmod.ent.remove(e)
  end
end)
```
For classes with full behaviour (use, damage, killed, NPC AI) see [[ModCreator Entities & NPCs|ModCreator-Entities-NPCs]].

### Entity fields (entvars) for `get` / `set`

| type | fields |
|---|---|
| float | `health max_health armorvalue takedamage dmg dmgtime speed maxspeed gravity friction frags fov nextthink ltime animtime framerate frame scale renderamt fuser1 fuser2 fuser3 fuser4` |
| int | `flags movetype solid effects deadflag sequence gaitsequence skin body rendermode renderfx button impulse weapons team playerclass spawnflags waterlevel watertype modelindex colormap iuser1 iuser2 iuser3 iuser4 oldbuttons groupinfo` |
| vector | `origin oldorigin velocity basevelocity angles avelocity v_angle punchangle mins maxs absmin absmax size view_ofs rendercolor movedir vuser1 vuser2 vuser3 vuser4` |
| string | `classname targetname target model globalname netname message noise noise1 noise2 noise3 viewmodel weaponmodel` |
| entity (index, 0 = none) | `owner enemy aiment groundentity chain dmg_inflictor euser1 euser2 euser3 euser4` |

```lua
-- glow a player red
xmod.ent.set(id, "renderfx", xmod.FX_GLOWSHELL)
xmod.ent.set(id, "rendercolor", 255, 0, 0)
xmod.ent.set(id, "rendermode", xmod.RENDER_NORMAL)
xmod.ent.set(id, "renderamt", 25)

-- godmode for 3 seconds
xmod.ent.set(id, "takedamage", 0)
xmod.timer.after(3, function(p) if xmod.player.connected(p) then xmod.ent.set(p, "takedamage", 2) end end, id)

-- low gravity, speed
xmod.ent.set(id, "gravity", 0.5)
xmod.ent.set(id, "maxspeed", 400)

-- is the player on the ground?
if xmod.ent.get(id, "flags") & xmod.FL_ONGROUND ~= 0 then ... end

-- zombie claws (precache first)
xmod.ent.set(id, "viewmodel", "models/x/v_claws.mdl")
```

## Raw private data — `xmod.mem.*`

AMXX `get_pdata_*` equivalents. **Offsets are in 4-byte units**, exactly as in AMXX. On Linux `linux_diff` is added
(players: `xmod.mem.LINUX_PLAYER` = 5; weapons are usually 4).

| function | |
|---|---|
| `get_int(ent, offset [, linux_diff])` | |
| `set_int(ent, offset, value [, linux_diff])` | |
| `get_float(ent, offset [, linux_diff])` | |
| `set_float(ent, offset, value [, linux_diff])` | |

```lua
local kevlar = xmod.mem.get_int(id, 112, xmod.mem.LINUX_PLAYER)     -- m_iKevlar
xmod.mem.set_float(id, 83, xmod.time() + 1.0, 5)                     -- m_flNextAttack
```
> **Unsafe:** a wrong offset crashes the server. Prefer [[ModCreator]]'s named access (`xmod.mc.pdata_get(ent, "m_iClip")`, correct
> on Windows/Linux, vanilla/ReGameDLL) or [[Codex]] (`codex.get`, fault-guarded).

## Traces — `xmod.trace.*`

| function | returns |
|---|---|
| `line(x1,y1,z1, x2,y2,z2 [, flags = 0 [, ignore_ent = 0]])` | `{fraction, ent, x, y, z, nx, ny, nz, startsolid, allsolid}` |
| `line_n(...)` | same arguments, **8 return values** `fraction, ent, x, y, z, nx, ny, nz` — no table, ~10× cheaper |
| `hull(x1,y1,z1, x2,y2,z2, hull [, flags [, ignore]])` | same table as `line` |
| `contents(x, y, z)` | point contents (CONTENTS_* number) |

`flags`: `xmod.TRACE_NORMAL`, `TRACE_IGNORE_MONSTERS`, `TRACE_IGNORE_GLASS`.

```lua
-- what is the player looking at? (simple version without view_ofs math)
local function aim(id, dist)
  local x, y, z = xmod.player.origin(id)
  local ox, oy, oz = xmod.ent.get(id, "view_ofs")
  local p, yw = xmod.player.view_angles(id)
  local rp, ry = math.rad(p), math.rad(yw)
  local dx, dy, dz = math.cos(rp) * math.cos(ry), math.cos(rp) * math.sin(ry), -math.sin(rp)
  local sx, sy, sz = x + ox, y + oy, z + oz
  return xmod.trace.line(sx, sy, sz, sx + dx * dist, sy + dy * dist, sz + dz * dist, 0, id)
end

local tr = aim(id, 4096)
if tr.ent > 0 then print("aiming at", xmod.ent.classname(tr.ent)) end
```
(ModCreator has this ready: `MC.player.aim(id)` / `MC.player.aim_ent(id)`.)
