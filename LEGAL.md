# Legal / ToS posture

What the terms say, how Rockstar/Take-Two have enforced them, and the publish/exclude
policy this repo follows. Engineering's read, with sources — **not legal advice**.

## 1. What the terms say

- **Current Rockstar legal page** (rockstargames.com/legal): the restriction is
  qualified — "You will not reverse engineer, decompile, or disassemble … *except
  where permitted under applicable legal exceptions deriving from EU* [law]". The
  carve-out for mandatory EU exceptions matters (see §3).
- **Older Rockstar EULAs** (the text shipped with the trilogy-era products and in
  the Steam EULA, clause h): an unqualified prohibition — "reverse engineer,
  decompile, disassemble, prepare derivative works based on or otherwise modify the
  Software, in whole or in part".
- **Store-page boilerplate**: "Unauthorized copying, reverse engineering,
  transmission, public performance, rental, pay for play, or circumvention of copy
  protection is strictly prohibited."
- The trilogy DE is licensed through the Rockstar Games Launcher / store accounts;
  the analyzed copy is a legitimately owned PC installation.

## 2. Enforcement history (why caution is warranted)

- Take-Two/Rockstar have pursued takedowns and litigation against GTA mod and
  reverse-engineering projects over the years (e.g., actions around OpenIV and
  related tools circa 2021–2022; a 2022 DMCA takedown against a VR modder). Several
  affected modders have asserted fair-use defenses; outcomes have been mixed, and
  some actions were dropped or settled.
- The DE itself was briefly pulled from sale/play at launch (Nov 2021) while
  Rockstar removed data — an indication of how sensitive the shipped content is.
- Practical takeaway: **facts, formats, counts, methodology, and tool links are low
  risk; redistributed or verbatim-derived content (assets, decompiled source text,
  disassembly listings) is where risk lives.**

## 3. Legal context for reverse engineering

- **EU**: Software Directive 2009/24/EC, Arts. 5–6 — decompilation and RE for
  interoperability is permitted notwithstanding contract terms, under conditions
  (lawful acquirer, necessity, no disproportionate effort). Rockstar's current
  terms acknowledge this exception class.
- **US**: reverse engineering for interoperability has fair-use protection
  (Sega v. Accolade; Sony v. Connectix); DMCA §1201(f) permits tripping for
  interoperability of lawfully obtained software. Facts/ideas are not copyrightable
  (Feist); file-format specifications and structural metadata are facts.
- These jurisdictions shape what a *public research repo* can safely contain:
  observations about structure and behavior, not copies of protected expression.

## 4. This repo's publish/exclude policy

**Published (this repo):**

- Archive structure: entry counts, sizes, extension tables, directory layout.
- Format research: container formats, header facts, how tools parse them.
- Structural metadata: UE4 class categories present, module/package names as
  observed identifiers, counts per class.
- Methodology: how to inventory, extract, and analyze (commands, tool names).
- Sourced summaries of publicly documented changes (what the remaster improved),
  with citations to press/tech analysis.
- Tool links and general-purpose code that contains no game data.

**Excluded (stays local, never committed):**

- Extracted game assets (textures, models, audio, levels) in any form.
- Decompiled blueprint text and property dumps (derivative of game content).
- Disassembly/decompiler output of the game binary (derivative of the code).
- Bulk catalogs of asset names (a functional copy of the content index).
- Localization dumps and other verbatim game text.
- The game binaries/paks themselves.

Borderline items (single observed identifier names quoted as evidence, region
addresses in the binary) are treated as factual observations and kept minimal.

## 5. GitHub's terms (why this repo is shaped the way it is)

The repo is hosted on GitHub, so its terms apply on top of the game's:

- **No infringing content.** GitHub's ToS and DMCA process target hosting of
  copyrighted material without permission. This repo therefore carries no game
  payloads: no assets, no verbatim game text, no decompiled/disassembly output,
  no bulk content catalogs — only measured facts, format structure, methodology,
  and cited summaries. Facts and structural data are not copyrightable subject
  matter (Feist), and format specifications are functional facts.
- **Trademark use is nominative.** "GTA", "Grand Theft Auto", "Rockstar" and
  product names appear only to identify the subject of research — the standard
  nominative/fair-use practice for reference material. The repo adds a
  non-affiliation disclaimer (README) and uses no Rockstar logos or artwork.
- **Original text is CC0.** The repo's own write-ups are dedicated to the
  public domain (LICENSE), so downstream reuse cannot create a dispute about
  the repo's content — only about the (excluded) game material it describes.
- **Good-faith takedown stance.** If a rights holder objects to anything here,
  the intended response is removal/adjustment, not litigation: the repo has no
  commercial value and exists to document research. That posture is stated here
  so any takedown requester sees it up front.
- **Acceptable use.** Research/education hosting is squarely within GitHub's
  community guidelines; nothing here is spam, malware, or abuse.

## 6. Disclaimer

Nothing here is legal advice. Terms can differ per platform/store and change over
time; verify the current EULA for your copy before relying on any of this.

## Sources

- rockstargames.com/legal (current terms, EU-exception clause)
- Steam EULA (store.steampowered.com/eula/eula_Rockstar), clause h
- GTA Trilogy PS2-era manual EULA text (media.rockstargames.com manuals)
- rockstargames.com store page boilerplate
- Coverage of Take-Two mod/RE enforcement: NME ("Modders fight back…", "'GTA'
  reverse-engineer modders defend projects as under 'fair use'"), r/pcgaming,
  r/pcgaming VR-modder DMCA thread
- Coverage of the launch data pull: resetera / comicbook (Nov 2021)
- Directive 2009/24/EC Arts. 5–6; Sega v. Accolade, 977 F.2d 1027 (9th Cir. 1992);
  Sony v. Connectix, 203 F.3d 596 (9th Cir. 2000); Feist v. Rural, 499 U.S. 340
  (1991); 17 U.S.C. §1201(f)
