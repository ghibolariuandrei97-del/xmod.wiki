# API — Commands (`xmod.cmd.*`)

| function | |
|---|---|
| `xmod.cmd.client(name, flags, fn(id, args) [, desc])` | client console command |
| `xmod.cmd.say(trigger, flags, fn(id, args) [, desc])` | chat command (say and say_team) |
| `xmod.cmd.server(name, fn(args) [, desc])` | server console / rcon command |

- `flags` = access letters required (`""` = everyone; `"d"` = ban access, …). Players without access get a message.
- `xmod.cmd.say` matches the **first word** of the chat line, case-insensitively (`"/menu"`, `"nextmap"`, `"rtv"`); `args` = the words after it.
- `desc` appears in `xmod cmds` and help lists.

## The `args` table

| field | |
|---|---|
| `args[1] … args[n]` | the arguments (quotes respected) |
| `args.n` | how many |
| `args.text` | the raw rest of the line |

## Return values

A command handler **consumes** the command unless it returns `false`. For a say command, `return false` lets the text also
appear as normal chat.

```lua
xmod.cmd.say("/rs", "", function(id)
  xmod.player.set_frags(id, 0)
  xmod.msg.chat(id, "{g}Score reset")
end, "reset your score")

xmod.cmd.say("rtv", "", function(id)
  start_rtv(id)
  return false                       -- "rtv" is still shown in chat
end)

xmod.cmd.client("myp_menu", "", function(id, args) open_menu(id) end, "open the menu")

xmod.cmd.server("myp_reload", function(args)
  reload_config()
  xmod.server_print("[myp] reloaded")
end, "reload myp config")

xmod.cmd.client("myp_give", "m", function(id, args)
  local what = args[1]
  if not what then return xmod.msg.print(id, "console", "usage: myp_give <weapon>") end
  xmod.player.give_item(id, "weapon_" .. what)
end, "<weapon> - give yourself a weapon")
```

## One handler for client + server console (`util`)

```lua
local U = require("util")
U.cmd("heal", "m", function(id, args)              -- registers xmod_heal AND amx_heal, client + server
  local list, err = U.target(id, args[1], { multi = true, alive = true })
  if not list then return U.reply(id, err) end      -- reply goes to the player's console or the server console
  for _, t in ipairs(list) do xmod.player.set_health(t, 100) end
  U.activity(id, "healed " .. #list .. " player(s)")
end, "<target|@group> - heal players")
```
`id == 0` when the command comes from the server console / rcon. Targets: name part, `#userid`, `STEAM_…`, and with
`multi = true` the groups `@all @t @ct @spec @alive @dead @bots @me`. See [[Libraries]] → util.

## Intercepting any client command

```lua
xmod.on("client_command", function(id, cmd, args)
  if cmd == "jointeam" and args == "1" and too_many_t() then
    xmod.msg.print(id, "center", "Terrorists are full")
    return true                      -- block it
  end
end)
```
`chat` (event) sees say / say_team text before the game processes it.

## Command equivalents

| AMXX | xmod |
|---|---|
| `register_clcmd("say /x", …)` | `xmod.cmd.say("/x", …)` |
| `register_clcmd("x", "fn", ADMIN_KICK)` | `xmod.cmd.client("x", "c", fn)` |
| `register_concmd` | `U.cmd("x", "c", fn)` |
| `register_srvcmd` | `xmod.cmd.server` |
| `read_argv(1, buf)` / `read_args` / `read_argc` | `args[1]` / `args.text` / `args.n` |
