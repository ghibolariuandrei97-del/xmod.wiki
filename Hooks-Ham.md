# Ham Hooks (`ham:<function>:<classname>`)

Ham hooks intercept **C++ virtual functions** of game entities — exactly like AMX Mod X Hamsandwich. They work on the stock
game DLL and on ReGameDLL, on Windows and Linux. The virtual indices come from AMXX's CS gamedata.

```lua
xmod.on("ham:<function>:<classname>", fn)          -- pre: before the original
xmod.on("ham:<function>:<classname>:post", fn)     -- post: after the original
```

- `classname` = any entity class: `player`, `weapon_ak47`, `weapon_knife`, `func_door`, `func_breakable`, `info_target`, `hostage_entity`, `grenade`, `armoury_entity` …
- Handler arguments: `this` (the entity), then the function's arguments. **Post** handlers also get the **return value** as the last argument.
- Entity arguments (`ent`) are entity indices (0 = world / none).

## What a handler can do

| goal | how (pre-hook) |
|---|---|
| change a numeric/entity argument | `xmod.hook.set_arg(n, value)` — `n` counts **after `this`**, starting at 1 |
| skip the original and return a value | `return xmod.HC_SUPERCEDE, value` |
| skip a void function | `return xmod.HC_SUPERCEDE` |
| stop other plugins' handlers (original still runs) | `return xmod.HC_BREAK` |
| do nothing | return nothing (`xmod.HC_CONTINUE`) |

Every pre-handler receives the **original** argument values (like Ham). If several handlers call `set_arg`, the last one wins.

- `xmod.ham.list()` → every supported function name.
- Registering an unknown function raises an error at `xmod.on` time.
- **Not supported:** functions that pass or return `Vector` by value (`traceattack`, `eyeposition`, `bodytarget`, …) — use the
  matching ReAPI hook (`reapi:CBasePlayer_TraceAttack`) or [[Codex]].
- Bots use their own class vtable: a hook on `player` is also installed into the bot vtable at the bot's first think (the very
  first bot spawn can be missed).
- Don't hook the same virtual slot with both Ham and a Codex vtable hook.

## Examples

```lua
-- 1) damage multiplier: arg 3 = damage (after this): (victim, inflictor, attacker, damage, bits)
xmod.on("ham:takedamage:player", function(victim, inflictor, attacker, damage, bits)
  if attacker >= 1 and attacker <= xmod.maxplayers() and attacker ~= victim then
    xmod.hook.set_arg(3, damage * 1.5)
  end
end)

-- 2) no fall damage (DMG_FALL = 32)
xmod.on("ham:takedamage:player", function(victim, inflictor, attacker, damage, bits)
  if bits & 32 ~= 0 then return xmod.HC_SUPERCEDE, 0 end
end)

-- 3) after spawn: spawn protection
xmod.on("ham:spawn:player:post", function(id)
  if not xmod.player.alive(id) then return end
  xmod.ent.set(id, "takedamage", 0)
  xmod.timer.after(3, function(p) if xmod.player.connected(p) and xmod.player.alive(p) then xmod.ent.set(p, "takedamage", 2) end end, id)
end)

-- 4) killed: (victim, attacker, gib)
xmod.on("ham:killed:player:post", function(victim, attacker, gib)
  if attacker >= 1 and attacker <= xmod.maxplayers() then xmod.player.set_health(attacker, math.min(100, xmod.player.health(attacker) + 15)) end
end)

-- 5) knife deploy: zombie claws
xmod.on("ham:item_deploy:weapon_knife:post", function(knife)
  local owner = xmod.ent.get(knife, "owner")
  if is_zombie[owner] then xmod.ent.set(owner, "viewmodel", "models/zm/v_claws.mdl"); xmod.ent.set(owner, "weaponmodel", "") end
end)

-- 6) block picking up weapons from the ground (armoury_entity touch)
xmod.on("ham:touch:armoury_entity", function(ent, toucher)
  if is_zombie[toucher] then return xmod.HC_SUPERCEDE end
end)

-- 7) infinite ammo: refill after each shot
xmod.on("ham:weapon_primaryattack:weapon_deagle:post", function(wpn)
  -- with ModCreator: xmod.mc.weapon_clip(wpn, 7)
end)

-- 8) breakables: double health
xmod.on("ham:spawn:func_breakable:post", function(e) xmod.ent.set(e, "health", xmod.ent.get(e, "health") * 2) end)
```

To **call** a virtual function (AMXX `ExecuteHamB`) use ModCreator: `xmod.mc.ham("takedamage", victim, inflictor, attacker, 50, 0)`.

## Function table

`Args` are the arguments after `this`. Post hooks receive the return value as an extra last argument.

|---|---|---|
| `spawn` | - | - |
| `precache` | - | - |
| `keyvalue` | int | - |
| `objectcaps` | - | int |
| `activate` | - | - |
| `setobjectcollisionbox` | - | - |
| `classify` | - | int |
| `deathnotice` | ent | - |
| `takedamage` | ent, ent, float, int | int |
| `takehealth` | float, int | int |
| `killed` | ent, int | - |
| `bloodcolor` | - | int |
| `istriggered` | ent | int |
| `mymonsterpointer` | - | ent |
| `mysquadmonsterpointer` | - | ent |
| `gettogglestate` | - | int |
| `addpoints` | int, int | - |
| `addpointstoteam` | int, int | - |
| `addplayeritem` | ent | int |
| `removeplayeritem` | ent | int |
| `giveammo` | int, string, int | int |
| `getdelay` | - | float |
| `ismoving` | - | int |
| `overridereset` | - | - |
| `damagedecal` | int | int |
| `settogglestate` | int | - |
| `startsneaking` | - | - |
| `stopsneaking` | - | - |
| `oncontrols` | ent | int |
| `issneaking` | - | int |
| `isalive` | - | int |
| `isbspmodel` | - | int |
| `reflectgauss` | - | int |
| `hastarget` | int | int |
| `isinworld` | - | int |
| `isplayer` | - | int |
| `isnetclient` | - | int |
| `teamid` | - | string |
| `getnexttarget` | - | ent |
| `think` | - | - |
| `touch` | ent | - |
| `use` | ent, ent, int, float | - |
| `blocked` | ent | - |
| `respawn` | - | ent |
| `updateowner` | - | - |
| `fbecomeprone` | - | int |
| `illumination` | - | int |
| `fvisible` | ent | int |
| `changeyaw` | int | float |
| `hashumangibs` | - | int |
| `hasaliengibs` | - | int |
| `fademonster` | - | - |
| `gibmonster` | - | - |
| `getdeathactivity` | - | int |
| `becomedead` | - | - |
| `irelationship` | ent | int |
| `painsound` | - | - |
| `reportaistate` | - | - |
| `monsterinitdead` | - | - |
| `look` | int | - |
| `bestvisibleenemy` | - | ent |
| `finviewcone` | ent | int |
| `player_jump` | - | - |
| `player_duck` | - | - |
| `player_prethink` | - | - |
| `player_postthink` | - | - |
| `player_shouldfadeondeath` | - | int |
| `player_impulsecommands` | - | - |
| `player_updateclientdata` | - | - |
| `item_addtoplayer` | ent | int |
| `item_addduplicate` | ent | int |
| `item_candeploy` | - | int |
| `item_deploy` | - | int |
| `item_canholster` | - | int |
| `item_holster` | int | - |
| `item_updateiteminfo` | - | - |
| `item_preframe` | - | - |
| `item_postframe` | - | - |
| `item_drop` | - | - |
| `item_kill` | - | - |
| `item_attachtoplayer` | ent | - |
| `item_primaryammoindex` | - | int |
| `item_secondaryammoindex` | - | int |
| `item_updateclientdata` | ent | int |
| `item_getweaponptr` | - | ent |
| `item_itemslot` | - | int |
| `weapon_extractammo` | ent | int |
| `weapon_extractclipammo` | ent | int |
| `weapon_addweapon` | - | int |
| `weapon_playemptysound` | - | int |
| `weapon_resetemptysound` | - | - |
| `weapon_isusable` | - | int |
| `weapon_primaryattack` | - | - |
| `weapon_secondaryattack` | - | - |
| `weapon_reload` | - | - |
| `weapon_weaponidle` | - | - |
| `weapon_retireweapon` | - | - |
| `weapon_shouldweaponidle` | - | int |
| `weapon_usedecrement` | - | int |
| `cstrike_restart` | - | - |
| `cstrike_roundrespawn` | - | - |
| `cstrike_item_candrop` | - | int |
| `cstrike_item_isweapon` | - | int |
| `cstrike_item_getmaxspeed` | - | float |
| `cstrike_weapon_sendweaponanim` | int, int | - |
| `cstrike_player_resetmaxspeed` | - | - |
| `cstrike_player_isbot` | - | int |
| `cstrike_player_ontouchingweapon` | ent | - |

### Virtual indices (for Codex / reference)

CS 1.6 (same on Windows and Linux for these): `spawn` 0, `precache` 1, `keyvalue` 3, `objectcaps` 6, `classify` 9, `traceattack` 11,
`takedamage` 12, `takehealth` 13, `killed` 14, `addplayeritem` 23, `think` 44, `touch` 45, `use` 46, `respawn` 48, `item_addtoplayer` 59,
`item_deploy` 64, `player_jump` 76, `player_prethink` 78, `weapon_primaryattack` 87.

## AMXX → xmod

| AMXX | xmod |
|---|---|
| `RegisterHam(Ham_TakeDamage, "player", "fn")` | `xmod.on("ham:takedamage:player", fn)` |
| `RegisterHam(Ham_Spawn, "player", "fn", 1)` | `xmod.on("ham:spawn:player:post", fn)` |
| `SetHamParamFloat(4, v)` | `xmod.hook.set_arg(3, v)` (xmod counts after `this`) |
| `return HAM_SUPERCEDE` + `SetHamReturnInteger(0)` | `return xmod.HC_SUPERCEDE, 0` |
| `GetHamReturnInteger` (post) | the last handler argument |
| `ExecuteHamB(Ham_X, …)` | `xmod.mc.ham("x", …)` ([[ModCreator]]) |
