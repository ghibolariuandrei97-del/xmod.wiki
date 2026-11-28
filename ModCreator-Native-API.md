# ModCreator — Effects, HUD, Players, Utilities and the Native API

## `MC.fx` — temp-entity effects

`beam(x1,y1,z1, x2,y2,z2, r,g,b [, {sprite, width, life, noise, alpha, speed}])` · `beam_ents(e1, e2, r,g,b [, opts])` · `trail(e, r,g,b [, opts])` ·
`ring(x,y,z, radius, r,g,b [, life10])` · `explosion(x,y,z [, {sprite, scale, framerate, silent}])` · `sprite(x,y,z, sprite [, scale, alpha])` · `smoke` · `sparks` ·
`tracer(x1,y1,z1, x2,y2,z2)` · `light(x,y,z [, radius, r,g,b, life, decay])` · `implosion` · `lava_splash` · `teleport` · `blood(x,y,z [, dx,dy,dz, color, amount])` ·
`decal(x,y,z [, name, ent])` · `shake(id | 0, amp, secs, freq)` · `fade(id | 0, secs, hold, r,g,b,a)`.

Sprites: a path (precached through `MC.precache`) or an index. Built in: `sprites/laserbeam.spr`, `sprites/shockwave.spr`, `sprites/zerogxplode.spr`, `sprites/steam1.spr`.

```lua
local x, y, z = xmod.player.origin(id)
MC.fx.ring(x, y, z, 300, 255, 0, 0)
MC.fx.light(x, y, z + 20, 25, 255, 120, 0, 10)
MC.fx.explosion(x, y, z)
MC.fx.beam_ents(id, target, 0, 255, 0, { width = 8, life = 0.2 })
```

## `MC.hud`

`text(id | 0, text, opts)` (xmod.msg.hud options) · `center(id | 0, text)` · `line(id, text [, opts])` (status line on channel 2, refreshed each second) ·
`bar(id | 0, seconds)` (CS progress bar) · `status_icon(id | 0, name, on | 2 = flash, r, g, b)` · `timer(seconds)` (round timer display) · `hide(id, flags)` (HideWeapon flags).

## `MC.player`

`respawn(id)` (RoundRespawn) · `freeze(id, on)` · `god(id, on)` · `glow(id, r,g,b [, amount])` / `unglow(id)` · `speed(id, v | nil)` (nil = default) ·
`next_attack(id [, s])` · `give(id, item)` · `strip(id [, keep_knife = true])` · `aim(id [, dist])` → sx,sy,sz, ex,ey,ez, dx,dy,dz ·
`aim_ent(id [, dist])` → ent, trace · `team_key(id)` · `alive_list()`.

## `MC.util`

`dist3` · `dist2` · `dist(a, b)` (entities or points) · `origin(e)` · `center(e)` · `aim(id)` · `is_player(e)` · `valid(e)` · `alive_players()` · `shuffle(t)` ·
`safe(where, fn, ...)`.

## `MC.precache`

`model / sound / generic(path)` → index — at load: registered for every map; inside `precache`: now · `index(path)` · `ok(path)` · `mark(path [, index])` (a file the
game precaches itself, so `MC.ent.create` accepts it).

---

## Native layer `xmod.mc.*` (C++)

Vectors come back as arrays `{x, y, z}`; rows as arrays. Entity arguments are indices (0 = world). Errors are Lua errors with a clear message. **Never call these
at the top level of a file.**

### Virtual calls (ExecuteHamB)
`xmod.mc.ham(name, ent, ...)` — any function of `xmod.mc.ham_list()` (same names as `ham:*` events): `takedamage(inflictor, attacker, dmg, bits)`,
`killed(attacker, gib)`, `takehealth(amount, bits)`, `use(activator, caller, type, value)`, `touch(other)`, `think`, `blocked(other)`, `classify`, `bloodcolor`,
`isalive`, `isplayer`, `objectcaps`, `respawn`, `addplayeritem(item)`, `removeplayeritem(item)`, `giveammo(amount, name, max)`, `item_deploy`,
`item_holster(skiplocal)`, `item_kill`, `weapon_primaryattack`, `weapon_secondaryattack`, `weapon_reload`, `weapon_retireweapon`, `cstrike_roundrespawn`,
`cstrike_player_resetmaxspeed`, `cstrike_item_getmaxspeed` … Returns int / float / string / ent or nil. Hooks fire.

### Entities
`create(classname)` (not spawned) · `keyvalue(ent, key, value [, classname])` → handled · `ev(ent, field [, value])` extra entvars: `ideal_yaw yaw_speed pitch_speed
idealpitch weaponanim dmg_take dmg_save light_level air_finished pain_finished radsuit_finished teleport_time gamestate impacttime starttime flFallVelocity bInDuck
flTimeStepSound flSwimTime flDuckTime iStepLeft pushmsec armortype fixangle maxspeed deadflag controller0..3 blending0..1` · `alloc_string(s)` / `string(i)` ·
`entity_count()` → `{used, max}`.

### Movement and sight
`walk_move(ent, yaw, dist [, mode])` → moved · `move_to_origin(ent, x,y,z, dist [, type])` · `drop_to_floor(ent)` → 1/0/-1 · `on_floor(ent)` · `change_yaw(ent)` ·
`face(ent, x,y,z [, instant])` · `vec_to_yaw(x,y,z)` · `vec_to_angles(x,y,z)` · `angle_vectors(p,y,r)` → 9 numbers (forward, right, up) · `visible(ent, target)` ·
`visible_point(ent, x,y,z)` · `in_view_cone(ent, x,y,z [, fov = 90])` · `illum(ent)`.

### Studio
`model_info seq_lookup seq_list seq_info seq_by_activity anim frame_advance seq_duration seq_fps set_controller set_blending set_body get_body attachment bone bone_list`
(the `MC.anim` functions use these).

### Combat
| function | |
|---|---|
| `fire_bullets(attacker, inflictor, sx,sy,sz, dx,dy,dz, spread, distance, damage [, shots = 1 [, bits = BULLET\|NEVERGIB [, fx = true]]])` | → `{{ent, x, y, z, hitgroup, damage}, …}`; CS hit group multipliers (head ×4, stomach ×1.25, legs ×0.75), blood, wall decals |
| `radius_damage(x,y,z, radius, damage, inflictor, attacker [, bits = BLAST [, falloff = true [, ignore_ent [, los = true]]]])` | → `{{ent, damage}, …}` |
| `damage(victim, inflictor, attacker, dmg [, bits [, hitgroup]])` | |
| `blood(x,y,z, dx,dy,dz [, color, amount])` · `decal(x,y,z [, name [, ent]])` · `blood_color(ent)` | |

### Private data by name
| function | |
|---|---|
| `pdata_get(ent, member [, index])` | |
| `pdata_set(ent, member, value [, index])` | vectors: `pdata_set(e, m, x, y, z)` |
| `pdata_info(member [, rules])` | `{class, member, type, count, offset, windows, linux, offset4, linux_diff4}` |
| `pdata_list([class_or_prefix [, rules]])` | |
| `raw_get(ent, byte_offset, type)` / `raw_set(ent, byte_offset, type, value)` | types `int float bool short char entity ehandle vector string_t` |

Member names = AMX Mod X gamedata (`m_iClip`, `m_pActiveItem`, `m_rgAmmo`, `m_iTeam`, `m_iAccount`, `m_flNextAttack`, `m_iFOV`, `m_bHasDefuser`, `m_iKevlar`,
`m_LastHitGroup`, `m_szAnimExtention`, `m_pPlayer`, `m_iId`, `m_flNextPrimaryAttack`, `m_fInReload`, `m_iShotsFired`…). Ambiguous names: `"Class.member"`
(e.g. `"CWeaponBox.m_rgpPlayerItems"`); bare names prefer CBasePlayer, CBasePlayerWeapon, CBasePlayerItem, CBaseMonster… Entity pointers / EHANDLEs read and
write as entity indices.

```lua
local wpn = xmod.mc.weapon_active(id)
xmod.mc.pdata_set(wpn, "m_iClip", 30)
xmod.mc.pdata_set(id, "m_flNextAttack", 0)
local fov = xmod.mc.pdata_get(id, "m_iFOV")
local has_kit = xmod.mc.pdata_get(id, "m_bHasDefuser")
print(xmod.mc.pdata_info("m_iClip").windows, xmod.mc.pdata_info("m_iClip").linux)
```

### Game rules
`rules_available()` → `{ok, source, regamedll}` · `rules_get(member [, index])` / `rules_set(member, value [, index])` — 76 CHalfLifeMultiplay / CGameRules members:
`m_iRoundTime m_iRoundTimeSecs m_iIntroRoundTime m_fRoundCount m_bFreezePeriod m_iNumCTWins m_iNumTerroristWins m_iRoundWinStatus m_bRoundTerminating m_fTeamCount
(restart time) m_bCompleteReset m_iAccountCT m_iAccountTerrorist m_bCTCantBuy m_bTCantBuy m_iMaxRounds m_iTotalRoundsPlayed m_bMapHasBuyZone m_bMapHasBombTarget
m_iC4Timer m_iLimitTeams m_bFirstConnected …` (ReGameDLL's extra 8 bytes handled) · `round_terminate(delay, win_status)` · `round_state()` →
`{terminating, freeze, win_status, restart_at, round_start, round_time, time_left, ct_wins, t_wins, rounds_played, game_started}`.

```lua
if xmod.mc.rules_get("m_bFreezePeriod") then ... end
xmod.mc.rules_set("m_bCTCantBuy", true)                -- CTs cannot buy this round
```

### Weapons
`weapon_active(id)` · `weapon_owner(wpn)` · `weapon_list(id)` · `weapon_find(id, classname_or_impulse)` · `weapon_info(wpn)` →
`{id, classname, owner, clip, ammo_type, bpammo, in_reload, next_primary, next_secondary, idle, impulse}` · `weapon_clip(wpn [, n])` · `bpammo(id, ammo_type_or_wpn [, n])` ·
`weapon_times(wpn [, primary, secondary, idle])` (relative seconds) · `next_attack(id [, s])` · `weapon_anim(id, anim [, body])` · `anim_ext(id [, ext])` ·
`custom_weapon(impulse, {wmodel =, block_events =} | nil)`.

```lua
-- infinite clip for the deagle
xmod.on("ham:weapon_primaryattack:weapon_deagle:post", function(wpn) xmod.mc.weapon_clip(wpn, 7) end)
```
