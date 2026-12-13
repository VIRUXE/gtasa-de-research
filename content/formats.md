# 03 — Format research

Every extension in the archive is now identified. Identification method: filtered
listing, sample extraction (22 samples), hex inspection, cross-reference against the
asset registry, decoded localization, and the classic game's installed files.
Confidence noted per format; static inspection does not establish runtime use.

## UE4 container formats

| Format | Facts |
|---|---|
| **.pak v11** | UE4 pak version 11, Oodle-compressed payload. One archive holds 99.99% of entries. Readable by rage-cli (`pak list/extract`), UE4Parse, repak, FModel. |
| **.uasset / .uexp / .ubulk** | Standard UE4 asset triad: header (names/imports/exports), export data, bulk payload. Engine branch 4.26; UAssetAPI `VER_UE4_26` round-trips verified byte-exact on sampled packages. Code assets keep K2 bytecode in .uexp; data assets keep payload in .ubulk. |
| **.umap** | UE4 level maps (350). 348 contain a BlueprintGeneratedClass export (level script). |
| **AssetRegistry.bin** | UE4 asset registry, version 7. 129,432 package names; class/size metadata per package. The fastest inventory route. |
| **.locres** | UE4 localization resource. 79 files, versions 1 and 3, 13 target locales per game. Namespace/key/string-pool layout; decoded totals: 262,079 key records across languages. |
| **.ini / .uplugin / .uproject / .upluginmanifest** | Standard UE4 config, plugin descriptors, project file. `Gameface.uproject` declares the modules and the DLSSBlueprint plugin; DefaultEngine.ini wires `/Script/GTABase.GTAGameEngine`, `GTAViewportClient`, `GTAWorldSettings`, and a `GameterSettings` class. |
| **.ufont / .ttf** | UE4 fonts and embedded typefaces (25 + 14). |
| **GlobalShaderCache-PCD3D_SM5.bin** | Precompiled D3D11 SM5 shader cache (loose file). |
| **ICU data (.brk/.dict/.nrm/.cfu)** | Unicode internationalization data under `Engine/Content/Internationalization/icudt64l` (icudt64l = ICU 64.2): brkitr break rules (`.brk`, "Brk " v5), segmentation dictionaries (`.dict`, "Dict" v1, Burmese/CJ/Thai/Khmer/Lao), normalization (`.nrm`, "Nrm2" v4: nfkc, nfkc_cf, uts46), confusables (`.cfu`, "Cfu " v2). Engine text-handling data, not game content. |
| **.tps** | Slate font third-party license notices (3; UTF-8 XML `TpsData`): Noto, Roboto, DroidSans/Android open-source attribution. |

## Classic SA formats bundled in OriginalData

DE ships the classic game's data under `Gameface/Content/OriginalData/**` (1,192
entries). All identified; several are byte-identical to the installed classic game:

| Format | Count | Identity |
|---|---:|---|
| `.scm` / `.sc` / `.img` | 1/1/2 | Classic main script (`mainV1.scm`, `main.sc`) and `scriptv1.img` archive. |
| `.ifp` / `.cut` / `.dat` | 149/148/272 | Classic animation, cutscene, and generic data files. |
| `.ide` / `.ipl` | 59/59 | Classic item/placement definitions (GTA3/VC-lineage format used by DE's bundled data). |
| `.txd` / `.col` | 10/4 | Classic texture dictionaries / collision. |
| `.ped` | 38 | Classic ped files. |
| `CINFO.BIN` / `MINFO.BIN` / `HOLES.DAT` | — | Classic info/collision indexes. |
| `.grp` | 5 | **Group AI decision tables** (Decision/Allowed MISSION+RANDOM, ADgrp). Text rows ("data values2:" / "data values:"), IDs + weights; sampled files byte-identical to classic. Loaded by classic-style decision-maker loaders; DE registry exposes `/Script/GTABase.GTACarRecordings` and carrec game-data paths. |
| `.zon` | 2 | **Text zone definitions** (two XYZ corners + int + label rows); byte-identical to classic. |
| `.fxp` | 1 | **Classic effects project** (`FX_PROJECT_DATA`, 82 FX_SYSTEM_DATA blocks). 15 of 43,617 lines differ from the local classic copy (smoke texture swap; teargas value tweaks). A UE Cascade counterpart exists in the registry for one effect. |
| `.rrr` | 426 | **Vehicle recording playback data** (`GTASA/data/paths/CARREC*`): binary recordings, 0x20-byte frames (LE time + XYZ), loaded as CARREC by a `GTACarRecordingFile`-style native. Localization confirms "Car record ON/OFF" strings. |

No additional executable bytecode was found in any sampled format.

## RAGE bridge metadata

`Gameface/Content/rageunreal/gtasa/metadata.dat` (2,249,186 bytes, loose file):
blob beginning with the ASCII marker `META` + build timestamp
(`META2021-12-07T15:34:17`). Contains localized mission/achievement-style text
mappings (multi-locale). Structure beyond the marker and its payload nature is not
yet documented — open item.

## Unidentified → resolved

| Ext | Count | Was | Now |
|---|---:|---|---|
| .rrr | 426 | unknown | vehicle recording playback data (classic CARREC) |
| .brk | 12 | unknown | ICU break rules |
| .grp | 5 | unknown | group AI decision tables (classic) |
| .dict | 5 | unknown | ICU segmentation dictionaries |
| .tps | 3 | unknown | Slate font license notices |
| .nrm | 3 | unknown | ICU normalization data |
| .zon | 2 | unknown | text zone definitions (classic) |
| .fxp | 1 | unknown | classic effects project |
| .cfu | 1 | unknown | ICU confusables data |

## Reading formats yourself

- Containers: rage-cli (`rage pak list/extract`, `rage info/list/extract` for
  classic RPF/IMG), UE4Parse, UAssetAPI, FModel, repak.
- Localization: FModel or a small locres parser (version byte at 0x10; namespace/key
  tables + indexed string pool).
- Native/PE: Ghidra, radare2, rizin, REA. See tools.md.
