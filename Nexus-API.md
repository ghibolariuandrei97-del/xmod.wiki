# Nexus API Reference (`local N = require("nexus")`)

Read [[Nexus]] first (rules). `id = 0` = every player with Nexus. Functions return the number of players addressed.

## Players

| function | returns |
|---|---|
| `N.available()` | the server side is loaded |
| `N.has(id)` | the player has a ready Nexus client |
| `N.info(id)` | `{version, proto, w, h, gl, cursor, world, images, urls, caps, fx}` or nil. `urls = false` → links switched off; `gl = false` → software renderer (**images are not drawn**, text uses the engine font); `fx` → Nexus 2 effects supported |
| `N.players()` | ids with Nexus |
| `N.on_ready(fn(id, info))` | register; also called at once for players already ready; again after every map change |
| `N.on_lost(fn(id))` | disconnect / map change / client gone |

## Elements

`N.set(id, name, props)` creates or updates; only the given props change. `name` = a string (→ ids 20001..60000) or a number (raw ids
1..20000 are yours; they never collide with names). Shortcuts that set `type`: `N.text`, `N.rect`, `N.image`, `N.bar` (same arguments).

| function | |
|---|---|
| `N.set(id, name, props)` | create / update |
| `N.text / N.rect / N.image / N.bar(id, name, props)` | create with that type |
| `N.remove(id, name)` | delete |
| `N.clear(id [, group])` | delete all (of a group) |
| `N.hide(id, name)` / `N.show(id, name)` | |

Limit: 512 elements per player.

### Properties

| prop | meaning |
|---|---|
| `type` | `"text"` `"rect"` `"image"` `"bar"` (needed the first time) |
| `x, y` | position as a fraction of screen width / height, measured from the anchor point |
| `px, py` | extra offset in virtual pixels (768 = screen height) |
| `anchor` | `topleft` (default) `top` `topright` `left` `center` `right` `bottomleft` `bottom` `bottomright` — the screen point **and** the point of the element placed there. `anchor = "bottomright", px = -10, py = -10` = 10 px from that corner |
| `w, h` / `pw, ph` | size (fraction / virtual px). rect & bar need a size. text: width = wrap width. image: omitted → natural size; one given → keeps aspect |
| `color` | `"#RRGGBB"`, `"#RRGGBBAA"`, a name (`white black red green blue yellow orange cyan magenta gray gold ct t spec`), or `{r, g, b [, a]}` |
| `color2` | text: background box · bar: track · rect with `outline = true`: border colour |
| `scale` | text/image size factor (text is 16 virtual px high at 1) |
| `text` | UTF-8, `\n` = new line |
| `markup` | `true`: `^1` red `^2` green `^3` yellow `^4` blue `^5` cyan `^6` magenta `^7` white `^8` gray `^9` orange `^0` element colour, `^^` = `^` |
| `shadow`, `outline` | text drop shadow / 8-way outline (rect: border using color2) |
| `image` | `.png .tga .bmp .jpg` below the game dir (≤ 2048×2048; 256 different images per client) |
| `value` | bar fill 0..1 (horizontal if w ≥ h, else vertical filling upwards) |
| `layer` | -127..127, higher draws on top (default 0; menus use 90+) |
| `group` | 0..254 for `N.clear(id, group)` (**250 is used by N.menu**) |
| `additive` | additive blending (images) |
| `hidden` | keep but don't draw |
| `on_click` | `function(id, name, button)` (1 left, 2 right, 3 middle). Needs the cursor on. Hover is highlighted. `false` removes it |
| `ent` + `offset = {x, y, z}` | glue to an entity (players: their id). Hidden when the entity is not sent to that client |
| `pos3 = {x, y, z}` | glue to a fixed world point |
| `maxdist` | world elements: hidden beyond this distance (fades the last 15 %) |
| `occlude` | world elements: hidden behind world geometry |
| `distscale` | world elements: smaller when far (×0.35..1.6) |
| `life` | seconds, then the element deletes itself on the client |
| `fadein`, `fadeout` | seconds (fadeout = last part of `life`) |

## Animation (runs on the client)

`N.anim(id, name, {targets…, time = 0.5, ease = "out" | "linear" | "inout", remove = false})`
Targets: `x`+`y`, `px`+`py`, `alpha` (0..255), `scale`, `value`, `color`. Several in one call run together. A new animation of the same property
replaces the old one; setting `x/y/px/py` with `N.set` cancels position animations. `remove = true` deletes the element when done. Max 8 per element.

```lua
N.anim(id, "shop.panel", { px = 16, alpha = 255, time = 0.3, ease = "out" })      -- slide in
N.anim(id, "shop.panel", { alpha = 0, time = 0.3, remove = true })                -- fade out and delete
```

## Ready-made widgets

| function | |
|---|---|
| `N.toast(id, text [, {time = 3, color, y = 0.22, scale = 1.3, markup, box = true}])` | centred message that slides in and fades out |
| `N.label3d(id, name, ent, text [, {offset = {0,0,40}, color, maxdist = 1500, occlude = true, distscale = true, scale, markup, layer, group}])` | name tag above an entity |
| `N.float_text(id, {x, y, z}, text [, {color = "yellow", time = 1, rise = 40, scale = 1.2, maxdist = 2500}])` | damage-number text that rises and fades |
| `N.menu(id, menu)` → `"nexus"` \| `"classic"` \| `false` | HUD menu, falls back to the classic menu |
| `N.menu_close(id)`, `N.menu_open(id)` | |

`menu = { title, items = { {label, value [, disabled = true]}, … }, on_select = fn(id, label, value)` (return `true` to keep it open)`,
on_close = fn(id, reason)` (`"exit" | "replaced" | "lost" | "timeout"`)`, cursor = false` (true = mouse + clickable rows)`, timeout, anchor = "left",
x, y, px = 16, width = 300, bg, border, color, title_color }`. 7 items per page, keys 1–7 pick, 8/9 page, 0 exit. While open, digit keys are captured.

## Input, camera, sound, links

| function | |
|---|---|
| `N.bind(id, key, fn(id, keynum, down) [, block])` | key: `"f"`, `"F3"`, `"TAB"`, `"MOUSE4"`, `"MWHEELUP"`… or a number. `block = true`: the game doesn't see it. Max 48 keys per player. Keys typed in chat/console are not seen |
| `N.unbind(id [, key])` | one key, or **all** |
| `N.keynum(key)`, `N.KEY` | key numbers (letters = lower-case ASCII; `F1` = 135…`F12` = 146, `MOUSE1` = 241) |
| `N.cursor(id, on)` | mouse cursor; while on, the view is frozen, attack is blocked, clicks go to `on_click` |
| `N.camera(id, {mode = "third", dist = 120, height = 0, side = 0, collide = true, time = 0.4})` | third person (experimental) |
| `N.camera(id, {mode = "fixed", pos = {x,y,z}, angles = {pitch,yaw,roll}, time})` · `N.camera(id)` | fixed camera / back to normal |
| `N.sound(id, "path.wav" [, vol 0..1])` | local sound below `sound/` |
| `N.music(id, "sound/x/theme.mp3" [, loop])` / `N.music(id)` | per-player MP3 / stop |
| `N.send(id, channel, data)` | to native client plugins (channel ≤ 31 chars, data ≤ 96 bytes, binary ok) |
| `N.on_data(channel, fn(id, data))` | from client plugins |
| `N.open_url(id, url, label [, cb(id, result)])` | ask the player to open an **https** link. The client shows its own prompt (host name big, Y = open, N/ESC = no, 20 s). `result`: `opened declined disabled busy bad_url no_nexus`. Max 200 chars, one prompt at a time, 5 s apart |
| `N.youtube(id, words [, cb])` | `open_url` of a YouTube search |
| `N.urlencode(text)` | |

## Nexus 2 — view, input, entities, world (need `N.info(id).fx`)

| function | |
|---|---|
| `N.fov(id, fov [, seconds = 0.25])` / `N.fov(id, 0)` | smooth zoom / widen; 0 = back to the game's fov |
| `N.shake(id [, degrees = 2, frequency = 12, seconds = 0.8])` | camera shake that fades out |
| `N.sway(id, degrees [, speed = 1])` / `N.sway(id, 0)` | slow drunk / underwater sway |
| `N.punch(id, pitch, yaw)` | view kick that settles by itself |
| `N.input(id, {block = {…}, force = {…}, sens = 1, invert_x, invert_y})` / `N.input(id)` | `block`: `attack attack2 jump duck move strafe use reload look`; `force`: `duck walk jump attack attack2 use`; `sens` 0..10; `look` freezes the view |
| `N.freeze(id, on)` · `N.drunk(id, strength)` | presets (`N.drunk(id, 0)` = sober) |
| `N.entity(viewer, ent, {hide = true} \| {rendermode, renderamt, color, renderfx, scale})` / `N.entity(viewer, ent)` | how one entity looks **for this viewer only**. rendermode `normal color texture glow alpha add`; renderfx `glowshell hologram pulse_fast distort …` |
| `N.clear_entities(viewer)` | |
| `N.glow(viewer, ent, color [, thickness = 20])` / `N.glow(viewer, ent)` | glowing outline |
| `N.shape(id, name, def)` | 3D shapes (OpenGL only, max 256): `{type = "line", from, to}`, `{type = "box" \| "quad", mins, maxs}`, `{type = "circle" \| "cylinder", center, radius, height, segments}` + `color, width = 2, fill, xray` (through walls)`, additive, pulse, ent` (coords become offsets, follows it)`, life` |
| `N.remove_shape(id, name)` | |
| `N.light(id, name, {pos \| ent, offset, radius = 200, color, life})` / `N.remove_light(id, name)` | dynamic light, max 32 |
| `N.effect(id, kind, {pos, to, color, size, count, life})` | particles: `explosion sparks teleport lava blob burst implosion beam` (beam needs `to`) |
| `N.sound3d(id, "path.wav", {pos \| ent, volume = 1, attn = 0.8, pitch = 100})` | positional sound only this player hears |
| `N.tint(id, color [, fade = 0.3, hold])` / `N.tint(id)` | full-screen colour |

## Helpers

`N.color(c [, alpha])` → `{r,g,b,a}` · `N.escape(text)` · `N.id(name)` · `N.temp_id()` (60001..65535, for elements with `life`).

## Events

| event | args |
|---|---|
| `nexus_ready` | id, info |
| `nexus_lost` | id |
| `nexus_key` | id, keynum, down (only subscribed keys) |
| `nexus_click` | id, elem_id (0 = nothing), button |
| `nexus_data` | id, channel, data |
| `nexus_url` | id, request, result (1 opened, 0 declined/timeout, 2 disabled, 3 busy, 4 bad url) |

## Raw API `xmod.nexus.*`

All synchronous (they only queue bytes): `has(id)` · `info(id)` · `players()` · `set(id|0, elem 1..65535, props)` (`type` always required, colours
only as `{r,g,b,a}`, `click = true` instead of `on_click`; the style fields `anchor layer group` + flags form one block: send all if you send any) ·
`del` · `clear` · `anim` · `keys(id|0, { keynum | {key=, block=} … })` (replaces the list) · `cursor` · `sound` · `music` · `camera` · `send` · `reset` ·
`open_url` → request id (0 = no Nexus, -1 = links not available) · `stats()` → `{ready, without_nexus, sent_bytes, sent_messages, queued_ops,
dropped_ops, version, proto}` · plus `fov shake sway punch input entity shape light effect sound3d`. Errors (bad type, path, too long) raise Lua errors.
Use the library unless you have a reason not to.

## Native client plugins (C/C++)

`include/nexus_plugin.h`. A plugin exports `int NexusPlugin_Init(const NexusApi *api, NexusPlugin *out)` returning `NEXUS_PLUGIN_ABI`. It is loaded
only if the **player** lists it in `cstrike/nexus/plugins.ini` (file `cstrike/nexus/plugins/<name>.dll`/`.so`). **Servers can never install or enable
client plugins.** Callbacks: `on_frame`, `on_draw` (use `api->rect/text/text_width/image/image_draw/world_to_screen`, real pixels, colours
`0xRRGGBBAA`), `on_key` (return 1 = swallow), `on_data(channel, data, len)`, `on_session(ready)`, `on_shutdown`. `api->send(channel, data, len)`
→ Lua `N.on_data`. `api->engine` = the SDK `cl_enginefunc_t`. Example: `examples/client_plugin/fps_plugin.cpp` (answers `fps.query` with `fps.value`).
