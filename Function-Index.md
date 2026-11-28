# Function Index

Every name that exists in xmod 0.4.4 (with Nexus built in and the extensions loaded), plus the extension namespaces. `x` is an alias of `xmod`.
Extension functions exist only when that extension is loaded (and only after it attached — not at the top level of a script).

| namespace | page |
|---|---|
| `xmod`, `xmod.ext`, `xmod.async` | [[API-Core]] |
| `xmod.player` | [[API-Player]] |
| `xmod.ent`, `xmod.mem`, `xmod.trace` | [[API-Entity]] |
| `xmod.msg` | [[API-Messages]] |
| `xmod.cmd` | [[API-Commands]] |
| `xmod.cvar` | [[API-Cvars]] |
| `xmod.timer` | [[API-Timers]] |
| `xmod.kv`, `xmod.fs`, `xmod.vault` | [[API-Storage]] |
| `xmod.sound`, `xmod.precache` | [[API-Sound-Precache]] |
| `xmod.fullpack`, `xmod.stats` | [[API-Fullpack-Performance]] |
| `xmod.hook`, `xmod.ham`, `xmod.reapi` | [[Hooks-Ham]] · [[Hooks-ReAPI]] |
| `xmod.nexus`, `require("nexus")` | [[Nexus-API]] |
| `xmod.query`, `require("query")` | [[xmod-Query]] |
| `require("metalog")` | [[Library-metalog]] |
| `require("translator")` | [[Library-translator]] |
| `require("util" / "menu" / "vote" / "json")` | [[Libraries]] |
| `xmod.codex`, `require("codex")` | [[Codex]] |
| `xmod.mc`, `require("modcreator")` | [[ModCreator]] · [[ModCreator-Native-API]] |
| `xmod.bot`, `xmod.call("xbots.*")` | [[xbots]] |

## Core

- **`xmod.async`**: `cancel` · `stats`
- **`xmod`**: `call` · `emit` · `error` · `exec` · `export` · `flags` · `gametime` · `has_export` · `is_dedicated` · `log` · `map` · `map_valid` · `maxentities` · `maxplayers` · `off` · `on` · `plugins` · `register` · `server_print` · `time`
- **`xmod.cmd`**: `client` · `say` · `server`
- **`xmod.cvar`**: `create` · `exists` · `get` · `int` · `num` · `query_client` · `set` · `watch`
- **`xmod.ent`**: `classname` · `create` · `find` · `find_sphere` · `get` · `remove` · `set` · `set_model` · `set_origin` · `set_size` · `spawn` · `valid`
- **`xmod.ext`**: `available` · `list`
- **`xmod.fs`**: `exists` · `exists_game` · `read` · `read_game` · `write`
- **`xmod.fullpack`**: `clear` · `get_render` · `hide` · `hide_all` · `native` · `set_effects` · `set_origin` · `set_render`
- **`xmod.ham`**: `list`
- **`xmod.hook`**: `set_arg`
- **`xmod.kv`**: `del` · `get` · `keys` · `save` · `set`
- **`xmod.mem`**: `get_float` · `get_int` · `set_float` · `set_int`
- **`xmod.msg`**: `angle` · `begin` · `block` · `byte` · `char` · `chat` · `coord` · `entity` · `fade` · `finish` · `hud` · `long` · `print` · `shake` · `short` · `show_menu` · `string`
- **`xmod.nexus`**: `anim` · `camera` · `clear` · `cursor` · `del` · `effect` · `entity` · `fov` · `has` · `info` · `input` · `keys` · `light` · `music` · `open_url` · `players` · `punch` · `reset` · `send` · `set` · `shake` · `shape` · `sound` · `sound3d` · `stats` · `sway`
- **`xmod.player`**: `access` · `alive` · `all` · `armor` · `connected` · `data` · `find` · `frags` · `give_item` · `has_access` · `health` · `infokey` · `ingame` · `ip` · `is_bot` · `kick` · `kill` · `money` · `name` · `origin` · `ping` · `set_access` · `set_armor` · `set_frags` · `set_health` · `set_infokey` · `set_money` · `set_origin` · `set_team` · `set_velocity` · `strip_weapons` · `steamid` · `team` · `team_name` · `userid` · `velocity` · `view_angles`
- **`xmod.precache`**: `generic` · `model` · `sound`
- **`xmod.reapi`**: `available` · `list`
- **`xmod.sound`**: `emit`
- **`xmod.stats`**: `enable` · `get` · `info` · `reset`
- **`xmod.timer`**: `after` · `cancel` · `every` · `times`
- **`xmod.trace`**: `contents` · `hull` · `line` · `line_n`
- **`xmod.vault`**: `list` · `open`
- **`xmod.query`**: `close` · `exec` · `http` · `http_get` · `http_post` · `open` · `profiles` · `reload_config` · `resolve` · `status` · `tcp_close` · `tcp_open` · `tcp_recv` · `tcp_request` · `tcp_send` · `udp_request`
- **`require("metalog")` → `ML`**: `new` · `get` · `list` · `flush_all` · `set_level` · `enabled` · `set_enabled` · `debug_only` · `dump` · `format` · `md_table` · `who` · `where` · `rebind` · `NOOP` · `CONFIG` · `LEVELS` · `VERSION` · `log`
- **`(logger log = ML.new(name))`**: `trace` · `debug` · `info` · `warn` · `error` · `dump` · `table` · `section` · `once` · `every` · `time` · `time_end` · `count` · `counts` · `bench` · `player` · `assert` · `try` · `wrap` · `fn` · `strip` · `trace_calls` · `is` · `set_level` · `get_level` · `path` · `flush`
- **`require("translator")` → `T`**: `load` · `new` · `dict` · `dicts` · `lang` · `set_lang` · `reset_lang` · `server_lang` · `languages` · `lang_name` · `menu` · `t` · `format` · `parse` · `code` · `plural_form` · `reload` · `common` · `NAMES` · `CONFIG` · `VERSION`
- **`(dictionary tr = T.load(name))`**: `tr(id, key, ...)` · `get` · `in_lang` · `chat` · `print` · `hud` · `console` · `plural` · `add` · `set` · `has` · `keys` · `langs_list` · `missing` · `reload` · `raw` · fields `name` `file` `langs`
- **`(vault object v = xmod.vault.open(name))`**: `set` · `get` · `has` · `remove` · `touch` · `timestamp` · `incr` · `keys` · `count` · `prune` · `clear` · `save` · `each`

Constants:
- **`xmod`**: `EF_BRIGHTLIGHT=2` · `EF_DIMLIGHT=8` · `EF_NODRAW=128` · `FL_CLIENT=8` · `FL_DUCKING=16384` · `FL_FAKECLIENT=8192` · `FL_FROZEN=4096` · `FL_GODMODE=64` · `FL_NOTARGET=128` · `FL_ONGROUND=512` · `FL_SPECTATOR=67108864` · `FX_DISTORT=15` · `FX_GLOWSHELL=19` · `FX_NONE=0` · `FX_PULSE_FAST=2` · `FX_PULSE_SLOW=1` · `HC_BREAK=2` · `HC_CONTINUE=0` · `HC_SUPERCEDE=1` · `IN_ATTACK=1` · `IN_ATTACK2=2048` · `IN_BACK=16` · `IN_DUCK=4` · `IN_FORWARD=8` · `IN_JUMP=2` · `IN_MOVELEFT=512` · `IN_MOVERIGHT=1024` · `IN_RELOAD=8192` · `IN_USE=32` · `MOVETYPE_FLY=5` · `MOVETYPE_NOCLIP=8` · `MOVETYPE_NONE=0` · `MOVETYPE_TOSS=6` · `MOVETYPE_WALK=3` · `RENDER_GLOW=3` · `RENDER_NORMAL=0` · `RENDER_TRANSADD=5` · `RENDER_TRANSALPHA=4` · `RENDER_TRANSCOLOR=1` · `RENDER_TRANSTEXTURE=2` · `SOLID_BBOX=2` · `SOLID_NOT=0` · `SOLID_TRIGGER=1` · `TEAM_CT=2` · `TEAM_SPEC=3` · `TEAM_T=1` · `TEAM_UNASSIGNED=0` · `TRACE_IGNORE_GLASS=256` · `TRACE_IGNORE_MONSTERS=1` · `TRACE_NORMAL=0` · `gamedir="cstrike"` · `version="0.4.4"`
- **`xmod.cvar`**: `ARCHIVE=1` · `PROTECTED=32` · `SERVER=4` · `SPONLY=64`
- **`xmod.mem`**: `LINUX_PLAYER=5`
- **`xmod.msg`**: `ALL=2` · `BROADCAST=0` · `INIT=3` · `ONE=1` · `ONE_UNRELIABLE=8` · `PAS=5` · `PVS=4` · `TEMPENTITY=23`
- **`xmod.sound`**: `CHAN_AUTO=0` · `CHAN_ITEM=3` · `CHAN_VOICE=2` · `CHAN_WEAPON=1`



## Libraries

- **`require("util")` → `U`**: `flag` · `flags_to_string` · `IMMUNITY` · `split` · `trim` · `startswith` · `clamp` · `fmt_time` · `shuffle` · `name` · `reply` · `say` · `activity` · `log` · `cmd` · `target` · `target1` · `each_player` · `count_humans` · `is_admin` · `admins` · `timeleft`
- **`require("menu")`**: `show` · `close` · `is_open`
- **`require("vote")`**: `start` · `running` · `finish`
- **`require("json")`**: `encode` · `decode`
- **`require("query")` → `Q`**: `NULL` · `with`
- **`require("nexus")` → `N`**: `available` · `has` · `info` · `players` · `on_ready` · `on_lost` · `on_data` · `set` · `text` · `rect` · `image` · `bar` · `remove` · `clear` · `hide` · `show` · `anim` · `toast` · `label3d` · `float_text` · `menu` · `menu_close` · `menu_open` · `bind` · `unbind` · `keynum` · `KEY` · `cursor` · `camera` · `sound` · `music` · `send` · `open_url` · `youtube` · `urlencode` · `fov` · `shake` · `sway` · `punch` · `input` · `freeze` · `drunk` · `entity` · `clear_entities` · `glow` · `shape` · `remove_shape` · `light` · `remove_light` · `effect` · `sound3d` · `tint` · `color` · `escape` · `id` · `temp_id`

## Extensions

- **`xmod.codex`**: `module` · `modules` · `module_of` · `find` · `find_all` · `symbol` · `xref` · `func_start` · `sig_make` · `insn` · `consts` · `set_const` · `callees` · `callers` · `calltree` · `analyze` · `treemap` · `treemap_find` · `symbol_at` · `find_value` · `replace_value` · `read` · `write` · `readable` · `writable` · `patch` · `unpatch` · `patches` · `alloc` · `free` · `pdata` · `ent` · `get` · `set` · `vtable` · `vfunc` · `vindex` · `engfunc` · `dllfunc` · `func` · `call` · `callh` · `addr` · `info` · `list` · `reset` · `hook` · `unhook` · `arg` · `this` · `set_arg` · `ret` · `set_ret` · `last_error` · `safe` · `cache_clear` · `status`
- **`require("codex")` → `cx`**: `C` · `available` · `platform` · `ready` · `define` · `has` · `need` · `describe` · `try` · `call` · `callh` · `hook` · `limit` · `patch` · `pdata` · `set_pdata` · `fields` · `dump` · `where` · `hex` · `vec` · `find_func` · `tree` · `wl` · `report` · `check` · `VERSION`
- **`xmod.mc`**: `ham` · `ham_list` · `create` · `keyvalue` · `ev` · `alloc_string` · `string` · `entity_count` · `walk_move` · `move_to_origin` · `drop_to_floor` · `on_floor` · `change_yaw` · `face` · `vec_to_yaw` · `vec_to_angles` · `angle_vectors` · `visible` · `visible_point` · `in_view_cone` · `illum` · `model_info` · `seq_lookup` · `seq_list` · `seq_info` · `seq_by_activity` · `anim` · `frame_advance` · `seq_duration` · `seq_fps` · `set_controller` · `set_blending` · `set_body` · `get_body` · `attachment` · `bone` · `bone_list` · `fire_bullets` · `radius_damage` · `damage` · `blood` · `decal` · `blood_color` · `pdata_get` · `pdata_set` · `pdata_info` · `pdata_list` · `raw_get` · `raw_set` · `rules_available` · `rules_get` · `rules_set` · `round_terminate` · `round_state` · `weapon_active` · `weapon_owner` · `weapon_list` · `weapon_find` · `weapon_info` · `weapon_clip` · `bpammo` · `weapon_times` · `next_attack` · `weapon_anim` · `anim_ext` · `custom_weapon`
- **`require("modcreator")` → `MC`**: `ent` (`create class class_of data remove keyvalue use touch think damage kill heal find_all in_sphere set_think glow unglow visible face`) · `anim` (`play advance lookup list info duration by_activity first pick controller blending body attachment bone bones model`) · `npc` (`register spawn get def all count remove_all relation`) · `round` (`on finish draw block_end win_check time_left set_time add_time scores set_scores number state is_live info rules_ok restart_game`) · `teams` (`define list get name color of cs assign on_change players count alive relation set_relation friendly_fire score add_score set_score reset_scores balance swap`) · `objectives` (`add get list remove reset complete progress status_text hud_style`) · `weapons` (`register give switch strip get of is list def shoot menu zoom`) · `fx` (`beam beam_ents trail ring explosion sprite smoke sparks tracer light implosion lava_splash teleport blood decal shake fade`) · `hud` (`text center line bar status_icon timer hide`) · `spawns` (`get random teleport add save clear`) · `player` (`respawn freeze god glow unglow speed next_attack give strip aim aim_ent team_key alive_list`) · `util` (`dist3 dist2 dist origin center aim is_player valid alive_players shuffle safe`) · `precache` (`model sound generic index ok mark`) · `info` · `ready` · `version` · `native` · `safe` · constants `SOLID MOVETYPE FL DMG HIT USE WIN`
- **`xmod.bot`**: `add` · `remove` · `is_bot` · `list` · `count` · `cmd` · `say` · `set` · `go` · `stop` · `strafe` · `look` · `look_ent` · `look_path` · `look_none` · `press` · `hold` · `release` · `fire` · `state` · `scan` · `visible` · `see_point` · `weapon` · `config` · `nav_info` · `nav_load` · `nav_save` · `nav_clear` · `nav_analyze` · `nav_add` · `nav_remove` · `nav_link` · `nav_unlink` · `nav_flags` · `nav_radius` · `nav_node` · `nav_nearest` · `nav_near` · `nav_find` · `nav_random` · `nav_path` · `nav_best` · `nav_learn`
- **xbots exports**: `xbots.add` · `xbots.kick` · `xbots.list` · `xbots.is_bot` · `xbots.skill` · `xbots.order` · `xbots.task` · `xbots.say` · `xbots.chat_event` · `xbots.brain` · `xbots.memory`

## Events (all)

`precache` `init` `config` `map_end` `shutdown` `frame` · `client_connect` `client_putinserver` `client_disconnect` `client_infochanged` `client_command` `chat`
`prethink` `postthink` `cmd_start` · `touch` `touch:<class>` `think` `think:<class>` `spawn` `emit_sound` `add_to_full_pack` `add_to_full_pack:post` ·
`message:<Name>` `message:svc:<n>` · `ham:<fn>:<class>[:post]` · `reapi:<Hook>[:post]` · `codex:<name>[:post]` · `nexus_ready` `nexus_lost` `nexus_key`
`nexus_click` `nexus_data` `nexus_url` · `lang_changed` · `mc:round_new` `mc:round_start` `mc:round_end` `mc:npc_spawned` `mc:npc_killed` `mc:npc_path_done`
`mc:npc_goal_reached` `mc:team_change` `mc:team_score` `mc:objective_progress` `mc:objective_complete` `mc:objective_captured` `mc:objective_collect`
`mc:weapon_given` · `bot_arrived` `bot_stuck` `bot_nav_done` · `xbots_added` `xbots_removed` `xbots_spawn` `xbots_kill` `xbots_death` `xbots_order` `xbots_think`
`xbots_target` `xbots_chat`
