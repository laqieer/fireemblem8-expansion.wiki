# Ch.14: Amelia's Village

🌐 [简体中文](Restoration-of-Grado-ZH-Ch14) | **English** | [日本語](Restoration-of-Grado-JA-Ch14)

⬅️ [Previous Chapter: Ch.13: Wyverns No Longer Invade](Restoration-of-Grado-EN-Ch13) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.15: Rausten's Terms](Restoration-of-Grado-EN-Ch15) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `19 × 13` (TileConfig 2) |
| **Prep Screen** | Yes |
| **Max Deployment** | 10 |
| **Victory Condition** | Seize the manor gate |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+3 Lv` |
| **Player / Enemy BGM** | `SONG_DETERMINATION` / `SONG_FROM_THE_DARKNESS` |

## Live Game Map (Annotated Units & Area Events)

![Ch.14: Amelia's Village — Live Game Map (Annotated Units & Area Events)](images/maps/CH14.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(2, 6)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(3, 6)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(2, 5)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(3, 5)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(2, 7)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(3, 7)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(4, 6)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(4, 7)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(1, 6)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(1, 5)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              111111111
    0123456789012345678
   +-------------------+
 0 |==============#####|
 1 |#=============#...#|
 2 |#==tt.==.=====#C★.#|
 3 |=========.====#...#|
 4 |====.=========##.##|
 5 |=PPP=====.==####%##|
 6 |#PPPP=====.=###.=..|
 7 |#=PPP.====.=...====|
 8 |==.===============#|
 9 |#######===.=====.=#|
10 |=#V##A#==t=.===t==#|
11 |#===============..=|
12 |#=..==##==####=====|
   +-------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

Returning to Amelia's home village of Silva, you discover Count Lund's lackey Vosk occupying the manor with forged deeds. Save witness Elwin and the village rep to expose Lund's conspiracy!

## Walkthrough & Tactical Strategy

1. **Keep Elwin Alive (Crucial for Ch.18!)**: Rush forward to shield Green NPCs **Elwin** and the **Village Rep**. Keeping Elwin alive here unlocks rescuing him in Ch.18 to trap Count Lund!
2. Visit southwest village `(2, 10)` for **+800G** and to expose Count Lund's forgery (`GRADO_FLAG_CH14_LUND_EXPOSED`).
3. **Silver Armory `(5, 10)`**: Buy **Silver Swords/Lances/Axes, Killer Lances, Steel weapons, and Chest Keys** here—this is your prime mid-to-late weapon upgrade stop!
4. Open chest `(15, 2)` for an **Ocean Seal**, defeat Paladin Boss **Vosk** (Lv.8, 46 HP / 18 Str / 15 Spd / 15 Def), and **Seize `(16, 2)`** for **+1,700G**.
5. **Clear Choice (`CHOICE-VILLAGE`)**: Choose **Local Self-Rule**, **Direct Garrison**, or **Mediated Charter**.

> 💡 If you picked `SUPPRESS` in Ch.8, extra hostile units deploy here—protect Elwin aggressively on Turn 1.

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(2, 10)` | Village | +800G + exposes Lund's forgery | Visit `(2, 10)` |
| `(5, 10)` | Armory | Steel/Silver weapons, Killer Lance, Vulnerary, Chest Key (10 items) | Open all chapter |
| `(15, 2)` | Chest | Ocean Seal | Open chest |
| `(16, 2)` | Clear Reward | +1,700G | Seize with Amelia |

### Armory `(5, 10)`

| Item | Rank | Uses | Price |
| --- | --- | ---: | ---: |
| Steel Sword | D | 30 | 600G |
| Steel Lance | D | 30 | 480G |
| Steel Axe | E | 30 | 360G |
| Steel Bow | D | 30 | 720G |
| Killer Lance | C | 20 | 1,200G |
| Silver Sword | A | 20 | 1,500G |
| Silver Lance | A | 20 | 1,200G |
| Silver Axe | A | 20 | 1,000G |
| Vulnerary | - | 3 | 300G |
| Chest Key | - | 1 | 300G |

## Chapter Strategic Choices & Consequences

### Ch.14: Governance of Silva Village (`STATE-VILLAGE`)

| Option | Effects / Notes |
| --- | --- |
| **Local Self-Rule** | Grants village self-rule; unlocks Reva solo & Amelia×Reva (SUP-010) paired ending variants. |
| **Direct Garrison** | Establishes a direct regular garrison; unlocks Reva's garrison solo ending variant. |
| **Mediated Charter** | Establishes a mediated charter balancing local elders and central oversight. |

➡️ [Story Arc, Strategic Choices & All Endings](Restoration-of-Grado-EN-Choices-Endings)

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Elwin | Civilian | 1 | `(7, 8)` | — |
| **`N2`** | Elder | Civilian | 1 | `(9, 8)` | — |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Remnant | Cavalier | 15 | `(11, 5)` | Steel Lance | — | Aggressive |
| **`E2`** | Remnant | Swordmaster | 4 | `(13, 4)` | Killing Edge | — | Guard / Range |
| **`E3`** | **[Boss] Vosk** | Paladin | 8 | `(16, 2)` | Silver Lance, Steel Sword | Yes | Guard / Range |

## Reinforcements & Turn Triggers

- Strong garrison force (plus extra hostiles if Ch.8 was `SUPPRESS`).

### Detailed Reinforcement & Conditional Wave Unit Data

#### Opening Conditional Extra (Ch.8 `SUPPRESS`)

*Spawns if Ch.8 Salt Road choice was `SUPPRESS`*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Remnant | Myrmidon | 15 | `(14, 7)` | Steel Sword | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.13: Wyverns No Longer Invade](Restoration-of-Grado-EN-Ch13) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.15: Rausten's Terms](Restoration-of-Grado-EN-Ch15) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
