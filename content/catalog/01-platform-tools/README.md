# 1. Platform & everyday tools

Detail tables: [learnable-desktop.md](../../learnable-desktop.md) · [learnable-mobile.md](../../learnable-mobile.md) · [mobile-utility-tools.md](../../mobile-utility-tools.md) · [ui-settings-binding-stacks.md](../../ui-settings-binding-stacks.md) · [harvest-mobile-utilities.md](../../harvest-mobile-utilities.md) · [learnable-web-tools.md](../../learnable-web-tools.md) · [tools-by-platform.md](../../tools-by-platform.md)

## 1.1 Windows classics

| Name | URL | Form | Open-source counterpart |
|---|---|---|---|
| Total Commander | [ghisler.com](https://www.ghisler.com/) | shareware | [doublecmd/doublecmd](https://github.com/doublecmd/doublecmd) 4,454 |
| Sysinternals Suite | [Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite) | **Free closed-source**. Do not check for new versions | Some tools later landed in Microsoft docs. The Suite itself is not an open-source GitHub repo |
| DiskGenius | [diskgenius.com](https://www.diskgenius.com/) | free + Pro | No official repo |
| Rufus | [pbatard/rufus](https://github.com/pbatard/rufus) 37,469 | **Open source** GPL-3.0 | Itself |
| Snipaste | [snipaste.com](https://www.snipaste.com/) | free + Pro | Feedback repo Snipaste/feedback 3,679 |
| Quicker | [getquicker.net](https://getquicker.net/) | free + Pro | Feedback repo cuiliang/Quicker 617 |
| Everything | [voidtools.com](https://www.voidtools.com/) | **Free closed-source** (donation / commercial license exists) | Instant filename search |
| Staged | [staged.gg](https://staged.gg) | closed-source **buyout**. Site (2026-11-22): Windows 11 64-bit **24H2+**; free full-feature demo; listed launch price €14.99 (struck regular €19.99). 14-day refund stated. Do not treat the euro amount as independently audited | Virtual display / “Game Stage” for games; signed driver. Not open source |

## 1.2 Window managers, launchers, menu bar

**Open source**

| Repo | star | License |
|---|---:|---|
| [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | 138,209 | MIT |
| [rxhanson/Rectangle](https://github.com/rxhanson/Rectangle) | 29,773 | |
| [nikitabobko/AeroSpace](https://github.com/nikitabobko/AeroSpace) | 22,742 | MIT |
| [asmvik/yabai](https://github.com/asmvik/yabai) | 29,520 | MIT |
| [lwouis/alt-tab-macos](https://github.com/lwouis/alt-tab-macos) | 16,224 | GPL-3.0 |
| [exelban/stats](https://github.com/exelban/stats) | 41,509 | MIT |
| [jordanbaird/Ice](https://github.com/jordanbaird/Ice) | 29,442 | GPL-3.0 |

**Free closed-source / paid**

| Name | Site | Form | Open-source counterpart |
|---|---|---|---|
| Raycast | [raycast.com](https://www.raycast.com/) | personal free closed-source + Pro subscription | PowerToys Run |
| Alfred | [alfredapp.com](https://www.alfredapp.com/) | free shell + Powerpack buyout | Same |
| Magnet | [magnet.crowdcafe.com](https://magnet.crowdcafe.com/) | buyout | Rectangle / FancyZones |
| Bartender | [macbartender.com](https://www.macbartender.com/) | buyout | Hidden / Ice |
| WindoWizard | [okaapps.com/product/0000000001](https://okaapps.com/product/0000000001) | free closed-source (site). Product ID is a placeholder | Rectangle / FancyZones |

## 1.3 Screenshots, sync, sending

**Open source**

| Repo | star | License |
|---|---:|---|
| [ShareX/ShareX](https://github.com/ShareX/ShareX) | 39,374 | GPL-3.0 |
| [p0deje/Maccy](https://github.com/p0deje/Maccy) | 21,378 | MIT |
| [obsproject/obs-studio](https://github.com/obsproject/obs-studio) | 75,601 | GPL-2.0 |
| [localsend/localsend](https://github.com/localsend/localsend) | 89,691 | Apache-2.0 |
| [syncthing/syncthing](https://github.com/syncthing/syncthing) | 88,114 | MPL-2.0 |
| [immich-app/immich](https://github.com/immich-app/immich) | 112,940 | AGPL-3.0 |

Harvest 2026-12-14 (exploratory source: Flathub recently-added feed): [tonyantony300/dashbeam](https://github.com/tonyantony300/dashbeam) · [dashbeam.net](https://dashbeam.net) 10,490 (2026-12-14) AGPL-3.0 — DashBeam, peer-to-peer file transfer for Windows, macOS, Linux, Android, a CLI, and a browser receiver at app.dashbeam.net (README says the web path has limited throughput). Nearby discovery uses mDNS; remote sends use pairing codes or one-time tickets/links/QR; README claims TLS 1.3 end-to-end encryption, BLAKE3 verification, resume, and optional self-hosted relays. No iOS build is listed. Throughput figures in the README are the project's own reports, not measured here. A paid "DashBeam Pro" is announced as coming; no price. Distinct from LocalSend (LAN) and Syncthing (continuous sync).

**Free closed-source / paid**

| Name | Site | Form | Open-source counterpart |
|---|---|---|---|
| CleanShot X | [cleanshot.com](https://cleanshot.com/) | buyout | ShareX |
| Dropbox | [dropbox.com](https://www.dropbox.com/) | free quota + subscription | Syncthing |
| iCloud Drive / AirDrop | Apple | bundled with the OS, closed-source | LocalSend / Syncthing |
| uPaste | [okaapps.com/product/1503649026](https://okaapps.com/product/1503649026) | free closed-source; IAP not verified | Maccy |
| Omi Screen Recorder | [okaapps.com/product/1592987853](https://okaapps.com/product/1592987853) | free closed-source; IAP not verified | ShareX / OBS |

## 1.4 Editors, terminals, vaults, flashcards, notes

**Open source:** [microsoft/vscode](https://github.com/microsoft/vscode) 190,040 · [microsoft/terminal](https://github.com/microsoft/terminal) 104,735 · [iina/iina](https://github.com/iina/iina) 46,135 · [keepassxreboot/keepassxc](https://github.com/keepassxreboot/keepassxc) 28,601 · [ankitects/anki](https://github.com/ankitects/anki) 30,124 · [laurent22/joplin](https://github.com/laurent22/joplin) 56,156 · [zed-industries/zed](https://github.com/zed-industries/zed) (already in [learnable-desktop.md](../../learnable-desktop.md) §5; commercial company, editor core open source; do not add a second independent product page) · [zellij-org/zellij](https://github.com/zellij-org/zellij) 36,177 MIT (2026-11-22) — terminal **workspace / multiplexer**, not an editor and not a container runtime · [squidowl/halloy](https://github.com/squidowl/halloy) 4,638 GPL-3.0 (2026-11-22) — desktop **IRC client** ([halloy.chat](https://halloy.chat)); not a self-hosted chat server

**Free closed-source / paid**

| Name | Site | Form | Open-source counterpart |
|---|---|---|---|
| Obsidian | [obsidian.md](https://obsidian.md/) | personal use free closed-source; Sync / Publish paid | Joplin / Logseq |
| 1Password | [1password.com](https://1password.com/) | subscription | KeePassXC / Bitwarden |
| Notion | [notion.com](https://www.notion.com/) | free quota + subscription | Joplin |
| AnkiMobile | App Store | buyout (desktop Anki is open source) | Anki desktop / AnkiDroid |
| Oka To Do | [okaapps.com/product/1521634562mac](https://okaapps.com/product/1521634562mac) | free closed-source + IAP (Pro 1 year $9.99, 1 month $2.99) | |
| Numi | [numi.app](https://numi.app) · [buy](https://numi.app/buy/) | closed-source **buyout** (site: Mac / Windows / Linux). Do not invent a price | natural-language calculator; not an open-source row |

**Agent skill packs (open source, harvest 2026-10-19)**

| Repo | star (2026-10-19) | License | Notes |
|---|---:|---|---|
| [cursor/plugins pstack](https://github.com/cursor/plugins/tree/main/pstack) | 12,760 (whole `cursor/plugins` repo) | MIT (pstack directory LICENSE, Lauren Tan; plugin.json v0.15.27) | Cursor agent-workflow skill stack (`/poteto-mode` playbooks: research, design, implement, review, debug). Slow-then-fast; write little, accurate code. Also installable into Claude Code via the `cursor/plugins` marketplace |
| [michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude) | 2,976 | MIT | pstack ported to Claude Code, Codex, Copilot, Pi, OpenCode, Gemini, and similar harnesses. Tracks upstream; extra policy forks in `tools/forks.json` |
| [backnotprop/pstack](https://github.com/backnotprop/pstack) | 2,234 | MIT | Standalone pstack mirror (Agent Skills directory). `npx skills add backnotprop/pstack` into various agents. Upstream README kept as-is |

**Free closed-source / paid:** none in this skill-pack harvest.

Agent browsers (desktop GUI + skill, harvest 2026-11-22): see §1.8 below. Headless engines / HTML toolkits / CDP controllers: §1.9. Unrelated to [egoist/mygo](https://github.com/egoist/mygo) in §1.7.

## 1.5 Mobile

**Paid (store paid charts that can be homework):** AnkiMobile, Paprika ([paprikaapp.com](https://www.paprikaapp.com/)), Streaks ([streaks.app](https://streaks.app/)), Things ([culturedcode.com/things](https://culturedcode.com/things/)), PhotoPills, SkyView, Procreate Pocket.

**Free closed-source from big companies (only the piece you can peel off):** Google/Microsoft Authenticator → TOTP; CapCut → timeline; Duolingo → SRS pacing. ChatGPT / TikTok free-chart headliners are not homework.

**Open-source companions:** Anki, LocalSend, Syncthing, [offa/android-foss](https://github.com/offa/android-foss) 11,052. Later harvest: [Gander](https://github.com/mokshablr/gander) · [Network Scanner](https://github.com/usamaiqb/network-scanner) · [De1984](https://github.com/dorumrr/de1984) · [DroidFRPD](https://github.com/donmor/DroidFRPD) · [Universal Installer](https://github.com/pass-with-high-score/universal-installer) · [Haven](https://github.com/GlassHaven/Haven) · LensCast · WGControl · Clean Your TV · WiProber · ArrowLoop · [Shizako](https://github.com/cr1437/Shizako) (harvest 2026-12-07). Detail: [mobile-utility-tools.md](../../mobile-utility-tools.md) · [tools-by-platform.md](../../tools-by-platform.md) §8.1.

**Free closed-source (OKA Apps, okaapps.com, harvest 2026-10-11):** macOS-first vendor set; some iOS/iPadOS/tvOS; **no Android or Windows**. All closed-source. **Open source:** none. **Paid-upfront SKUs:** none. Stated App Store IAP only for [Oka Unarchiver](https://okaapps.com/product/1441507725) (lifetime VIP $7.99, monthly $1.99, yearly $4.99) and [Oka To Do](https://okaapps.com/product/1521634562mac) (Pro 1 year $9.99, 1 month $2.99). Full 26-row tables: [tools-by-platform.md](../../tools-by-platform.md) §8.1.

## 1.6 Web tools

**Open source:** it-tools 40,406 · Stirling-PDF 90,918 · Squoosh 25,759 · pdf.js 53,802 · Excalidraw 130,774 · Penpot 59,377 · CyberChef 35,694 · Docling (MIT) · ConvertX (AGPL-3.0; self-hosted)

**Free closed-source / paid**

| Name | Site | Form | Open-source counterpart |
|---|---|---|---|
| Photopea | [photopea.com](https://www.photopea.com/) | free closed-source + ad-removal subscription | canvas / layers; a full clone is not realistic |
| iLovePDF | [ilovepdf.com](https://www.ilovepdf.com/) | free + Premium | Stirling-PDF |
| Figma | [figma.com](https://www.figma.com/) | free quota + subscription | Penpot / tldraw |
| Canva | [canva.com](https://www.canva.com/) | free quota + Pro | Excalidraw only for the whiteboard slice |

## 1.7 Desktop GUI frameworks & embeddable JS runtimes

Harvest 2026-11-08. Stars as of 2026-11-08 GitHub API. Two **independent** Go projects (no dependency either way). Desktop GUI stacks in frozen [11-lang-compare](../11-lang-compare/README.md) are not expanded. MyGo also in [learnable-desktop.md](../../learnable-desktop.md) §9; moejs stays here (library, not a desktop app). Detail also in [tools-by-platform.md](../../tools-by-platform.md) §8.1.

### Desktop GUI frameworks

**Open source**

| Repo | star (2026-11-08) | License | Notes |
|---|---:|---|---|
| [egoist/mygo](https://github.com/egoist/mygo) · [mygo.egoist.dev](https://mygo.egoist.dev) | 5,356 | MIT | Go desktop framework for **macOS 12+ / Windows 10–11 / Linux** (x64 and arm64). Each window is GPU-drawn native UI (`ui` package; Metal on macOS, Direct3D 11 on Windows; Linux native UI needs GTK 3) or the OS WebView (WKWebView / WebKitGTK 4.1 / WebView2); one app can mix both. README: generated TypeScript clients for bound Go services, desktop APIs (windows, menus, tray, dialogs, notifications, global shortcuts, deep links, file associations, and more), cgo-free cross-compilation, installers and signed auto-updates. Native-UI-only apps need no WebView runtime. Learnable slice: hybrid native+WebView desktop shell as a single Go binary, without bundling a browser. Free OSS |

**Free closed-source / paid:** none in this harvest. Do not invent prices.

### Embeddable JS runtimes (Go)

**Open source**

| Repo | star (2026-11-08) | License | Notes |
|---|---:|---|---|
| [MoeForge/moejs](https://github.com/MoeForge/moejs) | 474 | Apache-2.0 | Embeddable **pure-Go** JavaScript runtime for in-process plugins: ES modules, async/await, Go interop; host-controlled imports; interrupt from any goroutine; per-runtime memory limits. Optional `eventloop` and `webapi` packages; optional `node` fs stays inside a host directory when you install it. **Not** a Node.js replacement. `CompileTS` strips types the way Node does; enums, value namespaces, and other TypeScript that changes runtime semantics fail. Host-controlled limits are not an unconditional security boundary. **Alpha** — API may change. Smaller community than the usual harvest cutoff; included by request. Old [Calcium-Ion/moejs](https://github.com/Calcium-Ion/moejs) redirects here. Learnable slice: embed a JS plugin host in Go without cgo. Independent of MyGo |

**Free closed-source / paid:** none in this harvest. Do not invent prices.

## 1.8 Agent browsers (harvest 2026-11-22)

Stars as of 2026-11-22 GitHub API. A **desktop GUI browser** plus an MIT skill/SDK — not a headless-browser library, not Rust, and **not** [egoist/mygo](https://github.com/egoist/mygo) (§1.7). Frozen [11-lang-compare](../11-lang-compare/README.md) not expanded. Detail: [learnable-desktop.md](../../learnable-desktop.md) §10 · [tools-by-platform.md](../../tools-by-platform.md) §8.1.

**Open source (skill / SDK repo)**

| Repo | star (2026-11-22) | License | Notes |
|---|---:|---|---|
| [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite) · [lite.ego.app](https://lite.ego.app) · docs [lite.ego.app/document](https://lite.ego.app/document/) | 23,964 | MIT (this repo) | `ego-browser` JavaScript/TypeScript SDK and agent Skill (Node 22+ to build). Agents (Claude Code, Codex, Cursor, or a custom CLI) drive the installed ego lite app through in-page JS tools: snapshot, fill, click, wait, navigate, capture. CONTRIBUTING: the **browser application and native bindings are not in this repo**; GitHub Releases ship the SDK/Skill payload, not the installer. Learnable slice: skill + SDK that talks to a daily browser via native bindings (CDP transport in-repo), not a separate Playwright process |

**Free download (browser app; source not this repo)**

| Name | Site | Form | Notes |
|---|---|---|---|
| ego lite | [lite.ego.app](https://lite.ego.app) | **Free download**. README: separate from the MIT GitHub tree. Do not invent a price | Desktop browser for **macOS and Windows**; **Linux is planned** ([roadmap](https://lite.ego.app/roadmap)), not listed as shipping. Isolated **Spaces** so a human and agents browse in parallel in one app; optional Chrome-data import (logins, cookies, extensions, bookmarks) stays on-device. README: reusable skills / experience accumulation **coming soon**. Vendor speed/token benchmarks are not repeated as independent evidence |

**Paid:** none recorded. Do not invent prices.

## 1.9 Headless engines, HTML toolkits, and CDP controllers (harvest 2026-11-22)

Stars as of 2026-11-22 GitHub API. These are **not** [ego lite](#18-agent-browsers-harvest-2026-11-22) (a desktop GUI browser + skill/SDK). Frozen [11-lang-compare](../11-lang-compare/README.md) not expanded. Do not install these programs from this harvest. Vendor speed/memory/token numbers are not independent evidence.

**How the classes differ**

| Class | What it is | What it is not | This harvest |
|---|---|---|---|
| Desktop agent browser | A GUI browser a human uses; agents attach | Not a headless library | ego lite §1.8 |
| Independent headless engine | Own engine (not a Chromium/WebKit fork) | Not “Rust replacements” as a group — languages differ | Lightpanda (**Zig**), Obscura (**Rust**), Moli (**Rust**) |
| Embeddable web engine | Engine meant to embed in apps | Not a drop-in headless Chrome | Servo |
| HTML/CSS toolkit | Modular layout/paint; incomplete browser product | Not WebRTC/WebSocket/storage as a browser | Blitz (**Rust**; **beta**) |
| Experimental WASM engine | Runs on Cloudflare Workers; speaks CDP | Not a local daily driver; paid plan for cloud | Kitesurf (Rust compiled to WASM + TypeScript) |
| CDP / DevTools controller | Drives Chrome or another engine over CDP | Does **not** replace Chromium by itself | rust-headless-chrome, agent-browser |

**Open source — engines and toolkits**

| Repo | star (2026-11-22) | License | Notes |
|---|---:|---|---|
| [lightpanda-io/browser](https://github.com/lightpanda-io/browser) · [lightpanda.io](https://lightpanda.io) | 42,307 | AGPL-3.0 | Headless browser **written in Zig**, not a Chromium or WebKit fork. Official: JavaScript execution, **no graphical rendering engine**; `--dump png` is a **text-only** rendering. HTML parser is Servo [html5ever](https://github.com/servo/html5ever) (Rust crate), not the whole product. Linux (glibc; musl/Alpine release binaries fail) and macOS; no native Android build. Nightly binaries. Cloud offer exists; prices not recorded. Learnable slice: purpose-built headless engine vs wrapping Chrome |
| [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) · [obscura.sh](https://obscura.sh) | 36,871 | Apache-2.0 | Headless **Rust** engine for agents/scraping; V8 for JS; CDP; README: drop-in for Puppeteer/Playwright vs headless Chrome. Official also markets stealth/anti-detect and a hosted Cloud waitlist; OSS engine stays Apache-2.0. **Do not** repeat vendor memory/binary/load-time tables as independent measurements. Identity is this repo (name “Obscura” is overloaded) |
| [lexmount/moli](https://github.com/lexmount/moli) · [browser.lexmount.com](https://browser.lexmount.com) | 24,206 | Apache-2.0 | Headless **Rust** browser for agents. README: CLI, CDP, WebDriver Classic, WebDriver BiDi; Linux / macOS / Windows. Vendor “best/fastest” wording is not independent evidence |
| [servo/servo](https://github.com/servo/servo) · [servo.org](https://servo.org) | 38,582 | MPL-2.0 | Embeddable **web engine** (Rust). Official: lightweight embedding alternative, not a headless-Chrome product and not ego lite |
| [DioxusLabs/blitz](https://github.com/DioxusLabs/blitz) · [blitz.is](https://blitz.is) | 4,501 | Apache-2.0 | Modular **HTML/CSS rendering engine** (**beta**). Official: modern layout/CSS/forms/AccessKit; **not** WebRTC, WebSockets, bluetooth, localStorage. Used as a building block by Kitesurf. Name “Blitz” is common; this is the Dioxus Labs engine |
| [cloudflare/kitesurf](https://github.com/cloudflare/kitesurf) · [kitesurf.dev](https://kitesurf.dev) | 2,533 | Apache-2.0 | **Experimental** browser engine that runs on Cloudflare Workers (Rust → WASM). Speaks CDP; no Chromium container. Cloudflare deploy needs **Dynamic Workers on a Workers Paid plan**; local `wrangler dev`. Official warning: local page JS in workerd is **not** a hardened sandbox — do not open untrusted sites locally (including the Docker image). Uses Blitz and related crates. Vendor benches not independent |

**Open source — controllers (drive a browser; not a new engine)**

| Repo | star (2026-11-22) | License | Notes |
|---|---:|---|---|
| [rust-headless-chrome/rust-headless-chrome](https://github.com/rust-headless-chrome/rust-headless-chrome) | 2,960 | MIT | Puppeteer-class **Rust API over CDP** to control Chrome/Chromium. Canonical repo is this org; [atroche/rust-headless-chrome](https://github.com/atroche/rust-headless-chrome) is an older/related fork (29 star). Does not replace Chromium |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) · [agent-browser.dev](https://agent-browser.dev) | 53,236 | Apache-2.0 | Native **Rust CLI** for agents: snapshot as an accessibility tree with refs, then click/type. Default browser is **Chrome for Testing**; can `--engine` Lightpanda or Obscura, or attach via CDP. Distinct from ego lite (no daily GUI browser in this repo). npm `agent-browser` |

**Free closed-source / paid:** Lightpanda and Obscura cloud/waitlist offerings exist; amounts not recorded. Kitesurf cloud needs a Workers Paid plan; amount not recorded. Do not invent prices.

## 1.10 Developer toolchains (harvest 2026-11-22)

Stars as of 2026-11-22 GitHub API. Language of **implementation** is noted so these are not dumped as “Rust replacements” without a job. Compatibility is whatever current official docs say.

**Open source**

| Repo | star (2026-11-22) | License | Notes |
|---|---:|---|---|
| [astral-sh/uv](https://github.com/astral-sh/uv) · [docs](https://docs.astral.sh/uv) | 92,507 | Apache-2.0 | Python **package and project manager** (Rust). Same vendor as Ruff; **separate product**. Official wording is package/project manager — do not flatten it to “pip replacement” |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) · [docs](https://docs.astral.sh/ruff) | 51,351 | MIT | Python **linter and formatter** (Rust). Separate from uv |
| [jdx/mise](https://github.com/jdx/mise) · [mise.jdx.dev](https://mise.jdx.dev) | 36,376 | MIT | Dev tools, env vars, and task runner (Rust). Recheck current backends on the site; older asdf-compat notes are not a complete description |
| [biomejs/biome](https://github.com/biomejs/biome) · [biomejs.dev](https://biomejs.dev) | 26,169 | Apache-2.0 | Web **formatter and linter** (CLI + LSP). Not a browser and not a JS runtime |
| [jj-vcs/jj](https://github.com/jj-vcs/jj) · [jj-vcs.dev](https://jj-vcs.dev) · [docs](https://docs.jj-vcs.dev/) | 32,588 | Apache-2.0 | **Git-compatible VCS** (Rust). Official: simple and powerful. Distinct from [Mergiraf](../../tools-by-platform.md) (a merge driver that can sit on Git/jj). The old github.io docs URL redirects; current docs are docs.jj-vcs.dev |

**Free closed-source / paid:** none recorded. Do not invent prices.

## 1.11 Agent-to-User Interface protocol (harvest 2026-11-23)

Stars as of 2026-11-23 GitHub API. This is **not** a desktop agent browser ([§1.8](#18-agent-browsers-harvest-2026-11-22)) and **not** a headless engine or CDP controller ([§1.9](#19-headless-engines-html-toolkits-and-cdp-controllers-harvest-2026-11-22)). Official docs: the agent streams **UI as data** (JSON over a schema); the **host app** renders it with a developer-approved component catalog. It is not a license to generate and execute a page of HTML/JavaScript, and it is not a standalone end-user browser. Frozen [11-lang-compare](../11-lang-compare/README.md) not expanded. Detail: [tools-by-platform.md](../../tools-by-platform.md) §8.1.

**Open source**

| Repo | star (2026-11-23) | License | Notes |
|---|---:|---|---|
| [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui) · [a2ui.org](https://a2ui.org/) | 18,131 | Apache-2.0 | **A2UI** (Agent-to-User Interface): open generative-UI **protocol and framework**, started as a Google project. Official renderers include React, Angular, Lit, Flutter, SwiftUI, and Jetpack Compose. The app developer controls which components the agent may compose; layout and data are separate so updates can be incremental. [google/A2UI](https://github.com/google/A2UI) redirects to this repo. Learnable slice: a trust boundary for agent-driven UI (validated data, not executable code from the model). Not ego lite and not agent-browser |

**Free closed-source / paid:** none recorded. Do not invent prices.

## 1.12 Desktop API clients (harvest 2026-11-30)

Stars as of 2026-11-30 GitHub API. These are **desktop** API workspaces, not in-browser tools in [§1.6](#16-web-tools). Importing a Postman collection is not the same as being a drop-in Postman replacement. Detail: [tools-by-platform.md](../../tools-by-platform.md) §8.1 · [mobile-utility-tools.md](../../mobile-utility-tools.md) §2.6.

**Open source**

| Repo | star (2026-11-30) | License | Notes |
|---|---:|---|---|
| [VoidenHQ/voiden](https://github.com/VoidenHQ/voiden) · [voiden.md](https://voiden.md) · [docs](https://docs.voiden.md/docs/getting-started-section/intro) | 1,910 | Apache-2.0 | **Voiden**: offline, Git-native API workspace (**Electron** / TypeScript). Official: requests, tests, notes, and docs live in plain-text `.void` files; no account and no required cloud sync. REST, GraphQL, gRPC, and WebSocket are installable plugins, not a claim that every protocol is equally complete. A headless [Voiden Runner](https://github.com/VoidenHQ/voiden) CLI can run those files in a terminal or CI. Distinct from Bruno, Insomnia, and Postman (already listed as desktop patterns in the mobile-utility HTTP section). Console.dev reviewed it on 2026-11-26 and noted the Electron tradeoff |

**Free closed-source / paid:** none recorded. Official downloads are free. Do not invent prices.

## 1.13 User-mode Windows filesystems (harvest 2026-12-17)

Stars as of 2026-12-17 GitHub API. These ship a **signed kernel driver** plus user-mode libraries so apps can implement a virtual disk without writing their own driver. They are **not** remote-desktop tools ([09-network](../09-network/README.md) §9.2) and not FUSE-on-Linux. Detail: [tools-by-platform.md](../../tools-by-platform.md) §8.1.

**Open source**

| Repo / site | star (2026-12-17) | License | Notes |
|---|---:|---|---|
| [winfsp/winfsp](https://github.com/winfsp/winfsp) · [winfsp.dev](https://winfsp.dev) | 9,140 | GPLv3 + FLOSS exception; commercial licenses available | **WinFsp** (Windows File System Proxy). Native Windows FS API plus FUSE 2.8 / FUSE 3.2 compatibility layer; disk and network providers. README: Windows 7–11; x86 / x64 / ARM64. Known users include rclone, Cryptomator, SSHFS-Win, JuiceFS. Self-built .sys needs Microsoft attestation signing (or testsigning on a lab machine). Latest release **v2.2** / WinFsp 2026 (2026-11-19). Do not invent commercial prices |
| [dokan-dev/dokany](https://github.com/dokan-dev/dokany) · [dokan-dev.github.io](https://dokan-dev.github.io) | 5,999 | Driver/libs/installer **LGPL**; control/samples **MIT** | **Dokany**, maintained Dokan fork. Callback-style user-mode FS API plus FUSE 2.7 wrapper. Released **v2.3.1.1000** (2025-09-29) still documents Windows 7 SP1–11; master README already describes unreleased **3.0** (Win10/11 64-bit, dokan3). Known users include Keybase, MemProcFS, MooseFS, cppcryptfs, encfs4win. Same signing reality for a self-built kernel driver. Distinct from WinFsp |

**Free closed-source / paid:** WinFsp sells commercial licenses for proprietary products; amounts not recorded here. Dokany has no separate commercial SKU beyond LGPL obligations. Do not invent prices.


## 1.14 Desktop computer-use agents (harvest 2026-12-17)

Stars as of 2026-12-17 GitHub API. These drive the **whole desktop** (accessibility / UIA / screenshots / voice), not a browser-only agent in [§1.8](#18-agent-browsers-harvest-2026-11-22) or a CDP engine in [§1.9](#19-headless-engines-html-toolkits-and-cdp-controllers-harvest-2026-11-22). [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) stays in §1.9; **agent-desktop** below is the sibling desktop CLI. Detail: [tools-by-platform.md](../../tools-by-platform.md) §8.1. Do not install these from this harvest.

**Open source**

| Repo / site | star (2026-12-17) | License | Notes |
|---|---:|---|---|
| [trycua/cua](https://github.com/trycua/cua) · [cua.ai](https://cua.ai) | 36,179 | MIT | **Cua**: open-source computer-use drivers, cross-OS sandboxes, and benchmarks. Desktop accessibility tree and browser tools are separate planes; browser snapshots can combine Chrome CDP accessibility with layout metadata. HTTP endpoints listen on loopback |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) · [docs](https://agent-browser.dev/desktop) | 29,186 | Apache-2.0 | Cross-platform **computer-use CLI** (Rust) for AI agents over the system accessibility tree. launch --cdp opens a port for a newly started app so a separate tool such as agent-browser can attach; docs say it does not speak CDP itself and does not attach to already-open instances |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) · [freefall.run](https://freefall.run) | 23,318 | MIT | **Freefall**: open-source voice + screen computer-use agent positioned as an alternative to ChatGPT Skydive. Swift menu-bar client + Python backend; pluggable models (OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Ollama/LM Studio/vLLM, or Codex CLI). Modes include Dry-run, Background, Drive, Guide, plus MCP. macOS 14+ Apple silicon (unsigned DMG); Windows MSI and Linux AppImage are unsigned previews. Repo created 2026-12-15; latest release **v0.3.0**. Community hands-on reports lag behind Skydive on latency/stability; no independent head-to-head benchmark |
| [CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP) | 13,021 | MIT | MCP server for Windows computer use via **UI Automation**. Can expose an HTTP/SSE remote surface with auth and IP allowlists. README DOM Mode reads the UIA RootWebArea subtree — it is **not** Chrome CDP injection |
| [microsoft/UFO](https://github.com/microsoft/UFO) · [docs](https://microsoft.github.io/UFO/) | 10,254 | MIT | **UFO³**: multi-device Windows agent galaxy over UIA / Win32 / WinCOM. WebSocket control plane. No Chrome CDP merge layer in the core docs reviewed here. Latest release **v3.0.10** (2026-09-22) |
| [mediar-ai/terminator](https://github.com/mediar-ai/terminator) · [t8r.tech](https://t8r.tech/) | 1,682 | MIT | Playwright-style Windows computer use (Rust): desktop UIA tree + HTTP MCP; browser JS via a MV3 extension using chrome.debugger, kept as a **separate** channel from the desktop tree |

**Free closed-source / paid**

| Name | Site | Form | Notes |
|---|---|---|---|
| ChatGPT Skydive | [OpenAI announcement](https://openai.com/index/meet-skydive/) · [docs](https://learn.chatgpt.com/docs/features/skydive) | ChatGPT **Pro** / Business Premium feature (closed-source) | Built into the ChatGPT **macOS** app (requires **macOS 26+**). Streams live screen video + voice into GPT-6.1 Terra for computer control. Windows not shipped at catalog time. OpenAI states large speedups vs prior computer-use; weekly Skydive minute caps depend on the Pro tier and are not re-measured here. Moves the real cursor (user motion pauses it). Distinct from Freefall |

Low-star desktop-DOM prototypes discussed in the same thread ([thisnick/agent-rdp](https://github.com/thisnick/agent-rdp), [kortix-ai/agent-computer-use](https://github.com/kortix-ai/agent-computer-use)) were **not** cataloged — below the star bar.

## 1.15 Windows task manager alternative (harvest 2026-12-21)

Stars as of 2026-12-21 GitHub API. Desktop process and resource monitor, not a computer-use agent ([§1.14](#114-desktop-computer-use-agents-harvest-2026-12-17)). Detail: [tools-by-platform.md](../../tools-by-platform.md) §8.1. Do not install it from this harvest.

**Open source**

| Repo / site | star (2026-12-21) | License | Notes |
|---|---:|---|---|
| [Ray-lea/Argus](https://github.com/Ray-lea/Argus) · [argustask.com](https://argustask.com) | 29,159 | AGPL-3.0-or-later | **Argus**: Windows task-manager alternative written in Rust with GPUI Kit. README: Windows 10 22H2 (build 19045) or later, including Windows 11, x64 and ARM64; DirectX 11. Process views (by app, tree, or list), per-core performance, optional CPU temperature/power via kernel sensors (PawnIO), disk SMART, file-lock and port inspection, and resource-history kept 30 days by default. Optional privileged service and Task Manager replacement are off unless enabled. Read-only local MCP for AI clients on the same PC is **off by default** and uses a named pipe limited to the current user. README comparison timings against the system Task Manager are the project's own measurements, not re-measured here. Developer docs describe Authenticode signing of release executables; this harvest did not download or verify a binary. Latest release **v0.9.1** (2026-12-17). Distinct from other projects named Argus |

**Free closed-source / paid:** none recorded for this row. Do not invent prices.

## 1.16 Native Go IDE & terminal multiplexer — Rune (harvest 2026-12-28)

Stars as of 2026-12-28 GitHub API. Native GPU-accelerated IDE and terminal multiplexer in Go, distinct from Rust editors in [§1.4](#14-editors-terminals-vaults-flashcards-notes). Detail: [tools-by-platform.md](../../tools-by-platform.md) §8.1. Do not install it from this harvest.

**Open source**

| Repo / site | star (2026-12-28) | License | Notes |
|---|---:|---|---|
| [unstablebuild/rune](https://github.com/unstablebuild/rune) · [rune.build](https://rune.build) | 1,982 | GPL-3.0 | **Rune**: native GPU-accelerated IDE and screen/terminal multiplexer written in Go (OpenGL on Linux, Metal on macOS; no Electron; Windows is not listed among README install targets). Open-sourced under GPL-3.0 in September 2026. Provides nine workspace slots, built-in language intelligence, Git-installable extensions, and a headless Docker/remote mode connecting machines over an E2E-encrypted headscale-based peer network. Speed and ergonomics claims are the project's own, not independently benchmarked here |

**Free closed-source / paid:** none recorded for the open-source IDE; contributor revenue-sharing program described on the project blog is not a user price. Do not invent prices.
