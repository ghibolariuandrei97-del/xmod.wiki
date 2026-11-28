# ModCreator — Custom Weapons (WeaponMod style)

Custom weapons are built on a **base CS weapon** (`weapon_ak47`, `weapon_famas`, `weapon_scout`…) and change its models, damage, magazine, fire rate,
recoil, speed, knockback, sounds, animations — or replace the shot completely.

## Functions

| function | |
|---|---|
| `MC.weapons.register(key, def)` | at load |
| `MC.weapons.give(id, key [, switch])` → wpn | replaces a weapon of the same base |
| `MC.weapons.switch(id, wpn)` | |
| `MC.weapons.strip(id, wpn_or_classname)` | |
| `MC.weapons.get(wpn)` → def · `MC.weapons.of(id)` → def, wpn (in hands) · `MC.weapons.is(wpn, key)` | |
| `MC.weapons.list()` · `MC.weapons.def(key)` | |
| `MC.weapons.shoot(id, {damage, spread, shots, distance, bits, tracer})` → rows | fire bullets from the player's eyes |
| `MC.weapons.menu(id [, filter])` | buy menu (uses `cost`, `team`) |
| `MC.weapons.zoom(id, fov)` | |

Event: `mc:weapon_given(id, key, wpn)`.

## Definition

| field | |
|---|---|
| `base` | **required** — a CS weapon classname |
| `name` | display name (menus) |
| `v_model`, `p_model`, `w_model` | view / player / world models (precached for you) |
| `damage` | multiplier (1.5 = +50 %) — or `damage_fixed` |
| `clip` | magazine size (magazine weapons; not m3 / xm1014) |
| `ammo` | backpack ammo given |
| `rate` | seconds between shots |
| `recoil` | punch multiplier |
| `speed` | max speed while held |
| `knockback` | |
| `anim_ext` | player animation extension (`"rifle"`, `"knife"`…) |
| `sound` | fire sound (path or list) |
| `anims = {shoot = {…}, reload = n, draw = n}` | view-model animation indices |
| `reload_time` | |
| `cost`, `team` | buy menu |
| `block_events` | automatic when `sound`, `anims.shoot` or `fire` is set: hides the base weapon's own client shot sound/animation and turns off client weapon prediction for the holder |
| `fire` | `function(id, wpn, def)` or a `shoot` table — replaces the shot; clip, rate, recoil, muzzle flash, sound and anim are handled for you |
| `on_attack(id, wpn)` | `true` blocks |
| `on_secondary(id, wpn)` | `true` blocks the base secondary attack |
| `on_deploy(id, wpn)` · `on_reload(id, wpn)` (false blocks) | |
| `on_hit(attacker, victim, dmg, wpn)` | number = new damage / false = none; works on players **and NPCs** |

**How it works:** the weapon entity's `pev->impulse` holds the weapon's key number (it survives drop / pickup), Ham hooks on the base class do the rest, the
dropped weaponbox gets `w_model` (engine SetModel hook). Damage multipliers apply to the holder's bullets (inflictor == attacker, DMG_BULLET).

## Examples

```lua
local MC = require("modcreator")

-- 1) a stronger AK with no new files
MC.weapons.register("thunder", { base = "weapon_ak47", name = "Thunder AK", damage = 1.6, clip = 45, ammo = 180,
  rate = 0.085, recoil = 0.6, knockback = 110, cost = 2500 })

-- 2) freeze gun
MC.weapons.register("freeze_gun", { base = "weapon_ump45", name = "Freeze Gun", damage = 0.5, cost = 4000,
  on_hit = function(att, victim, dmg)
    if MC.util.is_player(victim) then
      MC.player.freeze(victim, true); MC.ent.glow(victim, 0, 128, 255)
      xmod.timer.after(1.5, function()
        if xmod.player.ingame(victim) then MC.player.freeze(victim, false); MC.ent.unglow(victim) end
      end)
    end
    return dmg
  end })

-- 3) railgun: a fully custom shot with a beam
MC.weapons.register("railgun", { base = "weapon_scout", name = "Railgun", clip = 4, ammo = 20, rate = 1.2,
  sound = "weapons/mymod/rail.wav",
  fire = function(id, wpn, def)
    local sx, sy, sz, ex, ey, ez, dx, dy, dz = MC.util.aim(id, 8192)
    local rows = xmod.mc.fire_bullets(id, id, sx, sy, sz, dx, dy, dz, 0, 8192, 120, 1)
    MC.fx.beam(sx, sy, sz - 4, rows[1][2], rows[1][3], rows[1][4], 0, 200, 255, { width = 20, life = 0.4 })
  end })

-- 4) a shotgun-style blaster with custom models
MC.weapons.register("scatter", { base = "weapon_famas", name = "Scatter Blaster",
  v_model = "models/mymod/v_scatter.mdl", p_model = "models/mymod/p_scatter.mdl", w_model = "models/mymod/w_scatter.mdl",
  clip = 8, ammo = 40, rate = 0.8, sound = "weapons/mymod/scatter.wav", anims = { shoot = { 3, 4 }, reload = 1, draw = 2 },
  fire = { damage = 18, spread = 0.08, shots = 8, distance = 2048 }, cost = 3500 })

-- 5) explosive hits
MC.weapons.register("boom_deagle", { base = "weapon_deagle", name = "Boom Deagle", clip = 3, ammo = 12, cost = 1200,
  on_hit = function(att, victim, dmg)
    local x, y, z = MC.util.origin(victim)
    MC.fx.explosion(x, y, z)
    xmod.mc.radius_damage(x, y, z, 150, 60, att, att)
    return dmg
  end })

-- give / menu
xmod.on("ham:spawn:player:post", function(id)
  xmod.timer.after(0.2, function() if xmod.player.alive(id) then MC.weapons.give(id, "thunder", true) end end)
end)
xmod.cmd.say("/guns", "", function(id) MC.weapons.menu(id) end)

-- which custom weapon is in his hands?
local def, wpn = MC.weapons.of(id)
if def and def.key == "railgun" then ... end
```
