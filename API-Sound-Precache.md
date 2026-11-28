# API — Sound and Precache

## `xmod.precache.*` — only inside the `precache` event

| function | |
|---|---|
| `xmod.precache.model(path)` → index | `.mdl`, `.spr`, `.bsp` only |
| `xmod.precache.sound(path)` → index | path **relative to `sound/`** (`"weapons/mymod/shot.wav"`, not `"sound/weapons/…"`) |
| `xmod.precache.generic(path)` → index | any file the client must download (`gfx/…png` for Nexus, `.mp3`, `.txt`) |

They return the engine index, or **0** when the precache was refused — **the server never crashes**: outside the precache event,
file missing on the server, a non-model given to `model()`, a `sound/` prefix given to `sound()`, a bad path, or the engine list
nearly full (512). Every refusal is logged with your plugin's file and line.

```lua
local beam_spr
xmod.on("precache", function()
  xmod.precache.model("models/mymod/v_sword.mdl")
  xmod.precache.sound("mymod/hit.wav")                   -- = cstrike/sound/mymod/hit.wav
  xmod.precache.generic("gfx/mymod/icon.png")             -- for a Nexus HUD image
  beam_spr = xmod.precache.model("sprites/laserbeam.spr")
end)
```
Precache does **not** run again after `xmod reload` (the map already started) — restart the map after adding new files.
ModCreator's `MC.precache.model/sound(path)` can be called at load time: it registers the file for every map.

## `xmod.sound.emit(ent, channel, sample [, volume = 1, attn = 0.8, flags = 0, pitch = 100])`

Channels: `xmod.sound.CHAN_AUTO` (0), `CHAN_WEAPON` (1), `CHAN_VOICE` (2), `CHAN_ITEM` (3).

```lua
xmod.sound.emit(id, xmod.sound.CHAN_VOICE, "mymod/hit.wav")
xmod.sound.emit(id, xmod.sound.CHAN_ITEM, "items/smallmedkit1.wav", 1.0, 0.8, 0, 110)
```

To play a sound only for one player use the client command `spk`/`mp3` via messages, or Nexus `N.sound(id, path)` /
`N.sound3d(id, path, {pos = …})` / `N.music(id, "sound/x/theme.mp3")`.

## Blocking / replacing game sounds

```lua
xmod.on("emit_sound", function(ent, channel, sample, volume, attn, flags, pitch)
  if sample == "weapons/knife_hit1.wav" then
    xmod.sound.emit(ent, channel, "mymod/claw_hit.wav", volume, attn, flags, pitch)
    return true                        -- block the original
  end
end)
```
