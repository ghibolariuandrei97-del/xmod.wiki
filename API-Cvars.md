# API — Cvars (`xmod.cvar.*`)

| function | |
|---|---|
| `create(name, default [, flags])` | create a cvar (no-op if it already exists). Flags: `xmod.cvar.SERVER` (4, shown to server browsers), `ARCHIVE` (1), `PROTECTED` (32), `SPONLY` (64), combine with `\|` |
| `get(name)` → string | |
| `num(name)` → float | |
| `int(name)` → integer | |
| `set(name, value)` | value may not contain `"`, `;` or a newline |
| `exists(name)` → bool | |
| `watch(name, fn(name, old, new))` | called when the value changes (polled 2× per second) |
| `query_client(id, cvarname, fn(id, cvar, value))` | ask a player's client for one of its cvars (needs engine support) |

**Rules**
- Create cvars at the top level of the plugin; **read them inside handlers or in the `config` event** — the top level runs
  before `xmod.cfg` is executed.
- Prefix names with your plugin name (`shop_price_ak`).
- `get/num/int` return an empty value for `rcon_password` and protected cvars (`sv_password`).

```lua
xmod.cvar.create("shop_enabled", "1")
xmod.cvar.create("shop_price_hp", "1500")

xmod.cmd.say("/hp", "", function(id)
  if xmod.cvar.int("shop_enabled") == 0 then return end
  local price = xmod.cvar.int("shop_price_hp")
  if xmod.player.money(id) < price then return xmod.msg.chat(id, "{g}[Shop] {y}Not enough money") end
  xmod.player.set_money(id, xmod.player.money(id) - price)
  xmod.player.set_health(id, xmod.player.health(id) + 50)
end)

-- react to changes live
xmod.cvar.watch("mp_freezetime", function(name, old, new)
  xmod.server_print(("freezetime changed %s -> %s"):format(old, new))
end)

-- check a client cvar
xmod.cvar.query_client(id, "fps_max", function(pid, cvar, value)
  if tonumber(value) and tonumber(value) > 101 then xmod.msg.chat(pid, "{g}Please use fps_max 100") end
end)

-- a public cvar visible in server browsers (the xcmd agent does this with xmod_version)
xmod.cvar.create("mymod_version", "1.0", xmod.cvar.SERVER)
```

Put the values you want into `addons/xmod/configs/xmod.cfg` (executed every map start before `config`).
