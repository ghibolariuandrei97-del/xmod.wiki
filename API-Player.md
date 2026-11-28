# API — Players (`xmod.player.*`)

Player ids are `1..xmod.maxplayers()` and are also entity indices (so every [[entity function|API-Entity]] works on players).
**Most functions raise a Lua error for an invalid or disconnected id.** `connected(id)` is safe for any integer — call it first in
timers and callbacks.

## State and identity

| function | returns | notes |
|---|---|---|
| `connected(id)` | bool | any connection state; safe for any number |
| `ingame(id)` | bool | fully joined (after `client_putinserver`) |
| `all()` | `{ids}` | every in-game player **including bots** |
| `name(id)` | string | |
| `ip(id)` | `"a.b.c.d:port"` | bots: `127.0.0.1` |
| `steamid(id)` | string | `STEAM_0:1:123…`, `BOT`, … |
| `userid(id)` | integer | the `#userid` shown by `status` |
| `is_bot(id)` | bool | CS bots, xbots, any fake client |
| `alive(id)` | bool | |
| `ping(id)` | ping, loss | |
| `find(key)` | `id, hits` | key = part of a name, `#userid` or `STEAM_…`; `hits == 1` means unique |
| `data(id)` | table | per-plugin, per-player Lua table (cleared on connect / disconnect) |

```lua
for _, id in ipairs(xmod.player.all()) do
  if not xmod.player.is_bot(id) then
    print(xmod.player.name(id), xmod.player.steamid(id), (xmod.player.ping(id)))
  end
end

local id, hits = xmod.player.find("andr")
if hits == 1 then ... elseif hits == 0 then -- not found
else -- ambiguous
end
```

## Team

| function | |
|---|---|
| `team(id)` | 0 unassigned, 1 T, 2 CT, 3 spectator (constants `xmod.TEAM_*`) |
| `set_team(id, 1\|2\|3)` | moves the player (CS private data + scoreboard) |
| `team_name(n)` | `"TERRORIST"`, `"CT"`, … |

## Health, armor, frags, money

| function | |
|---|---|
| `health(id)` / `set_health(id, v)` | |
| `armor(id)` / `set_armor(id, v)` | |
| `frags(id)` / `set_frags(id, v)` | |
| `money(id)` / `set_money(id, v [, update_hud = 1])` | 0–16000; the HUD is updated unless you pass 0 |

```lua
xmod.player.set_money(id, xmod.player.money(id) + 1000)
```

## Position and movement

| function | |
|---|---|
| `origin(id)` → x, y, z | |
| `set_origin(id, x, y, z)` | teleport |
| `velocity(id)` → x, y, z · `set_velocity(id, x, y, z)` | |
| `view_angles(id)` → pitch, yaw, roll | |

```lua
-- push the player upwards
local vx, vy = xmod.player.velocity(id)
xmod.player.set_velocity(id, vx, vy, 450)
```

## Actions

| function | |
|---|---|
| `kill(id)` | slay |
| `kick(id [, reason])` | |
| `give_item(id, classname)` → bool | `"weapon_ak47"`, `"item_assaultsuit"`, `"ammo_762nato"`, `"weapon_hegrenade"` … (guarded: false instead of a crash on a bad name) |
| `strip_weapons(id)` | removes every weapon and item including C4 and the shield (like `fm_strip_user_weapons`). Give `weapon_knife` back yourself |

```lua
xmod.player.strip_weapons(id)
xmod.player.give_item(id, "weapon_knife")
xmod.player.give_item(id, "weapon_deagle")
xmod.player.give_item(id, "ammo_50ae")
```
First/third-person weapon models are entvars: `xmod.ent.set(id, "viewmodel", "models/x/v_claws.mdl")` and `"weaponmodel"`
(precache them; set again on `ham:item_deploy:weapon_knife:post`).

## Admin access

| function | |
|---|---|
| `access(id)` → bitmask | flags given by the admin system |
| `set_access(id, mask)` | |
| `has_access(id, "abc" \| mask)` → bool | **all** given flags required |

```lua
if not xmod.player.has_access(id, "d") then return xmod.msg.chat(id, "{g}No access") end
```
Letters are listed in [[Admin System|Admin-System]].

## Userinfo

| function | |
|---|---|
| `infokey(id, key)` → string | e.g. `"model"`, `"_pw"`, `"lang"`, `"cl_lw"` |
| `set_infokey(id, key, value)` | |

## Examples

```lua
-- Give every CT a defuse kit and 100 armor at spawn
xmod.on("ham:spawn:player:post", function(id)
  if xmod.player.alive(id) and xmod.player.team(id) == xmod.TEAM_CT then
    xmod.player.give_item(id, "item_thighpack")
    xmod.player.set_armor(id, 100)
  end
end)

-- /swapme : move yourself to the other team
xmod.cmd.say("/swapme", "", function(id)
  local t = xmod.player.team(id)
  if t == 1 or t == 2 then xmod.player.set_team(id, 3 - t); xmod.player.kill(id) end
end)
```

AMXX equivalents: [[Porting from AMXX|Porting-from-AMXX]].
