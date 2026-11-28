# API — Messages (`xmod.msg.*`)

In every high-level function `id = 0` means **all in-game human players** (bots are skipped).

## Coloured chat — `chat(id | 0, text [, sender_id])`

Max ~186 bytes (longer text is cut). Colour codes in any style, mixed freely:

| colour | codes |
|---|---|
| default (yellow) | `{y}` `{n}` `{default}` `^1` `!y` |
| team colour | `{t}` `{team}` `^3` `!t` |
| green | `{g}` `{green}` `^4` `!g` |
| force red / blue / grey as the team colour of this message (one per message) | `{red}` `{blue}` `{grey}` |

`sender_id`: whose team colour `{t}` uses (default: the receiver's own).

```lua
xmod.msg.chat(0, "{g}[Server] {y}Welcome to {t}de_dust2{y}!")
xmod.msg.chat(id, "^4[Shop] ^1You bought an ^3AK-47")      -- AMXX codes work as-is
xmod.msg.chat(0, "{red}This is red: {t}text", 0)
```

## Console / center / chat print — `print(id | 0, where, text)`
`where` = `"console"`, `"center"` or `"chat"` (plain).
```lua
xmod.msg.print(id, "center", "Round starts in 5 seconds")
xmod.msg.print(id, "console", "Your stats: ...")
```

## HUD — `hud(id | 0, text, opts)`

| opt | default | |
|---|---|---|
| `r, g, b` | 0, 255, 0 | colour |
| `x, y` | -1, 0.35 | position (fraction of the screen; `-1` = centred) |
| `hold` | 4 | seconds |
| `fadein`, `fadeout` | 0.2, 0.5 | seconds |
| `channel` | 1 | 1–4; a new message on the same channel replaces the old one |
| `effect` | 0 | 0 fade, 1 flicker, 2 typewriter |

```lua
xmod.msg.hud(0, "BOMB PLANTED", { r = 255, g = 40, b = 40, y = 0.25, hold = 3, channel = 2 })
xmod.msg.hud(id, "HP: 100\nArmor: 50", { x = 0.02, y = 0.85, hold = 1.1, channel = 4 })
```
Text is UTF-8 safe; `\n` = new line. For rich, persistent HUDs (bars, images, any size) see [[Nexus]].

## Screen effects

| function | |
|---|---|
| `fade(id \| 0, seconds, hold, flags, r, g, b, a)` | ScreenFade (flags: 0 fade in, 1 fade out, 4 stay faded…) |
| `shake(id \| 0, amplitude, seconds, frequency)` | ScreenShake |

```lua
xmod.msg.fade(id, 1.0, 0.5, 0, 255, 0, 0, 120)     -- red flash
xmod.msg.shake(0, 8, 2, 10)                         -- everyone's screen shakes
```

## Classic menus — `show_menu(id, keys, seconds, text)`
Raw VGUI-style menu text with `\y \r \w \d` colour codes, auto-chunked. `keys` is a bitmask (bit 0 = key 1 … bit 9 = key 0),
`seconds = -1` = until closed. Selections arrive as the client command `menuselect N`.
**Use the [[menu library|Libraries]] instead** — it does paging and callbacks for you:
```lua
require("menu").show(id, { title = "Weapons", items = { { "AK-47", "ak47" }, { "M4A1", "m4a1" } },
  on_select = function(pid, label, value) xmod.player.give_item(pid, "weapon_" .. value) end })
```

## Blocking messages — `block(name, true | false)`
Drops a user message completely for everyone:
```lua
xmod.msg.block("HostagePos", true)     -- hide hostage radar dots
xmod.msg.block("Money", true)          -- careful: the client HUD won't update money anymore
```
To block **conditionally**, use a `message:<Name>` handler that returns `true` ([[Hooks-Messages]]).

## Low level messages

```lua
xmod.msg.begin(dest, name_or_id [, x, y, z [, ent]])
xmod.msg.byte(v)  xmod.msg.char(v)  xmod.msg.short(v)  xmod.msg.long(v)
xmod.msg.angle(v) xmod.msg.coord(v) xmod.msg.string(s) xmod.msg.entity(e)
xmod.msg.finish()
```
`dest` constants: `xmod.msg.BROADCAST` (0), `ONE` (1), `ALL` (2), `INIT` (3), `PVS` (4), `PAS` (5), `ONE_UNRELIABLE` (8). `xmod.msg.TEMPENTITY` (23)
is the SVC id of temp entities. `ent` = the receiver for `ONE` / `ONE_UNRELIABLE`. The message is buffered and sent atomically at
`finish()`; a script error in between discards it.

```lua
-- TE_BEAMPOINTS between two points, for everyone
local function beam(x1, y1, z1, x2, y2, z2, sprite)
  xmod.msg.begin(xmod.msg.BROADCAST, xmod.msg.TEMPENTITY)
  xmod.msg.byte(0)                                          -- TE_BEAMPOINTS
  xmod.msg.coord(x1) xmod.msg.coord(y1) xmod.msg.coord(z1)
  xmod.msg.coord(x2) xmod.msg.coord(y2) xmod.msg.coord(z2)
  xmod.msg.short(sprite)                                    -- index from xmod.precache.model("sprites/laserbeam.spr")
  xmod.msg.byte(0) xmod.msg.byte(10) xmod.msg.byte(10)      -- start frame, framerate, life
  xmod.msg.byte(20) xmod.msg.byte(0)                        -- width, noise
  xmod.msg.byte(255) xmod.msg.byte(0) xmod.msg.byte(0)      -- r g b
  xmod.msg.byte(200) xmod.msg.byte(0)                       -- brightness, speed
  xmod.msg.finish()
end

-- a user message by name, to one player
xmod.msg.begin(xmod.msg.ONE, "StatusIcon", nil, nil, nil, id)
xmod.msg.byte(1) xmod.msg.string("c4") xmod.msg.byte(0) xmod.msg.byte(160) xmod.msg.byte(0)
xmod.msg.finish()
```
(ModCreator wraps the common temp entities: `MC.fx.beam`, `MC.fx.explosion`, `MC.fx.ring`… — [[ModCreator Tools|ModCreator-Native-API]].)
