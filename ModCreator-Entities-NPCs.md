# ModCreator — Entities, Animations and NPCs

All on `local MC = require("modcreator")`. Vectors are tables `{x, y, z}`.

## `MC.ent` — entities

| function | |
|---|---|
| `MC.ent.create(def)` → ent | creates on `def.base` (default `info_target`), sets keyvalues, spawns, applies fields |
| `MC.ent.class(name, def)` | behaviour for a classname (below) |
| `MC.ent.class_of(e)` | its class def or nil |
| `MC.ent.data(e)` | per-entity Lua table (cleared by `MC.ent.remove`, when the class is killed, on map change) |
| `MC.ent.remove(e)` | removes (not players) + clears data |
| `MC.ent.keyvalue(e, k, v)` | game DispatchKeyValue (`targetname`, `target`, `wait`, `speed`, `spawnflags`…). Keys read in Spawn: use `def.kv` |
| `MC.ent.use(e, activator, caller, type, value)` | Use (buttons, doors, triggers, `multi_manager`…) |
| `MC.ent.touch(e, other)` / `MC.ent.think(e)` | |
| `MC.ent.damage(victim, inflictor, attacker, dmg, bits, hitgroup)` | TakeDamage (players get `m_LastHitGroup`: headshot / armor work) |
| `MC.ent.kill(e, attacker, gib)` / `MC.ent.heal(e, amount)` | Killed / TakeHealth |
| `MC.ent.find_all(classname)` / `MC.ent.in_sphere(x, y, z, r [, classname])` | lists |
| `MC.ent.set_think(e, delay)` | next think in `delay` s |
| `MC.ent.glow(e, r, g, b [, amount])` / `MC.ent.unglow(e)` | glow shell |
| `MC.ent.visible(e, target)` / `MC.ent.face(e, x, y, z [, instant])` | line of sight / turn |

### `MC.ent.create(def)` fields
`classname, base, model, origin = {x,y,z}, angles, mins, maxs, solid, movetype, health, max_health, takedamage (true/false/0/1/2), gravity, friction, scale,
skin, body, sequence, framerate, effects, flags, spawnflags, team, impulse, render = {mode, amt, fx, r, g, b}, owner, velocity, kv = {key = value}, nextthink,
spawn = true, drop = false (drop to floor), unsafe_model = false`

### `MC.ent.class(name, def)` fields
`base = "info_target"`, `think_interval`, `on_spawn(e, def)`, `on_think(e)` (return seconds = next think, `false` = stop), `on_touch(e, other)` (`true` blocks),
`on_use(e, activator, caller, type, value)` (`true` blocks), `on_damage(e, inflictor, attacker, dmg, bits)` (number = new damage, `false` = no damage),
`on_killed(e, attacker, gib)` (`true` = keep it; the game does not remove it).

```lua
-- a proximity mine
MC.ent.class("mymod_mine", { think_interval = 0.2,
  on_think = function(e)
    for _, id in ipairs(MC.util.alive_players()) do
      if MC.util.dist(e, id) < 90 then
        local x, y, z = xmod.ent.get(e, "origin")
        MC.fx.explosion(x, y, z)
        xmod.mc.radius_damage(x, y, z, 250, 120, e, xmod.ent.get(e, "owner"))
        MC.ent.remove(e)
        return false
      end
    end
  end })

local mine = MC.ent.create { classname = "mymod_mine", model = "models/mymod/mine.mdl", origin = { x, y, z },
  mins = { -6, -6, 0 }, maxs = { 6, 6, 6 }, solid = MC.SOLID.BBOX, movetype = MC.MOVETYPE.TOSS, owner = id }

-- a breakable crate that pays money
MC.ent.class("crate", { on_killed = function(e, att)
  if MC.util.is_player(att) then xmod.player.set_money(att, xmod.player.money(att) + 500) end
end })
MC.ent.create { classname = "crate", model = "models/mymod/crate.mdl", origin = { x, y, z },
  mins = { -16, -16, 0 }, maxs = { 16, 16, 32 }, solid = MC.SOLID.BBOX, health = 100, takedamage = true }

-- a usable button
MC.ent.class("mymod_button", { on_use = function(e, activator)
  if MC.util.is_player(activator) then xmod.msg.chat(activator, "{g}Click!") end
end })
```

### Constants
`MC.SOLID.NOT/TRIGGER/BBOX/SLIDEBOX/BSP` · `MC.MOVETYPE.NONE/WALK/STEP/FLY/TOSS/PUSH/NOCLIP/FLYMISSILE/BOUNCE/BOUNCEMISSILE/FOLLOW/PUSHSTEP` ·
`MC.FL.*` (CLIENT MONSTER GODMODE NOTARGET ONGROUND FAKECLIENT FROZEN…) · `MC.DMG.*` (BULLET SLASH BURN BLAST FALL SHOCK NERVEGAS…) ·
`MC.HIT.HEAD/CHEST/STOMACH/LEFTARM/RIGHTARM/LEFTLEG/RIGHTLEG` · `MC.USE.OFF/ON/SET/TOGGLE` · `MC.WIN.CT/T/DRAW`.

## `MC.anim` — studio models

| function | |
|---|---|
| `play(e, seq_or_name [, rate = 1 [, restart = true]])` → duration | |
| `advance(e [, interval])` → finished | HLSDK StudioFrameAdvance (call in think) |
| `lookup(e, name)` → index \| -1 | case-insensitive |
| `list(e)` → names | |
| `info(e, seq)` | `{index, name, fps, frames, duration, loop, activity, actweight, motion, events}` |
| `duration(e, seq)` | |
| `by_activity(e, act)` | weighted random like LookupActivity |
| `first(e, {names})` / `pick(e, {names})` | first existing / random existing |
| `controller(e, 0..3, degrees)` | head turning, turrets |
| `blending(e, 0..1, value)` | aim up/down |
| `body(e, group [, value])` | sub-models |
| `attachment(e, n)` → x, y, z | muzzle |
| `bone(e, index_or_name)` → x, y, z · `bones(e)` | |
| `model(e)` | `{name, sequences, bones, attachments, bodyparts, controllers, eye}` |

The entity needs its model set, else these return nil / -1.

```lua
local e = MC.ent.create { classname = "mymod_turret", model = "models/mymod/turret.mdl", origin = { x, y, z } }
MC.anim.play(e, "idle")
MC.anim.controller(e, 0, 45)                  -- turn the turret head 45°
local mx, my, mz = MC.anim.attachment(e, 1)   -- muzzle position
```

## `MC.npc` — NPCs and AI

| function | |
|---|---|
| `MC.npc.register(name, def)` | at load |
| `MC.npc.spawn(name, x, y, z [, yaw [, overrides]])` → npc object | |
| `MC.npc.get(ent)` → npc \| nil | |
| `MC.npc.def(name)` · `MC.npc.all([name])` · `MC.npc.count([name])` · `MC.npc.remove_all([name])` | |
| `MC.npc.relation(npc, other)` | |

### Definition fields (defaults)
| field | |
|---|---|
| `model` | **required** |
| `health = 100` · `speed = 200` (u/s; walking = half) · `mins = {-16,-16,0}` · `maxs = {16,16,72}` · `eye = 64` | |
| `turn = 25` deg/think · `think = 0.1` · `gravity = 1` · `scale, skin, body, render` | |
| `team = "monsters"` | a team key |
| `ai = "hunter"` | `"hunter"` search & chase · `"guard"` stay home within `leash` · `"wander"` random walk around home · `"follow"` follow `npc:follow(ent)` · `"idle"` · or `function(npc, dt)` |
| `sight = 1500` · `fov = 140` (≤ 220 units: notices you from any side) · `memory = 6` s · `leash = 400` · `aggressive = true` (false = only fights back) | |
| `movement = "step"` (HL monster walking: stairs, slopes) or `"fly"` · `jump = 260` (unstick jump) | |
| `blood = 247` · `corpse = 5` s (`-1` keep, `0` remove now) · `pain_chance = 0.35` · `follow_dist = 110` · `path_run`, `goal_run` | |
| `reward = {frags = 1, money = 300}` · `classname = "npc_<name>"` | |
| `attack = {damage = 10, range = 60, rate = 1.2, delay = 0.35 (hit moment), bits = DMG_SLASH, knockback = 0, sound = … \| {…}, ranged = false, spread = 0.05, shots = 1, attachment = nil}` | ranged: range default 800, real bullets (`xmod.mc.fire_bullets`) from the attachment or the eyes |
| `anims = {idle, walk, run, attack, rattack, pain, death}` | each a name, index or list (lists = random); missing ones fall back to common names then HL activities |
| `sounds = {idle, alert, attack, pain, death}` | paths or lists, precached automatically |

Callbacks: `on_spawn(npc)` · `on_think(npc)` (`true` = skip the built-in AI this tick) · `on_damage(npc, attacker, dmg, bits, inflictor)` (number / false) ·
`on_death(npc, attacker)` · `on_attack(npc, target)` (false cancels) · `on_enemy(npc, enemy)` · `relation(npc, other)` → `"enemy" | "ally" | "neutral"`.

### The npc object
Fields: `ent name def team ai state enemy home data dead`.
Methods: `npc:origin()` · `npc:alive()` · `npc:health()` · `npc:anim(kind_or_names [, rate [, restart]])` · `npc:move_to(x, y, z)` ·
`npc:path({{x,y,z}, …} [, loop])` · `npc:follow(ent)` · `npc:stop()` · `npc:set_enemy(e)` · `npc:sound(kind)` · `npc:hurt(dmg, attacker)` · `npc:kill(attacker)` ·
`npc:remove()`.

Change behaviour at runtime: `npc.ai = "guard"`, `npc.team = "humans"`. `npc.def` is **shared** by all NPCs of that name — use spawn `overrides` for per-NPC values.

Events: `mc:npc_spawned(ent, name)` · `mc:npc_killed(ent, name, attacker)` · `mc:npc_path_done(ent, name)` · `mc:npc_goal_reached(ent, name)`.

NPCs are `FL_MONSTER` + `SOLID_SLIDEBOX`: bullets use hitboxes (headshots), knockback works, CS bots ignore them.

```lua
-- a boss that enrages
MC.npc.register("boss", { model = "models/mymod/boss.mdl", health = 3000, speed = 160, scale = 1.4,
  attack = { damage = 40, range = 90, rate = 1.6, delay = 0.5, knockback = 400 },
  on_damage = function(npc, att, dmg)
    if npc:health() < 1000 and not npc.data.rage then
      npc.data.rage = true
      MC.ent.glow(npc.ent, 255, 0, 0, 20)
    end
    return dmg
  end,
  on_death = function(npc, killer) MC.round.finish("humans", { message = "The boss is dead!" }) end })

-- a ranged soldier on a CS player model (the game precaches player models itself)
MC.npc.register("soldier", { model = "models/player/leet/leet.mdl", team = "invaders", health = 120, speed = 200, sight = 1800,
  attack = { ranged = true, damage = 9, range = 900, rate = 0.9, delay = 0.15, spread = 0.06, sound = "weapons/ak47-1.wav" },
  anims = { idle = { "idle1" }, walk = { "walk" }, run = { "run" }, rattack = { "ref_shoot_ak47" },
            pain = { "gut_flinch", "head_flinch" }, death = { "death1", "death2", "death3" } },
  reward = { frags = 2, money = 250 } })

-- escort: a friendly NPC walks a path; the round is won when it arrives
local vip
MC.round.on("start", function()
  vip = MC.npc.spawn("vip", x, y, z, 0, { team = "humans", ai = "idle", aggressive = false })
  vip:path({ { 100, 200, 0 }, { 800, 200, 0 }, { 800, 900, 0 } })
end)
xmod.on("mc:npc_path_done", function(e) if vip and e == vip.ent then MC.round.finish("humans") end end)
```
