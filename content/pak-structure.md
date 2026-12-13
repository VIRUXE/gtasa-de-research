# 01 — Pak structure (measured)

The PC copy analyzed ships one UE4 archive plus loose files. All numbers below were
measured from the archive's directory (296,220 entries) on 2026-12-13.

## The archive

- `Gameface/Content/Paks/pakchunk0-WindowsNoEditor.pak` — 19,766,472,773 bytes
  (19.77 GB), UE4 **.pak version 11**, payload compression **Oodle**, 296,220 entries.
- `Gameface/AssetRegistry.bin` — 4,321,382 stored / 54,783,464 unpacked bytes.
  UE4 asset registry, registry version 7. Lists 129,432 package names.
- `Engine/GlobalShaderCache-PCD3D_SM5.bin` — 3,589,204 / 7,856,303 bytes
  (compiled D3D SM5 shader cache).
- `Gameface/Gameface.uproject` — project descriptor (engine version, modules, plugins).

Loose files outside the archive (game directory):
- `Gameface/Binaries/Win64/SanAndreas.exe` — 88,843,608 bytes (native game binary).
- `Gameface/Binaries/Win64/`: `steam_api64.dll`, `MTLX.dll`, `turbojpeg.dll`,
  `api-ms-win-downlevel-kernel32-l2-1-0.dll`.
- `Gameface/Content/Movies/1080/` — intro/credits video.
- `Gameface/Content/Splash/`, `Gameface/Content/rageunreal/gtasa/metadata.dat`
  (RAGE-bridge metadata; see code/layers.md/03).

## Directory layout (entry counts)

| Directory | Entries |
|---|---:|
| Gameface/Content | 291,879 |
| Engine/Content | 4,189 |
| Engine/Plugins | 124 |
| Engine/Config | 16 |
| Gameface/Plugins | 5 |
| Gameface/Config | 4 |
| loose (uproject, AssetRegistry, shader cache) | 3 |

Inside `Gameface/Content`:

| Subdir | Entries | What it is |
|---|---:|---|
| SanAndreas | 282,432 | the game: maps, blueprints, audio, meshes, textures |
| Common | 3,714 | shared blueprints/UI/systems |
| _PropImportTask | 2,427 | import-task working data |
| ViceCity | 1,330 | VC content (bundled game) |
| OriginalData | 1,192 | **classic SA data bundled in** (scripts, models, anim, cuts — see content/formats.md) |
| GTA3 | 745 | GTA III content (bundled game) |
| Localization | 39 | localization metadata |

Scope note: the `ViceCity` and `GTA3` directories inside this pak are content
assets (textures, environment pieces, Cascade effects, ped attachments) —
cross-game material bundled with the San Andreas install, not the Vice City or
GTA III games themselves. They were counted but not analyzed; VC/GTA3 DE research
would need their own installs/paks.

## Entry types (extension — count — stored MB — unpacked MB)

| Ext | Count | Stored | Unpacked | Notes |
|---|---:|---:|---:|---|
| uexp | 129,431 | 2,922.9 | 6,858.7 | UE4 export data (code + properties) |
| uasset | 129,081 | 96.1 | 184.3 | UE4 asset headers (names/imports/exports) |
| ubulk | 32,207 | 15,415.5 | 29,721.9 | UE4 bulk data (mostly textures/meshes/audio) |
| res | 3,438 | 6.2 | 16.8 | |
| rrr | 426 | 1.1 | 1.8 | vehicle recording playback data (classic CARREC) |
| umap | 350 | 4.0 | 41.0 | UE4 level maps |
| png | 282 | 1.1 | 1.5 | |
| dat | 272 | 2.9 | 24.9 | classic SA .dat (mixed case variants exist) |
| ifp | 149 | 156.9 | 255.3 | classic animation format |
| cut | 148 | 0.1 | 0.3 | classic cutscene data |
| locres | 79 | 8.0 | 22.0 | UE4 localization |
| ipl | 59 | 1.1 | 8.3 | classic placement (GTA3/VC lineage) |
| ide | 59 | 0.1 | 0.7 | classic item definitions (GTA3/VC lineage) |
| uplugin | 53 | ~0 | ~0 | UE4 plugin descriptors |
| ped | 38 | ~0.1 | | classic ped files |
| ini | 28 | 0.1 | 0.3 | UE4 config |
| ufont | 25 | 15.7 | 32.6 | UE4 fonts |
| ttf | 14 | 2.4 | 5.6 | |
| brk | 12 | 0.1 | 0.5 | ICU break rules |
| txd | 10 | 0.7 | 2.6 | classic texture dictionaries |
| cfg | 8 | ~0.1 | | |
| psd | 5 | 0.1 | 0.7 | source art |
| grp | 5 | ~0 | | group AI decision tables (classic) |
| dict | 5 | 2.1 | 2.7 | ICU segmentation dictionaries |
| bin | 5 | 8.3 | 60.9 | (incl. CINFO.BIN/MINFO.BIN classic data) |
| locmeta | 4 | ~0 | | |
| icu | 4 | 0.3 | 0.8 | ICU data |
| col | 4 | ~0 | | classic collision |
| txt | 3 | ~0 | | |
| tps | 3 | ~0 | | Slate font license notices |
| nrm | 3 | 0.1 | 0.2 | ICU normalization data |
| zon | 2 | ~0 | | text zone definitions (classic) |
| img | 2 | 1.1 | 2.8 | classic IMG archives (scriptv1.img) |
| uproject / upluginmanifest | 1 each | ~0 | | |
| scm | 1 | 0.9 | 3.0 | classic main script (mainV1.scm) |
| sc | 1 | ~0 | | classic script source stub |
| fxp | 1 | ~0 | 0.6 | classic effects project |
| cfu | 1 | ~0 | | ICU confusables data |

## Reading it

- The archive is readable with generic UE4 tooling: `rage pak list/extract`
  (rage-cli, v0.30.0+) parses pak v11 + Oodle; UE4Parse/UAssetAPI read the extracted
  uasset/uexp pairs. See tools.md.
- 97.5% of entries are UE4 asset containers (uasset/uexp/ubulk). The classic-SKA
  formats (dat/ifp/cut/ide/ipl/txd/col/img/scm/ped/bin) all live under
  `Gameface/Content/OriginalData/**` — the classic game's data bundled inside DE.
- Code-bearing entries are uasset+uexp (see code/layers.md); ubulk is bulk payload, almost
  entirely non-code data.
