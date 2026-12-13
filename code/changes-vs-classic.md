# 04 — What's new in DE (vs classic), and where the code lives

Sources: public tech press (Digital Foundry 2021/2022/2024, IGN, PCGamingWiki — see
sources.md) plus direct inspection of this build. Every "code location" is a
structural observation (registry class, config entry, binary string), per the policy
in LEGAL.md.

## The analyzed build

- `SanAndreas.exe` PE version resource: ProductVersion **1.0.17.37984884**,
  copyright "2005-2023 Take Two Interactive". Engine string `++UE4+Release-4.26-CL-0`.
- Predates Patch 6 (Dec 2024, Video Games Deluxe): no `ClassicLighting` strings in
  the binary, while `LightingMode` strings exist. The Patch 6 "classic lighting"
  mode is therefore **not in this build**.
- Present in this build (binary strings / packaged plugins / config):
  `worldcomp` (UE4 World Composition streaming; the `gta.worldcomp.distmult` CVar is
  community-known), DLSS (DLSSBlueprint plugin, DLSS 2.3.0 packaged), volumetric
  clouds, `GroundHaze` (a Patch 1.04 feature), `rageunreal` bridge strings
  (`URageUnrealInterface`, `OnRageUnrealEvent`), `Gameterface` natives.
- Ray tracing: strings exist (UE 4.26 engine-level) but project RT is disabled in
  config; no Lumen references found. D3D11 only.
- Developer lineage: Grove Street Games (2021 base); Video Games Deluxe took over
  the 2024 update. Data miners: DE derives from the **mobile port** lineage.

## What Rockstar/GSG improved — mapped to code

### Rendering & lighting (largest new-code area)

| Change | Where the code lives |
|---|---|
| New dynamic lighting system replacing RenderWare timecyc lighting | `NewSkyLighting` blueprint (15 functions), `BI_LightingSubLevel` interface, per-level lighting sublevel scripts (348 maps carry level BlueprintGeneratedClass); native lighting/timecycle code in the binary |
| PBR materials, reflections, SSAO/SSR | Materials (data); `BP_DynamicReflectionCapture_Cube/_WarpedPlane` blueprints; reflection-capture integration in natives |
| Weather effects: volumetric rain (reworked in 1.04), puddles, ground haze (1.04), fog, volumetric clouds | Weather/rain/fog blueprints (`BP_ExteriorHeightFog`), `VolumetricCloud` strings, native post-process |
| Post-processing: grading, bloom, motion blur, TAA/FXAA/TAA+, DLSS 2.3 | `BP_ExteriorPostProcess`; DLSSBlueprint plugin; engine scalability/settings ini |
| Large-world streaming/LOD | `worldcomp` (World Composition) — DE-specific streaming code, CVar `gta.worldcomp.distmult` |
| Procedural meshes | Native procedural-mesh tables observed near the gameplay name/address tables |
| Fire rework (later patches: brighter, light-casting) | `BP_Fire` derives from `GTABase.GTAFire`; classic counterpart `CFire::Extinguish` exists in gta-reversed |
| Interior mapping behind windows | Interior/portal rendering natives (platform-tiered feature) |

### Gameplay (new code)

| Change | Where the code lives |
|---|---|
| GTA V-style aiming, 360° movement, aim assist, modern controls | Aiming/weapon blueprints + GTABase input natives; locres: "Aim Assist Sensitivity", "Modern Drive Bys" |
| Radio wheel / weapon wheel | locres: "Radio Wheel", "Weapon Wheel" (zero classic hits); UI blueprints |
| Checkpoint saves/retry + autosave (new) | locres: "Retry From Last Checkpoint?", "Checkpoint Save", "Autosave cannot be resumed…"; save-system natives (`GTASaveSettings` blueprint exists) |
| GPS routing | locres: "GPS route" (radar tutorial tie-in) |
| Gyro controls | locres: "Gyro Controls", "Invert Gyro X" (input natives) |
| No weapon loss on death; fewer civilians; aggressive-driver behavior | Player/ped AI natives; compare with gta-reversed ped/driver code |
| New UI/menus/HUD, colorblind mode, accessibility, settings | `UI_Menu_Base_BP` (153 functions), HUD macro libraries, `Common/UI/**` blueprints; locres: "Color Blind Mode" |
| Social Club / achievements | locres: "Social Club", "Achievements", cheat-eligibility strings; OnlineSubsystem plugins (packaged; no evidence of a playable online mode) |
| FPS options (30/60/120/unlocked), multi/ultra-wide | Engine settings + frame-rate natives |

### Removed vs classic

- Custom soundtracks, photo gallery, expired radio tracks (license non-renewal).
- Some vehicle animations (e.g. garbage-truck rear control).

### Art pipeline (assets, not code)

- Textures: ML-upscaled + hand-redrawn + replaced art (PCGW AI-usage rating: level 3,
  "moderate AI"); higher-res signage with upscaling artifacts; some text errors.
- Characters: remodeled with added geometry + PBR materials; rig/animation mismatch
  is a known visual issue.
- Environment geometry largely unchanged from PS2-era sources; some normal maps added.

### The RAGE bridge (DE's core new code)

The re-implemented classic logic runs under UE4 through a bridge layer — the
highest-value native target:

- `/Script/rageunreal` module + `URageUnrealInterface` / `OnRageUnrealEvent`
  strings; loose `rageunreal/gtasa/metadata.dat` (marker `META` + build timestamp,
  localized mission/achievement mappings — see content/formats.md).
- `Gameterface` native class with RAGE-style gameplay accessors
  (`GetGTAPlayerPosition`, `GetGTAWaterZ`, … observed as strings).
- Native name/address tables in the binary pair short function names with code
  addresses; ~300 of ~317 distinct native references from decompiled blueprints have
  a short-name match there — the practical index into DE's native code.
- Config wires `GTABase.GTAGameEngine`, `GTAViewportClient`, `GTAWorldSettings`,
  `GameterSettings`; editor-side `DFFImporter`/`RWSDK` modules ship (authoring
  support for the classic DFF/RW pipeline).

## Priority order for researchers

1. RAGE bridge (rageunreal / Gameterface / GTABase natives).
2. Lighting systems (modern mode in this build; classic mode arrived in Patch 6).
3. World streaming (worldcomp), weather/haze/clouds, post-process.
4. Gameplay blueprints: aiming, wheels, checkpoint saves, UI.
5. Save/settings, radio/media removals.
6. Engine boilerplate — skip.
