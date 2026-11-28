# translator — Multi-language Texts (`require("translator")`)

`lib/translator.lua` gives every player texts in **his** language. Dictionaries use the **AMX Mod X dictionary format**, so AMXX
`data/lang/*.txt` files work unchanged.

## Dictionaries — `addons/xmod/lang/<name>.txt`

```ini
; comment (also // and #)
[en]
SHOP_TITLE = Shop
SHOP_BOUGHT = {g}[Shop] {y}You bought {t}%s
KILLS_ONE = %d kill
KILLS = %d kills
[ro]
SHOP_TITLE = Magazin
SHOP_BOUGHT = {g}[Shop] {y}Ai cumparat {t}%s
KILLS_ONE = %d kill
KILLS_FEW = %d kill-uri
KILLS = %d de kill-uri
```
- `[code]` sections (`en`, `ro`, `pt_br`/`pt-BR`, case-insensitive), `KEY = text` (key chars `[A-Za-z0-9_.-]`), `^n` newline, `^t` tab.
- Colour codes stay (`{g} {y} {t} {red}` or `^1 ^3 ^4`).
- Multi-line text: a line `KEY:`, then the lines, ended by a line with only `:`.
- Arguments: `%s %d %i %f %x %c`, or **one table** for named placeholders: `tr(id, "MSG", {name = "Bob", n = 3})` with `MSG = {name} has {n}`.
  AMXX `%L` is not supported. A wrong format never raises.

## Player language

The player's choice (`say /lang` menu, `xmod_lang <code>`, `T.set_lang`; saved by SteamID) > his `setinfo lang xx` (if
`xmod_lang_setinfo 1`) > the server language `xmod_language` (default `en`). Id 0 = the server language.

Missing key fallback: player language → its base (`pt_br` → `pt`) → server language → `en` → any language that has it → the key itself.
Missing texts are logged once (metalog logger `translator`).

The built-in dictionary `lang/common.txt` (`T.common`) has en, ro, es, de, fr, pt, ru, pl, tr for `YES NO ON OFF ENABLED DISABLED BACK NEXT EXIT
CLOSE SECONDS MINUTES PLAYER ADMIN NO_ACCESS NOT_FOUND`.

## API

```lua
local T  = require("translator")
local tr = T.load("shop")                     -- lang/shop.txt (missing file = empty dictionary)
tr:add("de", { SHOP_TITLE = "Laden" })        -- add texts from Lua (chainable)

tr(id, "SHOP_BOUGHT", "AK-47")                -- text in the player's language  (= tr:get(id, key, ...))
tr:in_lang("ro", "SHOP_TITLE")                -- explicit language
tr:chat(id | 0, "SHOP_BOUGHT", "AK-47")       -- xmod.msg.chat; 0 = every player, each in HIS language
tr:print(id | 0, "center" | "console" | "chat", key, ...)
tr:hud(id | 0, { y = 0.3, hold = 3 }, key, ...)
tr:console(id, key, ...)                      -- player console, or server console for 0
tr:plural(id, "KILLS", n, ...)                -- KILLS_ONE / KILLS_FEW / KILLS_MANY by the language's rule, fallback KILLS
```

Dictionary methods: `tr:add(code, tbl)` · `tr:set(code, key, text)` · `tr:has(key [, code])` · `tr:keys([code])` · `tr:langs_list()` ·
`tr:missing()` → `{ [code] = {missing keys} }` · `tr:reload()` · `tr:raw(code, key)` → `template, code_used` · fields `tr.name`, `tr.file`, `tr.langs`.

Module: `T.load(name [, file])` · `T.new(name)` · `T.dict(name)` · `T.dicts()` · `T.lang(id)` → code · `T.set_lang(id, code [, save = true])` → bool
(fires event **`lang_changed`**(id, old, new)) · `T.reset_lang(id)` · `T.server_lang()` · `T.languages()` · `T.lang_name(code)` · `T.menu(id)` ·
`T.t(id, key, ...)` (search every dictionary) · `T.format(tpl, ...)` · `T.parse(text)` · `T.code("pt-BR")` → `"pt_br"` · `T.plural_form(code, n)` ·
`T.reload()` · `T.common` · `T.NAMES` · `T.CONFIG` · `T.VERSION`.

### Plural rules
ro: 1 = ONE, 0 and 2–19 (mod 100) = FEW, else MANY ("20 **de** kill-uri") · ru/uk/sr/hr: ONE 1, 21, 31…; FEW 2–4, 22–24…; MANY ·
pl: ONE 1; FEW 2–4, 22–24…; MANY · cs/sk: ONE 1; FEW 2–4; MANY · fr/pt: 0 and 1 = ONE · others: 1 = ONE. FEW falls back to MANY, then to the plain key.

## Cvars and commands

| | |
|---|---|
| `xmod_language` | server language (AMXX `amx_language`) |
| `xmod_lang_players 1` | players may choose (AMXX `amx_client_languages`) |
| `xmod_lang_setinfo 1` | use the client's `setinfo lang` |
| say `/lang` `/language` `/limba` | language menu |
| `xmod_lang [code \| reset]` | client console |
| `xmod_lang_list` · `xmod_lang_check [dictionary]` · `xmod_lang_reload` | server console |

## Example

```lua
xmod.register("Shop", "1.0", "Andrew")
local tr = require("translator").load("shop")

xmod.cmd.say("/shop", "", function(id)
  if xmod.player.money(id) < 1000 then return tr:chat(id, "SHOP_NO_MONEY", 1000) end
  require("menu").show(id, { title = tr(id, "SHOP_TITLE"), items = { { tr(id, "SHOP_HP"), "hp" } },
    on_select = function(pid, label) tr:chat(pid, "SHOP_BOUGHT", label) end })
end)

xmod.on("lang_changed", function(id)
  -- redraw this player's HUD in the new language
end)
```

### Rules
- Never build a sentence by concatenating translated fragments (word order differs) — one key with arguments.
- Translate per player when sending (`tr:chat(0, …)`), never once for everybody.
- Keys in UPPER_CASE with a plugin prefix (`SHOP_`).

## Porting from AMXX

| AMXX | xmod |
|---|---|
| `register_dictionary("shop.txt")` | `local tr = require("translator").load("shop")` |
| `client_print(id, print_chat, "%L", id, "KEY", a)` | `tr:print(id, "chat", "KEY", a)` / colour: `tr:chat(id, "KEY", a)` |
| `client_print(0, …, "%L", LANG_PLAYER, "KEY")` | `tr:chat(0, "KEY")` |
| `formatex(buf, …, "%L", id, "KEY")` | `local s = tr(id, "KEY")` |
| `LANG_SERVER` | `tr(0, "KEY")` |
| `amx_language` / `amx_client_languages` | `xmod_language` / `xmod_lang_players` |

Example plugin: `plugins/examples/translator_demo.lua` with `lang/translator_demo.txt`.
