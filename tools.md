# 05 — Tools

Everything below is a generic, upstream tool — nothing game-derived is vendored
here. What each gets you, and which layer of the game it reads (see code/layers.md).

## Containers & archives

| Tool | Reads | Notes |
|---|---|---|
| [rage-cli](https://github.com/VIRUXE/rage-cli) | UE4 .pak (v11, Oodle) via `pak list/extract`; classic RAGE RPF/IMG; TXD/DFF/YTD/YDR; renders; catalogs | One tool for both DE's pak and the classic game's archives. `rage pak list -d` gives stored/unpacked sizes for inventory work. |
| [repak](https://github.com/trumank/repak) | UE4 .pak (all versions) | Rust pak library/CLI; alternative extractor. |
| [FModel](https://github.com/4sval/FModel) | UE4/UE5 archives (pak, io, abs…), locres, and export | GUI explorer; browses packages, exports to JSON/PNG/DDS; the standard datamine UI. Windows/Linux builds. |
| [UE Viewer (umodel)](https://www.gildor.org/en/projects/umodel) | UE1-4 packages, some UE5 | Mesh/skeletal export; older-engine specialist. |

## UE4 asset parsing (code assets — layer 1)

| Tool | Notes |
|---|---|
| [UE4Parse](https://github.com/443/UE4Parse) | C# parser library (what FModel uses); handles package/asset classes, properties, localization. |
| [UAssetAPI](https://github.com/Just-Drop-What/UAssetAPI) (or the [UAssetCLI](https://github.com/plush3881/UAssetCLI) frontend) | C# parser; `VER_UE4_26` verified byte-exact round-trip on sampled DE packages in this research. Good for scripted inventory + property dumps. |
| [UAssetGUI](https://github.com/ThisIsUtf/UAssetGUI) | GUI for the same format; manual inspection. |
| Asset registry readers | FModel and UE4Parse read `AssetRegistry.bin` (version 7 here) for class/type inventory without touching every header. |

Blueprint *logic* (K2 bytecode) needs a blueprint-aware walk of the parsed exports —
expression/opcode traversal producing pseudocode. The raw bytecode is not text;
 cooked graphs lose original layout/comments/names of temporaries.

## Native binary analysis (layers 2–3)

| Tool | Notes |
|---|---|
| [Ghidra](https://ghidra-sre.org/) | NSA's RE suite; headless analysis + scriptable decompiler export. Used in this research to scope the game binary from its name/address tables. Java 21+. |
| [radare2](https://github.com/radareorg/radare2) | CLI RE framework; `r2 -A`, rabin2/rarun2; scriptable via r2pipe. |
| [rizin](https://github.com/rizinorg/rizin) | radare2 fork; same family (`rz-bin`, `rz-find`, `rz-diff`). |
| [REA / rea-agents](https://github.com/morluto/rea) | Agent-driven RE toolkit (MCP + CLI): native binaries via Hopper/Ghidra/IDA providers, plus objdump/rizin offline inspection; bundles a `reverse-engineer-anything` agent skill. |
| GNU objdump / readelf | Baseline PE/ELF inspection (`objdump -p` for PE headers/imports). |

## Classic SA formats (OriginalData layer)

| Tool | Notes |
|---|---|
| [SASC / SCM tools](https://github.com/mk-inc/sa-remaster) family | Classic `.scm` decompilation (DE bundles `mainV1.scm`). |
| MKSA / IMG Tool / Magic.TXD | Classic IMG, TXD, IDE/IPL editing and inspection. |
| [gta-reversed](https://github.com/mk-inc) style references | Reverse-engineered classic source for behavioral comparison (research machines only). |

## Workflow that worked (this research)

1. `rage pak list -d` → full entry inventory with sizes.
2. Extract `AssetRegistry.bin` + all `.uasset` headers (small) → classify code vs
   data by class (02).
3. Extract `.uexp` for code-classified packages only → parse with UAssetAPI/UE4Parse.
4. Binary: locate name/address tables → seed Ghidra/REA → decompile scoped regions.
5. locres/ini/uplugin sweep → feature confirmation (what this build ships).
