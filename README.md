# FeatherLauncher client extras

Extra game files for [FeatherLauncher](https://eaglercraftlaunchers.github.io/featherlauncher/), hosted here because the main site
is close to GitHub Pages' 1 GB limit. Served at https://eaglercraftlaunchers.github.io/featherlauncher-clientextras/

| Folder | Client | Source |
| --- | --- | --- |
| `enhanced-1.14.4-wasm` | Enhanced Client 1.14.4 (0.3 stable) | by Hylex Clients, st4rf1re.space |
| `opus-26.2` | Opus Client 26.2 | by Hylex Clients, st4rf1re.space |
| `modpack2-1.14.4-wasm` | Eaglercraft 1.14.4 Modpack Version 2 - Christmas (replaced Version 1) | by Hylex Clients, st4rf1re.space |
| `festivecraft-1.8.8-wasm` | Halloween FestiveCraft 1.8.8 | by Hylex Clients, st4rf1re.space |
| `1.20.6-wasm` | EaglercraftX 1.20.6 WASM-GC offline | sent by Vardhika |
| `chromium-26.2` | Chromium Client 26.2 offline (Launcher, Standard, Shaders) | chromiumclient.com |
| `chromium-26.3-wasm`, `chromium-1.16.1-wasm`, `chromium-1.12.2-js`, `chromium-1.8.8-wasm`, `chromium-1.8.8-js` | Chromium's other versions, each one gzipped page (FeatherLauncher's `scripts/prepare-chromium-versions.py`, then `split-big-client-gz.py`) | chromiumclient.com |

GitHub takes files up to 100 MB, so bigger clients have their game assets split into `assets.epw.0`, `assets.epw.1`, ...
A small script in each `index.html` (marked `/*feather-epw*/`) downloads the parts and joins them before the game starts.
FeatherLauncher's "Download offline" rebuilds the original single HTML file in the browser.
Every page also reads `?joinServer=wss://...` (marked `/*feather-join*/`) so FeatherLauncher's Servers page can join a server.

Chromium's two game pages are stored as `<page>.html.0` (the start of the page, with a `<base>` placeholder) and `<page>-<build date>-0.bin`, `-1.bin`, ...
(the rest of the page, with join support added, gzipped and cut into pieces). `<page>.html` itself is a small page (marked `/*feather-parts*/`)
that downloads the pieces, unpacks and joins them and opens the result. Update them with FeatherLauncher's `scripts/split-chromium.py`.

Opus is one gzipped page in `opus-0.bin`, `-1.bin`, ... (made by FeatherLauncher's `scripts/split-big-client-gz.py`). Its page sets
`localStorageNamespace: "_eaglercraftOpus"`, so it has its own profile, which FeatherLauncher keeps on the player's username and skin.
