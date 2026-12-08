# xcmd 1.1 — "SteamCMD for xmod"

**xcmd** is one stand-alone program for everything around an xmod server: build install / update packages ready for FTP, manage mods like npm, a
live monitor (players, money, HP, weapons, CPU, RAM, graphs), a live top-down **tactical map**, and a **world server browser** of xmod servers.

Single file, no runtime: `xcmd.exe` (Windows 10/11, 32 and 64 bit) · `xcmd` (Linux 64-bit) · `xcmd-i386` (Linux 32-bit).

```
xcmd                         full-screen app: Home · Monitor · Map · Mods · Browser   (tab / 1-5 / F1-F5 switch, q quits)
```

## Quick start (FTP servers — nothing from Steam)

Most people rent a server and upload files by FTP. xcmd downloads everything from GitHub into a folder on **your PC** and makes a zip:

```
xcmd setup regamedll --dir D:\upload --zip
```
→ `D:\upload\` (a `cstrike/` tree), `D:\upload_upload.zip`, and `D:\upload\XCMD_UPLOAD.txt` telling you exactly what to upload and which lines the server
needs. Upload the contents into your server's game folder. Done.

### Profiles

| profile | contents | for |
|---|---|---|
| `xmod` | xmod alone | the server already has Metamod |
| `metamod` | xmod + Metamod-R | a server without Metamod |
| `regamedll` | xmod + Metamod-R + ReGameDLL | + the ReGameDLL hooks (`xmod.reapi`) |
| `rehlds` | xmod + Metamod-R + ReGameDLL + ReHLDS | the whole Re stack |
| `all` | everything: Re stack + xmod + query + Codex + ModCreator + xbots | |

Every profile also installs the **xcmd agent** (live data for the monitor/map; `--no-agent` skips it) and writes a standard `liblist.gam` that loads Metamod if
the folder has none.

### Updating by FTP
```
xcmd update --dir D:\upload --zip
```
The zip contains **only the files that changed** ("nothing changed" if none). Your edited configs are never overwritten.

### Windows or Linux binaries
By default xcmd puts the server binaries for **both** OSes (or what the folder already has). `--os linux` or `--os windows` keeps only one.

## All commands

| command | |
|---|---|
| `xcmd` | the full-screen app |
| `xcmd setup <profile> --dir D [--zip]` | `xmod \| metamod \| regamedll \| rehlds \| all` from GitHub, ready for FTP |
| `xcmd install hlds --dir D` | optional: a complete HLDS through Valve's SteamCMD |
| `xcmd install <pkg...>` | `hlds rehlds regamedll metamod xmod codex modcreator xbot query agent <mod> all` — dependencies come automatically |
| `xcmd update [pkg...] [--zip]` | newest releases (`--zip`: only the changed files) |
| `xcmd start [--map M --port P --maxplayers N --rcon PW]` | run the local server (and save it for the monitor) |
| `xcmd search [text]` | the library (your GitHub repo + upstream releases) |
| `xcmd info <pkg>` | details |
| `xcmd list` | installed packages |
| `xcmd enable \| disable \| remove <pkg>` | manage |
| `xcmd mods` | library UI |
| `xcmd monitor [ip:port] [--rcon PW]` | "htop" for your servers |
| `xcmd map [ip:port] [--rcon PW] [--maps DIR] [--bsp FILE]` | live tactical map (`DIR` = your CS 1.6 `cstrike/maps`) |
| `xcmd browser` | every xmod server in the world |
| `xcmd servers [ls \| add <ip:port> [--name N] [--rcon PW] [--dir D] \| rm <ip:port\|name>]` | saved servers |
| `xcmd doctor` | checks this machine and the server |
| `xcmd dir [path]` | show / set the default server folder |

Flags for every command: `--dir D` (default `C:\hlds` on Windows, `~/hlds` on Linux; changed by `xcmd dir`) · `--os linux|windows|both` · `--zip` · `--no-agent` ·
`--plain` (no full-screen UI) · `--force` · `--repo owner/name`.

## The app

| tab | keys |
|---|---|
| **Home** | `↑↓` select, `enter` run, `a`–`e` build a profile (xmod / metamod / regamedll / rehlds / all, with zip), `u` update with zip, `f` change folder, `d` doctor, `m` `t` `l` `w` jump to tabs |
| **Monitor** | `↑↓` select a server, `enter` tactical map, `a` add server, `p` rcon password, `d` delete |
| **Map** | `n` names, `c` view cones, `←→` other server, `esc` back to the monitor |
| **Mods** | `i` install, `u` update, `e` enable/disable, `x` remove, `/` search |
| **Browser** | `s` scan the world, `a` xmod only / all, `/` filter, `enter` add to the monitor |

Switch tabs with `tab`, `shift+tab`, `1`–`5` or `F1`–`F5`; `q` quits.

## Package library (mods like npm)

Packages come from:
- **ReHLDS, ReGameDLL_CS, Metamod-R:** the latest GitHub release of github.com/rehlds.
- **xmod and its packages:** the repository `ghibolariuandrei97-del/xmod`. xcmd recognises the files in its root (`xmod_0.4.5.zip`, `xmod_codex_1.2.1.zip`, `xmod_physics_1.0.0.zip`,
  `xmod_bots_1.0.3.zip`, `modCreator.zip`, `war3.lua`, any `name_1.2.zip` mod).
- **HLDS:** only when you ask (`xcmd install hlds`), through SteamCMD.

```
xcmd search zombie
xcmd info xzombie
xcmd install xzombie            # + ModCreator / Codex / xbots / query when the mod needs them
xcmd disable xzombie            # renames its plugins-*.ini to .disabled (and its metamod lines)
xcmd enable xzombie
xcmd remove xzombie             # removes its files, keeps configs you edited
xcmd list
```
Automatic dependencies: a mod whose Lua uses `require("modcreator")` / `xmod.mc.`, `xmod.codex.`, `xmod.bot.`, `xmod.query.` gets that package installed.
A single `.lua` package is placed in `plugins/` with its own `configs/plugins-<name>.ini`.

### The registry `xcmd.json` (repository root)

Optional. Gives names, descriptions, versions and dependencies; every entry overrides what xcmd detects from file names. A mod listed there appears in the
library only once its file is in the repository.

```json
{
  "packages": [
    { "name": "xmod", "title": "xmod core", "version": "0.4.5", "file": "xmod_0.4.5.zip" },
    { "name": "codex", "version": "1.2.1", "file": "xmod_codex_1.2.1.zip" },
    { "name": "xbot", "title": "xbots", "version": "1.0.3", "file": "xmod_bots_1.0.3.zip", "namespace": "bot" },
    { "name": "modcreator", "title": "ModCreator", "version": "1.0.0", "file": "modCreator.zip" },
    { "name": "war3", "title": "Warcraft 3 FT", "kind": "plugin", "version": "1.0", "file": "war3.lua",
      "description": "Warcraft 3 races, skills and levels for CS 1.6.", "tags": ["rpg", "war3"], "requires": ["xmod"] },
    { "name": "xzombie", "title": "XZombie", "kind": "mod", "version": "1.0.1", "file": "xzombie_1.0.1.zip",
      "description": "Zombie mod with Nexus HUD, Nemesis mode and effects.", "tags": ["zombie"], "requires": ["xmod"] }
  ]
}
```
Fields: `name, title, version, kind (core|extension|mod|plugin), description, tags, file` (path in the repo) or `url, requires, metamod` (dll base names),
`namespace` (extension namespace), `plugins` (lines for `configs/plugins-<name>.ini` when the zip has none), `order`.

**Publishing a mod:** put `mymod_1.0.zip` (with an `addons/xmod/…` tree, ideally its own `configs/plugins-mymod.ini`) in the repository root, add an entry to
`xcmd.json`. Everyone can then `xcmd install mymod`.

## Live monitor and tactical map

The monitor shows, per server: name, map, players, ping; with the agent: per player money, HP, armor, weapon, K/D, ping; server fps and frame time; CPU and
RAM (for a server on the same machine); graphs. The map draws the BSP as a coloured height map seen from above and the players on it — **T and CT positions,
view cones, names, a team panel, a kill feed**.

### The xcmd agent (`addons/xmod/plugins/xcmd_agent.lua`)

Installed by `xcmd setup` / `xcmd install agent` together with `configs/plugins-xcmd.ini` (turn it off with `xcmd disable agent`). It:
- writes `addons/xmod/data/xcmd_live.json` 4× per second (read directly when xcmd runs on the server machine);
- answers the server command **`xcmd_dump`** (JSON in chunks) — this is how a remote xcmd reads it over **rcon**;
- publishes the `FCVAR_SERVER` cvar `xmod_version`, so the browser can see a server runs xmod.

Cvars: `xcmd_live_rate 4` (writes per second, 0 = off) · `xcmd_live_stats 1` (uses `xmod.stats` for fps / frame time).

### Remote servers (rcon)
1. Set `rcon_password` in the server's `server.cfg`.
2. `xcmd monitor 1.2.3.4:27015 --rcon PASSWORD` (or in the Monitor tab: `a` add server, `p` rcon password).
3. Every rcon poll prints a line in the server console. With ReHLDS: `sv_rcon_condebug 0` hides them.
Without the agent / rcon you still get name, map, players and ping (A2S queries).

### Map images
The map needs the map's `.bsp`. xcmd looks in the server folder, `~/.xcmd/maps/`, the folder from `--maps`, the default folder and the usual Steam CS 1.6
folders. For a server on another PC point it once at your game:
```
xcmd map --maps "C:\Program Files (x86)\Steam\steamapps\common\Half-Life\cstrike\maps"
xcmd map --bsp de_custom.bsp           # copy one file into ~/.xcmd/maps
```
Without the `.bsp` the players are drawn on an empty grid.

## Server browser
`xcmd browser` (or the Browser tab, `s`) asks the Steam master servers for every CS 1.6 server, queries them, and shows the ones running xmod (the
`xmod_version` rule) — `a` toggles all servers. `enter` adds one to your monitor.

## Safety
- Edited configs are never overwritten: the new default is saved next to it as `*.xcmd-new`.
- `addons/metamod/plugins.ini` gets **one managed block** (`; ---- xcmd managed ... ----`); `metamod/config.ini` is never touched.
- `liblist.gam` is backed up once (`liblist.gam.xcmd-bak`).
- On Windows, DLLs locked by a running server are saved as `*.xcmd-pending`.
- Unchanged files are skipped.
- State per server: `<server>/.xcmd/state.json`; settings: `~/.xcmd/config.json`; log of the last run: `~/.xcmd/last.log`.

## Environment variables

| variable | |
|---|---|
| `XCMD_GITHUB_TOKEN` / `GITHUB_TOKEN` | GitHub token (the API allows 60 requests/hour without one) |
| `XCMD_REPO` | another repository (`owner/name`), same as `--repo` |
| `XCMD_HOME` | instead of `~/.xcmd` |
| `XCMD_PLAIN=1` | plain output, no full-screen UI |
| `XCMD_FORCE=1` | reinstall even when the version is unchanged (same as `--force`) |
| `XCMD_GLYPHS=unicode\|safe` | force fancy / safe glyphs (safe glyphs are used automatically in the old Windows console) |
| `XCMD_STEAMCMD`, `XCMD_STEAMCMD_URL` | use your own SteamCMD |
| `XCMD_GITHUB_API`, `XCMD_GITHUB_RAW` | other API / raw endpoints (mirrors, testing) |

## Troubleshooting

| problem | |
|---|---|
| Monitor shows players but the **Map** shows nothing / "no live data" | the agent is missing or old (copy the new `xcmd_agent.lua`), or the rcon password is not set in xcmd (`p`) |
| The map has no picture | xcmd can't find `maps/<map>.bsp` — use `--maps` |
| `rate limit` from GitHub | set `XCMD_GITHUB_TOKEN` |
| Strange characters in the Windows console | use Windows Terminal, or `set XCMD_GLYPHS=safe` |
| What did it do? | `~/.xcmd/last.log`, `xcmd doctor` |

## Build from source
`source/` in the zip: Go 1.22+ → `go mod tidy && go build -trimpath -ldflags "-s -w" -o xcmd .` (`GOOS=windows GOARCH=386` for `xcmd.exe`). Libraries: Bubble
Tea, Lip Gloss, Bubbles.
