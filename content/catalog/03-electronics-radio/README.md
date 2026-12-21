# 3. Electronics / embedded / radio

Detail table: [oshw-and-print.md](../../oshw-and-print.md)

## 3.1 Lists

Open-source lists: awesome-electronics 8,075 · awesome-opensource-hardware 2,412 · awesome-open-hardware 1,038 · awesome-canbus 3,435 · [kyleterry/awesome-radio](https://github.com/kyleterry/awesome-radio) 309.

Board-drop directories (not repos): Crowd Supply, OSHWA, Hackaday.io.

## 3.2 Boards and company hardware

**Open source (firmware / SDK / cores)**

| Repo | star |
|---|---:|
| [greatscottgadgets/hackrf](https://github.com/greatscottgadgets/hackrf) | 8,063 |
| [flipperdevices/flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware) | 16,528 |
| [raspberrypi/pico-sdk](https://github.com/raspberrypi/pico-sdk) | 4,945 |
| [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) | 17,302 |
| [FrameworkComputer/framework-system](https://github.com/FrameworkComputer/framework-system) | 115 |
| [openhwgroup/cva6](https://github.com/openhwgroup/cva6) | 3,087 |
| [lowRISC/ibex](https://github.com/lowRISC/ibex) | 2,030 |
| [PSU-Ext-Org/psu-ext-hardware](https://github.com/PSU-Ext-Org/psu-ext-hardware) · [Crowd Supply](https://www.crowdsupply.com/maxeelabs/psu-ext) | 8 (as of 2026-10-19) |
| [gili-yankovitch/SwordOfSecrets](https://github.com/gili-yankovitch/SwordOfSecrets) · [Crowd Supply](https://www.crowdsupply.com/nyx-software-security-solutions/sword-of-secrets) | 47 (as of 2026-10-19) |

Harvest 2026-10-19 (source 6, dated 2026-10-05): **PSU-EXT** — ESP32-S3 between bench PSU and load; hardware CERN-OHL-S-2.0, firmware/software Apache-2.0; not yet for sale, price unpublished. **Sword of Secrets** — CH32V003 RISC-V hardware-CTF keychain; MIT; board sold, price not recorded. Detail: [oshw-and-print.md](../../oshw-and-print.md) §4.

Harvest 2026-11-30 (source 6): **QuadRF** (Scale RF) — modular 4×4 MIMO SDR tile with an integrated Raspberry Pi 5 and a user-programmable Lattice ECP5. Official frequency range is 4.9–6.0 GHz (C-band). Official model is **hybrid**: the software stack is GPLv2/GPLv3; antenna and mechanical files are CC BY-SA 4.0; the production RF-core, official factory DSP bitstreams, and production RF-board layouts remain proprietary (source-available RF schematics are offered for debugging and education). This is **not** a fully open radio. Official frame-rate and transmit-power figures are vendor claims, not independent measurements. Crowd Supply pre-order is open; price not recorded. [ScaleRF/QuadRF](https://github.com/ScaleRF/QuadRF) 514 star (2026-11-30) · [Crowd Supply](https://www.crowdsupply.com/scale-rf/quadrf) · [docs](https://moonrf.com/docs/). Detail: [oshw-and-print.md](../../oshw-and-print.md) §4.

**Paid (hardware you buy; firmware may be open source)**

| Name | Site | Form |
|---|---|---|
| Flipper Zero | [flipperzero.one](https://flipperzero.one/) | hardware buyout; firmware open source |
| HackRF One | [greatscottgadgets.com](https://greatscottgadgets.com/) | hardware buyout; design open source |
| Framework Laptop | [frame.work](https://frame.work/) | laptop buyout; some design/tools open source |
| Raspberry Pi / Pico | [raspberrypi.com](https://www.raspberrypi.com/) | boards are paid; SDK open source |
| ESP32 dev boards (various) | Espressif / third parties | boards are paid; Arduino-ESP32 open source |

## 3.3 EDA / FPGA / simulation

**Open source:** KiCad mirror 2,900 · LibrePCB 2,973 · Yosys 4,716 · Verilator 3,887 · GHDL 2,871 · logisim-evolution 7,496

Harvest 2026-12-21 (family 1, FOSDEM 2026 FPGA/VLSI talk): **FABulous** — open-source embedded FPGA (eFPGA) framework. [FPGA-Research/FABulous](https://github.com/FPGA-Research/FABulous) · [docs](https://fabulous.readthedocs.io/) · 326 star (2026-12-21) · Apache-2.0 · Python 3.12+. Generates FPGA fabric from a CSV fabric definition and uses Yosys, nextpnr, and LibreLane toward GDSII. README says it is silicon-proven across several process nodes and supports frame-based partial reconfiguration; those are project claims, not checks from this harvest. README warns that `main` is active development and tagged releases should be used for production. Latest release **v2.3.1** (2026-11-30). Not a desktop FPGA IDE replacement for Vivado. Detail: [tools-by-platform.md](../../tools-by-platform.md) §8.1.

**Free closed-source**

| Name | Site | Notes |
|---|---|---|
| LTspice | [analog.com LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) | Analog Devices, free circuit simulation |
| EasyEDA | [easyeda.com](https://easyeda.com/) | web EDA, free account; tied to JLCPCB |
| STM32CubeMX | [st.com](https://www.st.com/en/development-tools/stm32cubemx.html) | ST config tool, free closed-source |
| Vivado entry tier | [AMD Vivado](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/vivado.html) | The site has described a free entry tier and tiered licensing |

**Paid**

| Name | Site | Form | Open-source counterpart |
|---|---|---|---|
| Altium Designer | [altium.com/altium-designer](https://www.altium.com/altium-designer) | subscription (now via Altium Develop / Agile) | KiCad / LibrePCB |
| Vivado upper tiers | same AMD page | tiered licensing | Yosys + open-source PnR; capability is not one-to-one |
| Siemens Questa / ModelSim | [eda.sw.siemens.com](https://eda.sw.siemens.com/) | commercial simulator | Verilator / GHDL |
| Saleae Logic | [saleae.com](https://www.saleae.com/) | hardware + software | PulseView / sigrok (open-source logic analysis; stars not checked in this table); [SucréLA](https://gitlab.com/yannsionneau/SucreLA/) (open USB 3 logic analyzer) |

## 3.4 Keyboard firmware

**Open source:** [qmk/qmk_firmware](https://github.com/qmk/qmk_firmware) 20,665 · [zmkfirmware/zmk](https://github.com/zmkfirmware/zmk) 4,244

**Paid:** finished keyboards, Keychron and similar complete units (hardware buyout). VIA/Vial is the config layer. The finished keyboard itself is closed-source.

## 3.5 SDR software

**Open source:** GNU Radio 6,242 · OpenWebRX 1,313

Harvest 2026-12-07 (exploratory: Terminal Trove): **sdrtop** — Rust terminal bench for SDR hardware (spectrum, waterfall, lab panels, SigMF recording, observer mode). License **GPL-3.0-or-later**. Official platforms: x86-64 Linux and Raspberry Pi; macOS unofficial; Termux is documented but needs a root-capable USB stack to reach the radio. Official hardware table separates radios tested on a desk from SoapySDR beta (API-written, not necessarily owned). The repository description still says early development. Official “measured” pages and NET-mode “does not transmit / does not join” wording are project claims, not tests from this harvest. Not GNU Radio and not SDR#. [musithang/sdrtop](https://github.com/musithang/sdrtop) 442 star (2026-12-07) · [Terminal Trove](https://terminaltrove.com/sdrtop/). Detail: [tools-by-platform.md](../../tools-by-platform.md) §8.1.

**Free closed-source**

| Name | Site | Notes |
|---|---|---|
| SDR# (SDRSharp) | [airspy.com/download](https://airspy.com/download/) | The usual free closed-source receiver app on Windows |

**Paid (hardware; software is often free)**

| Name | Site | Form |
|---|---|---|
| Airspy | [airspy.com](https://airspy.com/) | receiver hardware |
| SDRplay | [sdrplay.com](https://www.sdrplay.com/) | receiver hardware |
| Ettus USRP | [ettus.com](https://www.ettus.com/) | SDR platform that can transmit and receive |
| FlexRadio | [flexradio.com](https://www.flexradio.com/) | amateur-radio SDR; software is SmartSDR |

## 3.6 Over-the-air signals / off-grid

**Open source:** dump1090 (FlightAware 1,137 / antirez 2,929) · Meshtastic firmware 8,223

**Paid:** LoRa handhelds / finished Meshtastic units (hardware buyout). ADS-B receive with an RTL-SDR dongle is also hardware you buy.

**Open source (phone companion):** [tooyipjee/Spark-Analyzer](https://github.com/tooyipjee/Spark-Analyzer) (MIT) — Android dashboard for an ESP32-C3 USB-PD/PPS analyzer over Wi‑Fi/BLE (added 2026-10-05).

## 3.7 Board recovery / local KVM (harvest 2026-11-22)

Stars as of 2026-11-22 GitHub API. Original draft date **2026-10-26** (rotation family 1). Verification 2026-11-22.

**Open source:** [bootlin/snagboot](https://github.com/bootlin/snagboot) · [docs](https://snagboot.readthedocs.io/) 324 **GPL-2.0** (Python) — vendor-agnostic recovery/reflash for embedded SoCs (loads into RAM / runs U-Boot without touching non-volatile storage first). **Not** Rufus. Early-stage star count; included by requested backfill. Local USB KVM [usbkvm](https://github.com/carrotIndustries/usbkvm) is in [09-network](../09-network/README.md) §9.2 (not a network KVM).
