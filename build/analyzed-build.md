# The analyzed build

All research in this repo was measured on one installation of GTA San Andreas –
The Definitive Edition (PC). Identity facts come from the PE version resource,
binary strings, packaged config, and the asset registry.

## Identity

| Fact | Value |
|---|---|
| Product | Grand Theft Auto: San Andreas - The Definitive Edition |
| ProductVersion | **1.0.17.37984884** |
| Copyright | "Rockstar Games Inc. (C) 2005-2023 Take Two Interactive" |
| Game binary | `SanAndreas.exe`, 88,843,608 bytes, x64 PE |
| Binary SHA-256 | `f453ff24651efacac4ad2461a79531074563814ed2df295be7e79fa45ca87f88` |
| Engine string | `++UE4+Release-4.26-CL-0` (UE 4.26 custom branch) |
| Graphics API | Direct3D 11 (SM5 shader cache shipped) |
| Physics middleware | PhysX 3.4 |
| Content archive | one pak, 19,766,472,773 bytes, 296,220 entries (UE4 pak v11, Oodle) |
| Developer lineage | Grove Street Games (2021 base); Video Games Deluxe (2024 update) |

## Patch timeline vs this build

- **2021-11-11** launch (Grove Street Games).
- **2022** Title Updates 1.02–1.04: bug fixes, rain rework, ground-haze option,
  text fixes.
- **2024-12** Patch 6 (Video Games Deluxe): classic lighting mode, lighting
  overhaul for both modes, fire rework, frame-pacing fix.

This build is **pre-Patch 6**: the binary carries `LightingMode` strings but no
`ClassicLighting` strings, and the copyright year is 2023. The classic-lighting
mode therefore cannot be studied in it.

## Feature-presence matrix (measured in this build)

Present:

- `worldcomp` — UE4 World Composition streaming (community-known CVar
  `gta.worldcomp.distmult` adjusts LOD distance).
- DLSS — `DLSSBlueprint` plugin packaged, DLSS 2.3.0.
- Volumetric clouds (`VolumetricCloud` strings), `GroundHaze` (a 1.04 feature).
- RAGE bridge: `rageunreal` module strings, `URageUnrealInterface`,
  `OnRageUnrealEvent`, `Gameterface` natives; loose
  `Gameface/Content/rageunreal/gtasa/metadata.dat` (2,249,186 bytes, marker
  `META2021-12-07T15:34:17`, localized mission/achievement-style mappings).
- Engine wiring: `GTABase.GTAGameEngine`, `GTAViewportClient`, `GTAWorldSettings`,
  `GameterSettings` (DefaultEngine.ini).
- Editor-side `DFFImporter` / `RWSDK` modules (authoring support for the classic
  DFF/RW pipeline; presence does not establish runtime DFF import).
- Localization: 79 locres files, 13 locales per game target, 262,079 key records
  across languages (targets: GTASA, GTACommon, VCRom, Engine, OnlineSubsystem*).
  New-feature strings confirmed (zero hits in classic `american.gxt`): radio
  wheel, weapon wheel, checkpoint save/retry, autosave, GPS route, gyro controls,
  DLSS, color-blind mode, modern drive-bys, aim-assist sensitivity, tap-to-sprint,
  cloud/streetlight/reflection quality, Social Club, achievements.

Absent / disabled:

- Classic lighting mode (Patch 6 — later than this build).
- Ray tracing: engine-level strings exist, but project RT is disabled in config.
- Lumen: no references found in inspected config or plugin descriptors.
- Custom soundtracks / photo gallery / most radio tracks (public reporting;
  license non-renewal).

Unverified: runtime activation of packaged features (packaged ≠ enabled), and the
exact engine-fork revision beyond the 4.26 branch string.
