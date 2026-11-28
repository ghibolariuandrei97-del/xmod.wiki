# xmod_query — SQL, HTTP and Sockets (`xmod.query.*`)

`xmod_query` is an extension (ships with xmod) that gives Lua **asynchronous** database, HTTP(S) and socket access. Nothing blocks the
server: the work runs on worker threads and your callback runs later on the game thread.

## Install

1. `addons/metamod/plugins.ini`, **after** the xmod line:
   ```
   linux addons/xmod/dlls/xmod_query_mm_i386.so
   win32 addons/xmod/dlls/xmod_query_mm.dll
   ```
2. `configs/extensions.ini` contains `query` (default).
3. Settings, credentials and allow-lists: `configs/query.ini`. **Scripts never see passwords** — they only ask for a profile by name.

Check: `xmod ext`, or in Lua `xmod.ext.available("query")`, `xmod.query.status()`.

## The async convention

**The last argument is a callback `function(err, result)`.** `err` is `nil` on success, otherwise a string (and `result` is nil). The call returns a
job id at once; the callback runs later on the game thread (never while your current function is still running).

- `xmod.async.cancel(job_id)` drops the callback (the work is not interrupted).
- Callbacks are dropped after `xmod reload` or when your plugin was disabled.
- **Always re-check `xmod.player.connected(id)` inside callbacks** — the player may have left.
- Do not call `xmod.query.*` at the top level of a file (extensions attach after scripts load) — use `config`, `init`, events, commands.

## Status

| function | |
|---|---|
| `status()` | `{version, sqlite, mysql (bool), mysql_note, http, profiles, open_databases, open_sockets}` |
| `profiles()` | `{ {name, driver}, … }` |
| `reload_config()` | re-read `query.ini` (open connections keep working) |

## SQL (SQLite and MySQL / MariaDB)

| function | result |
|---|---|
| `open(profile, cb)` | `db` handle (an integer). `profile` = `[db:NAME]` in query.ini |
| `exec(db, sql [, params], cb)` | `{rows = { {col = value, …}, … }, columns = {…}, affected, insert_id, truncated}` |
| `close(db, cb)` | |

- `params` is an array for `?` placeholders (numbers, strings, booleans; SQL NULL = `require("query").NULL`). **Always use placeholders for text a
  player typed.**
- NULL columns are absent from a row (`row.col == nil`).
- All `exec` calls on one handle run **in the order you call them, one at a time** — fire `BEGIN`, statements, `COMMIT` without nesting callbacks.
- Results are capped at `max_rows` (then `truncated = true`).
- Open one handle in `config` and keep it; do not open one per query.
- SQLite files live in `addons/xmod/data/`. SQLite accepts several `;`-separated statements when there are no params; MySQL takes one statement per `exec`.

```lua
local db

xmod.on("config", function()
  if db or not xmod.ext.available("query") then return end
  xmod.query.open("main", function(err, h)
    if err then return xmod.error(err) end
    db = h
    xmod.query.exec(db, "CREATE TABLE IF NOT EXISTS pts ("
        .. "steamid TEXT PRIMARY KEY, name TEXT, points INTEGER NOT NULL DEFAULT 0)",
      function(e) if e then xmod.error(e) end end)
  end)
end)

local function add_points(id, n)
  if not db or xmod.player.is_bot(id) then return end
  xmod.query.exec(db, "INSERT INTO pts(steamid, name, points) VALUES(?, ?, ?) "
    .. "ON CONFLICT(steamid) DO UPDATE SET points = points + excluded.points, name = excluded.name",
    { xmod.player.steamid(id), xmod.player.name(id), n }, function(err) if err then xmod.error(err) end end)
end

xmod.cmd.say("/points", "", function(id)
  if not db then return end
  xmod.query.exec(db, "SELECT points FROM pts WHERE steamid = ?", { xmod.player.steamid(id) }, function(err, res)
    if err or not xmod.player.connected(id) then return end
    local p = res.rows[1] and res.rows[1].points or 0
    xmod.msg.chat(id, "{g}[pts] {y}You have {t}" .. p .. "{y} points")
  end)
end)

xmod.cmd.say("/top", "", function(id)
  if not db then return end
  xmod.query.exec(db, "SELECT name, points FROM pts ORDER BY points DESC LIMIT 5", function(err, res)
    if err or not xmod.player.connected(id) then return end
    for i, r in ipairs(res.rows) do xmod.msg.chat(id, ("{g}%d. {t}%s {y}%d"):format(i, r.name or "?", r.points)) end
  end)
end)
```

### Transactions
```lua
xmod.query.exec(db, "BEGIN", function() end)
for _, row in ipairs(batch) do xmod.query.exec(db, "INSERT INTO log(t, msg) VALUES(?, ?)", { row.t, row.msg }, function() end) end
xmod.query.exec(db, "COMMIT", function(err) if err then xmod.error(err) end end)
```

### Helper library `require("query")`
```lua
local Q = require("query")
Q.NULL                                              -- SQL NULL in parameter lists
Q.with("main", function(db, done)                   -- open, use, close
  xmod.query.exec(db, "DELETE FROM pts WHERE points = 0", function() done() end)
end, function(err) xmod.error(err) end)
```

## HTTP(S)

| function | result |
|---|---|
| `http_get(url [, opts], cb)` | `{status, body, headers (lower-case keys), truncated, backend}` |
| `http_post(url, body [, opts], cb)` | same |
| `http(method, url [, opts], cb)` | any method (`"PUT"`, `"DELETE"` …) |

`opts`: `headers = {["Content-Type"] = "application/json"}`, `body`, `timeout` (seconds), `max_bytes`, `follow` (redirects, default true).
A 404 / 500 is a **normal result** (check `status`); `err` is only for network / TLS / timeout / not-allowed.
HTTPS is built in on Windows; on Linux it needs the 32-bit libcurl installed (plain http works without).

```lua
local json = require("json")

-- Discord webhook
local function discord(text)
  xmod.query.http_post("https://discord.com/api/webhooks/XXX/YYY", json.encode({ content = text }),
    { headers = { ["Content-Type"] = "application/json" }, timeout = 5 },
    function(err, res) if err then xmod.error("discord: " .. err) end end)
end

-- read a JSON API
xmod.query.http_get("https://api.example.com/motd", { timeout = 5 }, function(err, res)
  if err or res.status ~= 200 then return end
  local data = json.decode(res.body)
  if data then xmod.msg.chat(0, "{g}[MOTD] {y}" .. tostring(data.text)) end
end)
```

## Sockets

| function | result |
|---|---|
| `tcp_request(host, port, data [, opts], cb)` | connect, send, read, close → `{data, bytes, timed_out, closed}`. opts: `timeout`, `max_bytes`, `read_until = "\n"`, `read = false` (send only) |
| `udp_request(host, port, data [, opts], cb)` | `{data, from}` |
| `resolve(host, cb)` | list of IPs |
| `tcp_open(host, port [, opts], cb)` | persistent handle |
| `tcp_send(h, data [, opts], cb)` | bytes |
| `tcp_recv(h [, opts], cb)` | `{data, bytes, timed_out, closed}` |
| `tcp_close(h, cb)` | calls on one handle run in order |

Hosts must be allowed by `http_allow` / `socket_allow` in query.ini. No listening (server) sockets.

```lua
-- query another GoldSrc server (A2S_INFO)
xmod.query.udp_request("1.2.3.4", 27015, "\255\255\255\255TSource Engine Query\0", { timeout = 2 }, function(err, res)
  if not err then print(#res.data .. " bytes from " .. res.from) end
end)
```

## `configs/query.ini`

```ini
[settings]
max_rows            = 10000      ; rows per SQL result
max_response_bytes  = 1048576    ; HTTP body / socket read limit
default_timeout     = 10
max_timeout         = 60
max_connections     = 8          ; open DB connections per profile
max_sockets         = 16
http_allow          = *          ; e.g. api.example.com, *.mycompany.net, 127.0.0.1   (restrict it if you run scripts you did not write!)
socket_allow        = *          ; e.g. 127.0.0.1:27015, game.example.com:*
; log_requests  = 1
; ca_file       = /path/to/cacert.pem
; curl_library  = /usr/lib32/libcurl.so.4
; mysql_library = /usr/lib32/libmariadb.so.3

[db:main]
driver = sqlite
file   = xmod.db                 ; in addons/xmod/data/  (":memory:" = throw-away)

; [db:stats]
; driver   = mysql
; host     = 127.0.0.1
; port     = 3306
; user     = xmod
; pass     = change-me
; database = xmod
; charset  = utf8mb4
; timeout  = 5
; read_timeout = 30
```
A value may contain `;` or `#` when it is glued to other characters (`pass = p@ss;word#1` works); ` ; comment` needs spaces around the `;`.

## Async tuning (xmod.cfg)

`xmod_async_threads 4` (max 16) · `xmod_async_budget_ms 2` (ms per frame spent delivering results) · `xmod_async_queue_max 4096`.
`xmod.async.stats()` shows threads, running, queued and pending jobs.

Example plugin: `plugins/examples/query_demo.lua`.
