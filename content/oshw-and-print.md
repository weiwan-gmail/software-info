# Open hardware · 3D print

Checked: 2026-08-29 PT. Stars are a GitHub API snapshot. This is a class seed, not an exhaustive ranking.

Collect: projects where you can buy a board, print a part, or follow a schematic. Collection sources are also in [tools-by-platform.md](/tools-by-platform) under talks / X / non-English sites.

---

## 1. Lists (watch these first; do not search from zero)

| List | star | What it covers |
|---|---:|---|
| [kitspace/awesome-electronics](https://github.com/kitspace/awesome-electronics) | 8,075 | electronics-engineering resources |
| [aolofsson/awesome-opensource-hardware](https://github.com/aolofsson/awesome-opensource-hardware) | 2,412 | open-hardware tools and generators |
| [delftopenhardware/awesome-open-hardware](https://github.com/delftopenhardware/awesome-open-hardware) | 1,038 | things you use when making open hardware |
| [ad-si/awesome-3d-printing](https://github.com/ad-si/awesome-3d-printing) | 1,940 | 3D-print resources |
| [iDoka/awesome-canbus](https://github.com/iDoka/awesome-canbus) | 3,435 | CAN bus (cars / industrial) |

Board drops and crowdfunding: Crowd Supply, the OSHWA certified directory, Hackaday.io. These are not GitHub charts.

---

## 2. Open hardware (the learnable slice)

| Project | star | What to study |
|---|---:|---|
| [greatscottgadgets/hackrf](https://github.com/greatscottgadgets/hackrf) | 8,063 | SDR. RF front end + USB. Not the same class as oscilloscope simulation, but it is an entry to “touch RF yourself” |
| [flipperdevices/flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware) | 16,528 | portable multi-protocol toy. Company hardware, firmware open source |
| [raspberrypi/pico-sdk](https://github.com/raspberrypi/pico-sdk) | 4,945 | RP2040. PIO is worth reading on its own |
| [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) | 17,302 | Wi-Fi MCU. Company SDK. Boards everywhere |
| [FrameworkComputer/framework-system](https://github.com/FrameworkComputer/framework-system) | 115 | modular laptop. The docs are more useful than the stars |
| [openhwgroup/cva6](https://github.com/openhwgroup/cva6) | 3,087 | RISC-V core |
| [lowRISC/ibex](https://github.com/lowRISC/ibex) | 2,030 | small RISC-V core |
| [YosysHQ/yosys](https://github.com/YosysHQ/yosys) | 4,716 | open-source synthesis |
| [verilator/verilator](https://github.com/verilator/verilator) | 3,887 | you already used this in osc-sim |
| [ghdl/ghdl](https://github.com/ghdl/ghdl) | 2,871 | VHDL simulation |
| [KiCad/kicad-source-mirror](https://github.com/KiCad/kicad-source-mirror) | 2,900 | PCB. Official mirror |
| [LibrePCB/LibrePCB](https://github.com/LibrePCB/LibrePCB) | 2,973 | lighter PCB |
| [logisim-evolution/logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) | 7,496 | digital-logic teaching |
| [OLIMEX/RVPC](https://github.com/OLIMEX/RVPC) | — | €1 RISC-V retro kit; CH32V003 bit-bang VGA + Woz-style hex monitor; FOSDEM 2026 soldering workshop |
| [SucréLA](https://gitlab.com/yannsionneau/SucreLA/) | — | open-source USB 3 logic analyzer (ECP5 + CH569); Yosys/nextpnr + PulseView; Saleae counterpart |

Closed-source counterparts: Altium / Vivado / ModelSim. Homework is KiCad + Yosys + Verilator, not cloning Vivado.

---

## 3. 3D print

| Project | star | What to study |
|---|---:|---|
| [openscad/openscad](https://github.com/openscad/openscad) | 10,048 | code modeling |
| [FreeCAD/FreeCAD](https://github.com/FreeCAD/FreeCAD) | 33,136 | parametric CAD |
| [prusa3d/PrusaSlicer](https://github.com/prusa3d/PrusaSlicer) | 9,250 | slicer. Prusa the company, open source |
| [OrcaSlicer/OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer) | 15,522 | slicer forked from the Bambu / Prusa line |
| [VoronDesign/Voron-2](https://github.com/VoronDesign/Voron-2) | 4,514 | open-source printer mechanics |
| [Klipper3d/klipper](https://github.com/Klipper3d/klipper) | 11,850 | host computes the path, MCU emits pulses |
| [OctoPrint/OctoPrint](https://github.com/OctoPrint/OctoPrint) | 9,084 | printer web control |
| [mainsail-crew/mainsail](https://github.com/mainsail-crew/mainsail) | 2,203 | Klipper web UI |
| [winder/Universal-G-Code-Sender](https://github.com/winder/Universal-G-Code-Sender) | 2,250 | CNC, send G-code |
| [cncjs/cncjs](https://github.com/cncjs/cncjs) | 2,640 | web-controlled CNC |

Printables / Thingiverse / MakerWorld are model sites, not repos. When collecting, record the model and the license, not stars.

---

## 4. Weekly harvest records

### 2026-08-31 · source 1 (tech talks / FOSDEM)

- Name: SucréLA
- Platform: OSHW / FPGA lab (Lattice ECP5 + WCH CH569; host side sigrok / PulseView)
- Site or repo: https://gitlab.com/yannsionneau/SucreLA/
- Paid: open source (LGPL v2.1 + CERN-OHL-W v2). Board price not published yet (README: “Not that expensive (To be defined)”)
- Source: FOSDEM 2026 — “SucréLA: open source usb 3.0 logic analyzer based on FPGA” (Yann Sionneau)
- Date: 2026-08-31
- Learnable slice: LiteX/Migen capture pipeline on ECP5, HSPI into CH569 SuperSpeed USB 3, using only Yosys/nextpnr (no vendor FPGA toolchain)

- Name: RVPC (Olimex)
- Platform: OSHW / embedded RISC-V teaching board (CH32V003, VGA + PS/2)
- Site or repo: https://github.com/OLIMEX/RVPC · product page https://www.olimex.com/Products/Retro-Computers/RVPC/open-source-hardware
- Paid: open-source hardware (CERN-OHL-S v2) + GPL-3 software. Official kit listed at EUR 1.00
- Source: FOSDEM 2026 — “RVPC RISC-V retro computer Soldering workshop” (Tsvetan Usunov)
- Date: 2026-08-31
- Learnable slice: hand-written bit-bang VGA on a 48 MHz RV32EC with 2 KB SRAM, plus a Woz-style hex monitor for hand-entered RISC-V machine code

### 2026-10-05 · Spark Analyzer companion

- Name: Spark Analyzer (companion app)
- Platform: Android (iOS via RemoteXY); phone UI for an ESP32-C3 USB-PD/PPS power analyzer
- Site or repo: https://github.com/tooyipjee/Spark-Analyzer · Play `com.elektrothing.SparkAnalyzer`
- Paid: free open source (MIT; repo includes `flutter/`)
- Source: [mobile-utility-tools.md](/mobile-utility-tools) §2.9 (added 2026-10-05)
- Date: 2026-10-05
- Learnable slice: phone dashboard over Wi‑Fi/BLE — voltage selector, output toggle, live current chart, CSV log

### 2026-10-05 · source 6 (Crowd Supply boards; stars as of 2026-10-19)

- Name: PSU-EXT (Maxee Labs)
- Platform: OSHW / ESP32-S3 PSU extension
- Site or repo: https://www.crowdsupply.com/maxeelabs/psu-ext · [hardware](https://github.com/PSU-Ext-Org/psu-ext-hardware) / [firmware](https://github.com/PSU-Ext-Org/psu-ext-firmware) / [software](https://github.com/PSU-Ext-Org/psu-ext-software)
- Paid: open source (hardware CERN-OHL-S-2.0; firmware / software Apache-2.0). Hardware not yet for sale; price unpublished
- Source: https://github.com/PSU-Ext-Org/psu-ext-hardware — 8 star (as of 2026-10-19)
- Date: 2026-10-05 (synced 2026-10-19)
- Learnable slice: sit between a bench PSU and the load: isolated measurement + relay-controlled output; SCPI over USB CDC and TCP 5025; browser dashboard and JS automation IDE

- Name: Sword of Secrets (Nyx Software Security Solutions)
- Platform: OSHW / CH32V003 RISC-V hardware-CTF keychain
- Site or repo: https://www.crowdsupply.com/nyx-software-security-solutions/sword-of-secrets · https://github.com/gili-yankovitch/SwordOfSecrets
- Paid: open source (MIT). Board sold separately; price not recorded
- Source: https://github.com/gili-yankovitch/SwordOfSecrets — 47 star (as of 2026-10-19)
- Date: 2026-10-05 (synced 2026-10-19)
- Learnable slice: read schematic and datasheet to find bugs, bypass protection registers, play with SPI timing; repo includes a WASM browser preview

### 2026-10-26 · USBKVM (synced 2026-11-22)

- Name: USBKVM
- Platform: local HDMI-over-USB hardware + client (not a network KVM)
- Site or repo: https://github.com/carrotIndustries/usbkvm · https://events.ccc.de/congress/2024/hub/en/project/usbkvm/
- Paid: free open source (firmware/client GPLv3; hardware CERN-OHL-P-2.0)
- Source: unsynced local harvest draft 2026-10-26; README rechecked 2026-11-22
- Date: 2026-10-26 (verified 2026-11-22)
- Learnable slice: matchbox-scale local KVM. Product row: [09-network](/catalog/09-network/README) §9.2. Distinct from GL.iNet Comet / glkvm. 241 star (2026-11-22)

### 2026-11-30 · source 6 (Crowd Supply / OSHWA / list diffs)

- Name: QuadRF (Scale RF)
- Platform: OSHW / 4×4 MIMO SDR kit (Raspberry Pi 5 host + Lattice ECP5; official 4.9–6.0 GHz C-band)
- Site or repo: https://github.com/ScaleRF/QuadRF · https://www.crowdsupply.com/scale-rf/quadrf · https://moonrf.com/docs/
- Paid: hybrid. Software stack GPLv2/GPLv3; antenna/mechanical files CC BY-SA 4.0; production RF-core, official factory DSP bitstreams, and production RF-board layouts remain proprietary. Crowd Supply pre-order; price not recorded
- Source: family 6 pass (Crowd Supply campaign + official repo). awesome-electronics had no new tool entries after 2026-10-05. Crowd Supply homepage was not exhaustively paginated (HTTP 403)
- Date: 2026-11-30
- Learnable slice: a tile-scale MIMO / spatial SDR platform you can talk to with GNU Radio or SoapySDR, while keeping the closed RF-core boundary explicit. Official 30 fps / 1 W figures are vendor claims, not measurements made for this catalog. Distinct from HackRF and from cataloged USBKVM (a local cable KVM, not an SDR)

Skipped after official-URL checks (below star bar): USBridge-KVM 2.0 (IP-KVM firmware; distinct from carrotIndustries/usbkvm, 37 star); ZuluSCSI Blaster Ultra Lite OSHW (0 star). ANAVI TPM 2.0 and several awesome-3d-printing CAD additions were not taken as catalog rows this week.
