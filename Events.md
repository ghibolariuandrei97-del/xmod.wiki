# Events

Everything in xmod is an event on one bus: engine and game DLL callbacks, user messages, Ham virtual hooks, ReGameDLL
hookchains, extension events, and your own custom events.

## The event bus API

| function | |
|---|---|
| `xmod.on(event, fn [, priority = 0])` | register a handler. **Higher priority runs first.** |
| `xmod.off(event, fn)` | remove it (pass the same function value) |
| `xmod.emit(event, ...)` → `nil \| true \| false` | fire an event yourself (custom events: any other name works) |

### Return values of a handler

| return | meaning |
|---|---|
| nothing / `nil` | pass — the next handler runs, then the default action |
| `true` | **consume / block** — stops other handlers and the default action where the event supports it (chat, client_command, touch, emit_sound, message:*, add_to_full_pack…) |
| `false, "reason"` | **reject** (`client_connect`: the player is refused with that reason) |
| `xmod.HC_SUPERCEDE, value` | native hooks (Ham / ReAPI / Codex): skip the original and return `value` |
| `xmod.HC_BREAK` | native hooks: stop other plugins' handlers, the original still runs |
| `xmod.HC_CONTINUE` (0) | same as nothing |

```lua
xmod.on("chat", function(id, text, team_only)
  if text:lower():find("badword") then
    xmod.msg.chat(id, "{g}No swearing!")
    return true                        -- the message is not shown
  end
end, 10)                               -- priority 10: before normal handlers
```

## Server / map events

| event | args | notes |
|---|---|---|
| `precache` | – | once per map; the **only** place `xmod.precache.*` works |
| `init` | maxplayers | map loaded (also after `xmod reload`) |
| `config` | – | after `xmod.cfg` was executed — **read cvars here** (also after `xmod reload`) |
| `map_end` | – | ServerDeactivate |
| `shutdown` | – | xmod unloads |
| `frame` | – | every server frame (**hot**) |

## Client events

| event | args | notes |
|---|---|---|
| `client_connect` | id, name, ip | return `false, "reason"` to reject |
| `client_putinserver` | id | player fully in game |
| `client_disconnect` | id | |
| `client_infochanged` | id, oldname, newname | name / setinfo change |
| `client_command` | id, cmd, args | every client console command (`say`, `menuselect`, `jointeam` …); `true` blocks |
| `chat` | id, text, team_only | before say / say_team is processed; `true` blocks the message |
| `prethink` / `postthink` | id | per player per frame (**hot**) |
| `cmd_start` | id, buttons, impulse, forwardmove, sidemove, upmove | use `xmod.IN_*` masks (**hot**) |

```lua
xmod.on("client_connect", function(id, name, ip)
  if name:find("http") then return false, "No advertising in names" end
end)

xmod.on("cmd_start", function(id, buttons)
  if buttons & xmod.IN_USE ~= 0 then
    -- the player is holding E
  end
end)
```

## Entity events

| event | args | notes |
|---|---|---|
| `touch` / `touch:<classname>` | ent, other | `true` blocks the touch |
| `think` / `think:<classname>` | ent | **hot** — prefer the classname form |
| `spawn` | ent, classname | an entity was spawned (post) |
| `emit_sound` | ent, channel, sample, volume, attn, flags, pitch | `true` blocks the sound |
| `add_to_full_pack` | ent, host, is_player (0/1) | **the hottest hook** (every entity × every client × every frame). Return `true` = hide `ent` from client `host`. Must be registered at plugin top level while the server starts (restart after adding it) |
| `add_to_full_pack:post` | ent, host, is_player, ret | only entities that were sent; `xmod.fullpack.set_render/set_effects/set_origin` change what that client sees; `true` hides |

```lua
xmod.on("touch:weaponbox", function(box, toucher)
  if toucher >= 1 and toucher <= xmod.maxplayers() and xmod.player.team(toucher) == 1 then
    return true                        -- Terrorists cannot pick up dropped weapons
  end
end)

xmod.on("emit_sound", function(ent, chan, sample)
  if sample:find("player/pl_step") then return true end   -- silent footsteps (server side)
end)
```
See [[Fullpack & Performance|API-Fullpack-Performance]] for `add_to_full_pack`.

## User message events

`message:<Name>` — args `name, dest, ent, args` where `args` is the table of written values in order. Return `true` to block.
SVC messages: `message:svc:<n>` (e.g. `message:svc:30` = intermission). Full page: [[User message hooks|Hooks-Messages]].

```lua
xmod.on("message:DeathMsg", function(_, _, _, a)   -- {killer, victim, headshot, weapon}
  print(a[1] .. " killed " .. a[2] .. " with " .. a[4])
end)
```

## Native hook events

| event | page |
|---|---|
| `ham:<function>:<classname>` / `…:post` | [[Ham hooks|Hooks-Ham]] |
| `reapi:<Hook>` / `…:post` | [[ReAPI hooks|Hooks-ReAPI]] (ReGameDLL) |
| `codex:<name>` / `…:post` | [[Codex Hooks|Codex-Hooks]] |

Pre-hook args = `(this_ent, args…)`; post-hook args = `(this_ent, args…, return_value)`.
`xmod.hook.set_arg(n, value)` changes numeric argument `n` (1-based, **not counting `this`**) before the original runs.

## Library and extension events

| event | args | from |
|---|---|---|
| `nexus_ready` | id, info | [[Nexus]] — client finished the handshake (also after every map change) |
| `nexus_lost` | id | Nexus |
| `nexus_key` | id, keynum, down | Nexus (only subscribed keys) |
| `nexus_click` | id, elem_id, button | Nexus |
| `nexus_data` | id, channel, data | Nexus client plugins |
| `nexus_url` | id, request, result | Nexus (the library turns it into the `open_url` callback) |
| `lang_changed` | id, old, new | [[translator|Library-translator]] |
| `mc:round_new` / `mc:round_start` / `mc:round_end` | … | [[ModCreator]] |
| `mc:npc_spawned`, `mc:npc_killed`, `mc:npc_path_done`, `mc:npc_goal_reached` | ent, name, … | ModCreator NPCs |
| `mc:team_change`, `mc:team_score` | … | ModCreator teams |
| `mc:objective_progress`, `mc:objective_complete`, `mc:objective_captured`, `mc:objective_collect` | … | ModCreator objectives |
| `mc:weapon_given` | id, key, wpn | ModCreator weapons |
| `bot_arrived`, `bot_stuck`, `bot_nav_done` | … | [[xbots]] extension |
| `xbots_added`, `xbots_removed`, `xbots_spawn`, `xbots_kill`, `xbots_death`, `xbots_order`, `xbots_think`, `xbots_target`, `xbots_chat` | … | xbots brain |

## Custom events

Any name that is not built in is a custom event:

```lua
-- shop.lua
xmod.emit("shop_bought", id, "ak47", 2700)

-- stats.lua
xmod.on("shop_bought", function(id, item, price) ... end)
```
`xmod.emit` returns `true` if a handler consumed it, `false` if one rejected it, `nil` otherwise.

## Performance of hot events

A hooked Lua call costs roughly 0.1–0.6 µs plus your code. Per-frame and per-entity hooks multiply that by players × entities ×
frames. **Rule: decide in Lua at low frequency (timers, events), apply natively.** Examples: use `think:<classname>` not `think`,
`touch:<classname>` not `touch`, and the native fullpack hide table instead of an `add_to_full_pack` Lua handler.
