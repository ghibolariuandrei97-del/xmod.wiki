# API — AddToFullPack, Performance and Diagnostics

## AddToFullPack

`AddToFullPack` decides, for every entity × every client × every frame, whether and how the entity is sent to that client. It is
the **hottest hook** in GoldSrc (a full server sees 1–3 million calls per second).

### Lua hook (flexible, expensive)

```lua
-- must be registered at plugin TOP LEVEL while the server starts (restart the server after adding it)
xmod.on("add_to_full_pack", function(ent, host, is_player)
  if hidden[host] and hidden[host][ent] then return true end      -- true = not sent to this client
end)

xmod.on("add_to_full_pack:post", function(ent, host, is_player, ret)
  if is_player == 1 and same_team(ent, host) then
    xmod.fullpack.set_render(xmod.RENDER_NORMAL, 16, xmod.FX_GLOWSHELL, 0, 255, 0)   -- teammates glow green for this viewer only
  end
end)
```
Inside `add_to_full_pack:post` only:

| function | |
|---|---|
| `xmod.fullpack.set_render(mode, amount, fx, r, g, b)` | `nil` keeps a value |
| `xmod.fullpack.get_render()` | |
| `xmod.fullpack.set_effects(mask)` | `EF_*` |
| `xmod.fullpack.set_origin(x, y, z)` | where this client sees it |

The hook is installed lazily: servers where no plugin registered it pay nothing.

### Native hide table (fast path — use this)

No Lua per entity: C++ applies a table every frame (~14 ns per check).

| function | |
|---|---|
| `xmod.fullpack.native()` | call **once at plugin load** (installs the hook) |
| `xmod.fullpack.hide(host, ent, true \| false)` | hide `ent` from client `host` |
| `xmod.fullpack.hide_all(ent, true \| false)` | hide from everyone |
| `xmod.fullpack.clear()` | reset (also cleared on map change) |

```lua
xmod.fullpack.native()
-- decide at 1 Hz, apply natively every frame
xmod.timer.every(1.0, function()
  for _, host in ipairs(xmod.player.all()) do
    for _, other in ipairs(xmod.player.all()) do
      xmod.fullpack.hide(host, other, host ~= other and is_invisible(other))
    end
  end
end)
```
Per-viewer looks for Nexus players also exist client-side: `N.entity`, `N.glow` ([[Nexus]]).

## Profiling — `xmod.stats`

| function | |
|---|---|
| `xmod.stats.enable(bool)` | |
| `xmod.stats.reset()` | |
| `xmod.stats.get()` | list `{name, calls, total_us, avg_us, max_us, handlers}` sorted by CPU time (names: event names, `<timers>`, `<commands>`) |
| `xmod.stats.info()` | `{frames, wall_s, fps, lua_kb, on, frame_ms_avg, frame_ms_max}` |

Call counts are exact; timing is sampled (every call for the first 256, then 1 in 16), so it costs ~10 ns per event and `max_us`
is the slowest *sampled* call (use `frame_ms_max` to spot hitches).

```lua
xmod.stats.enable(true)
xmod.cmd.server("myprof", function()
  for i, s in ipairs(xmod.stats.get()) do
    if i > 10 then break end
    xmod.server_print(("%-30s calls=%d avg=%.2fus max=%.1fus"):format(s.name, s.calls, s.avg_us, s.max_us))
  end
  local inf = xmod.stats.info()
  xmod.server_print(("fps %.0f  frame avg %.2f ms  max %.2f ms  lua %d KB"):format(inf.fps, inf.frame_ms_avg, inf.frame_ms_max, inf.lua_kb))
end)
```
The [[xcmd]] monitor shows server fps and frame time from `xmod.stats` through the xcmd agent.

## What things cost

Real listen server (Windows build, 1 human + bots, 20 000 add_to_full_pack calls/s): a counter-only Lua handler ≈ 0.63 µs per call
(~1.3 % of a core at that rate); once-per-frame events (prethink, cmd_start, frame) show 3–30 µs per call because their code is cold in
cache. Mock-engine micro-benchmarks (3 GHz-class core, warm caches): empty Lua call ~13 ns · `xmod.player.health(id)` ~18 ns ·
`xmod.ent.get(e, "health")` ~27 ns (`"origin"` ~50 ns) · `xmod.cvar.int` ~200 ns · `string.format` ~450 ns · table creation ~105 ns ·
one hooked call from the engine ~85–180 ns.

A full 20-player server: Lua `add_to_full_pack` handlers cost 10–50 % of a core; the native hide table ~2 %.

**Rule: per-entity / per-frame hooks should do almost nothing in Lua. Decide in Lua at low frequency, apply natively.**

Tips:
- Use `think:<classname>` / `touch:<classname>` instead of the generic `think` / `touch`.
- Cache cvar values in `config` + `xmod.cvar.watch` instead of reading them in `prethink`.
- `xmod.trace.line_n` instead of `xmod.trace.line` in loops.
- Avoid creating tables in hot handlers.

## The diagnostics plugin `xmod_debug.lua`

Enable `xmod_debug.lua` in `plugins.ini` (settings in `configs/xmod_debug.cfg`). It logs everything to `data/xmod_debug.log`, writes
PERFORMANCE REPORTS from `xmod.stats`, and has console commands:

| command | |
|---|---|
| `xmod_dbg test` | API self-test (PASS/FAIL per function) |
| `xmod_dbg bench` | micro-benchmarks |
| `xmod_dbg mode 0-4` | AddToFullPack stress test: 0 idle · 1 counter · 2 lookups · 3 real Lua work · 4 native hide table (set `atfp_register = 1` and restart first) |

Settings: `report_interval`, `autostats`, `log_players`, `log_chat`, `log_commands`, `log_messages`, `log_damage`, `hot_sample`,
`ham_log`, `reapi_log`, `warn_cpu_pct`, `warn_max_ms`, `atfp_*` — see [[Configuration Files|Configuration-Files]].
