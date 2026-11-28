# User Message Hooks (`message:<Name>`)

Every network user message the game sends (DeathMsg, TextMsg, Money, CurWeapon, StatusIcon, TeamInfo, ScoreInfo, …) can be
observed and blocked.

```lua
xmod.on("message:<Name>", function(name, dest, ent, args) ... end)
```

| arg | |
|---|---|
| `name` | message name (`"DeathMsg"`) |
| `dest` | destination (`xmod.msg.BROADCAST`, `ONE`, …) |
| `ent` | receiver entity for `ONE` messages (0 otherwise) |
| `args` | table of every written value **in order** (numbers / strings) |

Return `true` to **block** the message. Values cannot be modified — block it and send your own version with
[[xmod.msg.begin|API-Messages]] if you need different values.

SVC (engine) messages: `message:svc:<n>`, e.g. `message:svc:30` = intermission.

## Why it is safe

GoldSrc allows only one open message. xmod captures a message that has listeners, runs your handlers while **no** message is
open, then replays it (or drops it). Inside the handler you can send chat, HUD, kill players, give items — anything.

## Common messages (CS 1.6)

| message | args |
|---|---|
| `DeathMsg` | killer, victim, headshot (0/1), weapon (`"ak47"`, `"knife"`, `"grenade"` …) |
| `TextMsg` | dest type, `"#Key"` text, params… (e.g. `"#Terrorists_Win"`, `"#Game_will_restart_in"`) |
| `SendAudio` | sender, `"%!MRAD_terwin"` / `"%!MRAD_ctwin"` …, pitch |
| `Money` | amount, flag |
| `CurWeapon` | active (1), weapon id, clip |
| `Health` / `Battery` | value |
| `ScoreInfo` | id, frags, deaths, class, team |
| `TeamInfo` | id, `"TERRORIST"` / `"CT"` / `"SPECTATOR"` / `"UNASSIGNED"` |
| `TeamScore` | `"TERRORIST"` / `"CT"`, score |
| `StatusIcon` | status, sprite name, r, g, b |
| `HLTV` | 0, 0 at the start of a new round (AMXX `register_event("HLTV", …, "a", "1=0", "2=0")`) |
| `ResetHUD` | – (player spawned / HUD reset) |
| `BarTime` | seconds |
| `SayText` | sender, format, … |
| `HostagePos`, `HostageK` | hostage radar |

## Examples

```lua
-- 1) kill counter
xmod.on("message:DeathMsg", function(_, _, _, a)
  local killer, victim, hs, weapon = a[1], a[2], a[3], a[4]
  if killer >= 1 and killer ~= victim and xmod.player.connected(killer) and hs == 1 then
    xmod.msg.chat(killer, "{g}Headshot!")
  end
end)

-- 2) round winner from TextMsg
xmod.on("message:TextMsg", function(_, _, _, a)
  if a[2] == "#Terrorists_Win" then xmod.emit("my_round_won", 1)
  elseif a[2] == "#CTs_Win" then xmod.emit("my_round_won", 2) end
end)

-- 3) new round (HLTV 0 0)
xmod.on("message:HLTV", function(_, _, _, a)
  if a[1] == 0 and a[2] == 0 then print("new round") end
end)

-- 4) hide "Fire in the hole!" radio messages
xmod.on("message:TextMsg", function(_, _, _, a)
  if a[3] == "#Fire_in_the_hole" then return true end
end)
```

With ReGameDLL many of these moments have hookchains, which are more precise (e.g. `reapi:RoundEnd`,
`reapi:CSGameRules_RestartRound`) — see [[ReAPI hooks|Hooks-ReAPI]]. ModCreator gives ready round events: `MC.round.on("new" | "start" | "end")`.

To drop a message unconditionally: `xmod.msg.block("Name", true)`.
