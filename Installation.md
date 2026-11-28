# Installation

This page installs **xmod 0.4.4** on a Counter-Strike 1.6 server (Windows or Linux, dedicated or listen server).
The fastest way is [[xcmd]], which downloads everything from GitHub and builds a folder you upload by FTP. This page shows the
manual way, so you know what every file does.

## Requirements

| | |
|---|---|
| Game | Counter-Strike 1.6 (GoldSrc, 32-bit). Other GoldSrc mods load xmod too, but CS-specific functions (team, money, Ham offsets) assume CS. |
| Engine | HLDS or **ReHLDS** (recommended). A Windows listen server (hosting from the game) works. |
| Game DLL | Stock `mp.dll` / `cs.so`, or **ReGameDLL_CS** (recommended — needed for `reapi:*` hooks). |
| Metamod | **Metamod-R** (recommended) or Metamod-P. |

xmod does **not** need AMX Mod X. Both can run side by side, but you normally replace AMXX with xmod.

## 1. Copy the files

Unzip `xmod_0.4.4.zip` and copy its `addons/` folder into `cstrike/`. You get:

```
cstrike/addons/xmod/
├── dlls/        xmod_mm_i386.so (Linux)  ·  xmod_mm.dll (Windows)  ·  extension dlls (xmod_query_mm…)
├── configs/     xmod.cfg  plugins.ini  plugins-*.ini  extensions.ini  extensions-*.ini  users.ini  maps.ini  ads.ini  query.ini
├── plugins/     *.lua plugins (subfolders allowed: nexus/, examples/, …)
├── lib/         shared Lua libraries: util menu vote json query nexus metalog translator (+ codex, modcreator from their packages)
├── data/        writable: *.kv stores, vaults/, logs/, xmod_errors.log, SQLite files
└── lang/        dictionaries for lib/translator.lua (AMXX format)
```

## 2. Tell Metamod to load xmod

Edit `cstrike/addons/metamod/plugins.ini` and add **one** line for your OS:

```ini
; Linux
linux addons/xmod/dlls/xmod_mm_i386.so

; Windows
win32 addons/xmod/dlls/xmod_mm.dll
```

Extensions (xmod_query, Codex, ModCreator, xbots) are separate Metamod plugins and must come **after** the xmod line:

```ini
linux addons/xmod/dlls/xmod_mm_i386.so
linux addons/xmod/dlls/xmod_query_mm_i386.so
linux addons/xmod/dlls/xmod_codex_mm_i386.so
linux addons/xmod/dlls/modcreator_mm_i386.so
linux addons/xmod/dlls/xmod_bots_mm_i386.so
```
(Windows: `win32 addons/xmod/dlls/xmod_query_mm.dll`, `xmod_codex_mm.dll`, `modcreator_mm.dll`, `xmod_bots_mm.dll`.)

> **Nexus** is built into xmod since 0.4 — it needs no Metamod line. If an old standalone `nexus_mm` line is still there, remove it.

## 3. Make sure Metamod itself is loaded

`cstrike/liblist.gam` must point the game DLL to Metamod:

```
gamedll "addons\metamod\dlls\metamod.dll"
gamedll_linux "addons/metamod/dlls/metamod_i386.so"
```
(Metamod-R ships `metamod_i386.so` / `metamod.dll`. [[xcmd]] writes a standard `liblist.gam` for you if the folder has none.)

## 4. Start the server and check

In the server console:

```
meta list          → xmod should be RUN
xmod version       → xmod 0.4.4 …
xmod plugins       → every plugin, its version, author and state (DISABLED plugins show why)
xmod cmds          → every command registered by plugins
xmod ext           → loaded extensions (query, codex, mc, bot …)
```

## 5. Enable plugins

`addons/xmod/configs/plugins.ini` lists the plugins to load, one file per line, relative to `plugins/`:

```ini
; ';' or '#' start a comment
admin.lua
admin_cmds.lua
mapmanager.lua
nexus/nexus_fx.lua
myplugin.lua
```

Packages ship their own list as `configs/plugins-<name>.ini` (read after `plugins.ini`, in alphabetical order — like AMXX
`plugins-*.ini`), so installing a package never edits your own `plugins.ini`.

Extensions declare their Lua namespace in `configs/extensions.ini` or `configs/extensions-<name>.ini` (e.g. `extensions-codex.ini`
contains one line: `codex`). See [[Configuration Files|Configuration-Files]].

After changing plugins: `xmod reload` (no restart needed). After adding an extension DLL: restart the server.

## Server console commands

| command | |
|---|---|
| `xmod version` | version and build |
| `xmod plugins` | list plugins (and why one is DISABLED) |
| `xmod cmds` | all registered commands |
| `xmod ext` | loaded extensions and their functions |
| `xmod reload` | rebuild the Lua state and run every plugin again (fires `init` and `config`, **not** `precache`) |
| `xmod check` | re-check every plugin file (syntax + every `xmod.*` name) without running it |

## Installing for players (Nexus client, optional)

Nexus features (HUDs, mouse menus…) need the Nexus client on the **player's** PC. See [[Nexus]] → *Player install*. Players
without it play normally; they just don't see those extras.

## Updating

Copy the new zip over the old files. Your edited configs should be kept — with [[xcmd]] (`xcmd update --zip`) this is automatic:
edited configs are never overwritten (the new default is saved as `*.xcmd-new`) and the zip contains only the changed files.

## Uninstalling

Remove the xmod line(s) from `addons/metamod/plugins.ini` and delete `addons/xmod/`.

Next: [[Your First Plugin|Your-First-Plugin]].
