# NexusScript — Lua on the Player's PC (Nexus 3.0)

**NexusScript** is the big new feature of **Nexus 3.0** (xmod **0.4.5**). Your server plugin can send **Lua scripts that run on the
player's own PC**, every frame, in a strict sandbox. They draw HUDs and real windows, draw in the 3D world, move the camera, read keys
and the mouse, play sounds, spawn particles and lights, and save small amounts of data on the player's PC. They talk to your server
plugin with small messages.

Think of it like Garry's Mod: the client draws and reacts instantly, the server decides. Unlike Garry's Mod, the sandbox is strict by
design, and every player can switch it off.

```
 server plugin (xmod, Lua)                          player's PC (Nexus 3 client.dll, Lua sandbox)
 ───────────────────────────                        ─────────────────────────────────────────────
 N.lua.lib("ui")                           ──────►   downloaded once (compressed, hash-checked, cached)
 N.lua.file("hud", "myplugin/hud.lua")     ──────►   runs: nx.on("draw", ...) every frame
 N.lua.send(id, "stats", { hp = 87 })      ──────►   nx.receive("stats", function(v) ... end)
 N.lua.on("buy", function(id, v) ... end)  ◄──────   nx.send("buy", "ak47")
```

Pages: [[Nexus]] (concepts, install) · [[Nexus API Reference|Nexus-API]] (the classic `N.*` elements) · **this page** (NexusScript) · [[Nexus Examples|Nexus-Examples]]

---

## Contents
1. [Classic Nexus or NexusScript?](#classic-nexus-or-nexusscript)
2. [Install and requirements](#install-and-requirements)
3. [Quick start: your first client script](#quick-start-your-first-client-script)
4. [How it works](#how-it-works)
5. [Server API (`N.lua.*`)](#server-api-nlua)
6. [Client API](#client-api)
7. [The `ui` library](#the-ui-library)
8. [Tutorial: a shop window](#tutorial-a-shop-window)
9. [Patterns and best practices](#patterns-and-best-practices)
10. [Safety, sandbox and limits](#safety-sandbox-and-limits)
11. [Player controls](#player-controls)
12. [Debugging](#debugging)
13. [The demo plugin](#the-demo-plugin)
14. [FAQ](#faq)
15. [Test status (honest)](#test-status-honest)

---

## Classic Nexus or NexusScript?

Both are in Nexus 3 and you can mix them in one plugin.

| | Classic Nexus (`N.text`, `N.rect`, `N.menu`, …) | NexusScript (`N.lua.*`) |
|---|---|---|
| Where the logic runs | server; the client keeps the elements you created | client: your Lua runs every frame on the player's PC |
| Network | one message per change | the script once, then only your own messages |
| Good for | simple HUD lines, toasts, menus, labels, effects | anything animated or interactive: windows, inventories, radars, minimaps, custom scoreboards, damage numbers, cooldown rings |
| Works with `nexus_lua 0` | yes | no (the player refused scripts) |
| Learning curve | very low | you write two small programs (server + client) |

**Rule of thumb:** if it changes every frame or reacts to the mouse/keys instantly, use NexusScript. If it changes now and then, the
classic elements are simpler. For anything **important** (round info, errors, admin messages), keep a fallback that works without
Nexus (chat, HUD message, classic menu).

---

## Install and requirements

**Server:** xmod **0.4.5** or newer. Nexus is built in; nothing else to install. Copy the whole `addons/xmod/` folder, **including the
new `addons/xmod/client/` folder** (client scripts and the `ui` library live there).

```
addons/xmod/
├── client/                 ← NEW: files under here can be sent to players
│   ├── lib/ui.lua          ← the window/widget library   (N.lua.lib("ui"))
│   └── examples/           ← hud.lua, radar.lua, shop.lua (used by the demo)
├── lib/nexus.lua           ← require("nexus"), now with N.lua.*
└── plugins/nexus/nexus_lua_demo.lua   ← the demo (commented out in plugins.ini)
```

**Players:** the **Nexus 3** `client.dll` (Windows) / `client.so` (Linux) from the xmod 0.4.5 package, `client/cstrike/cl_dlls/`.
Installation is the same as before (see [[Nexus]] → *Install*): rename the game's `client.dll` to `client_orig.dll` and put the Nexus
one next to it. **Players with the Nexus 2 client must replace it.** Old clients still get the classic features; they just do not
receive scripts.

Check in the player's console:
```
nexus_info        → Nexus 3.0.0 ...
nexus_lua_list    → "Nexus client Lua: on, running, memory ... KB" + every script of this server and its state
```

---

## Quick start: your first client script

Two files. The server plugin:

```lua
-- addons/xmod/plugins/hello_lua.lua   (add "hello_lua.lua" to configs/plugins.ini)
xmod.register("Hello NexusScript", "1.0", "me")
local N = require("nexus")

N.lua.file("hello", "hello/hello.lua")          -- sends addons/xmod/client/hello/hello.lua to every Lua client

-- when the script has started on a player's PC, send it a value
N.lua.on_status(function(id, script, ok, err)
  if script ~= "hello" then return end
  if ok then N.lua.send(id, "welcome", { name = xmod.player.name(id), players = #xmod.player.all() })
  else xmod.log("hello.lua failed for " .. xmod.player.name(id) .. ": " .. tostring(err)) end
end)

-- the client can talk back
N.lua.on("clicked", function(id, times)
  xmod.msg.chat(id, "{g}[hello] {y}you clicked " .. tostring(times) .. " times")
end)
```

The client script:

```lua
-- addons/xmod/client/hello/hello.lua   (runs on the player's PC)
local text, clicks = "Connecting...", 0

nx.receive("welcome", function(v)
  text = "Welcome, " .. v.name .. "! (" .. v.players .. " players online)"
end)

nx.on("key", function(key, down)
  if down and key == input.keynum("F5") then
    clicks = clicks + 1
    nx.send("clicked", clicks)
    return true                                  -- swallow F5: the game does not see it
  end
end)

nx.on("draw", function(w, h)
  local pulse = 0.5 + 0.5 * math.sin(nx.time() * 3)
  draw.rounded(w / 2 - 220, 30, 440, 50, 12, { 10, 14, 24, 190 })
  draw.text(w / 2, 55, text, { size = 22, align = "center", valign = "middle", shadow = true,
    color = { 255, 200 + 55 * pulse, 60, 255 } })
  draw.text(w / 2, 90, "press F5", { size = 14, align = "center", color = { 255, 255, 255, 140 } })
end)
```

Restart the map (or `xmod reload`). Every player with the Nexus 3 client sees a pulsing banner; F5 sends a message to the server.

---

## How it works

1. **Detection.** When a player joins, Nexus does its normal handshake. The client reports its capabilities; Nexus 3 clients with
   `nexus_lua 1` report "Lua".
2. **Offer.** The server offers every registered script: name, size and a hash. The client answers `have` (it still has that exact
   script from an earlier connection: no download) or `need`.
3. **Download.** Scripts are compressed (LZSS), sent in small pieces paced so the reliable channel never overflows, and checked
   against the hash. Limits: 512 KB per script, 2 MB in total, 64 scripts per server.
4. **Start.** Scripts start **in the order the server added them**, each in its own environment. A script may `return` a value;
   other scripts get it with `nx.require("name")`. Every start reports back: `N.lua.on_status(id, script, ok, err)`.
5. **Running.** Your handlers run on events: `frame`, `draw`, `draw3d`, `key`, `mouse`, `char`, `resize`, and messages from the server.
6. **Messages.** `N.lua.send` → `nx.receive` and `nx.send` → `N.lua.on`. Values are typed (nil, booleans, integers, floats,
   strings, nested tables) and arrive exactly as sent.
7. **Map change / disconnect.** The client throws away the Lua state. On the next map the scripts are offered again; unchanged
   ones are answered with `have` from the client's cache, so nothing is downloaded again.
8. **`xmod reload`.** Changed scripts are sent again; scripts no plugin adds any more are unloaded on every client.

Each server gets its **own** Lua state, its own storage file, and nothing from other servers.

---

## Server API (`N.lua.*`)

`local N = require("nexus")`

| Function | Returns | What it does |
|---|---|---|
| `N.lua.available()` | bool | this xmod build supports client Lua (Nexus 3) |
| `N.lua.add(name, source)` | slot | registers a script from a string. Sent to every Lua client now and to everyone who joins later. |
| `N.lua.file(name, path)` | slot | the same, from `addons/xmod/client/<path>`. Paths cannot contain `..` or start with `/`. |
| `N.lua.lib(name)` | slot | a library shipped with xmod: `addons/xmod/client/lib/<name>.lua`. Currently: `ui`. Adding it twice is harmless. |
| `N.lua.remove(name)` | bool | unloads the script on every client |
| `N.lua.list()` | table | `{ {name=, slot=, hash=, size=, packed=}, ... }` |
| `N.lua.send(id, name, value)` | count | sends `value` to one player (`id`) or to every Lua client (`0`). Returns how many players it reached. |
| `N.lua.on(name, fn)` | — | `fn(id, value)` runs when a client calls `nx.send(name, value)` |
| `N.lua.on_status(fn)` | — | `fn(id, script, ok, err)` when a script started (`ok = true`) or failed (`err` = the Lua error text) on a client |
| `N.lua.has(id)` | bool | this player runs client Lua right now |
| `N.lua.status(id)` | table | `{ enabled = bool, scripts = { name = "ok" \| "loading" \| "error: ..." } }` |

**Names:** `[a-zA-Z0-9_./-]`, max 31 characters (scripts and messages).

**`add` rules:**
- **Text only.** Precompiled bytecode is refused. The server checks the syntax before accepting the script: a syntax error is an
  error in *your plugin*, with the line number, before any player gets it.
- Adding the **same source again** keeps the slot and causes no download.
- Adding **different source under the same name** unloads the old version on every client and sends the new one.
- **Order matters.** Add libraries first: `N.lua.lib("ui")` before `N.lua.file("shop", ...)` if the shop calls `nx.require("ui")`.

**Message values:** nil, booleans, numbers (integers stay integers), strings (binary-safe), tables (nested up to 16 levels, up to
20 000 items). Functions, userdata and cycles are refused. Size: max **16 KB** per message from the server, **2 KB** from the client.

**Events** (if you prefer `xmod.on` over the `N.lua.on*` helpers):
```lua
xmod.on("nexus_lua_msg", function(id, name, value) end)
xmod.on("nexus_lua_status", function(id, script, ok, err) end)
```

**Raw API** (what `N.lua.*` uses): `xmod.nexus.lua_add`, `lua_remove`, `lua_list`, `lua_send`, `lua_status`.

**Server console:** `nexus` lists every player's Nexus state, how many client scripts run / load / failed for each player, and the
registered scripts.

---

## Client API

Inside a client script these globals exist: `nx`, `draw`, `draw3d`, `view`, `ent`, `input`, `sound`, `fx`, `storage`, plus the safe
part of the Lua 5.4 standard library.

### Standard library

| Available | Not available |
|---|---|
| `string` (no `string.dump`), `table`, `math`, `utf8`, `coroutine` | `io`, `debug`, `package`, `require`, `dofile`, `loadfile`, `warn` |
| `os.time`, `os.clock`, `os.date`, `os.difftime` | the rest of `os` (`execute`, `remove`, `getenv`, `exit`, …) |
| `load` (text only, runs in your script's environment) | loading bytecode |
| `pcall`, `error`, `select`, `pairs`, `ipairs`, `type`, `tostring`, `tonumber`, `setmetatable` (no `__gc`), `rawget`, … | changing the string metatable |

Each script has **its own global variables** (writing `x = 1` in one script does not change another script's `x`). Use
`return` + `nx.require` to share code.

### `nx` — core

| | |
|---|---|
| `nx.on(event, fn)` / `nx.off(event, fn)` | subscribe / unsubscribe (events below) |
| `nx.receive(name, fn)` | `fn(value)` for messages from `N.lua.send` |
| `nx.send(name, value)` → bool | to the server (`N.lua.on`). Max 2 KB encoded; **20 messages and 4 KB per second**. Returns `false` when the rate limit refused it (nothing was sent). |
| `nx.timer(seconds, fn)` → id | run once later |
| `nx.every(seconds, fn)` → id | run repeatedly (min 0.01 s) |
| `nx.cancel(id)` | stop a timer (max 512 timers) |
| `nx.require(name)` | the value another script of this server returned (it must have been added earlier) |
| `nx.print(...)` | prints to the player's console, prefixed with the script name (rate-limited) |
| `nx.time()` | seconds, high resolution |
| `nx.frametime()` | duration of the last frame |
| `nx.screen()` → w, h, unit | screen size in pixels and the player's `nexus_scale` |
| `nx.gl()` | `true` with OpenGL; `false` in software mode (only rectangles and text are drawn) |
| `nx.mem()` → used KB, limit KB | Lua memory of this server's scripts |
| `nx.script()` | name of the running script |
| `nx.version` | client version string, e.g. `"3.0.0"` |

### Events

| Event | Arguments | Notes |
|---|---|---|
| `frame` | `dt` | every frame, before drawing: update state, animations |
| `draw` | `w, h` | every frame: the only place where `draw.*` works |
| `draw3d` | — | while the world is rendered: the only place where `draw3d.*` works |
| `resize` | `w, h` | the resolution changed |
| `key` | `key, down, binding` | every key press/release. **Return `true` to swallow it** (the game does not see it). ESC and the console key can never be swallowed. |
| `char` | `ch` | typed characters, only while `input.text(true)` |
| `mouse` | `button, down, x, y` | only while the cursor is shown |
| `unload` | — | the server removed or replaced this script (`N.lua.remove`, new source, `xmod reload`). On map change / disconnect the whole Lua state is simply dropped. |
| `net:<name>` | `value` | what `nx.receive(name, fn)` subscribes to |

### `draw` — 2D (only inside `nx.on("draw")`)

**Colours** can be `{r, g, b}` or `{r, g, b, a}` (0–255), `0xRRGGBBAA`, `"#rrggbb"`, `"#rrggbbaa"`, or a name:
`white black red green blue yellow orange cyan magenta gray grey gold ct t spec`.

```lua
draw.rect(x, y, w, h, colour)
draw.outline(x, y, w, h, colour [, thickness])
draw.gradient(x, y, w, h, colour1, colour2 [, horizontal])      -- vertical by default
draw.rounded(x, y, w, h, radius, colour)
draw.circle(x, y, r, colour [, { fill = true, width = 1, segments = 32, from = 0, to = 360 }])   -- arcs with from/to
draw.line(x1, y1, x2, y2, colour [, width])
draw.poly({ x1, y1, x2, y2, x3, y3, ... }, colour)               -- convex polygon
draw.triangles({ x, y, x, y, x, y, ... }, colour | { colour_per_vertex, ... })
draw.text(x, y, text [, { size, color, align = "left"|"center"|"right", valign = "top"|"middle"|"bottom",
                          shadow, outline, markup, wrap = width }])  → w, h
draw.text_size(text [, size [, markup]])  → w, h                  -- usable anywhere
draw.image(path, x, y [, w, h [, { color, angle, u0, v0, u1, v1, additive }]])
draw.image_size(path)  → w, h
draw.clip(x, y, w, h)   ...   draw.unclip()                       -- scissor
```

- Text supports UTF-8 (ă î ș ț, Cyrillic, …). With `markup = true`, `^1`…`^9` switch colours like in classic Nexus.
- Images are `.png` / `.tga` paths in the game folder (for example `gfx/myplugin/icon.png`). Make players download them with
  your normal precache / resource list.
- Coordinates are screen pixels. Multiply by `unit` from `nx.screen()` if you want to honour the player's `nexus_scale`
  (the `ui` library does this for you).

### `draw3d` — in the world (only inside `nx.on("draw3d")`)

Points are `{x, y, z}` in world units.
```lua
draw3d.line(a, b, colour [, width])
draw3d.box(mins, maxs, colour [, { fill, xray, width }])
draw3d.circle(center, radius, colour [, { fill, xray, width, segments }])
draw3d.poly({ {x,y,z}, {x,y,z}, ... }, colour [, { xray, additive }])          -- convex, filled
```
`xray = true` draws through walls. Use it only for things the player is allowed to know (an objective, a team mate the server listed).

### `view` — camera

| | |
|---|---|
| `view.origin()` → x, y, z | eye position |
| `view.angles()` → pitch, yaw, roll | |
| `view.forward()` → x, y, z | unit vector |
| `view.fov()` | current field of view |
| `view.w2s(x, y, z)` → sx, sy | world → screen; `nil` when the point is behind the camera |
| `view.zoom(fov [, time])` | smooth zoom; `view.zoom(0)` = back to normal |
| `view.shake(amplitude, frequency, duration)` | |
| `view.punch(pitch [, yaw])` | a quick kick that decays |
| `view.sway(amplitude [, speed])` | "drunk" camera; `view.sway(0)` stops |
| `view.camera({ mode = "third"\|"fixed", dist, height, side, pos, angles, time, collide })` | third-person or fixed camera; `view.camera()` = first person |

### `ent` — entities (only what this client already has)

The client only knows entities the server already sends it (visible / nearby ones). NexusScript **cannot** see anything more.

| | |
|---|---|
| `ent.local_index()` | the player's own entity index |
| `ent.origin(i)` → x, y, z | `nil` if the entity was not in the last update |
| `ent.get(i)` | `{ index, origin, angles, model, player, sequence, frame, solid, effects }` or `nil` |
| `ent.players()` | `{ { index, name, me, spectator, ping, origin }, ... }` (`origin` only when known) |
| `ent.render(i, { hide, rendermode, renderamt, color, renderfx, scale })` | change how **this player** sees an entity; `ent.render(i)` restores |

### `input`

| | |
|---|---|
| `input.keynum("F7")` | key name → number, any case: one character (`"k"`, `"5"`), `f1`…`f12`, `space enter tab escape backspace up down left right alt ctrl shift ins del pgup pgdn home end mouse1`…`mouse5 mwheelup mwheeldown` |
| `input.down(key)` | is the key held now |
| `input.cursor(on)` | show the mouse cursor (the view stays locked while it is shown) |
| `input.mouse()` → x, y, shown | |
| `input.text(on)` | receive `char` events (for text boxes); game keys are held back meanwhile |
| `input.block({ "attack", "jump", ... } [, { "duck", ... }])` | block buttons (first list) and force some (second list: `duck walk jump attack attack2 use`). `input.block()` releases. Names: `attack attack2 jump duck move strafe use reload walk` |

### `sound`

```lua
sound.play("buttons/blip1.wav" [, volume])
sound.play3d("ambience/alien_hollow.wav", { x, y, z } | entity_index [, volume, attenuation, pitch])
sound.music("media/round_start.mp3" [, loop])     sound.music()   -- stop
```
Paths: `[a-zA-Z0-9_./-]` only, `.wav` below `sound/`, `.mp3` for music.

### `fx`

```lua
fx.particles(kind, { x, y, z } [, { to = {x,y,z}, color, size, count, life }])
--   kind: "explosion" "sparks" "teleport" "lava" "blob" "burst" "implosion" "beam" (beam needs `to`)
fx.light(id, { pos = {x,y,z} | ent = index, offset = {x,y,z}, radius, color, life })   -- dynamic light, id 1..1000
fx.light(id)                                                                         -- remove it
```

### `storage` — data on the player's PC

```lua
storage.set("best_score", 1234)
storage.set("settings", { volume = 0.6, hud = "compact" })
local best = storage.get("best_score", 0)        -- second argument = default
storage.set("settings", nil)                     -- delete
for _, k in ipairs(storage.keys()) do ... end
storage.size()                                   -- bytes used
```
- **Per server** (the file is named after a hash of the server's ip:port: `<game>/nexus/data/<hash>.nxs`). Servers cannot read each other's data.
- **64 KB per server.** `storage.set` raises an error when it would go over.
- Keys: 1–64 characters. Values: the same types as messages.
- Good for settings, window positions, best scores, "don't show again". **Not** for anything a cheater must not change (money, XP,
  items, unlocks): those live on the server.
- The player can forbid it with `nexus_lua_storage 0`.

---

## The `ui` library

A small widget toolkit written in NexusScript itself (`addons/xmod/client/lib/ui.lua`). Windows can be dragged, closed with the X button,
and brought to the front; widgets have hover effects, tooltips and a click sound; sizes follow the player's `nexus_scale`.

Server: `N.lua.lib("ui")` **before** your own scripts. Client: `local ui = nx.require("ui")`.

```lua
local ui = nx.require("ui")

local win = ui.window { title = "Settings", w = 360, h = 300 }           -- centred unless you give x, y
local hello = win:add(ui.label { x = 0, y = 0, text = "^3Hello^7 there", markup = true, font = 18 })
win:add(ui.button   { x = 0, y = 36, w = 160, text = "Save", tooltip = "saves on your PC",
                      on_click = function() storage.set("cfg", cfg); ui.toast("Saved!", { color = "green" }) end })
win:add(ui.checkbox { x = 0, y = 80, text = "Compact HUD", value = true, on_change = function(v) cfg.compact = v end })
win:add(ui.slider   { x = 0, y = 110, w = 220, min = 0, max = 100, step = 5, value = 60, format = "volume %d%%",
                      on_change = function(v) cfg.volume = v end })
win:add(ui.textbox  { x = 0, y = 145, w = 220, placeholder = "clan tag", max = 16, on_submit = function(t) nx.send("tag", t) end })
win:add(ui.list     { x = 0, y = 182, w = 320, h = 80, items = { "de_dust2", "de_inferno", "^1de_nuke" },
                      on_select = function(i, item) nx.send("vote", i) end })

nx.on("key", function(k, down) if down and k == input.keynum("F8") then ui.toggle(win); return true end end)
```

**Widgets:** `ui.window`, `ui.panel`, `ui.label`, `ui.image`, `ui.button`, `ui.checkbox`, `ui.slider`, `ui.textbox`, `ui.progress`,
`ui.list`, `ui.tabs`.

| Widget | Options (besides `x y w h visible tooltip disabled`) | Callbacks |
|---|---|---|
| `window` | `title` | `on_close(win)` |
| `panel` | `color` | — |
| `label` | `text`, `font`, `color`, `markup`, `shadow`, `align` (with `w`: wraps) | — |
| `image` | `path`, `color` | — |
| `button` | `text`, `font`, `color`, `markup` | `on_click(btn)` |
| `checkbox` | `text`, `value` | `on_change(value, cb)` |
| `slider` | `min`, `max`, `step`, `value`, `format` | `on_change(value, s)` |
| `textbox` | `value`, `placeholder`, `max` | `on_change(text)`, `on_submit(text)` (Enter) |
| `progress` | `value` (0–1), `text` | — |
| `list` | `items` (strings, markup allowed), `selected`, `row` | `on_select(index, item, list)` |
| `tabs` | `tabs = { { title = "General", panel = ui.panel { ... } }, ... }`, `current` | `on_change(index)` |

> The text-size option is **`font`**, not `size` (`size` is a method of every widget).

Change a widget by setting its field: `hello.text = "new text"`, `bar.value = 0.4`, `list.items = { ... }`, `btn.disabled = true`.

**Functions:**

| | |
|---|---|
| `ui.open(win)` / `ui.close(win)` / `ui.toggle(win)` / `ui.is_open(win)` | opening shows the cursor; closing the last window hides it |
| `ui.focus(textbox)` / `ui.focus(nil)` | keyboard focus |
| `ui.front(win)` | bring to front |
| `ui.toast(text, { color, time })` | small notification (top right, slides in, max 6) |
| `ui.tween(obj, field, to, time [, ease [, done]])` | animate any number field. Eases: `linear` `out` `inout` `back` |
| `ui.scale()` | the current scale factor |
| `ui.theme` | colours, `font`, `radius`, `pad`, `title_h`, `click_sound`, `click_volume` — change them to restyle everything |

---

## Tutorial: a shop window

The goal: F7 opens a window with a weapon list; the player picks one and clicks **Buy**; the server checks the money and gives the
weapon. This is a shortened version of the shipped demo.

**1. Server: register the scripts and send the item list.**
```lua
local N = require("nexus")
local ITEMS = { { "ak47", "AK-47", 2700, "weapon_ak47" }, { "awp", "AWP", 4750, "weapon_awp" } }
local BY_ID = {}; for _, it in ipairs(ITEMS) do BY_ID[it[1]] = it end

N.lua.lib("ui")                              -- first the library
N.lua.file("shop", "myshop/shop.lua")        -- then the script that requires it

local function list_for_client() local t = {}; for i, it in ipairs(ITEMS) do t[i] = { it[1], it[2], it[3] } end; return t end

N.lua.on_status(function(id, script, ok)
  if ok and script == "shop" then N.lua.send(id, "shop", { items = list_for_client(), money = xmod.player.money(id) }) end
end)
```

**2. Server: handle the request — and check everything.**
```lua
N.lua.on("buy", function(id, what)
  local it = type(what) == "string" and BY_ID[what]          -- never trust the type or the value
  if not it then return end
  if not xmod.player.alive(id) then return N.lua.send(id, "denied", "You must be alive") end
  local money = xmod.player.money(id)
  if money < it[3] then return N.lua.send(id, "denied", "Not enough money") end
  if not xmod.player.give_item(id, it[4]) then return N.lua.send(id, "denied", "Cannot buy that now") end
  xmod.player.set_money(id, money - it[3])
  N.lua.send(id, "bought", it[2]); N.lua.send(id, "money", money - it[3])
end)
```

**3. Client: the window.**
```lua
-- addons/xmod/client/myshop/shop.lua
local ui = nx.require("ui")
local items, money = {}, 0

local win  = ui.window { title = "Shop", w = 340, h = 260 }
local cash = win:add(ui.label { x = 0, y = 0, text = "", font = 18, markup = true })
local list = win:add(ui.list  { x = 0, y = 30, w = 308, h = 140 })
win:add(ui.button { x = 0, y = 182, w = 150, text = "Buy", on_click = function()
  local it = items[list.selected or 0]
  if it then nx.send("buy", it[1]) else ui.toast("Pick something first", { color = "orange" }) end
end })
win:add(ui.button { x = 158, y = 182, w = 150, text = "Close", on_click = function() ui.close(win) end })

local function refresh()
  cash.text = "Money: ^3$" .. money
  local rows = {}
  for i, it in ipairs(items) do rows[i] = (money >= it[3] and "^7" or "^1") .. it[2] .. "  $" .. it[3] end
  list.items = rows
end

nx.receive("shop",   function(v) items, money = v.items, v.money; refresh() end)
nx.receive("money",  function(v) money = v; refresh() end)
nx.receive("bought", function(name) ui.toast("^2Bought ^7" .. name); sound.play("items/gunpickup2.wav") end)
nx.receive("denied", function(why) ui.toast("^1" .. why) end)

nx.on("key", function(k, down)
  if down and k == input.keynum("F7") then ui.toggle(win); return true end
end)
```

Things to notice:
- The client only **asks** (`nx.send("buy", id)`). The price check, the money and the weapon are all on the server.
- Red rows are just a hint for the player; the server decides anyway.
- Nothing is sent while the window is open, except the button click.

---

## Patterns and best practices

**Send state, animate on the client.** Send numbers a few times per second (or only when they change); let the client
interpolate. The demo HUD gets `stats` twice a second and still moves smoothly at any FPS:
```lua
nx.on("frame", function(dt) shown_hp = shown_hp + (hp - shown_hp) * math.min(1, dt * 8) end)
```

**Only send changes.** Keep the last value per player on the server and skip identical sends.

**Never trust the client.** Every `N.lua.on` handler must check the type and range of the value and every game condition (alive,
team, money, cooldown, distance). A modified client can send anything a normal one can.

**Do not send secrets.** Whatever you send, a cheater can read. Do not send enemy positions, hidden items or other players' private data.
The demo radar gets **only the team mates** from the server.

**Stay inside the time budget.** Each call into your script may run about **10 ms** (300 ms at startup). Do heavy work once (build
tables at startup, cache text sizes) and keep `draw` cheap. A 30-widget window plus a HUD costs about 2–3 ms in *software* OpenGL;
on a real GPU it is much less.

**Load order.** Libraries first. A script that `nx.require`s something not yet loaded gets a clear error saying so.

**Keep a fallback.** `N.lua.has(id)` tells you whether the player runs scripts. Important information should also go through chat,
a HUD message or a classic Nexus element.

**Reacting to errors.** `N.lua.on_status` gives you the real Lua error from the player's PC. Log it; it is usually a bug in your script.

**Unload cleanly.** `N.lua.remove(name)` when a feature is switched off. The client calls your `unload` handler, then drops the
script's event handlers and timers. Undo your own view changes there (`view.camera()`, `view.zoom(0)`, `fx.light(id)`, `input.block()`).

**Use `storage` for comfort, not for progress.** Window positions, HUD style, volume — yes. XP, money, unlocks — on the server
(`xmod.vault`).

---

## Safety, sandbox and limits

NexusScript runs code a server sent on a player's PC, so it is built to be **safe by default**.

**A script cannot:**
- read or write files (except its own 64 KB storage), list folders, or load DLLs;
- run console commands, change cvars, bind keys, open links or programs;
- load bytecode or use `debug`, `io`, `package`, `os.execute`, …;
- reach the network (it can only `nx.send` to *this* server, rate-limited);
- see other servers' scripts or storage;
- take ESC or the console key, or keep the cursor after its windows close.

**Resource limits:**

| Limit | Default | Notes |
|---|---|---|
| Memory for all scripts of a server | **48 MB** (`nexus_lua_mem`, 8–256) | a script that hits it is **switched off at once**, so it cannot starve the others |
| Time per call | **10 ms** (`nexus_lua_ms`); 300 ms when a script starts | measured on real time; also enforced inside string patterns and coroutines; `pcall` cannot catch it |
| Errors | 25 per script | then the script is switched off and the server is told |
| Script size | 512 KB each, 2 MB total, 64 scripts | |
| Server → client message | 16 KB | |
| Client → server message | 2 KB; 20 messages and 4 KB per second | `nx.send` returns `false` when refused |
| Timers / event handlers | 512 / 4000 | |
| Storage | 64 KB per server | |

**Integrity:** downloads are hash-checked; a damaged or incomplete download never runs. The client was tested with
20 000 random protocol messages without a crash.

**What is NOT promised:** NexusScript is not an anti-cheat and not hidden from the player. Anyone can read the scripts a server
sends. And as with every replaced `client.dll`, VAC behaviour is unknown — tell your players.

---

## Player controls

| Console | Default | |
|---|---|---|
| `nexus_lua 0/1` | 1 | **0 = refuse every server script.** The client then does not even announce Lua to servers. |
| `nexus_lua_mem <MB>` | 48 | memory cap per server (8–256) |
| `nexus_lua_ms <ms>` | 10 | time budget per call |
| `nexus_lua_storage 0/1` | 1 | 0 = scripts cannot save anything on this PC |
| `nexus_lua_list` | | which scripts this server sent, their state, size, CPU time, memory use, last error |
| `nexus_lua_stop` | | unload all scripts until the next map / reconnect |

All other Nexus switches still work (`nexus_enable 0` turns off Nexus completely).

---

## Debugging

- **Server console:** `nexus` → per player `client lua: X running, Y loading, Z failed`.
- **`N.lua.on_status`** → the exact Lua error (with the script name and line) from the player's PC. Log it.
- **`N.lua.status(id)`** in a debug command → per-script state for one player.
- **Player console:** `nexus_lua_list`; every script error is printed as `[nexus lua] <script>: <where>: <error>`.
- **`nx.print(...)`** inside a script prints to the player's console with the script's name.
- **Syntax errors** are caught on the server by `N.lua.add` / `N.lua.file`, with the line number, before anything is sent.
- **"not loaded yet"** from `nx.require` → add the library before the script that uses it.
- **Nothing happens at all** → `N.lua.has(id)` is false: old client (Nexus 2), `nexus_lua 0`, or no Nexus client.
- **Edit and reload:** change the file under `addons/xmod/client/`, run `xmod reload`; changed scripts are sent again.

---

## The demo plugin

`plugins/nexus/nexus_lua_demo.lua` — uncomment it in `configs/plugins.ini`:
```
nexus/nexus_lua_demo.lua  ; NexusScript: Lua that runs on the player PC - HUD (F6), radar, shop window (F7)
```

| Client script | What it shows |
|---|---|
| `client/examples/hud.lua` | animated HP / armor bars, money and kills, floating 3D damage numbers with a small view punch, best kill count kept in `storage` (**F6** toggles) |
| `client/examples/radar.lua` | rotating mini radar; it shows **only team mates the server listed** (fair by design) |
| `client/examples/shop.lua` | a `ui` window with a coloured list, Buy / Close buttons, a volume slider saved in `storage` (**F7**); the server checks the money and gives the weapon |

Chat: `/lshop` explains the shop, or tells players without NexusScript what they need.

---

## FAQ

**Do players have to download something extra?**
Only the Nexus 3 `client.dll` once. The scripts themselves come from the server automatically, and are cached for reconnects.

**What happens to players without Nexus, or with `nexus_lua 0`?**
They play normally. `N.lua.send` skips them, `N.lua.has(id)` is false. Give them a fallback for anything important.

**Can a server harm a player's PC with a script?**
It cannot touch files, run commands or reach the network, and memory/time are capped. The worst a bad script can do is draw
something ugly or lag the player's frame by up to its time budget — and the player can turn it off with `nexus_lua 0` / `nexus_lua_stop`.

**Can players see my client code?**
Yes. Whatever runs on a PC can be read. Keep secrets and game logic on the server.

**Can a cheater fake `nx.send` messages?**
Yes, assume so. That is why every server handler must validate everything. Treat client messages like chat commands.

**Can I use LuaJIT / C modules / `require` on the client?**
No. The client is plain Lua 5.4 in a sandbox, by design.

**Does it work in software rendering mode?**
Partly: `nx.gl()` is false and only rectangles and text are drawn (no images, circles, 3D).

**How big can my HUD be before it costs FPS?**
Keep `draw` under a millisecond or two. The `ui` library with a full window plus a HUD measures around 2–3 ms in software OpenGL;
real GPUs are much faster.

---

## Test status (honest)

Tested automatically in this repository:
- **Server:** 94 checks in a fake HLDS: registration, syntax check, bytecode refusal, compression, offers, uploads, messages both
  ways, rate limits, status events, reload.
- **Client:** ~130 checks on off-screen OpenGL (Mesa) and ~110 without OpenGL:
  - every API family;
  - the `ui` library;
  - the shipped examples, fed like the demo feeds them;
  - 3D drawing;
  - hostile scripts: pattern bombs, endless loops inside coroutines, deep recursion, memory bombs, a damaged download, a download
    with a gap, storage over quota, API misuse;
  - 20 000 random protocol messages.

**Not yet tested:**
- In a real game client or on a real HLDS.
- The Windows `client.dll` was compile-checked but not run (the test machine's Wine was broken); the Linux client and the test
  harness ran everything.

Please report anything that behaves differently in the real game.

---

Next: [[Nexus Examples|Nexus-Examples]] · [[Nexus API Reference|Nexus-API]] · [[Cookbook]]
