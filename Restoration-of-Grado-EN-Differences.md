# Key Differences from Original FE8

🌐 [简体中文](Restoration-of-Grado-ZH-Differences) | **English** | [日本語](Restoration-of-Grado-JA-Differences) · [Back to Grado Wiki Home](Restoration-of-Grado-EN)

If you already know official GBA *Fire Emblem: The Sacred Stones* (FE8), read this page carefully before starting *Restoration of Grado*! While built on the authentic FE8 combat engine, the campaign makes major changes to protagonist authority, permadeath rules, roster stats, support mechanics, branching politics, and save compatibility.

## 1. Core System & Campaign Differences

| Category | Original Official FE8 (*The Sacred Stones*) | *Restoration of Grado* | What Players Need to Watch For |
| --- | --- | --- | --- |
| **Campaign & Maps** | Prologue + Ch.1–20 + Final with Ch.8 Eirika/Ephraim route split; World Map skirmishes, Tower of Valni, Lagdou Ruins, and Creature Campaign postgame | **22 original post-war chapters** (Prologue + Ch.1–18 + **Ch.5x** + **Ch.18x** + Final) with 22 setting-matched custom maps crafted with coherent FE8 multi-tile transitions (full 3×3 / 3×2 gated villages, indoor castle halls, desert oases, and sunken crypt basins); linear campaign with **no route split and no Tower/Ruins grinding** | Designed as a tight **no-grind campaign**—manage XP, chests, and shops carefully, and don't miss the two Gaiden triggers (`Ch.5 (8,2)` and `Ch.17 (10,2)`)! |
| **Lord, Convoy & Seize** | Eirika / Ephraim; Convoy auto-available from Ch.2 | **Amelia** is the sole Lord (`CA_LORD` on Recruit), carries the **Supply Convoy** from **Ch.2 onward** (incl. Ch.5; Amelia + adjacent allies), and seizes every gate/throne; active **Duessel** can also seize in **Ch.2** | Don't bench Amelia expecting fragile vanilla Recruit stats—she is your mandatory Lord and a strong frontliner from Turn 1! |
| **Defeat & Permadeath** | Eirika/Ephraim cause Game Over; Innes, L'Arachel, Myrrh, etc. retreat wounded rather than dying | Only **Amelia** triggers standard Game Over (plus Ch.11 all grain wagons lost & Ch.15 Rausten Envoy killed); **ONLY the 4 Core Veterans (Duessel, Natasha, Knoll, Cormag)** retreat wounded (`STATE-RETREAT-*`); **L'Arachel, Rein (Innes's slot), and all 19 other non-core allies suffer TRUE PERMADEATH!** | **Big Vanilla Trap:** L'Arachel permanently dies if defeated! Meanwhile, losing any Core-4 veteran permanently locks them out and degrades/closes Ch.13, Ch.15, and Ch.18 choices. |
| **Support System** | Vanilla FE8 support pairs; very slow growth (often 40–80+ turns to A-Rank); several pairs lack paired endings | **All vanilla supports stripped** and replaced with **44 authored reciprocal Grado pairs (132 trilingual conversations)**; Core 5 have 5 partners, all other 21 have 3; **dramatically faster growth** (`9/19/29` turns, or **`4/10/16` turns** for late joiners!), and **all 44 pairs have Paired Endings** | Vanilla pairs like Amelia×Franz/Neimi/Ewan do not exist here—check the [Supports](Restoration-of-Grado-EN-Supports) table; reaching A-Rank is fast and rewarding! |
| **Choices & Endings** | Single linear ending with no policy choices | **10 major strategic/political choices** (protected past Start-skip with 2-step confirmation) alter shops, NPC/enemy spawns, Ch.Final consequence waves (`FEAT-DREAM-READ`), **4 parallel National Endings** (each with 14 dynamic overlays), and 31 character ending variants | There is **no hidden morality score or single "True Ending."** Keep a backup save before Ch.18 to experience all 4 National Endings. |
| **Unique Boss Interactions** | Bosses are simply defeated or retreat via script | Adds **Ch.18 Non-Lethal Boss Capture** (Amelia or Duessel Talks to Regent Roderich, avoiding Ch.Final's Martyr Paladin wave), **Ch.14→Ch.18 Elwin rescue** trapping Count Lund, and Ch.3/7/13 battlefield persuasion of wavering enemy squads | In Ch.18, think twice before killing Roderich—Talk with Amelia or Duessel to capture him cleanly! |
| **Difficulty Scaling** | Vanilla Easy `UnitAutolevelPenalty` could inadvertently buff non-autoleveled bosses whose level exceeded `baseLevel` | Fixed Easy scaling applies bounded direct stat drops to fixed-stat bosses so `Easy < Normal < Hard` is strictly monotonic across all 22 chapters; Hard adds extra enemies and reinforcement waves | Check each chapter's new per-phase Reinforcement tables before pushing forward on Hard! |
| **Dynamic Shops & Map Events** | Shops stay open permanently; Secret Shops require a Member Card | Ch.2 Armory unlocks by legitimacy turn (`T2/T4/T5`); Ch.9 `(13,3)` must be **Visited** first to unlock the Vendor on the same tile; Ch.15 `MED=REFUSE` **closes** Vendor `(4,2)` immediately; Ch.16 Turn 4 quake tears cliff fissures across the center road, and Secret Armory `(16,3)` requires **no Member Card**! | Always review chapter shop unlock/closure triggers and Ch.16's Turn 4 terrain split. |
| **Languages & Save Format** | Single-language 16 MiB regional ROMs; Save Epoch 2 | Single **32 MiB Trilingual ROM** switching live among **English, Japanese, and Simplified Chinese**; dedicated **Save Compatibility Epoch 256** with preflight integrity checks | **Do not** load vanilla FE8 `.sav` files; start with a fresh save file for *Restoration of Grado*. |

## 2. Returning Character Stat, Growth, Class & Join-Level Changes (vs. Vanilla FE8)

| Character | Vanilla FE8 Default | Restoration of Grado |
| --- | --- | --- |
| **[Amelia](Restoration-of-Grado-EN-Characters-Stats)** | Recruit Lv.1 · HP 16, Pow 4, Skl 3, Spd 4, Lck 6, Def 2, Res 3, Con 6 · Growth 270% (60/35/40/40/50/30/15) · Lance E | Recruit Lv.1 (CH00) · HP 20, Pow 7, Skl 7, Spd 8, Lck 8, Def 5, Res 4, Con 7 · Growth 335% (70/45/50/55/55/35/25) · Lance D · `CA_LORD` |
| **[Duessel](Restoration-of-Grado-EN-Characters-Stats)** | Great Knight Lv.8 (Ephraim) / Lv.10 (Eirika) · HP 41, Pow 17, Spd 12, Res 9 · Growth 305% (85/55/40/30/20/45/30) | Great Knight Lv.8 (CH00) · HP 40, Pow 12, Spd 7, Res 10 · Growth 395% (85/75/45/85/25/45/35) |
| **[Knoll](Restoration-of-Grado-EN-Characters-Stats)** | Shaman Lv.10 | Shaman Lv.9 (CH02) |
| **[Cormag](Restoration-of-Grado-EN-Characters-Stats)** | Wyvern Rider Lv.9 (Ephraim) / Lv.11 (Eirika) | Wyvern Rider Lv.9 (CH03) |
| **[Marisa](Restoration-of-Grado-EN-Characters-Stats)** | Myrmidon Lv.5 · Sword D | Myrmidon Lv.5 (CH08) · Sword C |
| **[Vanessa](Restoration-of-Grado-EN-Characters-Stats)** | Pegasus Kn. Lv.1 | Pegasus Kn. Lv.6 (CH06) |
| **[Franz](Restoration-of-Grado-EN-Characters-Stats)** | Cavalier Lv.1 | Cavalier Lv.6 (CH06) |
| **[Neimi](Restoration-of-Grado-EN-Characters-Stats)** | Archer Lv.1 | Archer Lv.5 (CH06) |
| **[Colm](Restoration-of-Grado-EN-Characters-Stats)** | Thief Lv.2 | Thief Lv.5 (CH06) |
| **[Saleh](Restoration-of-Grado-EN-Characters-Stats)** | Sage Lv.1 (Eirika) / Lv.4 (Ephraim) | Sage Lv.2 (CH12) |
| **[Ewan](Restoration-of-Grado-EN-Characters-Stats)** | Pupil Lv.1 · HP 15, Pow 3, Skl 2, Spd 5, Def 0 | Pupil Lv.5 (CH12) · HP 19, Pow 4, Skl 5, Spd 7, Def 3 |
| **[Artur](Restoration-of-Grado-EN-Characters-Stats)** | Monk Lv.2 | Monk Lv.9 (CH09) |
| **[L'Arachel](Restoration-of-Grado-EN-Characters-Stats)** | Troubadour Lv.3 · HP 18, Pow 6, Skl 6, Spd 10, Def 5, Res 8, Con 5 · Staff D · Vanilla: retreats | Valkyrie Lv.3 (CH15) · HP 22, Pow 9, Skl 8, Spd 12, Def 7, Res 11, Con 6 · Staff C / Light C · Permadeath |
| **[Dozla](Restoration-of-Grado-EN-Characters-Stats)** | Berserker Lv.1 | Berserker Lv.5 (CH15) |
| **[Tana](Restoration-of-Grado-EN-Characters-Stats)** | Pegasus Kn. Lv.4 · HP 20, Pow 7, Skl 9, Spd 13, Def 6, Res 7, Con 5 · Lance D | Falcoknight Lv.3 (CH13) · HP 26, Pow 9, Skl 11, Spd 15, Def 8, Res 9, Con 6 · Sword E / Lance A |

## 3. The 8 Original Grado Allies (Occupying Non-Returning Vanilla FE8 Slots)

| Character | Portrait | Join Ch. | Class | Lv | Replaced Vanilla Slot | Description |
| --- | :---: | --- | --- | ---: | --- | --- |
| **[Odo](Restoration-of-Grado-EN-Characters-Stats)** | ![Odo](images/portraits/odo_full.gif) | [CH02](Restoration-of-Grado-EN-Ch02) | Knight | 4 | `CHARACTER_GILLIAM` (Gilliam) | A veteran gate guard of Grado's capital. Steadfast and bound by duty. |
| **[Reva](Restoration-of-Grado-EN-Characters-Stats)** | ![Reva](images/portraits/reva_full.gif) | [CH01](Restoration-of-Grado-EN-Ch01) | Archer | 2 | `CHARACTER_ROSS` (Ross) | A hunter from an inland Grado town. Sharp-tongued, practical, and loyal. |
| **[Rein](Restoration-of-Grado-EN-Characters-Stats)** | ![Rein](images/portraits/rein_full.gif) | [CH04](Restoration-of-Grado-EN-Ch04) | Thief | 3 | `CHARACTER_INNES` (Innes) | A streetwise Grado thief who knows every back alley and lock in town. |
| **[Elna](Restoration-of-Grado-EN-Characters-Stats)** | ![Elna](images/portraits/elna_full.gif) | [CH09](Restoration-of-Grado-EN-Ch09) | Cleric | 6 | `CHARACTER_MOULDER` (Moulder) | A devoted Grado field healer tending refugees beneath the white tents. |
| **[Falk](Restoration-of-Grado-EN-Characters-Stats)** | ![Falk](images/portraits/falk_full.gif) | [CH07](Restoration-of-Grado-EN-Ch07) | Wyvern Rider | 7 | `CHARACTER_KYLE` (Kyle) | A wyvern rider of Glen's old guard who answers only to Cormag. |
| **[Perrin](Restoration-of-Grado-EN-Characters-Stats)** | ![Perrin](images/portraits/perrin_full.gif) | [CH02](Restoration-of-Grado-EN-Ch02) | Cavalier | 3 | `CHARACTER_FORDE` (Forde) | A young cavalier of Grado's border. He seeks order without chains. |
| **[Vera](Restoration-of-Grado-EN-Characters-Stats)** | ![Vera](images/portraits/vera_full.gif) | [CH05](Restoration-of-Grado-EN-Ch05) | Mage | 3 | `CHARACTER_SYRENE` (Syrene) | A young Grado court mage salvaging records from the burning library. |
| **[Halric](Restoration-of-Grado-EN-Characters-Stats)** | ![Halric](images/portraits/halric_full.gif) | [CH08](Restoration-of-Grado-EN-Ch08) | Fighter | 5 | `CHARACTER_GARCIA` (Garcia) | A salt-road laborer who took up an axe to shield local convoys. |

## 4. What Remains Identical to Official FE8

Returning *Sacred Stones* veterans can rely on these core engine rules remaining unchanged:

- **Core Combat Formulas**: 2RN True Hit, `AS = Spd - max(0, Wt - Con)`, `+4 AS` doubling threshold, `×3` effectiveness, `×3` critical damage, and dynamic staff range `1–max(5, Mag/2)`.
- **Weapon Triangle & Trinity of Magic**: `±15% Hit / ±1 Atk` across Sword/Lance/Axe and Anima/Light/Dark.
- **Class Trees, Caps & Class Skills**: Branching promotions (`gPromoJidLut`), promotion stat gains, class stat caps, terrain bonuses, and class skills (Swordmaster/Berserker +15% Crit, Sniper Sure Shot, Wyvern Knight Pierce, General Great Shield, Assassin Silencer, Bishop Slayer, Summoner Summon, Thief/Rogue Steal & Pick, Dancer Dance, Mounted/Flier Canto) all follow stock FE8 tables.
- **Weapon & Item Stats**: Stock weapon stats, ranks, uses, prices, and effects come directly from `src/data/items.json` (only where and when items are obtained has been redesigned for Grado's 22-chapter economy).

---
*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
