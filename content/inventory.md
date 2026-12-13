# Content inventory — everything obtainable from SA DE

What the game's files yield, by category, with measured counts (the analyzed build —
see [../build/analyzed-build.md](../build/analyzed-build.md)) and the route to get
each piece. Counts are pak entries unless noted. Nothing here is published as data;
this is the map of what exists and how researchers reach it.

## By content category (Gameface/Content/SanAndreas unless noted)

| Category | Entries | What you can get | Format / route |
|---|---:|---|---|
| Audio | 131,014 | sound effects (per-event uasset pairs), voice, radio (reduced set) | UE4 assets; ubulk payload; FModel/UE4Parse/rage-cli |
| Textures | 73,738 | all surface/signage/UI textures (ML-upscaled + redrawn art) | Texture2D (~32.5k registered) + ubulk; FModel export PNG/DDS |
| Environment | 43,755 | buildings, props, terrain pieces | StaticMesh/Landscape assets; FModel/umodel-class export |
| Characters | 18,381 | peds, attachments, clothing materials | UE4 skeletal meshes/skins; classic `.ped` (38) under OriginalData |
| Maps | 4,345 | level data | 350 `.umap` (348 carry level BlueprintGeneratedClass); worldcomp streaming |
| Vehicles | 3,672 | vehicle models/materials/data | UE4 assets; + CARREC recordings (below) |
| Cutscene | 2,803 | cutscene data | UE4 assets; classic ifp/cut (149/148) under OriginalData |
| Cinematics | 2,488 | cinematics | UE4 assets (Sequencer/LevelSequence classes present as data) |
| GameData | 828 | game-data tables (incl. carrec paths) | UE4 assets / registry-referenced |
| Weapons | 643 | weapon models/FX/data | UE4 assets |
| Radar | 418 | radar assets (e.g. BP_Radar_SA, 7 functions) | UE4 assets + code layer |
| UI | 337 | HUD/menu assets | WidgetBlueprint (135 total) + UI blueprints; see code layer |
| Effects | 4 (+195 in the cross-game GTA3 dir) | Cascade particle effects | UE4 Cascade assets; classic `.fxp` (1) under OriginalData |
| Common (top level) | 3,714 | shared systems: lighting sublevels, procedural sky, post-process, fire, UI macros | UE4 assets; heavy code-layer content |
| OriginalData | 1,192 | **the classic game's data bundled in** — see below | classic formats |
| Localization | 39 | locres metadata | 79 locres files, 13 locales, 262,079 keys |

## Code (the part researchers usually want)

| What | Scale | Route |
|---|---|---|
| Blueprint game logic | 1,485 Blueprint + 135 WidgetBlueprint + 12 UserDefinedStruct + 2 UserDefinedEnum; 1,982 code packages selected overall (SanAndreas 1,289, Common 669, VC 14, GTA3 9, Engine 1) | extract uasset/uexp pairs (rage-cli), parse (UAssetAPI `VER_UE4_26` verified byte-exact / UE4Parse), walk K2 bytecode. This research decoded 2,216 functions / 91,292 expression nodes locally |
| Level scripts | 348 of 350 maps carry a BlueprintGeneratedClass (e.g. NewSkyLighting, 15 functions) | same route; maps parsed with export-skipping readers |
| Native game code | modules `GTABase`, `Gameface`; name/address tables (~827 addresses) pairing short names to code | Ghidra/radare2/rizin/REA; seed from the tables (this research exported 5,067 scoped C files locally) |
| RAGE bridge | `rageunreal` / `URageUnrealInterface` / `OnRageUnrealEvent`; `Gameterface` natives (e.g. GetGTAPlayerPosition, GetGTAWaterZ); ~317 distinct native refs from blueprints, ~300 name-matched in tables | the index from blueprint native imports into the binary's tables is the practical entry point |
| Bridge metadata | `rageunreal/gtasa/metadata.dat` (2.2 MB, `META` + timestamp marker, localized mission/achievement mappings) | loose file; structure beyond marker not yet documented (open item) |

## Classic data bundled in OriginalData

The classic game ships inside DE (data miners: DE derives from the mobile-port
lineage). All formats identified — see [formats.md](formats.md):

- scripts: `mainV1.scm`, `main.sc`, `scriptv1.img` (SCM decompilable)
- models/anim/cutscenes: `.dat`, `.ifp` (149), `.cut` (148), `.ide`/`.ipl` (59 each)
- textures/collision: `.txd` (10), `.col` (4), `CINFO.BIN`, `MINFO.BIN`, `HOLES.DAT`
- AI/behavior data: `.grp` decision tables (5), `.zon` zones (2)
- effects: `.fxp` (1; 15 of 43,617 lines differ from a local classic copy)
- vehicle recordings: `.rrr` (426 CARREC playback recordings; native
  `GTACarRecordingFile`; locres confirms "Car record ON/OFF")
- peds: `.ped` (38)

Several sampled files are byte-identical to the installed classic game.

## Engine/platform extras

- Config: 28 `.ini` (DefaultEngine wires GTABase classes), 53 `.uplugin`,
  `.uproject`/`.upluginmanifest` (module + plugin map, DLSSBlueprint).
- Fonts: 25 `.ufont` + 14 `.ttf`; 3 `.tps` font-license notices.
- Localization: 79 `.locres` (v1/v3), 13 locales per game target.
- ICU i18n data: `.brk` (12), `.dict` (5), `.nrm` (3), `.cfu` (1).
- Shader cache: `GlobalShaderCache-PCD3D_SM5.bin` (precompiled D3D11 SM5).
- Cross-game dirs inside this pak: ViceCity 1,330 + GTA3 745 entries — content
  assets (textures, effects, attachments), not the other games; counted, not
  analyzed.

## Extraction workflow that worked

1. `rage pak list -d` → full inventory with stored/unpacked sizes.
2. Extract `AssetRegistry.bin` (v7) + all `.uasset` headers (184 MB) → classify
   code vs data by class.
3. Extract `.uexp` for code-classified packages only (~330 MB) → parse; walk K2
   bytecode for logic.
4. Binary: locate name/address tables → seed Ghidra/REA → scoped native decompile.
5. locres/ini/uplugin sweep → confirm which features this build ships.

Tools and links: [../tools.md](../tools.md).
