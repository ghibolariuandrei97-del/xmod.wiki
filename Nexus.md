# Nexus 2.0 — Client-side Features

NEW:  NexusScript on nexus 3.0, please  have a look at https://github.com/ghibolariuandrei97-del/xmod/wiki/NexusScript

**Nexus** lets xmod plugins work **on the player's PC**: real HUDs (any size, UTF-8, boxes, bars, PNG/TGA/JPG images), labels glued to
players and places, client-side animations, a mouse cursor with clickable UI, keys without `bind`, camera control, per-player MP3
music, player-confirmed links — and in Nexus 2: FOV / shake / sway / punch, input control (block, force, sensitivity), per-viewer
entity looks (hide, glow, colour), 3D lines/boxes/zones in the world, dynamic lights, particles, positional sounds, screen tints,
plus native client plugins with a data channel.

| part | where |
|---|---|
| server side | **built into xmod 0.4+** — nothing to install. Lua: `require("nexus")` (recommended) or raw `xmod.nexus.*` |
| Lua library + demos | `addons/xmod/lib/nexus.lua`, `addons/xmod/plugins/nexus/` |
| client (players) | `client/cstrike/cl_dlls/client.dll` (`client.so`) in the xmod package |
| native client plugins (optional) | `cstrike/nexus/plugins.ini` + `cstrike/nexus/plugins/*.dll` on the player's PC |

**Players without the client simply don't see Nexus things** — nothing is sent to them, calls just address 0 players, and the
library falls back where it can (e.g. `N.menu` → classic menu). Always keep a non-Nexus path for important information.

Pages: **this page** (concepts, install, rules) · [[Nexus API Reference|Nexus-API]] (every function) · [[Nexus Examples|Nexus-Examples]]

## Install

**Server:** nothing — Nexus is part of xmod. Remove any old standalone `nexus_mm` line from `metamod/plugins.ini`. Console `nexus` shows every
player's state. Cvars: `nexus_rate` (bytes/s per player, default 5000, min 500), `nexus_debug 1` (log handshakes).

**Player:**
1. Rename `cstrike/cl_dlls/client.dll` → `client_orig.dll` (Linux: `client.so` → `client_orig.so`).
2. Copy the Nexus `client.dll` there.
3. In game: `nexus_info` in the console. Problems are written to `cl_dlls/nexus_load.log` (rewritten every start).

Undo: delete the Nexus `client.dll` and rename `client_orig.dll` back (or Steam → Verify integrity of game files). After a game update
replaced `client.dll`, rename the new one again and put Nexus back.

Player cvars: `nexus_enable 0/1` · `nexus_scale` (0.5..3, UI size) · `nexus_keys 0` (never report keys) · `nexus_urls 0` (never show link
prompts) · `nexus_cursor_speed` · `nexus_cl_debug` · command `nexus_info`.

## How it works

- **Detection:** ~1.5 s after a player takes a slot the server queries the client cvar `nexus_version`; if present it sends HELLO with a random
  token, the client answers with its protocol, version, screen size, capabilities and the token. Then `nexus_ready` fires.
- **Server → client:** user message `Nexus` (≤190 bytes, several operations each), a per-player queue (max 4096 ops, updates of the same element
  are merged) and token-bucket pacing so the reliable channel never overflows.
- **Client → server:** `nexus_*` console commands, rate-limited (80/s server side, 60/s client side).
- The client only does what the protocol lists. There is **no operation that executes commands or changes cvars**; sound / music / image
  names are validated on both sides.
- Drawing: after the game's HUD, OpenGL 1.1 with all state saved/restored; software mode falls back to engine 2D functions (rects + console
  font, no images).
- The client library is a proxy `client.dll` that loads `client_orig.dll` and forwards every SDK function. No memory patching or signature
  scanning. How VAC treats a replaced client library is unknown — players install it at their own risk.
- **Map change:** both sides drop the session; HELLO again → `nexus_ready` again (all elements must be rebuilt).

## The rules

1. Use the library: `local N = require("nexus")`. It adds names, colours, style memory, callbacks and fallbacks.
2. **Build HUDs in `N.on_ready(function(id, info) … end)`** — it fires when the player's client is ready (~2 s after joining) **and again after
   every map change**. Never build HUDs in `client_putinserver` (the client is not ready yet).
3. Every function takes a player id; **0 = every player that has Nexus**. Calls return the number of players addressed. `N.has(id)` tells
   whether a player has it.
4. Elements are **persistent**: create once, then update only what changed (`N.set(id, "hp", {value = 0.4})`). Don't resend everything every
   frame. Prefer `N.anim` (runs on the client) over timers that move things. A few updates per second per element at most.
5. Positions: `x, y` are fractions of the screen (0..1); `px, py` are virtual pixels (the screen is **768 virtual pixels high** × the player's
   `nexus_scale`). Use `anchor` so layouts work on every resolution.
6. Element names are global across plugins: prefix them (`"shop.bg"`).
7. File paths (images, sounds, music) are relative, `[A-Za-z0-9_./-]`, no `..`, max 63 chars, and the files must exist on the client:
   precache them (`xmod.precache.generic("gfx/myplugin/icon.png")`, `xmod.precache.sound`).
8. Text is UTF-8, max 1024 bytes and 64 lines per element. Escape player text with `N.escape()` when `markup = true`.
9. Only capture keys / the cursor while a feature needs them; release them after. ESC and the console key can never be captured.
10. Keep UI state in local tables of your plugin.
11. `N.unbind(id)` without a key removes **every** bind of that player (also other plugins'): unbind your own keys by name.
12. Errors in your callbacks are caught and logged as `[lib:nexus] error in on_click callback: plugins/x.lua:LINE: …`.
13. Nexus 2 effects are **client-side**: great for feel and visuals, but a modified client can ignore them. Anything that must be enforced
    (freeze, speed, who may shoot) must ALSO be enforced on the server (`xmod.ent.set(id, "maxspeed", 1)`). Check `N.info(id).fx` first.
14. Never trust client data (`nexus_data`, clicks, keys come from the player's PC). Validate everything.

## A first HUD

```lua
xmod.register("myhud", "1.0", "me")
local N = require("nexus")

N.on_ready(function(id)
  N.rect(id, "myhud.bg",  { anchor = "bottomleft", px = 16, py = -16, pw = 220, ph = 40, color = { 0, 0, 0, 160 }, color2 = "gold", outline = true })
  N.text(id, "myhud.lvl", { anchor = "bottomleft", px = 28, py = -44, text = "Level 1", color = "gold", shadow = true, layer = 1 })
  N.bar(id,  "myhud.xp",  { anchor = "bottomleft", px = 28, py = -24, pw = 196, ph = 6, value = 0, color = "#4CE06A", color2 = { 255, 255, 255, 40 }, layer = 1 })
end)

local function set_xp(id, level, frac)                  -- call when it changes, not every frame
  N.set(id, "myhud.lvl", { text = "Level " .. level })
  N.anim(id, "myhud.xp", { value = frac, time = 0.4 })
end
```

## Demo plugins

| plugin | |
|---|---|
| `nexus/nexus_fx.lua` | say `/fx` — zoom, shake, drunk, freeze, glow, 3D zones, lights, particles (uses every Nexus 2 function) |
| `nexus/nexus_wheel.lua` | say `/test` — radial "power wheel" menu, cooldown bars, world markers |
| `nexus/nexus_song.lua` | say `/song` — open a song on YouTube (the player confirms with Y) |
| `nexus/nexus_motd.lua` | clickable 3-page MOTD on join (+ `/motd`) — copy its `put()` / `button()` helpers for your own windows |
| `nexus/nexus_demo.lua` | custom HUD, name tags, damage numbers, shop (`/shop`) |

## Test status (honest)

Tested: the server module inside xmod in a fake HLDS (every Nexus 2 function and its error cases), the client on Mesa off-screen OpenGL and
without OpenGL (incl. 30 000 random messages), the shipped `client.so` and the Windows `client.dll` loaded like the engine does (under Wine).
Nexus 1 features (HUD, menus, cursor, MOTD, wheel, links) are confirmed in game. Nexus 2 effects are new and need an in-game check.
