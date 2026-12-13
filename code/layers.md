# 02 — Where DE's code lives

DE is a UE4 game (engine string `++UE4+Release-4.26-CL-0` — a UE 4.26-based custom
branch). Its code is spread over three layers. All identifiers below are observed
structural facts (registry entries, import names, binary strings), not published
content.

## Layer 1 — UE4 code assets (the pak)

Game logic that used to be SCM scripts / C++ in classic SA is re-implemented as UE4
assets. From the asset registry (version 7) and header analysis of all 129,431
`.uasset` files:

| Class | Count | Code? |
|---|---:|---|
| Blueprint | 1,485 | yes — K2 bytecode + cooked properties |
| WidgetBlueprint | 135 | yes — UI logic |
| UserDefinedStruct | 12 | schema only |
| UserDefinedEnum | 2 | schema only |
| World (maps) | 350 | 348 carry a BlueprintGeneratedClass (level scripts) |
| Texture2D / StaticMesh / SoundWave / Material / MaterialFunction / LevelSequence / settings classes | ~127k | no — data |

No standalone `Function` or `K2Node` records exist; function logic lives inside the
Blueprint/WidgetBlueprint packages. A code-vs-data selection over all headers yields
1,982 packages (SanAndreas 1,289, Common 669, ViceCity 14, GTA3 9, Engine 1).

How to identify code assets yourself:

1. Read `AssetRegistry.bin` (or parse each uasset's export table) and filter by the
   classes above.
2. Code assets have `.uexp` export data containing script bytecode: cooked K2
   programs reference `ExecuteUbergraph` with VM offsets; function exports carry
   `ScriptSize`. Data assets (textures/meshes/audio) put payload in `.ubulk`.
3. Blueprints reference native classes via import tables — the import names are the
   map into Layer 3.

Extraction/decoding: any UE4 parser that handles the 4.26-era format works on the
extracted pairs. UAssetAPI (C#) with `VER_UE4_26` was verified byte-exact on a
sample of packages in this research. K2 bytecode → readable pseudocode needs a
blueprint-aware tool (expression/opcode walk); the raw bytecode is not text.

## Layer 2 — native modules (the binary)

`SanAndreas.exe` (88.8 MB, x64 PE) contains the UE4 engine plus three game modules
(visible as `/Script/...` package paths and strings):

- `/Script/GTABase` — base game framework (e.g. `GTAFire`, `Gameterface`).
- `/Script/Gameface` — game-specific natives.
- `/Script/rageunreal` — the RAGE bridge (see below).

The binary also carries name/address tables pairing short function names with code
addresses (observed in a contiguous region; ~827 distinct addresses seeded from
them), and string references to plugin paths (e.g. a `Gameterface.h` path inside a
`GTABase` plugin layout). These tables are the fastest way to scope native analysis:
they name the DE-specific functions without needing full disassembly.

## Layer 3 — the RAGE bridge (DE's core new code)

DE runs re-implemented classic game logic on UE4 through a bridge layer:

- Strings `URageUnrealInterface`, `/Script/rageunreal`, `OnRageUnrealEvent` in the
  binary; a `Gameface/Content/rageunreal/gtasa/metadata.dat` file ships loose in
  the game directory.
- Native class `Gameterface` exposes RAGE-style gameplay accessors (examples
  observed as strings: `GetGTAPlayerPosition`, `GetGTAWaterZ`).
- Decompiled blueprints import these natives heavily: ~317 distinct fully-qualified
  native references were observed across the code assets, and ~300 of them have a
  short-name match in the binary's name tables — i.e. the bridge is where blueprint
  logic meets native game code.

This layer is the highest-value target for understanding "what DE added": it is the
glue between classic-style game functions and the UE4 presentation layer.

## Lighting architecture (decoded)

DE splits lighting into a level-side controller, a sky actor, and light/post-process
assets (measured on build 1.0.17.37984884):

- `NewSkyLighting_C extends LevelScriptActor` and implements `BI_LightingSubLevel`.
  It holds references to `BP_GTA_ProceduralSky`, sun/moon directional lights
  (`BP_Exterior_DL_Sun`, `BP_Exterior_DL_Moon`), `BP_Exterior_Skylight`, and two
  `BP_ExteriorPostProcess` volumes; exposes editable HeatHazeAmount / WindPower /
  WindDir plus a `PostAdrenaline` MaterialInstance; and drives the look through UE4
  material-parameter setters rather than fixed constants.
- `SAWorld` fetches the lighting level at runtime
  (`GTALevelScriptActor.GetSkyLightingLevel` → cast to `BI_LightingSubLevel`) —
  lighting is streamed per sublevel, consistent with the worldcomp streaming system.
- `BP_GTA_ProceduralSky` (36 functions) carries the presentation: time-based curves,
  materials, clouds, lightning; the sun-direction calculation is guarded by
  `IsServer`. Time flows through the bridge (`GTAActor.GetTimeOfDay`, `TimeChanged`).
- Several level-side interface functions (`UpdateSkyColors`, `UpdateLightColors`,
  `UpdateCCTV`) return immediately in decoded paths — the interface remained, the
  bodies moved to the sky actor.
- Verified deltas vs classic: a wind floor (`max(WindPower, 0.07)` — classic clipped
  from above); heat haze uses a binary blend weight with the amount passed to the
  material separately; wet-road decals are gated by `r.MaterialQualityLevel == 1`
  and nonzero wetness (classic instead modulated reflection-sprite intensity);
  `UpdateAdrenaline`/`PostAdrenaline` hooks have no identified classic counterpart.
- The clock algorithm itself is not revealed statically (native time calls route
  through vtable offsets); weather-schedule changes are not establishable from code.

## Classic data bundled in (context, not code)

`Gameface/Content/OriginalData/**` ships the classic game's data inside DE
(1,192 entries): the original main script (`mainV1.scm`, `main.sc`, `scriptv1.img`),
models, animations (`ifp`/`cut`/`dat`), IDE/IPL placement, TXD/ COL, and CINFO/
MINFO bin files. Data miners note DE is based on the *mobile port* lineage — this
bundled data plus the re-implementation is how the original game's behavior is
reproduced under UE4. (Formats: see content/formats.md.)

## Getting the code out

1. `rage pak extract` the uasset/uexp pairs for the code classes (Layer 1).
2. Parse with a UE4 parser; walk K2 bytecode for blueprint logic.
3. For natives: locate the name/address tables in the binary, seed a decompiler
   (Ghidra) from them, and follow the bridge interfaces (`rageunreal`,
   `Gameterface`) outward.
4. Cross-reference blueprint native imports (Layer 1) against binary tables
   (Layer 2) to attribute native functions to features.

Tools: see tools.md. What each layer yields is summarized here; the actual
extracted/decompiled content stays local (LEGAL.md §4).
