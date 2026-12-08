# xmod Wiki

**xmod** is a next-generation scripting platform for **Counter-Strike 1.6 / GoldSrc** servers. It is a Metamod plugin that replaces the
AMX Mod X Pawn virtual machine with **Lua 5.4**: plugins are plain `.lua` text files, there is nothing to compile, and
`xmod reload` hot-reloads every script while the server keeps running.

Around the core there is a whole ecosystem:

| Part | What it is | Lua namespace |
|---|---|---|
| [[xmod Core|Core-Overview]] | The Metamod plugin: events, players, entities, messages, commands, cvars, timers, storage, Ham and ReAPI hooks | `xmod.*` (alias `x`) |
| [[Libraries|Libraries]] | `util`, `menu`, `vote`, `json`, `metalog`, `translator`, `query`, `nexus`, `codex`, `modcreator` | `require("name")` |
| [[Nexus|Nexus]] | Client extension built into xmod: real HUDs, mouse menus, keys, camera, 3D shapes, lights, per-player entity looks | `require("nexus")`, `xmod.nexus.*` |
| [[xmod_query|xmod-Query]] | Extension: async SQLite / MySQL, HTTP(S), TCP / UDP sockets | `xmod.query.*` |
| [[Codex|Codex]] | Extension: call, hook and patch any native function (Orpheu + Okapi successor) | `xmod.codex.*`, `require("codex")` |
| [[ModCreator|ModCreator]] | Extension + framework for making whole mods: entities, NPC AI, rounds, custom weapons, teams, objectives | `xmod.mc.*`, `require("modcreator")` |
| [[xbots|xbots]] | Extension + Lua brain: human-like bots with navigation, memory, chat | `xmod.bot.*`, `xmod.call("xbots.*")` |
| [[xcmd|xcmd]] | Stand-alone app (Windows / Linux): install packages, build FTP upload folders, live monitor, tactical map, world server browser | — |

> Current versions: **xmod 0.4.5** (Nexus 3 built in) · **Codex 1.2.1** · **xmod_physics 1.0.0** · **ModCreator 1.0.0** · **xbots 1.0.3** · **xmod_query** (ships with xmod) · **xcmd 1.1.0**

---

## Where to start

**I run a server and want to install xmod**
1. [[Installation]] — files, Metamod line, first start, checking it works
2. [[xcmd]] — the easy way: `xcmd setup regamedll --dir D:\upload --zip` builds a ready-to-upload folder
3. [[Configuration Files|Configuration-Files]] — `xmod.cfg`, `plugins.ini`, `users.ini`, …
4. [[Admin System|Admin-System]] — admins, access flags, commands

**I want to write plugins**
1. [[Your First Plugin|Your-First-Plugin]] — a complete step-by-step tutorial
2. [[Plugin Lifecycle and Sandbox|Plugin-Lifecycle]] — when your code runs and what it may do
3. [[Events]] — the event bus, every built-in event
4. API reference: [[Core|API-Core]] · [[Players|API-Player]] · [[Entities|API-Entity]] · [[Messages|API-Messages]] · [[Commands|API-Commands]] · [[Cvars|API-Cvars]] · [[Timers|API-Timers]] · [[Storage|API-Storage]] · [[Sound & Precache|API-Sound-Precache]] · [[Fullpack & Performance|API-Fullpack-Performance]]
5. Hooks: [[Ham hooks|Hooks-Ham]] · [[ReAPI hooks|Hooks-ReAPI]] · [[User messages|Hooks-Messages]]
6. [[Cookbook]] — copy-paste recipes
7. [[Coming from AMX Mod X|Porting-from-AMXX]] — Pawn → Lua cheat sheet

**I want to make a whole mod (zombie, NPC waves, custom weapons…)**
→ [[ModCreator]] · [[ModCreator Entities & NPCs|ModCreator-Entities-NPCs]] · [[ModCreator Rounds, Teams & Objectives|ModCreator-Rounds-Teams-Objectives]] · [[ModCreator Weapons|ModCreator-Weapons]] · [[ModCreator Tools & Native API|ModCreator-Native-API]]

**I want to touch native game code (signatures, hooks, memory)**
→ [[Codex]] · [[Codex Functions & Types|Codex-Functions-Types]] · [[Codex Hooks|Codex-Hooks]] · [[Codex Finding Code|Codex-Finding-Code]] · [[Codex Memory & Patches|Codex-Memory-Patches]] · [[Codex Library & Console|Codex-Library-Console]] · [[Codex Recipes|Codex-Recipes]]

**I want to write a native C++ extension**
→ [[Writing Extensions|Writing-Extensions]]

**Something broke**
→ [[Troubleshooting & FAQ|Troubleshooting]] · [[Function Index|Function-Index]]

---

## xmod in 20 lines

```lua
xmod.register("Welcome", "1.0", "Andrew")             -- plugin name, version, author

xmod.cvar.create("welcome_hp", "150")                  -- a cvar (read it inside handlers)

xmod.on("client_putinserver", function(id)            -- an event
  xmod.msg.chat(id, "{g}[Welcome] {y}Hello {t}" .. xmod.player.name(id) .. "{y}!")
end)

xmod.on("ham:spawn:player:post", function(id)         -- a Ham hook (works on stock CS)
  if xmod.player.alive(id) then
    xmod.player.set_health(id, xmod.cvar.int("welcome_hp"))
  end
end)

xmod.cmd.say("/hp", "", function(id)                  -- a chat command for everybody
  xmod.msg.chat(id, "{g}[Welcome] {y}You have {t}" .. xmod.player.health(id) .. "{y} HP")
end)
```
Save as `addons/xmod/plugins/welcome.lua`, add `welcome.lua` to `addons/xmod/configs/plugins.ini`, type `xmod reload` in the server console. Done.

---

## Why xmod

- **No compiler.** Edit a `.lua` file, `xmod reload`, test. Errors show the exact source line, its neighbours, a plain-language hint and *"did you mean xmod.msg.chat?"* for typos.
- **Safe by design.** Each plugin runs in its own sandbox. A watchdog aborts any script call that runs longer than 100 ms, memory is capped at 96 MB, a plugin that throws 25 errors is disabled on its own — the server keeps running.
- **Everything is an event.** Engine events, user messages, Ham virtual hooks and ReGameDLL hookchains all use one function: `xmod.on(...)`.
- **Real data types.** `xmod.vault` stores numbers, strings, booleans and nested tables (an nVault + nVault-array replacement with backups and checksums).
- **Async I/O.** SQL, HTTP and sockets never block the server (`xmod.query`).
- **Client side.** Nexus draws real HUDs, mouse menus and 3D shapes on players' screens.
- **Windows and Linux**, listen servers and dedicated servers, stock CS and ReGameDLL.

## Links
- Repository: <https://github.com/ghibolariuandrei97-del/xmod> (release zips are in the repository root)
- AI knowledge files shipped with the packages: `xmod_skills.md`, `codex_skills.md`, `modcreator_skills.md`, `xmod_skills_bots.md` — give them to an AI assistant to write plugins for you.
