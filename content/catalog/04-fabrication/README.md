# 4. Fabrication

Detail table: [oshw-and-print.md](../../oshw-and-print.md). The homework is slicers, firmware, and toolpaths, not another STL. Generative image/text → 3D assets are in [06-media](../06-media/README.md) §6.7. Headless polyhedral / mesh modeling for agents is [§4.7](#_4-7-headless-3d-polyhedral-modeling-for-agents-harvest-2026-12-13).

## 4.1 Lists and model sites

Open-source lists: awesome-3d-printing 1,940.

Model sites (directories, not repos): Printables, Thingiverse, MakerWorld. Record the model and the license.

## 4.2 CAD

**Open source:** OpenSCAD 10,048 · FreeCAD 33,136. Headless agent mesh / polyhedral modeling: [§4.7](#_4-7-headless-3d-polyhedral-modeling-for-agents-harvest-2026-12-13) (Sculta). Not a second OpenSCAD/FreeCAD row.

**Free closed-source**

| Name | Site | Notes |
|---|---|---|
| Tinkercad | [tinkercad.com](https://www.tinkercad.com/) | Autodesk, browser CAD, free account |
| Onshape free tier | [onshape.com](https://www.onshape.com/) | public documents free; private ones need a subscription |

**Paid**

| Name | Site | Form | Open-source counterpart |
|---|---|---|---|
| SOLIDWORKS | [solidworks.com](https://www.solidworks.com/) | subscription / license | FreeCAD |
| Autodesk Fusion | [autodesk.com/fusion-360](https://www.autodesk.com/products/fusion-360/overview) | subscription (personal-tier rules change) | FreeCAD |
| AutoCAD | [autodesk.com/autocad](https://www.autodesk.com/products/autocad/overview) | subscription | LibreCAD and similar; not star-checked in this table |

## 4.3 Slicers

**Open source:** PrusaSlicer 9,250 · OrcaSlicer 15,522 (Cura is also open source; stars not checked in this batch)

**Paid:** [Simplify3D](https://www.simplify3d.com/) slicer buyout. Bambu printers are a hardware subscription/buyout ecosystem. Studio itself has an open-source repo, so it is not listed as closed-source on its own.

## 4.4 Printer mechanics and firmware

**Open source:** Voron-2 4,514 · Klipper 11,850 · OctoPrint 9,084 · Mainsail 2,203

**Paid:** Prusa / Bambu / Creality complete machines ([prusa3d.com](https://www.prusa3d.com/) · [bambulab.com](https://bambulab.com/)). Voron is open-source mechanics. You buy the parts yourself.

## 4.5 CNC

**Open source:** Universal-G-Code-Sender 2,250 · cncjs 2,640

**Paid:** Mastercam, CAM inside Fusion, various desktop CNC complete machines.

## 4.6 Pen plotters

**Open source:** vpype 936 · EggBot software 316

**Paid:** [AxiDraw](https://www.evilmadscientist.com/axidraw/) (Evil Mad Scientist) hardware buyout.

## 4.7 Headless 3D / polyhedral modeling for agents (harvest 2026-12-13)

Stars as of 2026-12-13 GitHub API. This is **mesh / B-rep modeling from a CLI and MCP server**, not GUI CAD in [§4.2](#_4-2-cad) and not image/text → 3D in [06-media](../06-media/README.md) §6.7. Frozen [11-lang-compare](../11-lang-compare/README.md) not expanded. Do not install this program from this harvest. Detail: [tools-by-platform.md](../../tools-by-platform.md) §8.1.

**Open source**

| Repo | star (2026-12-13) | License | Notes |
|---|---:|---|---|
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) · npm [`sculta-3d`](https://www.npmjs.com/package/sculta-3d) · former [wrong-nebula/forma](https://github.com/wrong-nebula/forma) (redirects here) | 22,007 | GPL-3.0-or-later (`Cargo.toml` / README; GitHub license API reports GPL-3.0) | **Sculta** (formerly **Forma**). Pure-**Rust** headless polyhedral modeling engine for AI agents: CLI, MCP server, npm/WASM package `sculta-3d`. Official surfaces in this reading are headless — **no GUI**. GitHub description: independent alternative to headless Blender. README hero alt text says “Pure-Rust Rewrite of Headless Blender for AI Agents”; it is **not** a Blender rewrite, fork, or wrapper. It replaces **part** of the headless Blender / `bpy` mesh-modeling workflow for agents. `.blend` is **export-only**, via a local Blender executable that imports Sculta's `.glb` and saves `.blend`. Sculta does **not** read existing `.blend` files. Docs hand off rigging, animation, sculpting, texture painting, and path-traced rendering to Blender or companion tools. [Issue #362](https://github.com/wrong-nebula/sculta/issues/362) proposes relicensing to **MIT OR Apache-2.0** and is still **open** (2026-12-13). README speed, size, memory, and token comparisons are the **authors' own benchmarks**, not independently reproduced here. Relatively new (repo created 2026-12-02). Learnable slice: a compact agent-facing mesh kernel (pipe language + MCP), not a Blender substitute and not OpenSCAD |

**Free closed-source / paid:** none recorded. Do not invent prices.
