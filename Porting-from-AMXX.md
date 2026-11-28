# Coming from AMX Mod X

xmod replaces Pawn with Lua 5.4. Most AMXX concepts map one to one. This page is the cheat sheet; ModCreator, Codex and translator have their own porting
tables ([[ModCreator]], [[Codex Recipes|Codex-Recipes]], [[translator|Library-translator]]).

## Language in 2 minutes (Pawn → Lua)

| Pawn | Lua |
|---|---|
| `new x = 5` / `new Float:f = 1.0` | `local x = 5` / `local f = 1.0` (numbers are numbers) |
| `new name[32]; get_user_name(id, name, 31)` | `local name = xmod.player.name(id)` (strings are values, no buffers) |
| `formatex(buf, 63, "%s has %d", a, b)` | `local s = ("%s has %d"):format(a, b)` |
| `equal(a, b)` / `containi(a, b) != -1` | `a == b` / `a:lower():find(b:lower(), 1, true)` |
| `new arr[33]` | `local arr = {}` (tables grow) |
| `enum _:Data { ... }` + arrays | tables: `data[id] = { level = 1, xp = 0 }` |
| `if (x == 1 && y != 2)` | `if x == 1 and y ~= 2 then … end` |
| `for (new i = 1; i <= 32; i++)` | `for i = 1, 32 do … end` |
| `for each player` | `for _, id in ipairs(xmod.player.all()) do … end` |
| `public fn(id)` callbacks by name | pass functions: `xmod.on("x", function(id) … end)` |
| `return PLUGIN_HANDLED` | `return true` (events) / nothing (commands consume by default) |
| `return PLUGIN_CONTINUE` | return nothing / `return false` in a say command |
| `#define MAX 10` / `const MAX = 10` | `local MAX = 10` |
| `#include <x>` | `local x = require("x")` |
| `^n` `^"` in strings | `\n` `\"` |
| arrays start at 0 | tables start at 1 |
| `a & b`, `a | b`, `~a` | the same (`&`, `|`, `~`), `~=` is "not equal" |

## API mapping

| AMXX (Pawn) | xmod (Lua) |
|---|---|
| `register_plugin(n, v, a)` | `xmod.register(n, v, a)` |
| `plugin_init` / `plugin_precache` / `plugin_cfg` / `plugin_end` | top-level code / `precache` / `config` / `map_end`, `shutdown` |
| `register_clcmd("x", "fn", ADMIN_KICK)` | `xmod.cmd.client("x", "c", fn)` |
| `register_clcmd("say /x", "fn")` | `xmod.cmd.say("/x", "", fn)` |
| `register_concmd` | `U.cmd("x", "c", fn)` (`require("util")`) |
| `register_srvcmd` | `xmod.cmd.server` |
| `read_argv(1, buf)` / `read_args` / `read_argc` | `args[1]` / `args.text` / `args.n` |
| `register_event("DeathMsg", "fn", "a")` | `xmod.on("message:DeathMsg", fn)` |
| `register_event("HLTV", "new_round", "a", "1=0", "2=0")` | `xmod.on("message:HLTV", …)` or `reapi:CSGameRules_RestartRound` or `MC.round.on("new")` |
| `register_logevent("Round_Start", 2, …)` | `reapi:CSGameRules_OnRoundFreezeEnd` / `MC.round.on("start")` |
| `register_message` / `set_msg_arg_*` | `xmod.on("message:X", fn)` (observe/block) + send your own with `xmod.msg.begin` |
| `client_connect / putinserver / disconnect / infochanged` | same event names |
| `client_PreThink / client_PostThink` | `prethink` / `postthink` |
| `client_command(id)` | `xmod.on("client_command", fn)` |
| `RegisterHam(Ham_TakeDamage, "player", "fn")` | `xmod.on("ham:takedamage:player", fn)` (`:post` = Post) |
| `SetHamParamFloat(4, v)` | `xmod.hook.set_arg(3, v)` (n excludes `this`) |
| `return HAM_SUPERCEDE` / `SetHamReturnInteger` | `return xmod.HC_SUPERCEDE, value` |
| `ExecuteHamB(Ham_X, …)` | `xmod.mc.ham("x", …)` (ModCreator) |
| `RegisterHookChain(RG_CBasePlayer_TakeDamage, "fn")` | `xmod.on("reapi:CBasePlayer_TakeDamage", fn)` |
| `SetHookChainArg` / `SetHookChainReturn` | `xmod.hook.set_arg` / `return xmod.HC_SUPERCEDE, v` |
| `rg_round_end` / `rg_update_teamscores` / `get_member_game` | `MC.round.finish` / `MC.round.set_scores` / `xmod.mc.rules_get` |
| `set_task(2.0, "fn", id)` / `remove_task` | `xmod.timer.after(2.0, fn, id)` / `xmod.timer.cancel(tid)` |
| `set_task(1.0, "fn", id, _, _, "b")` | `xmod.timer.every(1.0, fn, id)` |
| `get_user_name / authid / ip / userid` | `xmod.player.name / steamid / ip / userid` |
| `is_user_connected / alive / bot` | `xmod.player.connected / alive / is_bot` |
| `get_user_health / set_user_health` (armor, frags) | `xmod.player.health / set_health` … |
| `get_user_origin` / `entity_get_vector(id, EV_VEC_origin)` | `xmod.player.origin(id)` / `xmod.ent.get(e, "origin")` |
| `pev(id, pev_health)` / `set_pev` | `xmod.ent.get(id, "health")` / `xmod.ent.set(id, "health", v)` |
| `get_pdata_int(id, ofs, linux)` | `xmod.mem.get_int(id, ofs, linux)` or `xmod.mc.pdata_get(id, "m_name")` |
| `cs_get_user_team / cs_set_user_team` | `xmod.player.team / set_team` |
| `cs_get_user_money / cs_set_user_money` | `xmod.player.money / set_money` |
| `give_item / fm_give_item` | `xmod.player.give_item` |
| `fm_strip_user_weapons` | `xmod.player.strip_weapons` |
| `user_kill` / `server_cmd("kick #%d", …)` | `xmod.player.kill` / `xmod.player.kick(id, reason)` |
| `get_user_flags` / `access(id, ADMIN_BAN)` | `xmod.player.access(id)` / `xmod.player.has_access(id, "d")` |
| `client_print(id, print_chat, …)` / `client_print_color` | `xmod.msg.chat(id, "{g}…")` / `xmod.msg.print(id, "chat"\|"console"\|"center", …)` |
| `client_print_color(id, sender, "^4…")` | `xmod.msg.chat(id, "^4…" [, sender])` (AMXX codes work as-is) |
| `set_hudmessage + show_hudmessage` | `xmod.msg.hud(id, text, {…})` |
| `set_dhudmessage + show_dhudmessage` | `xmod.msg.hud` or a [[Nexus]] text element |
| `message_begin / write_byte / message_end` | `xmod.msg.begin / byte / finish` |
| `menu_create / menu_additem / menu_display` | `require("menu").show(id, {…})` (or `N.menu`) |
| `show_menu` + `register_menucmd` | `xmod.msg.show_menu` + `client_command` "menuselect" — use the menu library |
| `get_cvar_string / get_pcvar_num / register_cvar / create_cvar` | `xmod.cvar.get / int / create` |
| `hook_cvar_change` | `xmod.cvar.watch` |
| `query_client_cvar` | `xmod.cvar.query_client` |
| `nvault_open / get / set / prune / touch` | `xmod.vault.open(name)` → `v:get / set / prune / touch` |
| `nvault_array` | `v:set(key, {tables})` |
| `sqlx_*` (SQL_ThreadQuery) | `xmod.query.open / exec` ([[xmod-Query]]) |
| `get_players(...)` | `xmod.player.all()` |
| `cmd_target(...)` | `U.target / U.target1` |
| `server_cmd("…")` | `xmod.exec("…")` |
| `get_mapname` / `get_timeleft` | `xmod.map()` / `U.timeleft()` |
| `emit_sound` | `xmod.sound.emit` |
| `precache_model / sound / generic` | `xmod.precache.*` inside `precache` |
| `engfunc(EngFunc_TraceLine…)` | `xmod.trace.line` |
| `create_entity / remove_entity / find_ent_by_class` | `xmod.ent.create / remove / find` |
| `register_think / register_touch` | `xmod.on("think:<class>")` / `xmod.on("touch:<class>")` (or `MC.ent.class`) |
| fakemeta `FM_Touch`, `FM_Think`, `FM_EmitSound`, `FM_CmdStart`, `FM_AddToFullPack` | events `touch`, `think`, `emit_sound`, `cmd_start`, `add_to_full_pack` |
| `register_dictionary` / `%L` | `require("translator").load(name)` / `tr(id, "KEY")` |
| `log_amx` / `log_to_file` | `xmod.log` / `require("metalog")` / `U.log(file, text)` |
| `callfunc_begin` / natives between plugins | `xmod.export` / `xmod.call` |
| `CreateMultiForward` / `ExecuteForward` | `xmod.emit("my_event", …)` / `xmod.on("my_event", fn)` |
| Orpheu / Okapi | [[Codex]] |

## A full port: "HP for kills"

**Pawn**
```pawn
#include <amxmodx>
#include <fun>
new g_hp
public plugin_init() {
    register_plugin("HP for kills", "1.0", "me")
    g_hp = register_cvar("hpk_amount", "15")
    register_event("DeathMsg", "on_death", "a")
}
public on_death() {
    new killer = read_data(1), victim = read_data(2)
    if (killer == victim || !is_user_alive(killer)) return
    new hp = min(get_user_health(killer) + get_pcvar_num(g_hp), 100)
    set_user_health(killer, hp)
    client_print(killer, print_chat, "+%d HP", get_pcvar_num(g_hp))
}
```

**Lua (xmod)**
```lua
xmod.register("HP for kills", "1.0", "me")
xmod.cvar.create("hpk_amount", "15")

xmod.on("message:DeathMsg", function(_, _, _, a)
  local killer, victim = a[1], a[2]
  if killer == victim or killer < 1 or not xmod.player.connected(killer) or not xmod.player.alive(killer) then return end
  local add = xmod.cvar.int("hpk_amount")
  xmod.player.set_health(killer, math.min(xmod.player.health(killer) + add, 100))
  xmod.msg.chat(killer, "{g}+" .. add .. " HP")
end)
```

## Things that work differently

- **No compile step**; `xmod reload` reloads everything.
- **Errors don't stop the server**: a broken handler is logged with its source line; after 25 errors the plugin is disabled.
- **Each plugin is sandboxed**; to share data use `xmod.export`/`xmod.call`, custom events or a library.
- **Timers survive map changes** (AMXX tasks are removed on map change unless flagged).
- **Message hooks can't edit values** — block and resend.
- **`message:*` handlers may send messages** (xmod replays the original afterwards) — no "message in progress" crashes.
- **Bots count as players** for every API.
- **`add_to_full_pack`** must be registered at the plugin's top level while the server starts.
