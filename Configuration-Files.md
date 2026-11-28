# Configuration Files (`addons/xmod/configs/`)

| file | what |
|---|---|
| `xmod.cfg` | cvars, executed on every map start (before the `config` event) |
| `plugins.ini` | plugins to load |
| `plugins-<name>.ini` | more plugin lists shipped by packages (read after `plugins.ini`, alphabetical) |
| `extensions.ini` | Lua namespaces of extensions |
| `extensions-<name>.ini` | more namespaces shipped by packages (`extensions-codex.ini` → `codex`, `extensions-modcreator.ini` → `mc`) |
| `users.ini` | admins — [[Admin System|Admin-System]] |
| `maps.ini` | maps for votes and the admin map menu (falls back to `mapcycle.txt`) |
| `ads.ini` | server ad lines |
| `query.ini` | [[xmod_query|xmod-Query]]: database profiles, allow-lists, limits |
| `xmod_debug.cfg` | settings of the diagnostics plugin |
| `xbots.cfg`, `xbots.ini`, `xbots_chat.ini` | [[xbots]] |
| `xzombie.cfg`, `plugins-xzombie.ini` | the XZombie mod |

Packages never need to edit your own files: they ship `plugins-<name>.ini` and `extensions-<name>.ini` (xmod 0.4.2+).
A package can ship a disabled entry (`;modcreator/mc_demo.lua`) that you enable by removing the `;`.

## Core cvars (`xmod.cfg`)

| cvar | default | |
|---|---|---|
| `xmod_script_timeout` | 100 | ms a single script call may run (0 = off; loading gets 10×) |
| `xmod_async_threads` | 4 | worker threads for async extension functions (1–16) |
| `xmod_async_budget_ms` | 2 | ms per frame spent delivering async results |
| `xmod_async_queue_max` | 4096 | max pending async jobs |
| `xmod_language` · `xmod_lang_players` · `xmod_lang_setinfo` | en · 1 · 1 | [[translator|Library-translator]] |
| admin cvars | | [[Admin System|Admin-System]] |

## `xmod.cfg`

```ini
// xmod settings - executed on every map start (before the 'config' event)
xmod_script_timeout 100       // ms a single script call may run before it is aborted (0 = off, loading gets 10x)
xmod_async_threads 4          // worker threads for extension async functions (xmod.query etc.), 1-16
xmod_async_budget_ms 2        // ms per frame spent delivering async results to Lua
xmod_async_queue_max 4096     // max pending async jobs
xmod_show_activity 2          // 0 = silent, 1 = "ADMIN: ...", 2 = "ADMIN name: ..."
xmod_default_access z
xmod_admin_join_msg 1
xmod_flood_time 0.75
xmod_gag_default 600
xmod_vote_enabled 1
xmod_vote_time 120
xmod_vote_maps 5
xmod_extend_step 15
xmod_extend_max 90
xmod_vote_ratio 0.5
xmod_ads_interval 90
xmod_ads_mode 0
xmod_reserved_slots 0
xmod_killstreaks 1
```

## `plugins.ini`

```ini
; xmod plugins - one Lua file from addons/xmod/plugins/ per line (subfolders allowed, '#' or ';' start a comment)
; Order matters only for plugins that call each other at load time.
; Add-on packages may ship their own configs/plugins-<name>.ini (loaded after this file, like AMXX plugins-*.ini).

; --- administration ---
admin.lua              ; users.ini admins, xmod_who, xmod_addadmin ...
admin_cmds.lua         ; kick / ban / slay / slap / map / cvar / rcon / fun commands
admin_chat.lua         ; say / csay / psay / "say @text" / gag
admin_menus.lua        ; say /admin
votes.lua              ; votemap / votekick / custom votes

; --- server utilities ---
mapmanager.lua         ; nextmap, timeleft, end-of-map vote, extend
antiflood.lua
scrollmsg.lua          ; server ads from configs/ads.ini
adminslots.lua         ; reserved slots (xmod_reserved_slots)
killstreaks.lua        ; first blood / streaks

; --- Nexus (client extension, built into xmod; players need the Nexus client.dll - see client/INSTALL.txt) ---
nexus/nexus_fx.lua         ; say /fx    - zoom, shake, drunk, freeze, glow, 3D zones, lights, particles
nexus/nexus_wheel.lua      ; say /test  - radial "power wheel" menu with cooldown bars
nexus/nexus_song.lua       ; say /song  - open a song on YouTube (the player confirms with Y)
;nexus/nexus_motd.lua      ; clickable 3-page MOTD shown on join (+ say /motd)
;nexus/nexus_demo.lua      ; custom HUD, name tags, damage numbers, shop (say /shop)

; --- demos ---
hello.lua
menu_demo.lua
;xmod_debug.lua         ; diagnostics + benchmarks -> data/xmod_debug.log  (see configs/xmod_debug.cfg)
;examples/ham_demo.lua
;examples/reapi_demo.lua
;examples/entity_demo.lua
;examples/query_demo.lua   ; needs the xmod_query extension
;examples/metalog_demo.lua ; lib/metalog.lua: say /mlog, console: metalog status
;examples/translator_demo.lua ; lib/translator.lua + lang/translator_demo.txt: say /lang /hp /kills /team
```

## `extensions.ini`

```ini
; Lua namespaces provided by xmod extensions (Metamod plugins listed AFTER xmod in addons/metamod/plugins.ini).
; A namespace listed here exists from the start (as a stable table), so scripts may write  local q = xmod.query  at load time.
; Functions appear in it when the extension attaches; calling one before that raises a clear "extension not loaded" error.
; Nexus is built into xmod since 0.4 - it needs no line here (and no line in metamod/plugins.ini).
; An extension package may also ship its own configs/extensions-<name>.ini (read after this file, like AMXX plugins-*.ini).
query
```

## `maps.ini`

```ini
; maps used by the map vote and the admin map menu (one per line). If this file has no valid maps, mapcycle.txt is used.
de_dust2
de_inferno
de_nuke
de_train
cs_italy
de_aztec
cs_assault
```

## `ads.ini`

```ini
; one message per line; placeholders: %map% %timeleft% %players% %max% %nextmap% %time%
Welcome! Type {g}/menu{y} for the demo menu and {g}/me{y} for your stats.
Current map: {t}%map%{y} - time left: {t}%timeleft%{y} - players: %players%/%max%
Need an admin? Type {g}@your message{y} in chat.
```

## `query.ini`

```ini
; xmod_query settings  (extension: addons/xmod/dlls/xmod_query_mm_i386.so / xmod_query_mm.dll - list it AFTER xmod in addons/metamod/plugins.ini)
; A line starting with ; or # is a comment. After a value, " ; text" (space before and after the ;) is a comment too;
; a ';' or '#' glued to other characters is part of the value, so passwords like  p@ss;word#1  work.
; Reload without restart:  xmod.query.reload_config()   (open connections keep working)
;
; Scripts NEVER see host/user/password: they only ask for a profile by name ->  xmod.query.open("main", function(err, db) ... end)

[settings]
max_rows            = 10000          ; rows returned per SQL result (extra rows are dropped and result.truncated = true)
max_response_bytes  = 1048576        ; HTTP body / socket read limit per request
default_timeout     = 10             ; seconds, used when a script gives no timeout
max_timeout         = 60             ; a script can never ask for more than this
max_connections     = 8              ; open DB connections per profile
max_sockets         = 16             ; open persistent TCP sockets (tcp_open)

; WHO may scripts talk to?  Comma separated patterns, * and ? wildcards, optional :port.
; THE DEFAULT IS * (everything) - restrict it if you run scripts you did not write!  Examples:
;   http_allow   = api.example.com, *.mycompany.net, 127.0.0.1
;   socket_allow = 127.0.0.1:27015, game.example.com:*
; With a restricted http_allow, redirects are not followed (the 3xx answer is returned instead).
http_allow          = *
socket_allow        = *

; log_requests  = 1                            ; log every outgoing HTTP request (method + host:port)
; ca_file       = /path/to/cacert.pem          ; CA bundle for HTTPS via libcurl (default: the system store)
; curl_library  = /usr/lib32/libcurl.so.4      ; Linux: explicit 32-bit libcurl (HTTPS needs it; plain http works without)
; mysql_library = /usr/lib32/libmariadb.so.3   ; explicit 32-bit MySQL/MariaDB client library (otherwise common names are tried)

; ---------------------------------------------------------------------------------------------------------------
; database profiles:  [db:NAME]   driver = sqlite | mysql
[db:main]
driver = sqlite
file   = xmod.db                     ; stored in addons/xmod/data/ (no path tricks allowed); use :memory: for a throw-away database
; wal  = 0                           ; journal_mode=WAL is on by default

; [db:stats]
; driver   = mysql
; host     = 127.0.0.1
; port     = 3306
; user     = xmod
; pass     = change-me
; database = xmod
; charset  = utf8mb4
; timeout  = 5                       ; connect timeout, seconds
; read_timeout = 30
```

## `xmod_debug.cfg`

```ini
# xmod_debug settings (key = value; '#' or ';' start a comment). Read when the server starts.
log_file        = xmod_debug.log   # written to addons/xmod/data/
append          = 0                # 0 = start a fresh log at every server start, 1 = keep appending
max_log_kb      = 8192             # rotate to xmod_debug_1.log, _2.log ... after this size
report_interval = 10               # seconds between PERFORMANCE REPORTS
flush_interval  = 2                # seconds between log file writes (each write opens/closes the file)
autostats       = 1                # 1 = measure every hooked event (cheap: 2 clock reads per call)
log_players     = 1                # connect / putinserver / disconnect / infochanged
log_chat        = 1
log_commands    = 1                # every client console command
log_messages    = 1                # hook ~30 common user messages (counts + first samples)
log_damage      = 1                # Ham/ReAPI damage lines (one log line per damage event)
hot_sample      = 3                # log only the first N occurrences of hot events (touch, cmd_start, messages ...)
ham_log         = 1                # Ham observers (spawn / killed / takedamage on players)
reapi_log       = 1                # ReAPI observers (needs ReGameDLL; skipped automatically otherwise)
warn_cpu_pct    = 10               # WARN line if one event uses more than this % of a core in Lua
warn_max_ms     = 5                # WARN line if a single call took longer than this many ms

# ---- AddToFullPack stress test (the hottest hook in GoldSrc: every entity x every client x every frame) ----
# The hook can only be installed at server start, so set atfp_register=1 and RESTART the server. Then switch workload live with: xmod_dbg mode <0-3>
atfp_register   = 0
atfp_mode       = 1                # 0 idle | 1 counter | 2 lookups | 3 real Lua work (culls far entities, glows teammates) | 4 NATIVE hide table (no Lua per entity)
atfp_hide_dist  = 3000             # mode 3: non-player entities farther than this are hidden from the client (demo - affects gameplay!)
```

## `extensions-codex.ini`

```ini
; Codex (xmod_codex extension): makes the xmod.codex namespace exist from the start, so scripts can write
; local C = xmod.codex at load time. Shipped by the Codex package - xmod reads every configs/extensions-*.ini.
codex
```

## `plugins-codex.ini`

```ini
; Codex scripts - shipped by the Codex package (xmod loads every configs/plugins-*.ini after plugins.ini).
codex_tools.lua            ; "codex" server console command (codex help)
;examples/codex_demo.lua   ; demo: GiveNamedItem hook, money limit (CODEX_README.md)
```

## `extensions-modcreator.ini`

```ini
; ModCreator (modcreator extension): makes the xmod.mc namespace exist from the start, so scripts and
; lib/modcreator.lua can use it at load time. Shipped by the ModCreator package - xmod reads every configs/extensions-*.ini.
mc
```

## `plugins-modcreator.ini`

```ini
; ModCreator - demo mod and examples (all OFF by default: remove the ";" to switch one on, then change the map).
; Your own mod: put it in plugins/<yourmod>/ and list it here or in plugins.ini. The library itself (lib/modcreator.lua)
; is loaded by require("modcreator") and needs no line.
;modcreator/mc_demo.lua
;modcreator/examples/mc_ex_npc.lua
;modcreator/examples/mc_ex_weapon.lua
;modcreator/examples/mc_ex_koth.lua
```

## `users.ini` (header)

```ini
; xmod admins  (AMX Mod X compatible format)
; "auth" "password" "access flags" "account flags"
; Examples (remove the leading ; and edit):
; "STEAM_0:1:12345678"  ""         "abcdefghijklmnopqrstu"  "ce"
; "192.168.1.50"        ""         "abcdefghijklmnopqrstu"  "de"
; "Andrew"              "secret"   "abcdefghijklmnopqrstu"  "a"
; "[MOD]"               "clanpass" "bcefijmu"               "ab"
```
Flags: [[Admin System|Admin-System]].

## `addons/metamod/plugins.ini`

```ini
linux addons/xmod/dlls/xmod_mm_i386.so            ; xmod FIRST
linux addons/xmod/dlls/xmod_query_mm_i386.so      ; then extensions
linux addons/xmod/dlls/xmod_codex_mm_i386.so
linux addons/xmod/dlls/modcreator_mm_i386.so
linux addons/xmod/dlls/xmod_bots_mm_i386.so
; Windows: win32 addons/xmod/dlls/xmod_mm.dll, xmod_query_mm.dll, xmod_codex_mm.dll, modcreator_mm.dll, xmod_bots_mm.dll
```
[[xcmd]] keeps these lines in a managed block (`; ---- xcmd managed ... ----`) and never touches the rest of the file.
