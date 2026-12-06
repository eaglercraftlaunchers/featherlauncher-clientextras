# FeatherLauncher client extras

Extra game files for [FeatherLauncher](https://eaglercraftlaunchers.github.io/featherlauncher/), hosted here because the main site
is close to GitHub Pages' 1 GB limit. Served at https://eaglercraftlaunchers.github.io/featherlauncher-clientextras/

| Folder | Client | Source |
| --- | --- | --- |
| `enhanced-1.14.4-wasm` | Enhanced Client 1.14.4 (0.3 stable) | by Hylex Clients, st4rf1re.space |
| `modpack-1.14.4-wasm` | Eaglercraft 1.14.4 Modpack Version 1 | by Hylex Clients, st4rf1re.space |
| `festivecraft-1.8.8-wasm` | Halloween FestiveCraft 1.8.8 | by Hylex Clients, st4rf1re.space |

GitHub takes files up to 100 MB, so bigger clients have their game assets split into `assets.epw.0`, `assets.epw.1`, ...
A small script in each `index.html` (marked `/*feather-epw*/`) downloads the parts and joins them before the game starts.
FeatherLauncher's "Download offline" rebuilds the original single HTML file in the browser.
Every page also reads `?joinServer=wss://...` (marked `/*feather-join*/`) so FeatherLauncher's Servers page can join a server.
