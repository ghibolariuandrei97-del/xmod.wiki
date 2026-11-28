# API — Storage: Vaults, Key-Value Stores and Files

| | use for | file |
|---|---|---|
| **`xmod.vault`** | player data, anything structured (numbers, strings, booleans, **tables**) with timestamps | `data/vaults/<name>.vault` |
| `xmod.kv` | simple string key → string value stores | `data/<store>.kv` |
| `xmod.fs` | reading/writing text files | `addons/xmod/…` |
| [[xmod_query|xmod-Query]] | SQLite / MySQL databases (async) | `data/*.db` or a server |

---

## `xmod.vault` — the nVault replacement

Values keep their type: integers, floats, strings, booleans and **tables** (arrays, nested). Every entry has a timestamp
(unix seconds) for pruning. Files are written atomically with a `.bak` backup and a checksum: a damaged file is restored from
the backup automatically. Saved on map end, shutdown, `v:save()`, and every 2 minutes when changed.

```lua
local v = xmod.vault.open("ranks")        -- name: 1..48 characters of [A-Za-z0-9_-]
```

| method | |
|---|---|
| `v:set(key, value [, timestamp])` | key: string or number (1..255 bytes); `value = nil` removes; functions cannot be stored |
| `v:get(key [, default])` → value, ts | |
| `v:has(key)` → bool | |
| `v:remove(key)` | |
| `v:touch(key [, ts])` | update the timestamp (keeps the entry alive for pruning) |
| `v:timestamp(key)` | |
| `v:incr(key [, by = 1])` → new value | counters |
| `v:keys([prefix])` → sorted list | |
| `v:each(function(key, value, ts) … end [, prefix])` | return `false` from the function to stop |
| `v:count()` · `v:clear()` · `v:save()` | |
| `v:prune(older_than_seconds)` → removed | entries with timestamp 0 are never pruned |
| `v:prune(start_ts, end_ts)` → removed | |
| `xmod.vault.list()` → names | all vaults |

```lua
local v = xmod.vault.open("rpg")

xmod.on("client_putinserver", function(id)
  if xmod.player.is_bot(id) then return end
  local d = xmod.player.data(id)
  d.save = v:get(xmod.player.steamid(id), { level = 1, xp = 0, items = {} })
  v:touch(xmod.player.steamid(id))
end)

xmod.on("client_disconnect", function(id)
  local d = xmod.player.data(id)
  if d.save then v:set(xmod.player.steamid(id), d.save) end
end)

-- counters
v:incr("total_kills")

-- delete players not seen for 30 days (at map start)
xmod.on("init", function() v:prune(30 * 24 * 3600) end)

-- top list
local rows = {}
v:each(function(key, val) if type(val) == "table" then rows[#rows + 1] = { key, val.level } end end)
table.sort(rows, function(a, b) return a[2] > b[2] end)
```

**nVault → vault:** `nvault_open` → `xmod.vault.open`, `nvault_get/set` → `v:get/set`, `nvault_touch` → `v:touch`,
`nvault_prune` → `v:prune`, nvault-array / `^n`-packed strings → store a real table.

---

## `xmod.kv` — string stores

| function | |
|---|---|
| `xmod.kv.get(store, key [, default])` → string | |
| `xmod.kv.set(store, key, value)` | values are strings |
| `xmod.kv.del(store, key)` | |
| `xmod.kv.keys(store [, prefix])` → list | |
| `xmod.kv.save(store)` | flushed automatically on map end / shutdown |

```lua
xmod.kv.set("bans", xmod.player.steamid(id), tostring(os.time() + 3600))
local until_ts = tonumber(xmod.kv.get("bans", sid, "0"))
```

---

## `xmod.fs` — files

| function | |
|---|---|
| `xmod.fs.read(rel)` → string \| nil | relative to `addons/xmod/` |
| `xmod.fs.read_game(rel)` | relative to the mod dir (`mapcycle.txt`, `server.cfg`, `maps/de_dust2.txt`) |
| `xmod.fs.write(rel, text [, append])` | **only** `data/…` and `configs/…` |
| `xmod.fs.exists(rel)` · `xmod.fs.exists_game(rel)` | |

Paths containing `..`, absolute paths and `:` are rejected. xmod cannot create folders (ship them in your package).

```lua
-- read a config file of your plugin
local text = xmod.fs.read("configs/shop.ini") or ""
for line in text:gmatch("[^\r\n]+") do
  if not line:match("^%s*[;#]") then
    local name, price = line:match("^(%S+)%s+(%d+)")
    if name then prices[name] = tonumber(price) end
  end
end

-- append a log line
xmod.fs.write("data/shop.log", os.date("%Y-%m-%d %H:%M:%S ") .. "bought ak47\n", true)

-- JSON files
local json = require("json")
xmod.fs.write("data/state.json", json.encode(state, true))
local state2 = json.decode(xmod.fs.read("data/state.json") or "{}")
```
