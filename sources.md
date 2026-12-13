# 06 — Sources

Everything this repo relies on, by category.

## The game & its changes

- PCGamingWiki — [GTA: San Andreas – The Definitive Edition](https://pcgamingwiki.com/wiki/GTA:_San_Andreas_%E2%80%93_The_Definitive_Edition) (rev. 2026-11-20): developer lineage, mobile-port basis, AI-usage disclosure, features, mods, CVar `gta.worldcomp.distmult`.
- Digital Foundry — [GTA Definitive Edition: Vice City and San Andreas tech review](https://digitalfoundry.net/articles/digitalfoundry-2021-gta-definitive-vice-city-san-andreas-tech-review) (2021-11-21): launch-state rendering analysis.
- Digital Foundry — [Has Rockstar finally fixed GTA Definitive Edition?](https://digitalfoundry.net/articles/digitalfoundry-2022-has-rockstar-finally-fixed-gta-definitive-edition) (2022-05-12): patch 1.02–1.04 changes, rain/haze reworks, texture pipeline.
- Digital Foundry — [Does Patch 6's classic lighting mode finally fix the look?](https://digitalfoundry.net/articles/digitalfoundry-2024-gta-definitive-edition-does-patch-6s-classic-lighting-mode-finally-fix-the-look-of-the-games) (2024-12-04): Patch 6 / Video Games Deluxe, classic lighting mode, fire rework.
- IGN — [21 of the Biggest Changes in GTA: The Trilogy DE](https://ign.com/articles/21-biggest-changes-in-grand-theft-auto-the-trilogy-definitive-edition): gameplay changes (aiming, vehicle gunplay).
- Den of Geek — [GTA Trilogy DE: Biggest Changes and Differences](https://denofgeek.com/games/gta-trilogy-definitive-edition-changes-differences-content): content removals/changes.
- gta.wiki — [GTA San Andreas / Editions](https://gta.wiki/w/Grand_Theft_Auto:_San_Andreas/Editions): edition lineage.
- Rockstar Newswire — [A Note from the Rockstar Games Team RE: GTA Trilogy](https://www.rockstargames.com/newswire/article/393o373751k48k/): Title Update 1.02 communication.
- Rockstar Support — [Trilogy DE Title Update Notes](https://support.rockstargames.com/articles/4410898533395/): official patch notes.
- TheGamer — [Rockstar interview on remastering the classic 3D GTA games](https://www.thegamer.com/gta-remastered-trilogy-rockstar-interview/): ML-upscaling + hand-rework statement (cited by PCGamingWiki).

## Legal / ToS / enforcement history

- [Rockstar Games legal](https://www.rockstargames.com/legal) — current terms incl. the EU-exception carve-out for RE/decompilation.
- [Steam EULA (Rockstar)](https://store.steampowered.com/eula/eula_Rockstar) — clause h (unqualified RE prohibition, older text).
- GTA Trilogy PS2-era manual EULA text — [media.rockstargames.com](https://media.rockstargames.com/rockstargames-newsite/img/manuals/en_us/GTATrilogy_GTAVC_PS2_Manual_M01.pdf).
- NME — [Modders fight back as Take-Two looks to get GTA mods taken down](https://nme.com/news/gaming-news/rockstar-sorry-for-gta-the-trilogy-as-original-games-return-to-pc); ["GTA" reverse-engineer modders defend projects as under "fair use"](https://nme.com/news/gaming-news/gta-reverse-engineer-modders-defend-projects-as-under-fair-use-3097321).
- Coverage of the Nov 2021 launch data pull — [resetera](https://www.resetera.com/threads/rockstar-removing-access-to-play-or-purchase-gta-the-trilogy-definitive-edition-until-they-scrub-some-data.513675/), [comicbook.com](https://comicbook.com/gaming/news/gta-trilogy-definitive-edition-san-andreas-vice-city-rockstar-games-launcher-support/).
- 2022 DMCA takedown against a VR modder — [r/virtualreality thread](https://www.reddit.com/r/virtualreality/comments/vswak1/vr_modder_lukeross_has_received_a_dmca_takedown/).
- Law: Directive 2009/24/EC Arts. 5–6; *Sega v. Accolade*, 977 F.2d 1027 (9th Cir. 1992); *Sony v. Connectix*, 203 F.3d 596 (9th Cir. 2000); *Feist v. Rural*, 499 U.S. 340 (1991); 17 U.S.C. §1201(f).
- GitHub — [Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service), [DMCA takedown process](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#6-notice-of-claimed-infringement-and-takedown-process), [Community Guidelines](https://docs.github.com/en/site-policy/content- moderation-guidelines/github-community-guidelines).

## Tools

- [rage-cli](https://github.com/VIRUXE/rage-cli) — pak/RPF/TXD/DFF tooling used throughout this research.
- [UE4Parse](https://github.com/443/UE4Parse), [UAssetAPI](https://github.com/Just-Drop-What/UAssetAPI), [UAssetGUI](https://github.com/ThisIsUtf/UAssetGUI), [repak](https://github.com/trumank/repak), [FModel](https://github.com/4sval/FModel), [UE Viewer](https://www.gildor.org/en/projects/umodel).
- [Ghidra](https://ghidra-sre.org/), [radare2](https://github.com/radareorg/radare2), [rizin](https://github.com/rizinorg/rizin), [REA (rea-agents)](https://github.com/morluto/rea) + [rea.tools](https://rea.tools/).
- [modding.wiki — Installing FModel](https://modding.wiki/en/UnrealEngineModdingGuides/InstallingFModel).

## Reverse-engineered classic reference (used on research machines)

- gta-reversed — reverse-engineered classic GTA SA source (referenced for
  classic-behavior comparisons: `CFire::Extinguish` Fire.cpp:219, `CRadar::DrawRadarMap`
  Radar.cpp:1544, TimeCycle.cpp:221, Weather.cpp:374, VehicleRecording.cpp:101–132,
  DecisionMakers loaders, FileLoader.cpp:1944 LoadZone, Fx/Fx.cpp:137 LoadFxProject).
