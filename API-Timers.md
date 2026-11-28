# API — Timers (`xmod.timer.*`)

| function | |
|---|---|
| `after(seconds, fn, ...)` → id | run once |
| `every(seconds, fn, ...)` → id | repeat forever |
| `times(count, seconds, fn, ...)` → id | repeat `count` times |
| `cancel(id)` | stop it |

- Extra arguments after `fn` are passed to the callback.
- **Return `false` from the callback to cancel the timer.**
- Timers **survive map changes**. They are dropped on `xmod reload` (the plugin runs again and creates new ones).
- A callback must finish within `xmod_script_timeout` (100 ms). Split heavy work over several timer ticks.
- `after(0, fn)` runs on the next frame (useful to leave the current hook first).

```lua
-- countdown 5..1
local left = 5
xmod.timer.times(5, 1.0, function()
  xmod.msg.print(0, "center", "Starting in " .. left)
  left = left - 1
end)

-- regeneration while alive
xmod.on("ham:spawn:player:post", function(id)
  local d = xmod.player.data(id)
  if d.regen then xmod.timer.cancel(d.regen) end
  d.regen = xmod.timer.every(1.0, function(pid)
    if not xmod.player.connected(pid) or not xmod.player.alive(pid) then return false end   -- stop
    local hp = xmod.player.health(pid)
    if hp < 100 then xmod.player.set_health(pid, math.min(100, hp + 5)) end
  end, id)
end)

-- a periodic job for the whole server
xmod.timer.every(60, function()
  xmod.msg.chat(0, "{g}[Info] {y}Visit our forum!")
end)
```

AMXX: `set_task(2.0, "fn", id)` → `xmod.timer.after(2.0, fn, id)`; `set_task(1.0, "fn", id, _, _, "b")` → `xmod.timer.every`;
`remove_task(id)` → `xmod.timer.cancel(timer_id)` (keep the id the function returned).
