# gtasa-de-research

Research on **Grand Theft Auto: San Andreas – The Definitive Edition** (2021, Grove
Street Games / Rockstar Games): everything a researcher can get out of it — file
structure, formats, content inventory, code layers, and what Rockstar changed vs
classic SA — with **no game data published**.

**Scope: GTA San Andreas DE only.** Everything here was measured on one analyzed
build (see [build/analyzed-build.md](build/analyzed-build.md)): the San Andreas
install, one 19.77 GB pak. The trilogy bundle shares the engine and packaging, and
the SA build carries a small amount of cross-game material (noted where relevant),
but GTA III / Vice City DE are out of scope — their paks were not analyzed.

## Headline findings

- The build is **1.0.17.37984884** (© 2023), UE **4.26** custom branch, D3D11 — it
  predates Patch 6 (Dec 2024), so the "classic lighting" mode is **not** in it.
- One pak holds **296,220 entries**; 97.5% are UE4 asset containers. Every entry
  type is identified, including nine previously-unusual extensions
  ([content/formats.md](content/formats.md)).
- The game's code lives in three layers: **UE4 code assets** (1,982 code packages:
  1,485 Blueprints, 135 WidgetBlueprints, structs/enums, level scripts), **native
  modules** (`GTABase`, `Gameface`), and the **RAGE bridge** (`rageunreal`,
  `Gameterface`) — the bridge is DE's core new code
  ([code/layers.md](code/layers.md)).
- What changed vs classic, mapped to code: aiming/controls, checkpoint saves,
  radio/weapon wheels, GPS, new lighting/weather/streaming systems, new UI
  ([code/changes-vs-classic.md](code/changes-vs-classic.md)).
- Full content inventory by category — maps, vehicles, characters, audio, UI,
  effects, classic data — with counts and extraction routes
  ([content/inventory.md](content/inventory.md)).

## Repo map

| File | Contents |
|---|---|
| [build/analyzed-build.md](build/analyzed-build.md) | Build identity, patch timeline, feature-presence matrix |
| [content/inventory.md](content/inventory.md) | Everything obtainable, by category: counts, formats, how to get it |
| [content/pak-structure.md](content/pak-structure.md) | Archive structure: entries, sizes, extensions, directories |
| [content/formats.md](content/formats.md) | Format research: UE4 containers, classic formats, all extensions identified |
| [code/layers.md](code/layers.md) | Where the code lives: UE4 assets, natives, RAGE bridge |
| [code/changes-vs-classic.md](code/changes-vs-classic.md) | What Rockstar/GSG changed vs classic SA, mapped to code |
| [tools.md](tools.md) | Tools that read each layer, and the workflow that worked |
| [sources.md](sources.md) | Every source consulted |
| [LEGAL.md](LEGAL.md) | ToS/EULA + GitHub posture, publish/exclude policy |

## Ground rules

1. **No game data.** No extracted assets, no decompiled blueprint text, no
   disassembly listings, no bulk content catalogs. Counts, sizes, class names,
   format specs, methodology: fine. Payloads: not.
2. **Facts and sources only.** Every claim is either measured (stated as such) or
   cited to a public source.
3. **Tools are links, not vendored.** Nothing game-derived is bundled here.
4. **Not legal advice.** LEGAL.md is an engineering's read of the terms.
5. **Work items link here, not duplicate.** Downstream task trackers (e.g.
   rage-cli feature issues) reference this repo for findings instead of restating
   them — one canonical source, no drift.

## Status

Resolved: build identity; full entry-type identification; code-layer mapping and
inventory (1,982 code packages; blueprint functions and native regions extracted
locally); changes-vs-classic mapping; measured feature maps — localization
classification (18,450 keys), blueprint system tagging (2,216 functions), native
ownership (2,053/3,054 assigned), and behavioral spot-checks (six systems).

Open items (results land here as sanitized summaries):

- Structure of the RAGE-bridge `metadata.dat` beyond its marker and payload nature.
- 1,001 native region candidates without ownership evidence (attribution ceiling
  without runtime observation).
- GPS route calculation and checkpoint-restoration internals (UI confirmed,
  mechanics unresolved).
- Runtime activation of packaged features (DLSS, worldcomp streaming) —
  packaged ≠ necessarily enabled.
- Mission/script logic diffs, asset-level new/upscaled/redrawn classification,
  audio re-encode diffs.

## Trademark notice

Grand Theft Auto, Rockstar Games, Grove Street Games, and related product names are
trademarks of Take-Two Interactive Software, Inc. / Rockstar Games. They are used
here solely to identify the subject of research. This repository is not affiliated
with, endorsed by, or produced by Rockstar Games or Take-Two.

The repository's own text is [CC0-1.0](LICENSE).
