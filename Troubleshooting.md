# Troubleshooting & FAQ

## Where are the errors?

| place | what |
|---|---|
| server console | everything (also on a listen server) |
| `addons/xmod/data/xmod_errors.log` | every Lua error with source line, hint and call chain |
| Metamod log | load problems |
| `xmod plugins` | which plugins are DISABLED and why |
| `xmod check` | syntax + every `xmod.*` name of every file, without running |
| `addons/xmod/data/logs/*.md` | [[metalog|Library-metalog]] logs (`metalog errors`, `metalog tail <name>`) |
| `data/xmod_debug.log` | the diagnostics plugin `xmod_debug.lua` |
| `cl_dlls/nexus_load.log` (player) | Nexus client loading |
| `~/.xcmd/last.log` | the last [[xcmd]] run |

An error report looks like this (the line, its neighbours, a hint and the call chain):
```
ERROR in plugin "shop" (plugins/shop.lua) - event client_putinserver
    plugins/shop.lua:42: attempt to index a nil value (local 'd')
       41 |   local d = data[id]
    >> 42 |   d.money = d.money + 100
       43 | end
    hint: 'd' is nil, so 'd.something' / 'd[...]' cannot be read. Check that it was set (and spelled the same everywhere)
    called from: plugins/shop.lua:42 (function 'give')  <-  plugins/shop.lua:60 (a function)
```
Hints exist for the common Lua mistakes: nil values, maths on text, `..` with nil, comparing different types, wrong argument types, endless recursion,
timeouts, missing `end` / `then` / `do`, and misspelled names (*"did you mean xmod.msg.chat ?"*).

## Common problems

**`meta list` doesn't show xmod / shows BADF**
- The line in `addons/metamod/plugins.ini` is wrong: `linux addons/xmod/dlls/xmod_mm_i386.so` / `win32 addons/xmod/dlls/xmod_mm.dll`.
- Metamod itself isn't loaded: check `liblist.gam` (`gamedll_linux "addons/metamod/dlls/metamod_i386.so"`).
- 64-bit libraries cannot load: GoldSrc is 32-bit.

**"xmod.X does not exist - did you mean …"**: a typo; the message gives the right name.

**"attempt to call … not available: the extension providing 'query' / 'codex' / 'mc' is not loaded"**
- You called an extension function at the **top level** of the file. Move it into `config`/`init`/an event/a command (or `cx.ready` / `MC.ready`).
- Or the extension's Metamod line is missing / placed **before** xmod.

**"script timeout: a single call ran longer than 100 ms"**: a loop that takes too long. Split work over timers, or raise `xmod_script_timeout` (not recommended).

**My plugin was disabled**: it raised 25 errors. Fix the error and `xmod reload`. `xmod plugins` shows the last reason.

**Cvar values are wrong at load time**: the top level runs before `xmod.cfg`. Read cvars inside handlers or in `config`.

**`xmod.precache.*` returns 0**: called outside the `precache` event, the file is missing on the server, `sound/` prefix given to `sound()`, or the 512 limit.
The log line says which. After adding files, restart the map (precache doesn't run on `xmod reload`).

**`add_to_full_pack` handler never runs**: it must be registered at the plugin's top level **when the server starts** — restart the server.

**`reapi:*` error when registering**: ReGameDLL is not installed, or the hook name is wrong — check `xmod.reapi.available()` and `xmod.reapi.list()`.

**`ham:*` error**: unknown function name (`xmod.ham.list()`), or a function with Vector-by-value arguments (use ReAPI).

**A timer callback crashes with "invalid player"**: the player left. Always `if not xmod.player.connected(id) then return end` first.

**Chat text is cut**: chat lines are limited to ~186 bytes.

**HUD messages overwrite each other**: use different `channel` values (1–4). For many HUD items use [[Nexus]].

**Bots don't trigger `client_connect`**: they do (ip `127.0.0.1`), and `client_putinserver` fires at their first think. A Ham hook can miss the very first bot spawn.

**Nexus things don't show**
- The player doesn't have the client (`N.has(id)` false) — `nexus_info` in his console, `cl_dlls/nexus_load.log`.
- You built the HUD in `client_putinserver` — use `N.on_ready` (also re-fires after each map change).
- Images not drawn: software renderer (`N.info(id).gl == false`), or the file isn't on the client (precache it).

**Codex: "'X' is not resolved"**: `codex info X` / `cx.describe("X")` shows why each method failed. Windows has no symbols → use `xref` or `sig`.
**Codex: "'X' crashed"**: the definition is wrong (conv, args, this). Fix it, then `codex.reset("X")`.

**ModCreator: NPC doesn't move**: spawned inside a wall or without ground; steps > 18 units; try `movement = "fly"`. Check `npc.state`.

**xcmd map shows no players**: the agent isn't installed / old, or the rcon password isn't set. No picture: `--maps <your cstrike/maps>`.

## FAQ

**Can xmod run together with AMX Mod X?** Yes, both are Metamod plugins. Avoid hooking the same things twice.

**Does it work on a Windows listen server?** Yes — host from the game, xmod loads through Metamod like on a dedicated server.

**Stock CS or ReGameDLL?** Both. ReGameDLL adds the `reapi:*` hooks and `MC.round.block_end`.

**Do players need to install anything?** No. Only Nexus features need the Nexus client; everything else is server side.

**How fast is Lua?** A hooked Lua call costs ~0.1–0.6 µs plus your code. Keep per-frame/per-entity hooks tiny; decide at low frequency, apply natively.
See [[Fullpack & Performance|API-Fullpack-Performance]].

**Can I use `io`/`os.execute`/`require` of C modules?** No (sandbox). Use `xmod.fs`, `xmod.vault`, `xmod.query`, or write an [[extension|Writing-Extensions]].

**Can a plugin create new entity classes?** Not new C++ classes; use `info_target` + `think:/touch:` events, or `MC.ent.class` in ModCreator.

**How do I share code between plugins?** A library in `lib/` (`require`), `xmod.export`/`xmod.call`, or custom events.

**Can an AI write plugins for me?** Yes: give it `xmod_skills.md` (and `codex_skills.md`, `modcreator_skills.md`, `xmod_skills_bots.md` when needed). They list every
function, so the AI doesn't invent APIs.

**How do I publish a mod so others can install it with xcmd?** Put `mymod_1.0.zip` (with `addons/xmod/…`) in the repository root and add it to `xcmd.json` —
see [[xcmd]].
