# Fire Emblem: Restoration of Grado

*Complete Player Walkthrough & Game Data Wiki*

🌐 [简体中文](Restoration-of-Grado-ZH) | **English** | [日本語](Restoration-of-Grado-JA) · [Back to Framework Wiki Home](Home)

## Game Overview

| | |
| --- | --- |
| **Title** | **Fire Emblem: Restoration of Grado** (Example Campaign Project) |
| **Platform / Engine** | Game Boy Advance (built on `fireemblem8-expansion` modern `arm-none-eabi` GCC/AAPCS framework) |
| **Supported Languages** | **English (`en`)**, **Japanese (`ja`)**, and **Simplified Chinese (`zh-Hans`)** in a single 32 MiB trilingual ROM |
| **Campaign Length** | **22 Chapters** (Prologue + Ch.1–Ch.18 + Gaiden Ch.5x + Gaiden Ch.18x + Final Chapter) |
| **Playable Roster** | **26 Playable Units** (Core 5 + Original 8 + Returning 13), **44 Support Pairs / 132 C–B–A Conversations** |
| **Branching & Endings** | **10 Major Strategic Choices**, multi-outcome antagonist fates, **4 Parallel National Endings** + Solo/Paired Epilogues |
| **ROM Size / Save** | 32 MiB (`GRADO RESTOR`), dedicated Save Compatibility Epoch 256 |
| **Premise** | Set six months after *The Sacred Stones*, follow **Amelia**, **Duessel**, **Natasha**, **Knoll**, and **Cormag** as they rebuild a shattered Grado amid famine, rogue generals, diplomatic pressure from Renais and Rausten, and lingering echoes of the Demon King's war. |

## Key Differences from Original FE8 (Must-Read for Returning Players)

- **New Lord, Convoy & Seize Rules**: **Amelia** (Lv.1 Recruit with `CA_LORD`) replaces Eirika/Ephraim as sole Lord, carries the **Supply Convoy** (accessible by Amelia and adjacent allies), and seizes every gate/throne (active **Duessel** can also seize in Ch.2).
- **Defeat & Permadeath Warning (Critical for Vanilla FE8 Players!)**: ONLY the **4 Core Veterans (Duessel, Natasha, Knoll, Cormag)** retreat wounded (`STATE-RETREAT-*`, blocking future deployment and altering choices/endings). **L'Arachel**, **Rein** (Innes's slot), and all other 19 non-core allies suffer **TRUE PERMADEATH**!
- **Major Roster & Stat Rebalance**: Amelia is heavily buffed (`HP 16→20, Str 4→7, Spd 4→8, Lance E→D`, 335% growth total); Duessel joins in the Prologue as a classic Jagen (`Str 17→12, Spd 12→7`) with massive late-game growths (`Str 75%, Spd 85%`, 395% total). Eight brand-new original Grado allies replace non-returning FE8 slots, while returning allies like **Tana** (Lv.3 Falcon Knight, Lance A) and **L'Arachel** (Lv.3 Valkyrie, Staff/Light C) join pre-promoted.
- **Overhauled Supports, Branching Politics & 4 National Endings**: All vanilla supports are replaced by **44 reciprocal Grado pairs** with much faster turn rates (`9/19/29` and `4/10/16` turns) and 44 paired endings. Features **10 major political choices**, Ch.18 non-lethal Boss capture, 2 optional Gaidens (`CH-05X`, `CH-18X`), Ch.Final consequence waves (`FEAT-DREAM-READ`), and **4 parallel National Endings**—with no Eirika/Ephraim split or Tower/Ruins postgame grind.
- **Trilingual ROM & Isolated Save Epoch 256**: One 32 MiB ROM switches live between English, Japanese, and Simplified Chinese, using Save Epoch `256` (isolated from vanilla FE8 Epoch `2` `.sav` files).

➡️ **[Key Differences from Original FE8](Restoration-of-Grado-EN-Differences)**

## 22-Chapter Walkthrough Guide

### Act I: Ashes of Empire (Prologue – Ch.4)

| Chapter | Title | Objective | Map | Deploy | Recruits |
| --- | --- | --- | --- | ---: | --- |
| **CH00** | [Prologue: Funeral of an Empire](Restoration-of-Grado-EN-Ch00) | Defeat the captain | `16×12` | 3 | Amelia, Duessel, Natasha |
| **CH01** | [Ch.1: A Recruit Returns](Restoration-of-Grado-EN-Ch01) | Rout all foes | `17×12` | 6 | Reva |
| **CH02** | [Ch.2: An Empire Without an Emperor](Restoration-of-Grado-EN-Ch02) | Seize the dais | `16×12` | 7 | Knoll, Odo, Perrin |
| **CH03** | [Ch.3: Wyverns Return](Restoration-of-Grado-EN-Ch03) | Rout / Persuade | `17×13` | 7 | Cormag |
| **CH04** | [Ch.4: Village in Ashes](Restoration-of-Grado-EN-Ch04) | Escape west | `18×13` | 8 | Rein |

### Act II: Roads of Rebuilding (Ch.5 – Ch.8, incl. Ch.5x)

| Chapter | Title | Objective | Map | Deploy | Recruits |
| --- | --- | --- | --- | ---: | --- |
| **CH05** | [Ch.5: Lyon's Library](Restoration-of-Grado-EN-Ch05) | Seize archive | `17×12` | 9 | Vera |
| **CH05X** `Gaiden` | [Ch.5x: Unsent Letters](Restoration-of-Grado-EN-Ch05x) | Rout phantoms | `15×11` | 9 | — |
| **CH06** | [Ch.6: Renais Envoys](Restoration-of-Grado-EN-Ch06) | Reach station | `19×12` | 10 | Vanessa, Franz, Neimi, Colm |
| **CH07** | [Ch.7: Glen's Old Guard](Restoration-of-Grado-EN-Ch07) | Defeat Delvin | `17×13` | 10 | Falk |
| **CH08** | [Ch.8: Salt Road Revolt](Restoration-of-Grado-EN-Ch08) | Seize customs | `19×14` | 10 | Halric, Gerik, Tethys, Marisa |

### Act III: Crisis & Reckoning (Ch.9 – Ch.12)

| Chapter | Title | Objective | Map | Deploy | Recruits |
| --- | --- | --- | --- | ---: | --- |
| **CH09** | [Ch.9: The White Tents](Restoration-of-Grado-EN-Ch09) | Defend camp | `16×12` | 9 | Elna, Artur |
| **CH10** | [Ch.10: Whose Guilt](Restoration-of-Grado-EN-Ch10) | Protect trial | `17×12` | 9 | — |
| **CH11** | [Ch.11: Winter of Hunger](Restoration-of-Grado-EN-Ch11) | Escort grain | `20×13` | 10 | — |
| **CH12** | [Ch.12: Prince's Shadow](Restoration-of-Grado-EN-Ch12) | Defeat shadow | `18×13` | 10 | Saleh, Ewan |

### Act IV: Fissure & New Order (Ch.13 – Final, incl. Ch.18x)

| Chapter | Title | Objective | Map | Deploy | Recruits |
| --- | --- | --- | --- | ---: | --- |
| **CH13** | [Ch.13: Wyverns No Longer Invade](Restoration-of-Grado-EN-Ch13) | Defeat all foes | `18×13` | 10 | Tana |
| **CH14** | [Ch.14: Amelia's Village](Restoration-of-Grado-EN-Ch14) | Seize the manor gate | `19×13` | 10 | — |
| **CH15** | [Ch.15: Rausten's Terms](Restoration-of-Grado-EN-Ch15) | Escort envoy (8 turns) | `18×12` | 11 | L'Arachel, Dozla |
| **CH16** | [Ch.16: The Southern Fissure](Restoration-of-Grado-EN-Ch16) | Escape the fissure | `20×14` | 11 | — |
| **CH17** | [Ch.17: The Last of the Six](Restoration-of-Grado-EN-Ch17) | Defeat all phantoms | `20×14` | 11 | — |
| **CH18** | [Ch.18: The Regent's End](Restoration-of-Grado-EN-Ch18) | Defend the Hall (10t) | `20×14` | 12 | — |
| **CH18X** `Gaiden` | [Ch.18x: May Everyone Be Happy](Restoration-of-Grado-EN-Ch18x) | Gather all memories | `18×13` | 10 | — |
| **CHFINAL** | [Final: A New Grado](Restoration-of-Grado-EN-ChFinal) | Seal the Dream | `20×15` | 12 | — |

## Detailed Game Data

| Detailed Game Data | Story, Strategic Choices & Endings / Build, Languages & Player Guide |
| --- | --- |
| [Key Differences from Original FE8](Restoration-of-Grado-EN-Differences) | [All Shops, Chests & Village Rewards](Restoration-of-Grado-EN-Shops-Chests) |
| [Character Recruitment & Profiles](Restoration-of-Grado-EN-Characters-Recruitment) | [Supports, Affinity Bonuses & Conversations](Restoration-of-Grado-EN-Supports) |
| [Character Base Stats & Weapon Ranks](Restoration-of-Grado-EN-Characters-Stats) | [Combat Formulas, Terrain, Weapon Triangle & Skills](Restoration-of-Grado-EN-Mechanics) |
| [Growth Rates & Lv.20 Expected Stats](Restoration-of-Grado-EN-Characters-Growths) | [Story Arc, Strategic Choices & All Endings](Restoration-of-Grado-EN-Choices-Endings) |
| [Classes: Base Stats, Caps & Promotions](Restoration-of-Grado-EN-Classes) | [Bosses & Antagonists Encyclopedia](Restoration-of-Grado-EN-Bosses) |
| [Weapons, Staves & Items Database](Restoration-of-Grado-EN-Items) | [How to Build, Switch Languages & Play](Restoration-of-Grado-EN-Play-Guide) |

---
*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
