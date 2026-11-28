# ModCreator 1.0 — Make Whole Mods with xmod

**ModCreator** is an xmod extension (C++, namespace `xmod.mc`) plus a Lua framework (`lib/modcreator.lua`, `local MC = require("modcreator")`) with every
tool a scripter needs to build a complete Counter-Strike 1.6 mod — zombie mods, NPC waves, escort, King of the Hill, custom weapons — **using only Lua**.

| area | what you get | page |
|---|---|---|
| **Entities & NPCs** | entity classes (think / touch / use / damage / killed per classname), keyvalues, virtual calls (ExecuteHamB), HL-style NPCs with AI (hunter, guard, wander, follow, paths, melee & ranged attacks, pain/death animations, rewards), studio models (sequences, controllers, blending, bodies, attachments, bones) | [[ModCreator-Entities-NPCs]] |
| **Rounds** | new/start/end events, end a round with any winner, custom win conditions, round timer, scores, stop the game's own round end | [[ModCreator-Rounds-Teams-Objectives]] |
| **Teams & objectives** | custom teams with relations and friendly fire, team scores, balance; capture / destroy / reach / collect / kills / survive / custom objectives with progress, HUD and round wins | [[ModCreator-Rounds-Teams-Objectives]] |
| **WeaponMod** | custom weapons on a base CS weapon: v/p/w models, damage, clip, ammo, fire rate, recoil, speed, knockback, sounds, animations, fully custom shots, hit callbacks, buy menu | [[ModCreator-Weapons]] |
| **Tools** | named private data (859 CS members + 76 game-rules members, Windows/Linux, vanilla/ReGameDLL), bullets, radius damage, temp-entity effects, HUD helpers, spawn points, player helpers | [[ModCreator-Native-API]] |

Requirements: **xmod 0.4.0 or newer (tested on 0.4.4 — no xmod update needed)**, Counter-Strike 1.6 (ReGameDLL recommended; the stock game DLL works
too, except `MC.round.block_end`). Windows and Linux.

## Install

1. Copy `addons/` over your `cstrike/addons/` (ModCreator only adds files).
2. `addons/metamod/plugins.ini` — **after** the xmod line:
   ```
   win32 addons/xmod/dlls/modcreator_mm.dll
   linux addons/xmod/dlls/modcreator_mm_i386.so
   ```
3. Keep `addons/xmod/configs/extensions-modcreator.ini` (it contains `mc`).
4. Restart. The log shows `[modcreator] ModCreator 1.0.0 ready: xmod.mc.* + require("modcreator")  (…, game rules: …)`.
5. Demo: in `configs/plugins-modcreator.ini` remove the `;` before `modcreator/mc_demo.lua`, change the map.

Or: `xcmd install modcreator` ([[xcmd]]). Mods that `require("modcreator")` get it installed automatically by xcmd.

| file | |
|---|---|
| `addons/xmod/dlls/modcreator_mm.dll`, `modcreator_mm_i386.so` | the extension |
| `addons/xmod/lib/modcreator.lua` | the framework |
| `addons/xmod/configs/extensions-modcreator.ini` | declares `xmod.mc` |
| `addons/xmod/configs/plugins-modcreator.ini` | demo + examples (off) |
| `addons/xmod/plugins/modcreator/mc_demo.lua` | "Bot Siege" demo mod |
| `addons/xmod/plugins/modcreator/examples/*.lua` | NPC, weapons, King of the Hill |
| `modcreator_skills.md` | the complete reference for AI assistants |

## The 12 rules

1. Install = the DLL listed **after** xmod + `extensions-modcreator.ini` (`mc`). Check for `[modcreator] ModCreator 1.0.0 ready`.
2. **Never call `xmod.mc.*` at the top level of a script.** The Lua library respects this: `MC.npc.register`, `MC.weapons.register`, `MC.ent.class`,
   `MC.teams.define`, `MC.round.on`, `MC.objectives.add` are safe at load time. Everything that touches the game (spawn, give, damage, round.finish…)
   goes into events, commands, timers. `MC.ready()` tells whether the extension is up.
3. **Models/sounds must be precached.** Register NPCs/weapons/objectives at load (they precache their files every map), or call
   `MC.precache.model/sound(path)` at load. `MC.ent.create` refuses a model ModCreator did not precache (it would be a Host_Error crash); use
   `MC.precache.mark(path)` for files the game precaches itself, or `unsafe_model = true`.
4. CS team numbers: **1 = T, 2 = CT, 3 = SPEC**. Win status numbers: **1 = CT won, 2 = T won, 3 = draw**. ModCreator APIs take team **keys**
   (`"t"`, `"ct"`, `"draw"`, or your own keys) so you rarely need numbers.
5. Custom entities are created on `info_target` (default base). Their `think`/`touch` come per classname, their `use`/`damage`/`killed` through Ham hooks on
   the base class, dispatched by classname.
6. An entity only thinks when `nextthink` is set; `MC.ent.class{think_interval = …}` keeps it going.
7. Every user callback runs protected (`MC.safe`): an error is logged, the framework keeps going.
8. Handlers of one hook all see the **original** arguments. Returning a number from `on_damage` changes the damage.
9. `xmod.mc.ham(...)` = AMXX `ExecuteHamB` (hooks fire). There is no "skip hooks" variant.
10. Keep per-frame work low: NPC AI runs at 10 Hz; 20–40 NPCs are fine, hundreds are not (edict limit too).
11. `MC.round.block_end(true)` needs ReGameDLL (`mp_round_infinite`); `MC.round.finish` works wherever game rules were found (`MC.round.rules_ok()`).
12. Private data **names** (`m_iClip`, `m_pActiveItem`…) replace raw offsets: `xmod.mc.pdata_get(ent, "m_iClip")` is right on Windows/Linux, vanilla/ReGameDLL.

## Skeleton of a complete mod

```lua
-- plugins/mymod/mymod.lua   (list "mymod/mymod.lua" in configs/plugins.ini or configs/plugins-mymod.ini)
plugin = { name = "mymod", version = "1.0", author = "me" }
local MC = require("modcreator")

MC.teams.define {                                   -- custom teams mapped onto CS teams
  { key = "humans", name = "Humans", cs = 2, color = { 60, 160, 255 } },
  { key = "aliens", name = "Aliens", cs = 1, color = { 120, 255, 60 } },
}
MC.teams.friendly_fire(false)

MC.npc.register("drone", { model = "models/mymod/drone.mdl", team = "aliens", health = 80, speed = 260,
  attack = { damage = 10, range = 60, rate = 1.0 }, reward = { frags = 1, money = 200 } })

MC.weapons.register("blaster", { base = "weapon_famas", name = "Blaster", v_model = "models/mymod/v_blaster.mdl",
  p_model = "models/mymod/p_blaster.mdl", w_model = "models/mymod/w_blaster.mdl", damage = 1.4, clip = 40, ammo = 160,
  rate = 0.09, sound = "weapons/mymod/blaster.wav", anims = { shoot = { 3, 4 } }, cost = 3000 })

MC.round.block_end(true)
MC.round.on("new", function(n)
  MC.npc.remove_all()
  MC.objectives.remove("core")
  MC.objectives.add { id = "core", name = "Alien Core", type = "destroy", model = "models/mymod/core.mdl",
    origin = { 0, 0, 0 }, health = 2000, team = "humans", round_win = true }
end)
MC.round.on("start", function()
  for i = 1, 6 do
    local x, y, z, yaw = MC.spawns.random("t")
    if x then MC.npc.spawn("drone", x, y, z, yaw) end
  end
end)
MC.round.win_check(function() if MC.teams.alive("humans") == 0 then return "aliens" end end)
xmod.cmd.say("/guns", "", function(id) MC.weapons.menu(id) end)
```

## The demo: "Bot Siege" (`modcreator/mc_demo.lua`)

Every player is a Human (CT); waves of NPC Invaders (knife grunts + rifle soldiers on CS player models) attack from the T spawns. Hold out until the timer
runs down (a `survive` objective) → Humans win; everybody dead → Invaders win. A custom weapon "Thunder AK" (`/guns`), money for kills, a HUD line with wave /
enemies / time. ~80 lines — read it as a tutorial.

Other examples: `examples/mc_ex_npc.lua` (NPCs), `examples/mc_ex_weapon.lua` (weapons), `examples/mc_ex_koth.lua` (King of the Hill: a capture point in the
middle of both spawns wins the round).

## `MC.info()` and friends

`MC.info()` → `{version, rules, rules_source, regamedll, npcs, weapons}` · `MC.ready()` · `MC.version` · `MC.native` (= `xmod.mc`) · `MC.safe(where, fn, ...)`.

## AMXX → ModCreator

| AMXX | ModCreator |
|---|---|
| `create_entity("info_target")` + `entity_set_*` | `MC.ent.create{…}` |
| `register_think("cls", "fn")` / `register_touch` | `MC.ent.class("cls", {on_think =, on_touch =})` |
| `RegisterHam(Ham_TakeDamage, "info_target", …)` filtered by classname | `MC.ent.class("cls", {on_damage =})` |
| `ExecuteHamB(Ham_Use, ent, id, id, 1, 1.0)` | `MC.ent.use(ent, id)` / `xmod.mc.ham("use", ent, id, id, 1, 1)` |
| `ExecuteHamB(Ham_TakeDamage, …)` / `ExecuteHamB(Ham_CS_RoundRespawn, id)` | `MC.ent.damage(…)` / `MC.player.respawn(id)` |
| `DispatchKeyValue(ent, "k", "v")` | `MC.ent.keyvalue(ent, "k", "v")` / `def.kv` |
| `engfunc(EngFunc_WalkMove / MoveToOrigin / DropToFloor)` | `xmod.mc.walk_move / move_to_origin / drop_to_floor` |
| `lookup_sequence` / `set_controller` / `EngFunc_GetAttachment / GetBonePosition` | `MC.anim.lookup / controller / attachment / bone` |
| `get_pdata_int(wpn, 51, 4)` / `set_pdata_float(id, 83, t, 5)` | `xmod.mc.pdata_get(wpn, "m_iClip")` / `xmod.mc.pdata_set(id, "m_flNextAttack", t)` |
| `cs_get_weapon_ammo` / `cs_set_user_bpammo` | `xmod.mc.weapon_clip(wpn[, n])` / `xmod.mc.bpammo(id, wpn, n)` |
| `ham_strip_weapon` / `fm_give_item` + clip | `MC.weapons.strip(id, "weapon_x")` / `MC.weapons.give(id, key)` |
| `rg_round_end(5.0, WINSTATUS_CTS, ROUND_CTS_WIN)` | `MC.round.finish("ct", {delay = 5})` |
| `rg_update_teamscores(1, 0)` | `MC.round.set_scores(ct + 1, t)` |
| `get_member_game(m_bFreezePeriod)` / `set_member_game(m_iRoundTimeSecs, 300)` | `xmod.mc.rules_get("m_bFreezePeriod")` / `MC.round.set_time(300)` |
| `register_logevent("Round_Start", 2, …)` / `register_event("HLTV", …)` | `MC.round.on("start" / "new", fn)` |
| WeaponMod `wpn_register_weapon` | `MC.weapons.register(key, def)` |
| `fm_radius_damage` | `xmod.mc.radius_damage(...)` |

## Pitfalls

- *"attempt to call … not available: the extension providing 'mc' is not loaded"* at load → you called a native at the top level (rule 2), or the extension
  line is missing / before xmod.
- NPC doesn't move: it needs ground (spawning inside a wall fails); `movement = "step"` climbs only 18-unit steps; use `movement = "fly"` for flyers.
  Check `npc.state` / `npc.enemy`.
- NPC animations wrong: check names with `MC.anim.list(npc.ent)` and give `anims = {…}`. Player models have `idle1 walk run ref_shoot_knife ref_shoot_ak47
  gut_flinch head_flinch death1 death2 death3 head gutshot back`.
- Custom weapon plays the base weapon's sound for the shooter: give it a `sound` (or `block_events = true`).
- `MC.round.finish` returns false: the round already ended (`MC.round.state() == "ended"`).
- Several plugins changing the same damage: each sees the original — coordinate in one `on_damage` / `on_hit`.
- Entity limit: `xmod.mc.entity_count()`; NPC corpses go after `corpse` seconds.
- Windows vs Linux: nothing to do — offsets, calling conventions and vtables are handled natively.
