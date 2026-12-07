# Games (including online)

Checked: 2026-08-29 PT. This collects things you can play, modify, or browse as a directory. Not the Steam bestsellers chart.

---

## 1. Lists and directories

| Name | URL | Notes |
|---|---|---|
| [michelpereira/awesome-open-source-games](https://github.com/michelpereira/awesome-open-source-games) | 3,038 star | games with source |
| [godotengine/awesome-godot](https://github.com/godotengine/awesome-godot) | 10,665 | Godot plugins and games |
| [hstcscolor/awesome-gameserver-cn](https://github.com/hstcscolor/awesome-gameserver-cn) | 1,957 | Chinese-language game-server material |
| [itch.io](https://itch.io/) | site | indie store / browser games / jams |
| [Flashpoint Archive](https://flashpointarchive.org/) | site | preserves web games. The site has claimed 100k+ entries (Flash / Shockwave / HTML5). New site in 2026-06 |
| [4399](https://www.4399.com/) | site | Chinese browser-game directory. Flashpoint’s fpcurator can collect from here |
| [Galaxy](https://galaxy.click/) · [galaxy/click](https://codeberg.org/galaxy/click) | site (MIT source) | Incremental / browser-game directory. Official: iframes the game’s original host; no ads or paid features. Optional account features (playtime, completion, non-automatic cloud saves). Harvest 2026-12-07, family 7 |
| [Kongregate](https://www.kongregate.com/), [Newgrounds](https://www.newgrounds.com/), [Poki](https://poki.com/) | sites | HTML5 / old Flash portals still running |

Internet Archive also has a Flash online library. Poki / CrazyGames are traffic sites. Use them as directories, not as homework.

---

## 2. Open-source games (learnable, or you can run a private server)

| Project | star | Notes |
|---|---:|---|
| [godotengine/godot](https://github.com/godotengine/godot) | 116,365 | engine. Worth more to study than a AAA title |
| [luanti-org/luanti](https://github.com/luanti-org/luanti) | 13,522 | formerly Minetest. Voxels. You can run your own server |
| [veloren/veloren](https://github.com/veloren/veloren) | 7,512 | open-source multiplayer sandbox RPG |
| [OpenRA/OpenRA](https://github.com/OpenRA/OpenRA) | 17,299 | Westwood RTS rebuilt as open source |
| [endless-sky/endless-sky](https://github.com/endless-sky/endless-sky) | 7,526 | 2D space |
| [0ad/0ad](https://github.com/0ad/0ad) | 2,823 | historical RTS. GitHub mirror is marked DEPRECATED. Source is on gitea.wildfiregames.com |
| [CleverRaven/Cataclysm-DDA](https://github.com/CleverRaven/Cataclysm-DDA) | 13,052 | turn-based survival. Huge content volume |

---

## 3. Launchers / emulators (tools for playing games)

| Project | star |
|---|---:|
| [lutris/lutris](https://github.com/lutris/lutris) | 10,202 |
| [Heroic-Games-Launcher/HeroicGamesLauncher](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher) | 12,094 |
| [bottlesdevs/Bottles](https://github.com/bottlesdevs/Bottles) | 8,752 |
| [libretro/RetroArch](https://github.com/libretro/RetroArch) | 13,714 |
| [dolphin-emu/dolphin](https://github.com/dolphin-emu/dolphin) | 15,458 |
| [PCSX2/pcsx2](https://github.com/PCSX2/pcsx2) | 15,414 |
| [RPCS3/rpcs3](https://github.com/RPCS3/rpcs3) | 19,599 |

Yuzu and other Switch emulator repos are gone from the original URLs. Do not write dead links.

---

## 4. How to dig for online small games (ones you do not already know)

- itch.io by tag: `browser`, `one-button`, `incremental`
- Flashpoint filtered by original site: 4399, Coolmath, Kongregate
- Personal sites like neal.fun (one author, a string of small experiments) are cleaner than portals
- Prototypes demoed in FOSDEM / GDC talks
- Do not treat “another io reskin” as a discovery

When collecting, write: playable as a single-player webpage / needs an account / needs a downloaded launcher.


---

## 5. Weekly harvest · 2026-10-12 (source 7 · Games)

### Isometry (Dark Mode Games)

- Name: Isometry
- URL: https://dark-mode-games.itch.io/isometry · docs https://darkmodegames.github.io/guide/ · https://darkmodegames.github.io/manual/ · editor https://dark-mode-games.itch.io/isometry-editor
- Class: isometric RPG framework / data-driven campaign tool (Godot; downloadable on Win / macOS / Linux)
- Paid: free (itch open beta is downloadable; donations welcome). Asset license is CC0; the GitHub link on itch currently 404s, so treat the binary + public docs as the source of truth
- Learnable slice: a whole campaign is written in YAML/JSON, not engine code — units, skills, dice expressions, flying terrain, CLI multiplayer; study “data is the game” instead of wrapping another engine
- Why new: the catalog already has engines / open-source finished games / launchers, but not this “single executable + data-only campaign” isometric RPG framework

### Flashpoint Web (darkraise/flashpoint-web)

- Name: Flashpoint Web
- URL: https://github.com/darkraise/flashpoint-web · Demo https://flash.quangtc.dev
- Class: self-hosted web frontend (talks to a local Flashpoint Archive; Docker / Node)
- Paid: free open source (GPL-3.0)
- Learnable slice: Ruffle for Flash, native HTML5; a multi-user / play-stats / playlist browser shell on top of a local Flashpoint library, instead of installing another desktop Launcher
- Why new: games.md already has Flashpoint Archive itself, but not the self-hosted web UI layer; matches this week’s “filter web games by original site” digging method
