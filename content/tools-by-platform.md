# Collect by platform: classics + new names

The domain catalog is in [catalog/README.md](/catalog/).

Checked: 2026-08-29 PT. The six you named all went into Windows. How to keep collecting is section 1. X is one of those lines.

What goes in: usable, learnable, or classic enough that you should know it. Big companies are fine. Skip products that only work if you have a frontier model or ad recommendations.

---

## 1. How to keep collecting

Do not only scrape GitHub stars. Many classics have no repo. New things often show up first on X, Appinn, V2EX.

### 1.1 Five lines in parallel

| Line | What to do | Examples |
|---|---|---|
| Platform awesome lists | Watch recent commits, who got added | See 1.2 |
| Package-manager repos | New formula / winget manifest | winget-pkgs, Scoop Extras, Homebrew |
| **X** | Author release posts, “my toolbox” threads, list screenshots | See 1.3 |
| Chinese-language communities | Appinn, SSPAI, V2EX, Playing with Digital Life | [@appinn](https://x.com/appinn) mirrors Appinn and upgrades |
| Obscure sources | talks, interviews, podcasts, non-English sites | See 1.5. The goal is names you do not already know |

Every candidate gets four questions first: official URL, which platform, free vs buyout/subscription, and whether there is a learnable slice or an open-source counterpart. Fail those and it is a note only, not homework.

### 1.2 Platform lists to watch (GitHub)

| Platform | List | star (then) |
|---|---|---:|
| Master index | [sindresorhus/awesome](https://github.com/sindresorhus/awesome) | 501,191 |
| Windows | [0PandaDEV/awesome-windows](https://github.com/0PandaDEV/awesome-windows) | 2,792 |
| macOS | [jaywcjlove/awesome-mac](https://github.com/jaywcjlove/awesome-mac) | 112,090 |
| Linux | [luong-komorebi/Awesome-Linux-Software](https://github.com/luong-komorebi/Awesome-Linux-Software) | 25,584 |
| Android | [JStumpp/awesome-android](https://github.com/JStumpp/awesome-android) (libraries) / [offa/android-foss](https://github.com/offa/android-foss) (installable apps) | 12,306 / 11,052 |
| iOS | [vsouza/awesome-ios](https://github.com/vsouza/awesome-ios) | 53,210 |
| Windows install sources | [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs), [ScoopInstaller/Extras](https://github.com/ScoopInstaller/Extras) | 11,026 / 2,148 |

`awesome-ios` / `awesome-android` lean toward developer libraries. For apps, also watch F-Droid, android-foss, AltStore threads.

### 1.3 Collecting from X

There is no official X connector. Public posts: search, [fxtwitter](https://fxtwitter.com), or a browser. You already archive X posts into video-summary. Tool posts can land in this table the same way.

**What to search (rotate platforms weekly):**

- `Windows tools` / `must have utilities` / `Sysinternals` / `file manager`
- `Snipaste` / `Rufus` / `Total Commander` / `DiskGenius` / `Quicker`
- `macOS apps` / `Raycast` / `Homebrew cask`
- `F-Droid` / `Android FOSS`
- Chinese: `小众软件`, `效率工具`, `启动器`

**Who to watch:**

- Author releases: Sysinternals updates often come from Mark Russinovich (the 2026-05 ProcDump / ZoomIt drop did); Snipaste author levie / [liulex](https://github.com/liulex); Rufus is [pbatard](https://github.com/pbatard)
- List accounts: [Appinn @appinn](https://x.com/appinn) (mirrors appinn.com and upgrades). SSPAI, It's FOSS, Omgyubuntu also post often. Check the official site before collecting
- Post shapes: one desktop screenshot + a string of names; a long “my Windows toolbox” thread; someone forwarding an awesome update

**What to do with one X post:**

1. Write down the name and link (or the fxtwitter full text)
2. Find the official site or repo. Do not trust the download button in a forwarded image
3. Mark platform, paid form, classic vs new
4. Put it in the matching platform table below. Source as `X @account date`
5. Mark the learnable slice separately. Another large-model wrapper does not go in

### 1.4 Cadence

- Do not check Sysinternals / Rufus / tools already in the table for new versions. You want names you do not know.
- Each week, swap in one obscure source (1.5) plus a pass of X or new awesome entries.
- Site **Updated** is not a harvest skip. Use the processed-through watermark in [harvest-cadence.md](/harvest-cadence) · [harvest/HARVEST.md](https://github.com/weiwan-gmail/software-info/blob/main/harvest/HARVEST.md). Dedup by official URL, not by name.
- Steps are in [Collect classic tools](sand-workflow:collect-classic-tools). Run it on Mondays. Report nothing if there is nothing new.

### 1.5 Dig for “still unknown” (more useful than chart-scraping)

These places mention tools in passing, not as a product launch.

| Source | How to dig | Why you see names you have not seen |
|---|---|---|
| Tech talk | FOSDEM, CCC, CppCon, SREcon, USENIX, Black Hat **Arsenal** (tools on purpose), FPGA / embedded rooms. Watch what the speaker opened. Skip sponsor keynotes | Small tools demoed on stage rarely hit a free chart |
| [usesthis.com](https://usesthis.com/) | one person’s whole desk | Cross-era, cross-country. Often obscure buyout software |
| Ask HN / Lobsters | search `what tools do you use` in the last month | Low overlap with awesome lists |
| Podcast notes | Changelog, Self-Hosted, Oxide and Friends | One episode often drops two or three unknowns |
| Famous uses / dotfiles | an engineer’s `/uses` page | Nothing like a store chart |
| video-summary transcripts | talks you already store. Pull software names | Do not open a new source |
| Non-English sites | Japan [窓の杜](https://forest.watch.impress.co.jp/), German Heise/c't, Ruanyifeng Weekly | Regional classics never reach the Chinese-language circle |
| Same-class replacements | known Total Commander → Eastern-European dual-pane; known Snipaste → JP/KR pin-a-screenshot | Deliberately look for the same class in a parallel universe |
| Crowd Supply / Hackaday / OSHWA | new boards, certified hardware, teardowns | Open hardware rarely hits an app chart |
| Printables / MakerWorld | model + license, no stars | 3D-print homework is slicers and firmware, not another STL |
| itch.io / Flashpoint | filter by tag or original site | Browser games and indie games are not Steam bestsellers |
| ctext / charting repos | digitized texts, non-LLM hexagrams | Divination collects texts and algorithms first, not AI fortune wrappers |

Black Hat Arsenal, FOSDEM booths, and lightning talks (one tool in five minutes) are cleaner than a conference keynote. SIGGRAPH / oscilloscope / FPGA rooms sit closer to the current direction.


---

## 2. Windows (including the six you named)

| Name | Site / repo | Paid | Notes |
|---|---|---|---|
| **Total Commander** | [ghisler.com](https://www.ghisler.com/) | shareware | Dual-pane file manager. 11.58 on 2026-07-01. Since 1995. Open-source counterpart [doublecmd/doublecmd](https://github.com/doublecmd/doublecmd) (4,454 star) |
| **Sysinternals Suite** | [Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite) · also [live.sysinternals.com](https://live.sysinternals.com/) | free | Mark Russinovich, site from 1996, Microsoft bought it in 2006. Suite update 2026-08-19. ProcExp / ProcMon / Autoruns / Sysmon / PsTools / ZoomIt. Big company, but portable small tools you can study |
| **DiskGenius** | [diskgenius.com](https://www.diskgenius.com/) | free + Pro | Partition, recover, backup. No official repo. Study partition tables and recovery as a product. Do not crack it |
| **Rufus** | [pbatard/rufus](https://github.com/pbatard/rufus) (37,469 star, GPL-3.0) | free | Bootable USB. Rare high-star open source among Windows classics |
| **Snipaste** | [snipaste.com](https://www.snipaste.com/) · feedback [Snipaste/feedback](https://github.com/Snipaste/feedback) (3,679) | free + Pro | Screenshot and pin to the desktop. Author levie ([liulex](https://github.com/liulex)). Win / Mac. Linux has clones |
| **Quicker** | [getquicker.net](https://getquicker.net/) · feedback [cuiliang/Quicker](https://github.com/cuiliang/Quicker) (617) | free + Pro | Windows fingertip toolbox: middle-click panel, action library (the site has claimed 8000+ actions). Android client [cuiliang/QuickerAndroid](https://github.com/cuiliang/QuickerAndroid) |
| **Lazy Nezumi Pro** | [lazynezumi.com](https://lazynezumi.com/) | buyout $39 | Overlay that injects stroke stabilizers / geometric rulers / scripts into an existing painting host (Attach To Window). Site price; includes one year of updates from purchase, renewal optional; personal license up to 3 machines |

Same class, already in the learnable-desktop table: PowerToys, ShareX, Everything (search awesome-windows), KeePassXC.

---

## 3. macOS

The seed is still open-source small tools. Detail is in [learnable-desktop.md](/learnable-desktop).

Watch often: Rectangle, AeroSpace, Maccy, AltTab, IINA, LocalSend, Raycast (closed-source), Snipaste (has Mac), Stats, Hidden / Ice. Also watch RansomWhere? (Objective-See). Also: [OKA Apps](https://okaapps.com/) — free closed-source Mac utilities (some iOS/tvOS); harvest 2026-10-11 in §8.1.

List: [awesome-mac](https://github.com/jaywcjlove/awesome-mac). Install: Homebrew cask.

---

## 4. Linux

List: [Awesome-Linux-Software](https://github.com/luong-komorebi/Awesome-Linux-Software). Dual-pane files: Double Commander, Midnight Commander. Screenshots: Flameshot, Spectacle. Launchers: rofi, Albert. Some Sysinternals tools have Linux ports (Microsoft was still updating them in 2026).

---

## 5. Android

List leans libraries: [awesome-android](https://github.com/JStumpp/awesome-android). Installable apps: [android-foss](https://github.com/offa/android-foss), F-Droid.

Desktop counterparts that also exist here: LocalSend, AnkiDroid, Syncthing, KeePass-compatible clients, Quicker Android. Paid-chart homework is in [learnable-mobile.md](/learnable-mobile) (AnkiMobile, Paprika, Streaks). Recent harvest apps (Gander, Network Scanner, De1984, DroidFRPD, Universal Installer, Haven) are in §8.1.

---

## 6. iOS

List leans development: [awesome-ios](https://github.com/vsouza/awesome-ios). Store paid-chart classics: AnkiMobile, Things, Streaks, Procreate Pocket. System-level small tools are rarely open source. Collecting leans on X / SSPAI more than GitHub.

---

## 7. Cross-platform web tools

See [learnable-web-tools.md](/learnable-web-tools). it-tools, Stirling-PDF, Squoosh, Excalidraw.

---

## 8. Record format (use this for every later entry)

```
- Name:
- Platform: Windows / macOS / Linux / Android / iOS / Web
- Site or repo:
- Paid:
- Source: X @x / awesome-windows commit / Appinn / official release
- Date:
- Learnable slice:
```


---

## 8.1 Weekly harvest records

### 2026-08-31 · source 1 (tech talks / Black Hat Arsenal)

- Name: RansomWhere?
- Platform: macOS
- Site or repo: https://github.com/objective-see/RansomWhere · https://objective-see.org/products/ransomwhere.html
- Paid: free open source (GPL-3.0)
- Source: Black Hat Arsenal USA 2026 — “Practical Ransomware Detection on macOS (via Math, not AI)” (Patrick Wardle)
- Date: 2026-08-31
- Learnable slice: watch Shannon entropy of newly written files via Apple Endpoint Security, plus simple heuristics to separate high-entropy ciphertext from compression (no signatures, no ML)

### 2026-09-06 · source 2 (usesthis / Ask HN / Lobsters)

- Name: Lazy Nezumi Pro
- Platform: Windows
- Site or repo: https://lazynezumi.com/
- Paid: buyout $39 (site price; includes one year of updates from purchase, renewal optional; personal license up to 3 machines)
- Source: https://usesthis.com/interviews/torben.bokemeyer/ — Uses This / Torben Bökemeyer (Illustrator, game artist · 2026-09-05)
- Date: 2026-09-06
- Learnable slice: as an overlay, inject stroke stabilizers / geometric rulers / scripts into an existing painting host (Attach To Window) instead of rewriting a full canvas

- Name: lnav
- Platform: Linux / macOS / Windows (terminal)
- Site or repo: https://lnav.org/ · https://github.com/tstack/lnav
- Paid: free open source (BSD-2-Clause)
- Source: https://news.ycombinator.com/item?id=49314700 — Ask HN: What is your favorite lightweight tool or CLI utility in 2026?
- Date: 2026-09-06
- Learnable slice: merge multiple logs by time + auto-detect formats + query logs with SQLite inside a TUI (no server, no pre-ingest)

- Name: Mergiraf
- Platform: Linux / macOS / Windows (Git / jj merge driver)
- Site or repo: https://mergiraf.org/ · https://codeberg.org/mergiraf/mergiraf
- Paid: free open source (GPL-3.0)
- Source: https://lobste.rs/s/ttxwdz/what_software_do_you_use_daily_2026 — What software do you use daily in 2026? (2026-08-18)
- Date: 2026-09-06
- Learnable slice: syntax-tree-aware Git merge driver (not pure line diff); falls back to conflict markers when unsafe; `mergiraf review` to re-check auto-resolutions

### 2026-09-14 · source 3 (Changelog / Self-Hosted podcast notes)

- Name: Docling
- Platform: Linux / macOS / Windows (Python CLI / library; self-hostable API)
- Site or repo: https://github.com/docling-project/docling · https://docling-project.github.io/docling/
- Paid: free open source (MIT; started at IBM Research, now LF AI & Data)
- Source: https://changelog.com/friends/125 — Changelog & Friends #125 “The state of homelab tech (2026)” with Techno Tim (show notes wrote Dockling; it is Docling)
- Date: 2026-09-14
- Learnable slice: parse PDF/Office into a unified `DoclingDocument` with layout, reading order, and table structure, then export Markdown/JSON (a document-understanding pipeline, not a chat wrapper)

- Name: Pangolin
- Platform: Linux (self-hosted control plane + WireGuard site connectors; Cloud also exists)
- Site or repo: https://github.com/fosrl/pangolin · https://docs.pangolin.net/ · https://pangolin.net/
- Paid: Community Edition free open source (AGPL-3.0); Enterprise source-available (free for personal/hobby and annual revenue <$100K); Pangolin Cloud hosted separately
- Source: https://selfhosted.show/142 · https://notes.jupiterbroadcasting.com/self-hosted/2025/episode-142/ — Self-Hosted #142 “Cloud Your Judgment” (Alex deploys Pangolin)
- Date: 2026-09-14
- Learnable slice: userspace WireGuard tunnel (Newt) + Traefik/Badger identity-aware reverse proxy; expose intranet HTTP/SSH/RDP by resource instead of a whole-network VPN

- Name: ConvertX
- Platform: Linux (Docker self-hosted web)
- Site or repo: https://github.com/C4illin/ConvertX
- Paid: free open source (AGPL-3.0)
- Source: https://www.jupiterbroadcasting.com/show/self-hosted/149/ — Self-Hosted #149 “Notify Thyself” show notes
- Date: 2026-09-14
- Learnable slice: one Web UI that orchestrates Inkscape / libvips / Calibre / LibreOffice / Pandoc and similar CLIs into a multi-format conversion gateway (counterpart to web converter sites; wider format surface than Stirling-PDF)

### 2026-09-21 · source 4 (regional curation: ruanyf weekly / new F-Droid; plus a short mobile-tools sweep)

- Name: Gander
- Platform: Android 8+
- Site or repo: https://github.com/mokshablr/gander · https://arjun.maniyani.com/gander/
- Paid: free open source (MIT)
- Source: https://github.com/ruanyf/weekly/blob/master/docs/issue-407.md — Ruanyifeng Weekly #407
- Date: 2026-09-21
- Learnable slice: zero `INTERNET` permission; sandboxed WebView + local pdf.js / docx-preview / SheetJS / PPTXjs to render documents offline; open zip entries without writing them to disk

- Name: Network Scanner (WiFi & IP)
- Platform: Android 8+
- Site or repo: https://github.com/usamaiqb/network-scanner · https://f-droid.org/packages/com.networkscanner.app/
- Paid: free open source (GPL-3.0); F-Droid / Play same signature
- Source: this week’s mobile-tools sweep · F-Droid Connectivity (fdroiddata MR !33497, 2026-08/09)
- Date: 2026-09-21
- Learnable slice: parallel ping + TCP fallback when ICMP fails; mDNS / SSDP / NetBIOS; honest handling of Android 10+ ARP/MAC limits and Android 16+ `NEARBY_WIFI_DEVICES` local-network permission

- Name: De1984
- Platform: Android 8+
- Site or repo: https://github.com/dorumrr/de1984 · https://f-droid.org/packages/io.github.dorumrr.de1984/
- Paid: free open source (MIT)
- Source: this week’s mobile-tools sweep · F-Droid (builds active through 2.7.x)
- Date: 2026-09-21
- Learnable slice: pick a firewall backend by capability — iptables (root/Shizuku), ConnectivityManager (A13+ Shizuku), VpnService fallback; per-app Wi‑Fi / mobile / roaming; optional Shizuku package management

### 2026-09-28 · source 5 (X toolbox / setup threads + awesome-list diff; plus a short mobile-tools sweep)

- Name: MoonProxy (月神代理)
- Platform: Windows / macOS (desktop)
- Site or repo: https://moonproxy.app/ · https://github.com/MoonProxyHQ/moonproxy-desktop
- Paid: free open source (MIT)
- Source: https://github.com/0PandaDEV/awesome-windows/pull/208 — awesome-windows Networking (merged 2026-09-02)
- Date: 2026-09-28
- Learnable slice: Tauri v2 sidecar wrapping frpc; visual TCP/UDP/HTTP(S) proxy rules + four connection states; endpoint health polling and atomic self-update from upstream frpc Releases (lifecycle/UI, not a protocol fork)

- Name: DroidFRPD
- Platform: Android
- Site or repo: https://github.com/donmor/DroidFRPD · IzzyOnDroid `top.donmor.droidfrpd`
- Paid: free open source (GPL-3.0)
- Source: this week’s mobile-tools sweep · IzzyOnDroid / fdroid rfp #3306 (Android FRP daemon manager)
- Date: 2026-09-28
- Learnable slice: host frpc/frps as Android subprocesses (Go build + optional 16KB page alignment); SAF for configs, boot start, and battery exemptions; compare with desktop MoonProxy for always-on reverse-tunnel UX on a phone

- Name: Universal Installer
- Platform: Android (Phone / TV / Wear OS)
- Site or repo: https://github.com/pass-with-high-score/universal-installer · https://f-droid.org/packages/app.pwhs.universalinstaller/
- Paid: free open source (GPL-3.0)
- Source: this week’s mobile-tools sweep · https://github.com/offa/android-foss/commit/60de1503cce8c631e2fd291b6cdd2e74bb6bc126 (android-foss #759, 2026-09-26)
- Date: 2026-09-28
- Learnable slice: multi-backend silent install/uninstall (system / Shizuku / Root); `.apks`/`.xapk`/`.apkm` splits and OBB; built-in LAN HTTP send/receive + TV QR pairing (sideload toolchain, not an LLM wrapper)

### 2026-10-11 · OKA Apps (okaapps.com vendor sweep)

Developer: ChengHao Wu (Nanjing; Mac App Store seller name 成浩 吴). An App Store account named “OKA” (id1670124785) that only ships OKA Life is probably a different vendor and is not counted. Platform: macOS-first; some titles have iOS/iPadOS/tvOS. **No Android or Windows.** All 26 are closed-source. Column: **Free closed-source**. “Free download + IAP/subscription” is marked only as a form, not a price, unless the App Store page stated an amount. Product URL shape: `https://okaapps.com/product/<App Store ID>`. Keep those URLs exact. Do not invent prices.

#### Network / screen mirroring

| Name | Site | Platform | Form | Notes |
|---|---|---|---|---|
| WiFi Speed Test | https://okaapps.com/product/1455463454 | macOS | free closed-source | Wi‑Fi speed test. Site calls it free; IAP not verified |
| iWifi - SpeedTest & Signal Test | https://okaapps.com/ (listed on the homepage; no independent product page) | macOS / iOS | free closed-source | Speed test + Wi‑Fi signal-strength test. Pricing not verified |
| Oka Mirror for Samsung TV | https://okaapps.com/product/1499584783 | macOS | free closed-source | Mirror a Mac to Samsung/LG/Sony TVs (DLNA-class). Site calls it free; IAP not verified |
| Oka Mirror for Chromecast | https://okaapps.com/product/1512564265 | macOS | free closed-source | Mirror a Mac to Chromecast. Site calls it free; IAP not verified |
| Oka Mirror for Roku | https://okaapps.com/product/1519399703 | macOS | free closed-source | Mirror a Mac to Roku. Site calls it free; IAP not verified |
| Oka Mirror for any device | https://okaapps.com/product/1523794932 | macOS | free closed-source | Low-latency Mac screen in a web browser on any device. Site calls it free; IAP not verified |

#### System / files

| Name | Site | Platform | Form | Notes |
|---|---|---|---|---|
| Oka Unarchiver | https://okaapps.com/product/1441507725 | macOS 10.13+ | free closed-source + IAP | Unpack 7z/RAR/ZIP/ISO and similar; pack ZIP. App Store IAP: lifetime VIP $7.99, monthly $1.99, yearly $4.99 |
| Omi NTFS Disk Pro | https://okaapps.com/product/1580856488 | macOS | free closed-source | Read/write NTFS disks on a Mac. Site calls it free; IAP not verified |
| X-Disk | https://okaapps.com/product/1461463493 | macOS | free closed-source | USB / external-disk monitor and eject. Pricing not verified |
| File Zip and Encryptor | https://okaapps.com/product/1467156679 | macOS | free closed-source | Encrypt/decrypt files and pack archives. Site calls it free |
| F-Vault | https://okaapps.com/product/1420002626 | macOS | free closed-source | Hide private files / photos / videos. Pricing not verified |
| Color Folder Master | https://okaapps.com/product/1450345160 | macOS | free closed-source | One-click folder color. Pricing not verified |
| WindoWizard | https://okaapps.com/product/0000000001 | macOS | free closed-source | Window management / tiling. Product ID on the site is a placeholder; may not be on the App Store. Site calls it free |

#### Productivity / browser helpers

| Name | Site | Platform | Form | Notes |
|---|---|---|---|---|
| uPaste | https://okaapps.com/product/1503649026 | macOS | free closed-source | Clipboard history. Site calls it free; IAP not verified |
| Oka To Do | https://okaapps.com/product/1521634562mac | iOS / iPadOS / macOS / visionOS | free closed-source + IAP | Todos + reminders, iCloud sync. App Store IAP: Pro 1 year $9.99, 1 month $2.99 |
| goBrowser | https://okaapps.com/product/1556461417 | macOS | free closed-source | Pick which browser opens a link. Pricing not verified |
| i-Picker - open with browsers | https://okaapps.com/ (listed on the homepage; no independent product page) | macOS | free closed-source | Same class of browser picker. Pricing not verified |
| Aye — Delegate Browser Work | https://okaapps.com/product/6760281977 | macOS (inferred) | free closed-source | AI-delegated browser tasks (new). Pricing not verified |

#### Media

| Name | Site | Platform | Form | Notes |
|---|---|---|---|---|
| VidHub | https://okaapps.com/product/1659622164 | iOS / macOS / tvOS | free closed-source | Video library and player (NAS / cloud-drive-class sources). Pricing not verified |
| OmniPlayer | https://okaapps.com/product/1470926410 | macOS / iOS | free closed-source | Full-format player including MKV. Site calls it free; IAP not verified |
| OmniConverter | https://okaapps.com/product/1536071582 | macOS | free closed-source | Audio/video format conversion. Site calls it free |
| Video Converter X2 | https://okaapps.com/ (listed on the homepage; no independent product page) | macOS | free closed-source | Video conversion. Pricing not verified |
| Fig Player | https://okaapps.com/ (listed on the homepage; no independent product page) | macOS | free closed-source | Video player. Pricing not verified |
| Omi Screen Recorder | https://okaapps.com/product/1592987853 | macOS | free closed-source | Screen + camera recording. Site calls it free; IAP not verified |
| xHub | App Store “More by” this developer (no okaapps.com product page) | macOS | free closed-source | Unarchiver + video player in one. Pricing not verified |

#### AI / social

| Name | Site | Platform | Form | Notes |
|---|---|---|---|---|
| Ping AI | https://okaapps.com/product/6445983074 | iOS / macOS | free closed-source | AI chat. Pricing not verified. Flagged as a wrapper, not homework |
| Ainder | https://okaapps.com/ (listed on the homepage; no independent product page) | iOS | free closed-source | Tinder-style “match” with an AI companion. Pricing not verified. Flagged as a wrapper, not homework |
| Yuni: Secret between couples | App Store “More by” this developer (no okaapps.com product page) | iOS | free closed-source | Private space for couples. Pricing not verified |

26 titles (OKA Life from the other developer account is omitted). Open source: none in this vendor set. Paid-upfront SKUs: none. Two apps have stated App Store IAP amounts (Oka Unarchiver, Oka To Do).

### 2026-10-12 · source 7 (Games: itch.io / Flashpoint / prototype; plus a short mobile-tools sweep)

- Name: Isometry
- Platform: Windows / macOS / Linux (isometric RPG framework; campaigns are YAML/JSON)
- Site or repo: https://dark-mode-games.itch.io/isometry · docs https://darkmodegames.github.io/guide/ · https://darkmodegames.github.io/manual/
- Paid: free (itch open beta is downloadable; donations welcome)
- Source: https://dark-mode-games.itch.io/isometry — itch.io indie framework / prototype (not a Steam bestseller)
- Date: 2026-10-12
- Learnable slice: one executable loads data-only campaigns; skills / dice / terrain / CLI multiplayer are all configured in YAML/JSON — study a data-driven content pipeline instead of wrapping another engine

- Name: Flashpoint Web
- Platform: self-hosted Web (Docker; talks to a local Flashpoint Archive)
- Site or repo: https://github.com/darkraise/flashpoint-web · Demo https://flash.quangtc.dev
- Paid: free open source (GPL-3.0)
- Source: https://github.com/darkraise/flashpoint-web — Flashpoint-ecosystem self-hosted browser shell (this week’s Games line)
- Date: 2026-10-12
- Learnable slice: Ruffle for Flash + native HTML5; multi-user permissions, play stats, playlists — turn a local Flashpoint library into a remotely browsable web directory

- Name: Haven (Haven SSH Client)
- Platform: Android 8+
- Site or repo: https://github.com/GlassHaven/Haven · https://glasshaven.github.io/Haven/ · F-Droid `sh.haven.app`
- Paid: free open source (AGPL-3.0)
- Source: this week’s mobile-tools sweep · F-Droid Connectivity / SSH (F-Droid listed a 2026-10-08 build 5.89.20; GitHub Releases through v5.89.25)
- Date: 2026-10-12
- Learnable slice: one app chains SSH/Mosh/ET + VNC/RDP/SPICE + on-device labwc Wayland desktop (PRoot) + SFTP/SMB/rclone + USB/BLE serial bridge; WireGuard/Tailscale per connection without taking the device VPN slot — compare with RustDesk / Termius for “phone as a thin client”

- Name: REA (Reverse Engineer Anything)
- Platform: Linux / macOS / Windows (Node CLI / MCP; analysis runs locally)
- Site or repo: https://github.com/morluto/rea · https://rea.tools/ · npm `rea-agents`
- Paid: free open source (MIT)
- Source: https://github.com/morluto/rea — MCP + CLI for coding agents (harvest 2026-10-12)
- Date: 2026-10-12
- Learnable slice: recover how a feature is implemented when you have no source — native binaries (Hopper / Ghidra / IDA), Go, WASM, EVM, JS/Electron, sites, HAR, .NET, Android APK (JADX) and a device (adb), firmware, Linux crash records, process behavior — and attach evidence. Needs Node.js 22.19+ / 24.11+ / 26+; `npx rea-agents setup`. Authorized reverse-engineering research only.

Stars below as of 2026-10-12 GitHub API. “Similar” means one image or text in, a usable 3D asset out (mesh / Gaussian splat / explorable scene). Do not invent prices. Catalog: [06-media](/catalog/06-media/README) §6.7.

- Name: image-blaster
- Platform: TypeScript (React viewer); runs through Claude Code in a terminal. Output imports into Unity/Unreal/Godot, Blender/Maya, Three.js/Electron
- Site or repo: https://github.com/neilsonnn/image-blaster
- Paid: free open source (MIT). Cloud backends (World Labs, FAL) are paid APIs
- Source: https://github.com/neilsonnn/image-blaster — 11,174 star, 1,113 fork (2026-10-12)
- Date: 2026-10-12
- Learnable slice: a Claude Code skill pack that orchestrates Marble (static environment Gaussian splat `.spz`), Hunyuan3D on FAL (dynamic object meshes `.glb`/`.obj`), and ElevenLabs (environment/object `.mp3`). Repo claims “under 5 minutes.” Study the agent-skill orchestration, not as an Android/Qt library

**Open source (same class)**

| Name | Site or repo | star (2026-10-12) | Paid | Learnable slice |
|---|---|---:|---|---|
| HunyuanWorld-1.0 | https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0 | 2,944 | custom license (Other); local GPU | text/image → explorable 3D world; closest local Marble stand-in |
| Hunyuan3D-2.1 | https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1 | 4,164 | NOASSERTION; local GPU | image → high-fidelity PBR assets; the object-model family image-blaster calls |
| Modly | https://github.com/lightningpixel/modly | 8,139 | NOASSERTION | local desktop GUI, image or prompt → 3D; Qt-shaped reference |
| img2threejs | https://github.com/img2threejs/img2threejs | 17,962 | Apache-2.0 | reconstruct objects as procedural Three.js code, not a mesh |
| Wonder3D | https://github.com/xxlong0/Wonder3D | 5,444 | MIT | single image → 3D (cross-domain diffusion); permissive, offline-capable |
| Stable-Dreamfusion | https://github.com/ashawkey/stable-dreamfusion | 8,870 | Apache-2.0 | text/image → 3D + mesh export (NeRF + diffusion); classic, slow |

**Free closed-source**

| Name | Site | Form | Notes |
|---|---|---|---|
| Tencent Hunyuan 3D (online) | https://3d.hunyuan.tencent.com/sceneTo3D | price not verified | official HunyuanWorld web: image/text → 3D scene; no GPU needed to try it |

**Paid**

| Name | Site | Form | Notes |
|---|---|---|---|
| World Labs Marble | https://marble.worldlabs.ai/ · API https://platform.worldlabs.ai/ | price not verified | image → explorable 3D world (Gaussian splat). image-blaster’s core dependency |
| Meshy | https://www.meshy.ai/pricing | Free 100 credits/month (output CC BY 4.0); Pro 1,000 credits/month (no dollar amount on the page) | text/image → 3D + AI textures; REST API; Blender/Unity plugins |
| fal.ai | https://fal.ai/ | usage-based; specific prices not verified | hosts Hunyuan3D, ElevenLabs, and others. image-blaster’s other cloud dependency |

### 2026-10-17 · Numa (portable Rust DNS resolver)

- Name: Numa
- Platform: Linux / macOS / Windows (single binary; also Docker `ghcr.io/razvandimescu/numa`)
- Site or repo: https://github.com/razvandimescu/numa · https://numa.rs · https://crates.io/crates/numa
- Paid: free open source (MIT)
- Source: https://github.com/razvandimescu/numa — snapshot commit `767ad44`; crates.io / GitHub Release v0.24.1; ~1,597 star (2026-10-17)
- Date: 2026-10-17
- Learnable slice: laptop-first DNS — `.numa` HTTPS reverse proxy, expiring overrides, Hagezi ad-block, split-DNS forwarding, DoH/DoT/ODoH — hand-written Rust parser, one binary. Clash Verge (mihomo) stacking, config snippets, and modding ideas: [catalog/09-network](/catalog/09-network/README) §9.5. Combination configs: **tested on Linux box** / **untested on Windows**. Do not invent prices.

### 2026-10-19 · source 8

Stars as of 2026-10-19 GitHub API. Do not invent prices. Rest of this harvest batch is in catalog §6.8 / §6.9 / §9.2 / §9.6 / §9.7, 01-platform-tools §1.4, 08-divination §8.2, 11-lang-compare GUI binding, and oshw-and-print §4.

- Name: iztro
- Platform: JS/TS (browser / Node)
- Site or repo: https://github.com/SylarLong/iztro · https://iztro.com · npm `iztro`
- Paid: free open source (MIT). A separate paid hosted AI-reading API exists; that layer is not collected
- Source: https://github.com/SylarLong/iztro — 4,234 star (2026-10-19)
- Date: 2026-10-19
- Learnable slice: deterministic Zi Wei Dou Shu charting as structured objects (stars, sihua, palaces, decade/year layers) — the chart engine, not an LLM wrapper

- Name: Tyme (tyme4ts / tyme4j)
- Platform: TypeScript / Java (same API in several languages)
- Site or repo: https://github.com/6tail/tyme4ts · https://github.com/6tail/tyme4j · https://6tail.cn/tyme.html
- Paid: free open source (MIT)
- Source: https://github.com/6tail/tyme4ts — 514 star (2026-10-19)
- Date: 2026-10-19
- Learnable slice: Lunar successor calendric library (Gregorian / lunar / Tibetan / Islamic, stems-and-branches, solar terms) as the substrate under charting

- Name: Sshd4a
- Platform: Android
- Site or repo: https://github.com/tfonteyn/Sshd4a · F-Droid / IzzyOnDroid `com.hardbacknutter.sshd`
- Paid: free open source (GPL-3.0)
- Source: https://github.com/tfonteyn/Sshd4a — 155 star (2026-10-19)
- Date: 2026-10-19
- Learnable slice: Android as SSH **server** (Dropbear + rsync + OpenSSH sftp-server; no root). Pair with Haven as the client

### 2026-11-08 · MyGo and moejs (desktop framework / embeddable JS)

Stars as of 2026-11-08 GitHub API. Two independent Go projects — **do not** treat them as a stack. Catalog: [01-platform-tools](/catalog/01-platform-tools/README) §1.7. MyGo also in [learnable-desktop.md](/learnable-desktop) §9. Frozen domain 11 not expanded. Do not invent prices.

- Name: MyGo
- Platform: macOS 12+ / Windows 10–11 / Linux (x64, arm64); desktop only
- Site or repo: https://github.com/egoist/mygo · https://mygo.egoist.dev
- Paid: free open source (MIT)
- Source: https://github.com/egoist/mygo · https://raw.githubusercontent.com/egoist/mygo/main/README.md · https://mygo.egoist.dev — official README + site + docs (2026-11-08)
- Date: 2026-11-08
- Learnable slice: hybrid Go desktop — GPU-drawn native UI (`ui`) or OS WebView (WKWebView / WebKitGTK / WebView2), generated TypeScript clients for bound Go services, desktop APIs, cgo-free cross-compilation, installers and signed auto-updates. Native-UI-only apps need no WebView runtime. 5,356 star (2026-11-08)

- Name: moejs
- Platform: Go library (embed in a Go program; `CGO_ENABLED=0`)
- Site or repo: https://github.com/MoeForge/moejs (old https://github.com/Calcium-Ion/moejs redirects here)
- Paid: free open source (Apache-2.0)
- Source: https://github.com/MoeForge/moejs · https://raw.githubusercontent.com/MoeForge/moejs/main/README.md — official README (2026-11-08)
- Date: 2026-11-08
- Learnable slice: embed a pure-Go JS plugin host (ES modules, async/await, Go interop, host-controlled imports, interrupt, per-runtime memory limits; optional event loop / Web API packages). Not a Node.js replacement. TypeScript strip-types only. Host limits are not an unconditional security boundary. Alpha API; smaller community (474 star, 2026-11-08); included by request. Do not repeat upstream benchmark numbers as independent evidence

### 2026-11-08 · awesome-dsh-plugin (DeepSeek Harness plugin list)

Stars as of 2026-11-08 GitHub API. Public collection only — not private harness notes, not ComposioHQ/awesome-claude-skills. Catalog: [02-awesome-github](/catalog/02-awesome-github/README) §2.5 · [awesome-and-orgs.md](/awesome-and-orgs) §2.1. Frozen domain 11 not expanded. Do not invent prices. Do not install listed plugins from this harvest.

- Name: awesome-dsh-plugin
- Platform: document / market index for DeepSeek Harness (`dsh`) plugins (Web and headless host; not a standalone app)
- Site or repo: https://github.com/awesome-dsh-plugin/awesome-dsh-plugin · https://awesome-dsh-plugin.com
- Paid: free open source (CC0-1.0 for the **list**; plugins keep their own licenses)
- Source: https://github.com/awesome-dsh-plugin/awesome-dsh-plugin · https://raw.githubusercontent.com/awesome-dsh-plugin/awesome-dsh-plugin/main/README.md · https://awesome-dsh-plugin.com/count.json — official README + site (2026-11-08)
- Date: 2026-11-08
- Learnable slice: curated DSH plugin list + Discover index (`dsh.bundle` / `dsh plugin add`). 23,720 star; upstream count.json 9,463 plugins. Listing ≠ security review; installing runs third-party code. Host/version pins vary. Study the marketplace shape, not the 9k plugins

### 2026-11-22 · ego lite (agent browser)

Stars as of 2026-11-22 GitHub API. Desktop GUI browser + MIT skill/SDK — not a headless library, not Rust, not [egoist/mygo](https://github.com/egoist/mygo). Catalog: [01-platform-tools](/catalog/01-platform-tools/README) §1.8 · [learnable-desktop.md](/learnable-desktop) §10. Frozen domain 11 not expanded. Do not invent prices. Do not install the app from this harvest.

- Name: ego lite / ego-browser
- Platform: macOS / Windows desktop (Linux planned); agents via Claude Code, Codex, Cursor, or custom CLI
- Site or repo: https://github.com/citrolabs/ego-lite · https://lite.ego.app · docs https://lite.ego.app/document/
- Paid: GitHub tree MIT (skill/SDK). Browser app: free separate download; installer not in this repo
- Source: https://github.com/citrolabs/ego-lite · https://raw.githubusercontent.com/citrolabs/ego-lite/main/README.md · https://raw.githubusercontent.com/citrolabs/ego-lite/main/CONTRIBUTING.md · https://lite.ego.app/roadmap — official README, CONTRIBUTING, site (2026-11-22)
- Date: 2026-11-22
- Learnable slice: isolated agent Spaces in a local daily browser; `ego-browser` JS tools against native bindings. 23,964 star. Linux and reusable skills not claimed as shipping. Vendor speed/token benches not used as independent evidence

### 2026-10-26 · source 1 (FOSDEM-class talks + mobile sweep) — synced 2026-11-22

Original collection date **2026-10-26**; official URLs rechecked 2026-11-22. Catalog: [03-electronics-radio](/catalog/03-electronics-radio/README) §3.7 · [09-network](/catalog/09-network/README) §9.2 · [mobile-utility-tools.md](/mobile-utility-tools). Frozen domain 11 not expanded.

- Name: Snagboot
- Platform: Linux host → embedded boards
- Site or repo: https://github.com/bootlin/snagboot · https://snagboot.readthedocs.io/
- Paid: free open source (GPL-2.0)
- Source: unsynced local harvest draft 2026-10-26 (FOSDEM 2026 talk listing); README rechecked 2026-11-22
- Date: 2026-10-26 (verified 2026-11-22)
- Learnable slice: vendor-agnostic recovery/reflash into RAM / U-Boot without first rewriting non-volatile storage. 324 star. Not Rufus

- Name: USBKVM
- Platform: local HDMI-over-USB hardware + client
- Site or repo: https://github.com/carrotIndustries/usbkvm · https://events.ccc.de/congress/2024/hub/en/project/usbkvm/
- Paid: free open source (firmware/client GPLv3; hardware CERN-OHL-P-2.0)
- Source: unsynced local harvest draft 2026-10-26; README rechecked 2026-11-22
- Date: 2026-10-26 (verified 2026-11-22)
- Learnable slice: matchbox-scale local KVM. Distinct from GL.iNet Comet / glkvm. 241 star

- Name: LensCast
- Platform: Android
- Site or repo: https://github.com/raulshma/lenscast · https://f-droid.org/packages/com.raulshma.lenscast/
- Paid: free open source (GPL-3.0)
- Source: unsynced local harvest draft 2026-10-26; GitHub/F-Droid rechecked 2026-11-22
- Date: 2026-10-26 (verified 2026-11-22)
- Learnable slice: phone as Wi-Fi MJPEG camera. **Early-stage** (41 star)

### 2026-11-02 · source 2 (usesthis / Ask HN class + mobile sweep) — synced 2026-11-22

Original collection date **2026-11-02**; official URLs rechecked 2026-11-22.

- Name: Halloy
- Platform: desktop IRC client
- Site or repo: https://halloy.chat · https://github.com/squidowl/halloy
- Paid: free open source (GPL-3.0)
- Source: unsynced local harvest draft 2026-11-02; README rechecked 2026-11-22
- Date: 2026-11-02 (verified 2026-11-22)
- Learnable slice: desktop IRC client (Rust/iced). Not a self-hosted chat server. 4,638 star

- Name: Numi
- Platform: Mac / Windows / Linux (site, 2026-11-22)
- Site or repo: https://numi.app · https://numi.app/buy/
- Paid: closed-source buyout. Do not invent a price
- Source: unsynced local harvest draft 2026-11-02; site rechecked 2026-11-22
- Date: 2026-11-02 (verified 2026-11-22)
- Learnable slice: natural-language calculator (usable first; license wall for extras per draft). Closed-source

- Name: WGControl
- Platform: Android
- Site or repo: https://codeberg.org/FadeFX/WGControl · https://f-droid.org/packages/org.supersane.wgcontrol/
- Paid: free open source (GPL-3.0-or-later; Codeberg LICENSE + F-Droid SPDX, 2026-11-22)
- Source: unsynced local harvest draft 2026-11-02; Codeberg/F-Droid HTTP 200 on 2026-11-22
- Date: 2026-11-02 (verified 2026-11-22)
- Learnable slice: SSID/Bluetooth triggers for official WireGuard tunnels. Not a new VPN protocol

### 2026-11-09 · source 3 (podcast/self-host class + mobile sweep) — synced 2026-11-22

Original collection date **2026-11-09**; official URLs rechecked 2026-11-22.

- Name: Termix
- Platform: self-hosted hub + clients
- Site or repo: https://termix.site · https://github.com/Termix-SSH/Termix
- Paid: free open source (Apache-2.0)
- Source: unsynced local harvest draft 2026-11-09; README rechecked 2026-11-22
- Date: 2026-11-09 (verified 2026-11-22)
- Learnable slice: pluginized Termius-class hub. Distinct from Haven / RustDesk. 16,092 star

- Name: PatchMon
- Platform: Linux self-hosted
- Site or repo: https://patchmon.net · https://github.com/PatchMon/PatchMon
- Paid: Community Edition AGPL-3.0; Cloud is a separate hosted offering — do not invent a price
- Source: unsynced local harvest draft 2026-11-09; README rechecked 2026-11-22
- Date: 2026-11-09 (verified 2026-11-22)
- Learnable slice: self-hosted Linux patch/CVE workflow. 3,684 star

- Name: Clean Your TV
- Platform: Android phone → Android TV
- Site or repo: https://cleanyour.tv/app/android · https://github.com/udhaykumarbala/cleanyourtv-app · https://f-droid.org/packages/tv.cleanyour.app/
- Paid: free open source (MIT)
- Source: unsynced local harvest draft 2026-11-09; README rechecked 2026-11-22
- Date: 2026-11-09 (verified 2026-11-22)
- Learnable slice: LAN TV cleanup (disable, not uninstall; restore + watchdog). Not an attack guide. 2,376 star

### 2026-11-16 · source 4 (窓の杜 / F-Droid TWIF46 + mobile sweep) — synced 2026-11-22

Parent-reported family **4** completion 2026-11-16 Asia/Shanghai. Official URLs rechecked 2026-11-22. Items were not in the 8125aec ledger-correction commit.

- Name: Staged
- Platform: Windows 11 64-bit 24H2+
- Site or repo: https://staged.gg
- Paid: closed-source buyout. Site (2026-11-22) lists launch €14.99 (struck regular €19.99), free full-feature demo, 14-day refund. Do not treat the euro amount as independently audited
- Source: unsynced local harvest draft 2026-11-16; staged.gg rechecked 2026-11-22
- Date: 2026-11-16 (verified 2026-11-22)
- Learnable slice: virtual display / Game Stage for games; signed driver. Not open source

- Name: WiProber
- Platform: Android
- Site or repo: https://github.com/htechno/WiProber · https://f-droid.org/packages/com.example.wiprober/
- Paid: free open source (MIT)
- Source: unsynced local harvest draft 2026-11-16; README rechecked 2026-11-22
- Date: 2026-11-16 (verified 2026-11-22)
- Learnable slice: floor-plan Wi-Fi site survey (no GPS); ESX; no Ekahau affiliation. **Early-stage** (78 star)

- Name: ArrowLoop
- Platform: Android / desktop / self-hosted
- Site or repo: https://junkerderprovinz.github.io/arrowloop/ · https://github.com/junkerderprovinz/arrowloop
- Paid: free open source (AGPL-3.0)
- Source: unsynced local harvest draft 2026-11-16; README rechecked 2026-11-22
- Date: 2026-11-16 (verified 2026-11-22)
- Learnable slice: two-way sync with a pre-run plan. Distinct from Syncthing. **Early-stage** (47 star)

### 2026-11-22 · historical known-list backfill (not a conversation watermark)

Known sanitized candidate list plus the four unsynced weekly drafts above. Official docs rechecked 2026-11-22. **Does not** set `conversation_catchup.processed_through_utc`. Catalog: [01-platform-tools](/catalog/01-platform-tools/README) §1.8–§1.10 · [09-network](/catalog/09-network/README) §9.8–§9.11. Frozen domain 11 not expanded. Do not invent prices. Do not install these programs from this harvest.

Topic comparisons (not a name dump): independent headless **engine** vs CDP **controller** vs HTML **toolkit** vs desktop **agent browser**; S3 stores Silo (**Go** MinIO fork, AGPL) vs RustFS (**Rust**, Apache-2.0) vs Garage (**Rust**, AGPL, geo-small-host) with **no measured memory comparison**; small-host lab cloud as a combination of already-distinct runtimes (Kiri ≠ youki ≠ Firecracker ≠ Incus ≠ Podman).

Representative names in this pass: Lightpanda, Obscura, Moli, Servo, Blitz, Kitesurf, rust-headless-chrome, agent-browser, uv, Ruff, mise, Biome, jj, Zellij, Halloy, Numi, Staged, Garage, Silo, RustFS, Vector, Meilisearch, Kanidm, Quickwit, Kiri, Docker Compose, Komodo, K3s, k0s, Flux CD, Lima, NATS, Forgejo, Woodpecker, Pingora (domain-9 row), plus the 12 draft items above. Deduped already-published: MyGo, moejs, awesome-dsh-plugin, ego lite, Caddy, Firecracker, Incus, Typst, Zed.

### 2026-11-23 · conversation catch-up

Accessible Researcher chat was searched; this is **not** a complete record-by-record bootstrap, so the conversation catch-up watermark stays null. Official docs rechecked 2026-11-23. Frozen domain 11 not expanded. Do not install these programs from this harvest.

- Name: A2UI
- Platform: Web / iOS / Android (host-app renderers: React, Angular, Lit, Flutter, SwiftUI, Jetpack Compose)
- Site or repo: https://a2ui.org/ · https://github.com/a2ui-project/a2ui
- Paid: free open source (Apache-2.0)
- Source: conversation catch-up (discussed after the 2026-11-22 backfill)
- Date: 2026-11-23
- Learnable slice: agent streams UI as validated data; the host app renders an approved component catalog — not HTML generation and not a desktop agent browser

- Name: Yobiru
- Platform: Python plugin (desktop / cloud workspaces); optional official or self-hosted Friends gateway
- Site or repo: https://github.com/chekusu/yobiru · https://yobiru.com
- Paid: free open source (MIT)
- Source: conversation catch-up (explicit architecture discussion)
- Date: 2026-11-23
- Learnable slice: two planes — Tailscale private messaging vs Friends HTTPS gateway that does not require Tailscale. Not a chat app. Relatively new (repo created 2026-10-10)

- Name: Dock
- Platform: Windows / macOS / Linux (via Avalonia)
- Site or repo: https://github.com/wieslawsoltes/Dock · https://wieslawsoltes.github.io/Dock/ · NuGet Dock.Avalonia
- Paid: free open source (MIT)
- Source: conversation catch-up (explicit Avalonia docking-library question)
- Date: 2026-11-23
- Learnable slice: docking layout library for Avalonia (floating windows, layout persistence). Not a replacement for Avalonia itself

### 2026-11-23 · source 5 (X toolbox / awesome-list diff + mobile sweep)

Family **5** ledger-era pass. awesome-windows, awesome-mac, android-foss, and @appinn posts were reviewed; [luong-komorebi/Awesome-Linux-Software](https://github.com/luong-komorebi/Awesome-Linux-Software) is **archived** (May 2026) with no commits in the window, so it was not treated as a living list. Official URLs rechecked 2026-11-23. This weekly family pass does **not** set the eight-family processed-through watermark (awesome-mac was sampled, not exhaustively paginated).

- Name: L×Box
- Platform: Android
- Site or repo: https://github.com/Leadaxe/LxBox · https://f-droid.org/packages/com.leadaxe.lxbox/
- Paid: free open source (GPL-3.0)
- Source: android-foss list addition (VPN, 2026-10-01) plus this week’s mobile-utility pass / F-Droid presence
- Date: 2026-11-23
- Learnable slice: one Android VpnService holding several protocols (sing-box fork), including a Tailscale endpoint inside the same core so it does not fight the official Tailscale app for the single VPN slot. Distinct from v2rayNG, WGControl, and desktop Clash Verge. Vendor performance claims are not independent measurements

Skipped after official-URL checks: WinMerge (well-known classic, not an unfamiliar harvest target); capyknock (below star bar); DPIMech (below star bar). @appinn posts in early November were scanned; no additional established official-URL entry was added from that slice.

Exploratory source (does not replace family 5): first bounded pass on [Self-Host Weekly](https://selfh.st/weekly/2026-11-20/) (2026-11-20 issue). New-software tiles were mostly early/preview projects; none met the catalog bar this week (example: Roobyx/mish, 25 star). The source stays a candidate for later rotation, with no invented coverage watermark.

### 2026-11-30 · conversation catch-up

Accessible Researcher chat since the 2026-11-23 harvest was searched (user-facing messages in that interval, plus a keyword pass over earlier backlog names already in the catalog). This is **not** a complete record-by-record bootstrap of the full transcript, so the conversation catch-up watermark stays null. Official docs rechecked 2026-11-30. Frozen domain 11 not expanded. Do not install these programs from this harvest.

- Name: WebRTC Network Limiter
- Platform: Chrome / Chromium extension
- Site or repo: https://chromewebstore.google.com/detail/webrtc-network-limiter/npeicpdbkakmehahjeeohfdhnlpdklia
- Paid: free Google-published extension (no price). The store listing says it will not collect or use your data
- Source: conversation catch-up (explicit discussion of the extension after the 2026-11-23 harvest)
- Date: 2026-11-30
- Learnable slice: official control of Chrome's WebRTC IP-handling policy, not a general site-speed or login fix, and not a disable-WebRTC-API switch. Product row: [09-network](/catalog/09-network/README) §9.13

### 2026-11-30 · source 6 (Crowd Supply / OSHWA / list diffs)

Family **6** ledger-era pass. Crowd Supply campaign pages, recent OSHWA / Hackaday.io search hits, [kitspace/awesome-electronics](https://github.com/kitspace/awesome-electronics) commits since 2026-10-05, and [ad-si/awesome-3d-printing](https://github.com/ad-si/awesome-3d-printing) additions were reviewed. The Crowd Supply homepage itself returned HTTP 403, so this weekly family pass does **not** set the eight-family processed-through watermark. Official URLs rechecked 2026-11-30.

- Name: QuadRF (Scale RF)
- Platform: OSHW / 4×4 MIMO SDR kit (Raspberry Pi 5 + Lattice ECP5)
- Site or repo: https://github.com/ScaleRF/QuadRF · https://www.crowdsupply.com/scale-rf/quadrf · https://moonrf.com/docs/
- Paid: hybrid open model (software GPLv2/GPLv3; antenna/mechanical CC BY-SA 4.0; production RF-core and official factory DSP bitstreams proprietary). Crowd Supply pre-order; price not recorded
- Source: family 6 Crowd Supply / official repo (514 star, 2026-11-30)
- Date: 2026-11-30
- Learnable slice: tile-scale MIMO / spatial SDR with GNU Radio and SoapySDR, with the closed RF-core boundary stated plainly. Vendor 30 fps / 1 W figures are official claims, not independent measurements

Skipped after official-URL checks: USBridge-KVM 2.0 (below star bar; an IP-KVM firmware stack, distinct from already-cataloged USBKVM); ZuluSCSI Blaster Ultra Lite OSHW (0 star). awesome-electronics had no new tool entries in the window.

### 2026-11-30 · exploratory source + mobile sweep

Exploratory source (does not replace family 6): first bounded pass on [Console.dev newsletter (2026-11-26)](https://console.dev/newsletter/2026-11-26). One catalog row this week; the source is a productive candidate for later supplementary rotation, with no coverage watermark.

- Name: Voiden
- Platform: Windows / macOS / Linux (desktop; official Electron app)
- Site or repo: https://github.com/VoidenHQ/voiden · https://voiden.md · https://docs.voiden.md/docs/getting-started-section/intro
- Paid: free open source (Apache-2.0)
- Source: https://console.dev/newsletter/2026-11-26 — featured review (1,910 star, 2026-11-30)
- Date: 2026-11-30
- Learnable slice: Git-native plain-text `.void` API workspace (offline, no account). Distinct from Bruno, Insomnia, and Postman. Importing those collections is not drop-in compatibility. Console.dev noted the Electron tradeoff

Skipped from the same newsletter: npkill (well-known node_modules / dev-artifact disk cleaner; not an unfamiliar harvest target). Beta tiles (Ladybird, GPUI, and similar) were not taken as new catalog rows.

Short mobile-utility pass: [F-Droid TWIF week 48 (2026-11-24)](https://f-droid.org/2026/11/24/twif.html) plus [offa/android-foss](https://github.com/offa/android-foss) commits since 2026-11-16. Newly added network/SSH utilities (NetLens, rassh, MangoSSH, White List?) were below this catalog's star bar and were not published. No new mobile row this week; L×Box appears only as a TWIF update of an existing entry. No mobile coverage watermark.


### 2026-12-07 · conversation catch-up

Accessible Researcher user-facing history since the 2026-11-30 harvest was searched. The only new user topic in that interval was a question about where a call-chain RPC had been discussed (existing project work, not a new product). This is **not** a complete record-by-record bootstrap of the full transcript, so the conversation catch-up watermark stays null. Official docs for the items below were rechecked 2026-12-07. Frozen domain 11 not expanded. Do not install these programs from this harvest.

### 2026-12-07 · source 7 (itch.io / Flashpoint / game prototypes)

Family **7** ledger-era pass. Incremental jam pages, itch.io browser/prototype engine listings, Flashpoint curator-tool docs, and FOSDEM 2026 Gaming / Embedded talks were reviewed. Official URLs rechecked 2026-12-07. This weekly family pass does **not** set the eight-family processed-through watermark (itch.io and Flashpoint were sampled, not exhaustively paginated).

- Name: Galaxy (galaxy.click)
- Platform: Web (incremental / browser-game directory)
- Site or repo: https://galaxy.click · source https://codeberg.org/galaxy/click
- Paid: free open source (MIT)
- Source: family 7 — Incremental Game Jam pages point at galaxy as an aggregator; official site and Codeberg repo verified 2026-12-07
- Date: 2026-12-07
- Learnable slice: a curated incremental/browser-game directory that iframes each game's **original host** instead of re-hosting a second copy. Optional account features include playtime and completion tracking, and **non-automatic** cloud saves. Distinct from the itch.io store, Flashpoint Archive, and Steam. Official user-count / hours-played figures are project claims, not independent measurements

Skipped after official-URL checks: jamshell (0 star, below bar); HABBengine and Sanctuary Engine (itch listings without an established public source tree); Fluorite (https://fluorite.game/ — FOSDEM 2026 talk and site still say “More coming soon”; no public engine source or license to catalog, despite “open-source” announcements); Litecanvas and IncrementalDB (reviewed; not published this week in order to keep the family yield to one directory row).

### 2026-12-07 · exploratory source + mobile sweep

Exploratory source (does not replace family 7): first bounded pass on [Terminal Trove new tools](https://terminaltrove.com/new/) and the [sdrtop listing](https://terminaltrove.com/sdrtop/). One catalog row this week; the source is a productive candidate for later supplementary rotation, with no coverage watermark. Well-known tools already on typical CLI shortlists (yq, trurl, dasel, mycli, rustic, iptraf-ng, and similar) were not treated as harvest targets. adbtop and termtastic were identified with official URLs and left un-published this week to stay within the usual B/C yield.

- Name: sdrtop
- Platform: Linux (x86-64 and Raspberry Pi official). macOS is unofficial (tested by users; the author has not run it with a radio on macOS). A Termux build is documented, but official docs say a root-capable USB stack is needed to reach the radio
- Site or repo: https://github.com/musithang/sdrtop · https://terminaltrove.com/sdrtop/
- Paid: free open source (GPL-3.0-or-later)
- Source: https://terminaltrove.com/sdrtop/ — Terminal Trove (Tool of the Week listing); 442 star on 2026-12-07
- Date: 2026-12-07
- Learnable slice: a terminal bench for SDR hardware (spectrum, waterfall, lab panels, SigMF recording, and observer mode when another app holds the radio) — not a GNU Radio flowgraph host and not a receiver app like SDR#. Official hardware table distinguishes radios **tested on a desk** from SoapySDR **beta** devices written from the API and not yet owned. The GitHub description still says early development. Device “measured” pages are official, not independent lab results. Official NET-mode wording: it does not transmit and does not join networks. Product row: [03-electronics-radio](/catalog/03-electronics-radio/README) §3.5

Short mobile-utility pass: [F-Droid TWIF week 49 (2026-12-01)](https://f-droid.org/2026/12/01/twif.html) plus [offa/android-foss](https://github.com/offa/android-foss) commits since 2026-11-30.

- Name: Shizako
- Platform: Android 7+ (F-Droid). Wireless-debugging activation is documented for Android 11+
- Site or repo: https://github.com/cr1437/Shizako · https://cr1437.github.io/Shizako/ · F-Droid `com.churan.shizako`
- Paid: free open source (Apache-2.0). NOTICE: a Shizuku fork with a renamed application id and permissions
- Source: F-Droid TWIF week 49 (added 2026-11-30 / news 2026-12-01); 224 star on 2026-12-07
- Date: 2026-12-07
- Learnable slice: a Shizuku-API-compatible privilege helper that is on F-Droid (upstream Shizuku is not, for licensing reasons). Official activation paths are wireless debugging, computer ADB, root, or Dhizuku device-owner mode; apps must be authorized per package. Current official NOTICE says it uses only its own provider authority and **can** be installed beside official Shizuku; the F-Droid package-page blurb still describes an older “cannot be installed alongside official Shizuku” behavior — do not treat that listing as current. “Near-root” and zero-change API compatibility are official claims, not tests from this harvest. Distinct from Universal Installer and De1984. Not a VPN

Skipped after official-URL checks: CarbonPanel (18 star), Rakkyo (4 star), Unbar (57 star, created 2026-11-22), and Yet Another LuCI App (45 star) as below this catalog’s usual bar; XFiles and Clipy met a modest star count but were not published this week (short pass kept to one new mobile row). Kiwix appeared in the same TWIF as a newly packaged known project, not as an unfamiliar harvest target.

### 2026-12-13 · conversation catch-up

Explicit request to catalog two products. Official docs rechecked 2026-12-13. This is **not** a complete record-by-record bootstrap of the full transcript, so the conversation catch-up watermark stays null. Frozen domain 11 not expanded. Do not install these programs from this harvest. Neither official URL was already in the catalog.

- Name: VMPal (also vmpal)
- Platform: Mac (Apple silicon, macOS 26+). Windows host and Linux host are Alpha (Windows 10+ x64 or Arm; Linux Ubuntu 24.04+ or other recent distros, x64 or Arm)
- Site or repo: https://vmpal.com/ · https://vmpal.com/download · https://vmpal.com/pricing · https://vmpal.com/blog/why-vmpal-is-free · https://github.com/TablePlus/VMPal-issue-tracker
- Paid: closed source. Since 2026-12-06, free for individuals, students, teachers, and non-profits, including commercial work. Teams and companies: VMPal Fleet, $6 per device per month (pricing page). Enterprise custom pricing not recorded. Pricing page says they will open source it when the time is right; the blog says they are seriously considering it. Not open source now
- Source: conversation catch-up (explicit catalog request)
- Date: 2026-12-13
- Learnable slice: TablePlus desktop VM plus agent MCP/CLI and a claimed Docker Desktop-class container engine. Official guest/OS, snapshot, clone, shared-folder, MCP, CLI, and SSH-remote claims are vendor wording, not measurements from this harvest. Distinct from Multipass, WSL, Incus, Firecracker, Lima, and Kiri. Product row: [09-network](/catalog/09-network/README) §9.6

- Name: Sculta (formerly Forma)
- Platform: CLI / MCP / npm WASM (`sculta-3d`); no GUI in the official surfaces checked here
- Site or repo: https://github.com/wrong-nebula/sculta · https://www.npmjs.com/package/sculta-3d · https://github.com/wrong-nebula/forma (redirects to sculta)
- Paid: free open source (GPL-3.0-or-later). Issue #362 proposes MIT OR Apache-2.0 and is still open
- Source: conversation catch-up (explicit catalog request); 22,007 star on 2026-12-13
- Date: 2026-12-13
- Learnable slice: pure-Rust headless polyhedral modeling for agents (CLI, MCP, WASM), not a Blender rewrite/fork/wrapper and not OpenSCAD. `.blend` is export-only through a local Blender that imports `.glb`; Sculta does not read existing `.blend` files. README speed/size/memory/token tables are the authors' own benchmarks, not reproduced here. Product row: [04-fabrication](/catalog/04-fabrication/README) §4.7


### 2026-12-14 · conversation catch-up

Accessible Researcher user-facing history was paged from the start of the transcript through this run's cutoff, and the earlier bootstrap candidate list was rechecked against the current catalog by official URL. VMPal and Sculta were already published on 2026-12-13. One older discussed product was still missing and is added below. Assistant replies were not re-read record by record, so this is **not** a complete record-by-record bootstrap and the conversation catch-up watermark stays null. Official docs rechecked 2026-12-14. Frozen domain 11 not expanded. Do not install these programs from this harvest.

- Name: StemDeck
- Platform: Windows, Linux, macOS (Apple silicon and Intel), Docker / Unraid; a phone can open the library and mixer over the local network
- Site or repo: https://github.com/stemdeckapp/stemdeck · https://stemdeck.app
- Paid: free open source (AGPL-3.0-only). Bundled models and tools (Demucs, FFmpeg, and others) keep their own licenses
- Source: conversation catch-up (discussed 2026-10-02 as a stem-separation and practice tool); 4,803 star on 2026-12-14
- Date: 2026-12-14
- Learnable slice: a local practice studio around Demucs `htdemucs_6s` separation (up to six stems): mute/solo mixer, slow-down to 0.50x without pitch change, loop, key change, click track, and optional per-stem MIDI export through YourMT3+, Basic Pitch, or a piano transcription model. Not an optical notation tool, and the README lists no chord detection. Separation quality and speed are not measured here. Product row: [06-media](/catalog/06-media/README) §6.8

Left unqueued as comparisons rather than catalog requests: REDox (a .NET JSON engine discussed for cross-language interop) and easy-novnc (an archived portable noVNC base discussed for a fork).

### 2026-12-14 · source 8 (digitized 术数 texts / non-LLM charting repositories)

Family **8** ledger-era pass. GitHub searches for 大六壬, 奇门遁甲, 梅花易数, 六爻, 太乙 and 紫微斗数 charting repositories were reviewed, together with the kentang2017 charting packages beside the already-cataloged ichingshifa. After this pass `last_completed_family` is 8 and `next_family` wraps to 1. The eight-family processed-through watermark stays null (searches were sampled, not exhaustively paginated). Official URLs rechecked 2026-12-14.

- Name: qimen (qfdk)
- Platform: Node.js web app (Express + EJS; Docker supported); live demo at qm.qfdk.me
- Site or repo: https://github.com/qfdk/qimen · https://qm.qfdk.me
- Paid: free open source (MIT LICENSE file; package.json declares ISC)
- Source: family 8 GitHub search for 奇门遁甲排盘; 215 star on 2026-12-14
- Date: 2026-12-14
- Learnable slice: rotating-plate (转盘) Qi Men Dun Jia hour chart laid out as the nine palaces — earth plate, heaven plate, eight doors, nine stars, eight spirits, hidden stems — with the calendar from `lunar-javascript`. The repository has node:test checks against a reference chart and no LLM component. Chart correctness for other schools (for example 拆补 vs 置闰) is not evaluated here. Product row: [08-divination](/catalog/08-divination/README) §8.2 and [divination.md](/divination)

Reviewed, not published: kentang2017/kinliuren (MIT, 120 star; the Da Liu Ren library computes charts, but its Streamlit app adds optional Cerebras/OpenAI analysis) and kentang2017/kintaiyi (MIT, 71 star; ships `system_prompts.json`), both left aside this week because of the AI-analysis layer; kentang2017/kinqimen (198 star; no license file found); ChesterRa/mingpan (Apache-2.0, 144 star; deterministic MCP chart engine, kept as a later candidate); Brhiza/mingyu and hhszzzz/taibu (chart engines bundled with AI prompt / agent layers). LLM skill packs and AI fortune wrappers were skipped by the family rule.

### 2026-12-14 · exploratory source + mobile sweep

Exploratory source (does not replace family 8): first bounded pass on the [Flathub recently added apps API](https://flathub.org/api/v2/collection/recently-added) (package new-entry feed). Also glanced at [It's FOSS News](https://itsfoss.com/news/). The Flathub feed is a productive candidate for later supplementary rotation, with no coverage watermark.

- Name: DashBeam
- Platform: Windows, macOS, Linux, Android, CLI, and a browser receiver (app.dashbeam.net; README: limited throughput). No iOS build listed
- Site or repo: https://github.com/tonyantony300/dashbeam · https://dashbeam.net · Flathub `net.dashbeam.DashBeam`
- Paid: free open source (AGPL-3.0). README says DashBeam stays free and open source and that an optional paid "DashBeam Pro" is coming; no price
- Source: Flathub recently added, 2026-12-11; 10,490 star on 2026-12-14
- Date: 2026-12-14
- Learnable slice: peer-to-peer file transfer that is not limited to one LAN — mDNS nearby discovery and pairing, remote pairing codes, and one-time tickets / links / QR codes that a receiver can open in a browser. README claims TLS 1.3 end-to-end encryption, BLAKE3 verification, resumable transfers, and optional self-hosted relays. Its throughput table is the project's own report, not measured here. Distinct from LocalSend (LAN) and Syncthing (continuous sync). Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.3; mobile row: [mobile-utility-tools.md](/mobile-utility-tools) §2.4

Reviewed from It's FOSS News, not published: Vino (FireBurn/Vino, 189 star; GPL-2.0 Rust DisplayLink DL3 driver whose README says the picture-encoding components are withheld during a patent dispute, and that this version has not been tried on a dock). Other Flathub additions checked were below the star bar (Louper, 12 star) or outside this catalog's harvest targets.

Short mobile-utility pass: F-Droid repository index apps added since 2026-12-02 (no TWIF newer than week 49, 2026-12-01, was in the F-Droid feed) plus [offa/android-foss](https://github.com/offa/android-foss) additions since 2026-12-06. No new mobile row this week. Skipped as below the star bar: ViBRo Navigator (offline vibration-guided BRouter navigation; 3 star; README says the project is entirely AI-created), PeakPing GPS altimeter (4 star), Miroir (Android screen to browser on Wi-Fi; 26 star), DevToys Android (33 star), and Lightweight-SRT (4 star). No mobile coverage watermark.


### 2026-12-17 · conversation catch-up

Explicit request to investigate orgmio/mio and to register recently discussed tools that were not yet in the catalog. Official URLs were rechecked against GitHub API / project docs on 2026-12-17. This is **not** a record-by-record transcript bootstrap; the conversation catch-up watermark stays null. Frozen domain 11 not expanded. Do not install these programs from this harvest.

- Name: MIO
- Platform: Go client/server binaries (Linux, macOS, Windows release assets); local SOCKS5 on the client
- Site or repo: https://github.com/orgmio/mio
- Paid: free open source (AGPL-3.0-or-later; README notes Cubo userland is AGPL while a Linux-kernel Cubo path would be GPL-2.0-only)
- Source: conversation catch-up (explicit request 2026-12-17); 28 star on 2026-12-17 — early-stage; included by explicit request despite the usual low-star skip
- Date: 2026-12-17
- Learnable slice: TLS-camouflaged TCP proxy with handshake-bound auth, optional QUIC/H3 upgrade, and multiplexed streams — not a remote desktop. Product row: [09-network](/catalog/09-network/README) §9.14

- Name: TailRemote
- Platform: host on macOS Apple silicon 13+, Windows 10/11 x64, Omarchy; controller is any modern browser (Android controller-only)
- Site or repo: https://github.com/LewisOrton/tailremote · https://tailremote.com
- Paid: free open source (AGPL-3.0)
- Source: conversation catch-up (discussed 2026-12-15 / 2026-12-17); 9,637 star on 2026-12-17
- Date: 2026-12-17
- Learnable slice: browser WebRTC remote desktop without a relay — depends on Tailscale or an existing LAN/VPN. Product row: [09-network](/catalog/09-network/README) §9.2

- Name: WinFsp
- Platform: Windows 7–11 (x86 / x64 / ARM64)
- Site or repo: https://github.com/winfsp/winfsp · https://winfsp.dev
- Paid: GPLv3 + FLOSS exception for qualifying open-source software; commercial licenses for proprietary products (amounts not recorded)
- Source: conversation catch-up (discussed with Dokany 2026-12-14); 9,140 star on 2026-12-17
- Date: 2026-12-17
- Learnable slice: signed Windows user-mode filesystem proxy with FUSE 2.8/3.2 compatibility. Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.13

- Name: Dokany
- Platform: Windows (released 2.x still lists Win7 SP1–11; unreleased 3.0 targets Win10/11 64-bit)
- Site or repo: https://github.com/dokan-dev/dokany · https://dokan-dev.github.io
- Paid: free open source (LGPL for driver/libs/installer; MIT for control/samples)
- Source: conversation catch-up (discussed with WinFsp 2026-12-14); 5,999 star on 2026-12-17
- Date: 2026-12-17
- Learnable slice: Dokan-lineage user-mode Windows FS library with FUSE 2.7 wrapper. Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.13

- Name: Freefall
- Platform: macOS 14+ Apple silicon (primary); Windows/Linux unsigned previews
- Site or repo: https://github.com/walidboulanouar/freefall · https://freefall.run
- Paid: free open source (MIT); bring your own model API keys / local models
- Source: conversation catch-up (discussed 2026-12-17 vs Skydive); 23,318 star on 2026-12-17
- Date: 2026-12-17
- Learnable slice: open voice+screen computer-use agent with pluggable models — not ChatGPT Skydive. Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.14

- Name: ChatGPT Skydive
- Platform: ChatGPT macOS app on macOS 26+; Windows not available at catalog time
- Site or repo: https://openai.com/index/meet-skydive/ · https://learn.chatgpt.com/docs/features/skydive
- Paid: closed-source ChatGPT Pro / Business Premium feature (tier minute caps on the OpenAI docs; amounts not re-measured here)
- Source: conversation catch-up (discussed 2026-12-17); not a GitHub star product
- Date: 2026-12-17
- Learnable slice: vendor computer-use inside ChatGPT (live screen + voice). Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.14

- Name: Cua
- Platform: cross-OS computer-use sandboxes / drivers (see cua.ai)
- Site or repo: https://github.com/trycua/cua · https://cua.ai
- Paid: free open source (MIT); hosted offerings may exist — do not invent prices
- Source: conversation catch-up (desktop DOM / computer-use survey 2026-12-17); 36,179 star on 2026-12-17
- Date: 2026-12-17
- Learnable slice: open computer-use stack with separate desktop and browser planes. Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.14

- Name: agent-desktop
- Platform: cross-platform desktop CLI for agents
- Site or repo: https://github.com/vercel-labs/agent-desktop · https://agent-browser.dev/desktop
- Paid: free open source (Apache-2.0)
- Source: conversation catch-up (desktop DOM / computer-use survey 2026-12-17); 29,186 star on 2026-12-17
- Date: 2026-12-17
- Learnable slice: accessibility-tree computer-use CLI; CDP hand-off is via a sibling tool, not in-process. Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.14

- Name: Windows-MCP
- Platform: Windows (MCP server; optional remote HTTP/SSE)
- Site or repo: https://github.com/CursorTouch/Windows-MCP
- Paid: free open source (MIT)
- Source: conversation catch-up (desktop DOM / computer-use survey 2026-12-17); 13,021 star on 2026-12-17
- Date: 2026-12-17
- Learnable slice: Windows UIA as MCP; DOM Mode is RootWebArea, not CDP. Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.14

- Name: UFO (UFO3)
- Platform: Windows multi-device agents
- Site or repo: https://github.com/microsoft/UFO · https://microsoft.github.io/UFO/
- Paid: free open source (MIT)
- Source: conversation catch-up (desktop DOM / computer-use survey 2026-12-17); 10,254 star on 2026-12-17
- Date: 2026-12-17
- Learnable slice: Microsoft UFO3 agent galaxy over UIA/Win32/WinCOM. Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.14

- Name: Terminator
- Platform: Windows computer use (Rust)
- Site or repo: https://github.com/mediar-ai/terminator · https://t8r.tech/
- Paid: free open source (MIT)
- Source: conversation catch-up (desktop DOM / computer-use survey 2026-12-17); 1,682 star on 2026-12-17
- Date: 2026-12-17
- Learnable slice: UIA desktop tree plus optional Chrome debugger extension as a separate browser channel. Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.14

Skipped as below the star bar (discussed only as low-star prototypes in the same thread): thisnick/agent-rdp (32 star) and kortix-ai/agent-computer-use (69 star, README marks stop-maintained).


### 2026-12-21 · conversation catch-up

Accessible Researcher history since the 2026-12-17 catch-up was checked for software Wei asked about. The earlier bootstrap candidate list is already accounted on the queue by official URL. One newly discussed product was missing and is added below. This is **not** a record-by-record transcript bootstrap; the conversation catch-up watermark stays null. Official docs rechecked 2026-12-21. Frozen domain 11 not expanded. Do not install these programs from this harvest.

- Name: Argus (Ray-lea)
- Platform: Windows 10 22H2+ and Windows 11, x64 and ARM64
- Site or repo: https://github.com/Ray-lea/Argus · https://argustask.com
- Paid: free open source (AGPL-3.0-or-later)
- Source: conversation catch-up (asked 2026-12-20); 29,159 star on 2026-12-21
- Date: 2026-12-21
- Learnable slice: Rust + GPUI Kit task-manager alternative with process trees, longer local resource history (30 days by default), and optional read-only MCP that is off by default. README speed comparisons are the project's own measurements. Distinct from other repositories named Argus. Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.15

### 2026-12-21 · source 1 (FOSDEM / CCC / talk tools)

Family **1** ledger-era pass. FOSDEM 2026 FPGA/VLSI, embedded, SDR/DSP, and open-hardware devroom listings were reviewed, plus a bounded look at the Black Hat USA 2026 Arsenal tool list. After this pass `last_completed_family` is 1 and `next_family` is 2. The eight-family processed-through watermark stays null (talk listings were sampled, not exhaustively paginated). Official URLs rechecked 2026-12-21.

- Name: FABulous
- Platform: Python 3.12+ eFPGA generation framework (Linux-oriented CAD flow; not a phone app)
- Site or repo: https://github.com/FPGA-Research/FABulous · https://fabulous.readthedocs.io/
- Paid: free open source (Apache-2.0)
- Source: FOSDEM 2026 FPGA and VLSI devroom, "From Specification to Silicon: Building a Tapeout Ready Custom eFPGA with the FABulous 2.0 Framework"; 326 star on 2026-12-21
- Date: 2026-12-21
- Learnable slice: CSV-defined embedded FPGA fabric plus an open CAD flow (Yosys, nextpnr, LibreLane) toward GDSII, including frame-based partial reconfiguration. Silicon-proven wording is a project claim. Product row: [03-electronics-radio](/catalog/03-electronics-radio/README) §3.3

Reviewed, not published: ZigRadio (https://github.com/vsergeev/zigradio, MIT, 54 star; FOSDEM 2026 SDR/DSP flow-graph framework, below the star bar); MicroPythonOS (https://github.com/MicroPythonOS/MicroPythonOS, MIT, 793 star; FOSDEM 2026 embedded talk, kept as a later candidate under the weekly yield cap). Snagboot was already cataloged from an earlier family 1 pass.

### 2026-12-21 · exploratory source + mobile sweep

Exploratory source (does not replace family 1): first bounded pass on [Awesome Rust Weekly / LibHunt](https://rust.libhunt.com/newsletter/547) issue 547 (2026-12-17). No coverage watermark.

- Name: Usque
- Platform: Windows, macOS, Linux, Android / Android TV. iOS is outside this release
- Site or repo: https://github.com/GeorgeXie2333/usque-app
- Paid: free open source (MIT). Uses Cloudflare WARP accounts; WARP pricing is not recorded here
- Source: Awesome Rust Weekly issue 547, 2026-12-17; 1,941 star on 2026-12-21
- Date: 2026-12-21
- Learnable slice: unofficial WARP MASQUE client with system VPN plus local SOCKS5/HTTP proxy, written as a Flutter UI over a Rust engine. Not an official Cloudflare client. Product row: [09-network](/catalog/09-network/README) §9.15; mobile row: [mobile-utility-tools.md](/mobile-utility-tools) §2.5

Reviewed from the same newsletter, not published: solidcore (https://github.com/tangency-labs/solidcore, Apache-2.0, 596 star; Rust CAD B-rep kernel port, left aside under the weekly yield cap). gpui was already represented through Zed.

Short mobile-utility pass: [This Week in F-Droid week 51](https://f-droid.org/en/2026/12/14/twif.html) (2026-12-14) newly added apps, plus [offa/android-foss](https://github.com/offa/android-foss) additions after 2026-12-13. No new mobile-utility row from that pass. Previously skipped TWIF names (Miroir, PeakPing GPS altimeter, ViBRo Navigator, DevToys) appeared again and stay skipped. KyuubiMask (notification-content mask, 24 star) is below the star bar and is not a network utility. Usque is filed in the mobile VPN section because the exploratory find includes Android, not because the TWIF pass produced it. No mobile coverage watermark.



### 2026-12-28 · conversation catch-up

Accessible Researcher history since the 2026-12-21 catch-up (with 24h overlap) was checked for software Wei asked about. Two discussions yielded four missing entries added below (three per-application proxifiers from the 2026-12-22 Proxifier discussion and OpenUEM from the 2026-12-25 explicit request). This is **not** a record-by-record transcript bootstrap; the conversation catch-up watermark stays null. Official docs rechecked 2026-12-28. Frozen domain 11 not expanded. Do not install these programs from this harvest.

- Name: ProxiFyre
- Platform: Windows (requires administrator privileges; Windows Packet Filter `ndisapi` driver)
- Site or repo: https://github.com/wiresock/proxifyre
- Paid: free open source (AGPL-3.0; pre-signed `ndisapi` driver carries separate commercial-redistribution licensing)
- Source: conversation catch-up (asked 2026-12-22); 1,768 star on 2026-12-28
- Date: 2026-12-28
- Learnable slice: per-application Windows TCP/UDP SOCKS5 proxifier that intercepts via NDISAPI without altering system routing tables, avoiding TUN route conflicts with WireGuard/ZeroTier. Product row: [09-network](/catalog/09-network/README) §9.16

- Name: ProxyBridge
- Platform: Windows, macOS, Linux (repo also lists Android and iOS)
- Site or repo: https://github.com/InterceptSuite/ProxyBridge · https://proxybridge.interceptsuite.com/download/
- Paid: free open source (MIT)
- Source: conversation catch-up (asked 2026-12-22); 7,993 star on 2026-12-28
- Date: 2026-12-28
- Learnable slice: cross-platform per-app transparent proxy architecture comparing WinDivert (Windows), Network Extension (macOS), and eBPF (Linux). Note Windows 11 24H2+/build 26300 WinDivert driver-signing caveat and fake-site warning. Product row: [09-network](/catalog/09-network/README) §9.16

- Name: graftcp
- Platform: Linux
- Site or repo: https://github.com/hmgle/graftcp
- Paid: free open source (GPL-3.0)
- Source: conversation catch-up (asked 2026-12-22); 2,646 star on 2026-12-28
- Date: 2026-12-28
- Learnable slice: redirects a process's TCP/UDP/DNS to SOCKS5 or HTTP using `ptrace` + `seccomp-BPF`, handling statically linked binaries (such as Go) where `LD_PRELOAD` fails. Product row: [09-network](/catalog/09-network/README) §9.16

- Name: OpenUEM
- Platform: Linux / Windows / Docker Compose server; Windows, Linux, and macOS agents (no mobile MDM)
- Site or repo: https://openuem.eu · https://github.com/open-uem/openuem-console
- Paid: free open source (Apache-2.0)
- Source: conversation catch-up (explicit request 2026-12-25); 136 star on `openuem-console` on 2026-12-28 (early 0.x maturity, included by explicit user request)
- Date: 2026-12-28
- Learnable slice: Go + NATS JetStream + PostgreSQL + built-in mTLS PKI self-hosted UEM with WinGet/Flatpak/Homebrew deployment, SFTP file browser, and RustDesk/VNC/RDP remote-assistance integration. Early 0.x caveats: single primary maintainer, no RBAC yet, patches view-only. Product row: [09-network](/catalog/09-network/README) §9.17

### 2026-12-28 · source 2 (usesthis.com / Ask HN / Lobsters)

Family **2** ledger-era pass. Recent [usesthis.com](https://usesthis.com/) interviews (through December 2026) and recent [Lobsters](https://lobste.rs/t/ask) ask/show threads (including the 2026-12-09 personal infosec setup thread) were reviewed. After this pass `last_completed_family` is 2 and `next_family` is 3. The eight-family processed-through watermark stays null (interviews and threads were sampled, not exhaustively paginated). Official URLs rechecked 2026-12-28.

- Name: Ping (Neat Software)
- Platform: macOS
- Site or repo: https://ping.neat.software/
- Paid: closed-source freemium (free tier + paid upgrade; prices not recorded here)
- Source: usesthis.com interview (Manuel Moreale, 2026-10-24)
- Date: 2026-12-28
- Learnable slice: native macOS menu-bar HTTP/ICMP/TCP uptime monitor running directly from the Mac with offline LAN monitoring, CSV import, webhooks, AppleScript, and Terminal log streaming. Product row: [09-network](/catalog/09-network/README) §9.18

Reviewed, not published: Halloy (`squidowl/halloy`), Numi (`numi.app`), and Lazy Nezumi Pro (`lazynezumi.com`) from the same usesthis.com pass were already cataloged. Pass for iOS (https://github.com/mssun/passforios, MIT, 1,654 star; Lobsters 2026-12-09 infosec thread) was left aside under the weekly yield cap.

### 2026-12-28 · exploratory source + mobile sweep

Exploratory source (does not replace family 2): first bounded pass on [Golang Weekly](https://golangweekly.com/issues/629) issue 629 (2026-12-18). No coverage watermark.

- Name: Rune
- Platform: Linux and macOS (OpenGL / Metal; Windows not listed in README install targets)
- Site or repo: https://github.com/unstablebuild/rune · https://rune.build
- Paid: free open source (GPL-3.0)
- Source: Golang Weekly issue 629, 2026-12-18; 1,982 star on 2026-12-28
- Date: 2026-12-28
- Learnable slice: native GPU-accelerated IDE and terminal multiplexer written in Go (no Electron) with nine workspace slots and a headless Docker/remote mode over an E2E-encrypted headscale-based peer network. Product row: [01-platform-tools](/catalog/01-platform-tools/README) §1.16

Reviewed from the same newsletter, not published: Wails 3.0 (https://github.com/wailsapp/wails, MIT, 37,450 star; Go desktop webview framework, left aside under the weekly yield cap).

Short mobile-utility pass: [This Week in F-Droid week 52](https://f-droid.org/en/2026/12/21/twif.html) (2026-12-21) newly added apps, plus [offa/android-foss](https://github.com/offa/android-foss) additions after 2026-12-21.

- Name: URnetwork
- Platform: Android (F-Droid `com.bringyour.network`, Kotlin + Go protocol)
- Site or repo: https://github.com/urnetwork/android · https://ur.io
- Paid: free open-source client (MPL-2.0) backed by an account/service with a free tier; paid tiers not recorded here
- Source: `offa/android-foss` VPN addition (commit 741db36, 2026-12-23); 262 star on `urnetwork/android` on 2026-12-28
- Date: 2026-12-28
- Learnable slice: decentralized two-hop community-node encrypted VPN client with open-source Android client and Go protocol (`urnetwork/connect`). Mobile row: [mobile-utility-tools.md](/mobile-utility-tools) §2.5

F-Droid week 52 newly added apps (including Armbat, Kwik EFIS Universal, OmniMorse, Photo Light Meter) were non-network or left aside for this bounded pass. No mobile coverage watermark.

---

## 9. Other classes (seeds)

| Class | Doc |
|---|---|
| Open hardware / 3D print | [oshw-and-print.md](/oshw-and-print) |
| Games / online small games | [games.md](/games) |
| Divination / I Ching / tarot | [divination.md](/divination) |
