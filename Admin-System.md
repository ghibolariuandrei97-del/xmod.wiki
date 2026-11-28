# Admin System

xmod ships a complete AMXX-compatible admin system as normal Lua plugins:

| plugin | |
|---|---|
| `admin.lua` | reads `configs/users.ini`, gives access flags, `xmod_who`, `xmod_addadmin` … |
| `admin_cmds.lua` | kick / ban / slay / slap / team / map / cvar / rcon / fun commands |
| `admin_chat.lua` | say / csay / hsay / psay / `@text` / gag |
| `admin_menus.lua` | `say /admin` menu |
| `votes.lua` | votemap / votekick / custom votes |
| `mapmanager.lua` | nextmap, timeleft, end-of-map vote, extend |
| `antiflood.lua` · `scrollmsg.lua` · `adminslots.lua` · `killstreaks.lua` | chat flood protection · server ads · reserved slots · first blood / streaks |

## `configs/users.ini`

```
"auth" "password" "access flags" "account flags"
```

```ini
"STEAM_0:1:12345678"  ""         "abcdefghijklmnopqrstu"  "ce"
"192.168.1.50"        ""         "abcdefghijklmnopqrstu"  "de"
"Andrew"              "secret"   "abcdefghijklmnopqrstu"  "a"
"[MOD]"               "clanpass" "bcefijmu"               "ab"
```
Players give their password with `setinfo _pw "password"` in their console. `xmod_reloadadmins` re-reads the file.

### Access flags

| flag | | flag | |
|---|---|---|---|
| `a` | immunity (cannot be targeted) | `j` | votes |
| `b` | reserved slot | `k` | sv_password |
| `c` | kick | `l` | rcon |
| `d` | ban / unban | `m` | fun (hp, god, noclip, teleport, give…) |
| `e` | slay / slap / team / gag | `n`–`t` | free for your own plugins |
| `f` | map / restart | `u` | admin menu |
| `g` | cvars | `z` | normal user (everybody gets `z` through `xmod_default_access`) |
| `h` | configs / admin management | | |
| `i` | admin chat / say commands | | |

### Account flags

| flag | |
|---|---|
| `a` | kick the player if the password is wrong |
| `b` | auth is a clan tag (name prefix) |
| `c` | auth is a SteamID |
| `d` | auth is an IP address |
| `e` | do not check the password |
| none of b/c/d | auth is the exact player name |

## Commands

Every command exists as `xmod_<name>` **and** `amx_<name>` (client and server console).

**Admins:** `xmod_who` · `xmod_admins` · `xmod_reloadadmins` · `xmod_addadmin <auth> <access> [pass] [flags]` · `xmod_removeadmin <auth>`

**Moderation:** `kick` · `ban` · `addban` · `unban` · `slay` · `slap` · `team` · `swap` · `nick` · `map` · `restart` · `cvar` · `cfg` · `rcon` ·
`votemap` · `votekick` · `vote` · `cancelvote` · `say` · `csay` · `hsay` · `psay` · `chat` · `gag` · `ungag`

**Fun:** `hp` · `armor` · `money` · `god` · `noclip` · `freeze` · `blind` · `give` · `teleport` · `bring` · `goto`

**Targets:** part of a name, `#userid`, `STEAM_…`, and groups `@all @t @ct @spec @alive @dead @bots @me`.

**Chat:** `/admin` opens the admin menu · `@text` talks to online admins.

```
amx_kick Bob "bad language"
amx_ban #12 60 "camping"
amx_slap @t 5
amx_hp @ct 200
amx_give Andrew weapon_awp
amx_map de_inferno
```

## Cvars

| cvar | default | |
|---|---|---|
| `xmod_show_activity` | 2 | 0 silent · 1 "ADMIN: …" · 2 "ADMIN name: …" |
| `xmod_default_access` | z | flags everybody gets |
| `xmod_admin_join_msg` | 1 | announce admins joining |
| `xmod_flood_time` | 0.75 | antiflood seconds |
| `xmod_gag_default` | 600 | gag seconds |
| `xmod_vote_enabled` · `xmod_vote_time` · `xmod_vote_maps` · `xmod_vote_ratio` | 1 · 120 · 5 · 0.5 | end-of-map vote |
| `xmod_extend_step` · `xmod_extend_max` | 15 · 90 | map extension minutes |
| `xmod_ads_interval` · `xmod_ads_mode` | 90 · 0 | ads from `configs/ads.ini` |
| `xmod_reserved_slots` | 0 | |
| `xmod_killstreaks` | 1 | |

## Using the admin system from your plugin

```lua
-- access checks
if xmod.player.has_access(id, "d") then ... end
xmod.cmd.client("myp_admin", "u", fn)                 -- only admins with 'u'

-- exports
xmod.call("admin.kick", admin_id, target_id, "reason")
xmod.call("admin.ban", admin_id, target_id, minutes, "reason")
xmod.call("admin.slay", admin_id, target_id)
xmod.call("admin.slap", admin_id, target_id, damage)
xmod.call("admin.team", admin_id, target_id, 1 | 2 | 3)
xmod.call("admin.map", admin_id, "de_dust2")
local maps = xmod.call("maps.list")
xmod.call("admin.reload")
```
`admin_id` may be 0 (the server). Use flags `n`–`t` for your own features (e.g. `t` = VIP).
