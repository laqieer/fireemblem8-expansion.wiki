# Ch.3: Wyverns Return

🌐 [简体中文](Restoration-of-Grado-ZH-Ch03) | **English** | [日本語](Restoration-of-Grado-JA-Ch03)

⬅️ [Previous Chapter: Ch.2: An Empire Without an Emperor](Restoration-of-Grado-EN-Ch02) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.4: Village in Ashes](Restoration-of-Grado-EN-Ch04) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `17 × 13` (TileConfig 1) |
| **Prep Screen** | Yes |
| **Max Deployment** | 7 |
| **Victory Condition** | Rout / Persuade |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-2 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_FOLLOW_ME` / `SONG_SHADOW_OF_THE_ENEMY` |

## Live Game Map (Annotated Units & Area Events)

![Ch.3: Wyverns Return — Live Game Map (Annotated Units & Area Events)](images/maps/CH03.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(8, 2)` | Camp Banner Tile (triggers banner omen & wavering-squad switch) |

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(8, 9)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(7, 10)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(8, 10)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(9, 10)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(7, 11)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(8, 11)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(9, 11)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111
    01234567890123456
   +-----------------+
 0 |MT.....+.......MM|
 1 |TT...TT.B.TT...TT|
 2 |...B....★....+...|
 3 |.................|
 4 |.................|
 5 |..tt.........tt..|
 6 |..t...........t..|
 7 |.................|
 8 |....t.......t....|
 9 |........R........|
10 |MMT....PPP....MMM|
11 |.MTM...PPP...MMMM|
12 |MTTMM.......^MMMM|
   +-----------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

On a sunset mountain plateau, the surviving Grado Wyvern Corps is split: Baldric urges fanatical resistance while returning rider Cormag tries to persuade wavering officer Kahn to stand down.

## Walkthrough & Tactical Strategy

1. **Cormag** (Lv.9 Wyvern Rider) joins automatically at chapter start, and **Knoll** is now deployable—his dark magic shreds low-Res wyverns!
2. **Key Persuasion**: Have **Cormag or Amelia** Talk to **Kahn** so the wavering wyvern squad stands down peacefully, slashing enemy pressure and recording preserved wyverns (`GRADO_FLAG_CH03_WYVERN_KEPT`).
3. Reva's bow deals **×3 flier effectiveness** against holdout wyverns; protect her with Odo and Duessel.
4. Baldric withdraws upon defeat for later chapters. Stepping on the banner at `(8, 2)` triggers the banner omen and faction-switch event (it does NOT clear the chapter)—**rout all remaining enemies** to win and earn **+1,500G**.

> 💡 If you chose `LOCAL` in Ch.2, expect one extra holdout wyvern—position Reva and Knoll accordingly.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Cormag](Restoration-of-Grado-EN-Characters-Stats)** | Wyvern Rider | 9 | Steel Lance, Vulnerary | Joins automatically at Ch.3 opening |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(8, 2)` | Banner Event | Triggers banner omen & wavering-faction switch event (does not clear chapter) | Step on `(8, 2)` with a blue unit |
| `Clear` | Clear Reward | +1,500G | Rout all remaining enemies |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Remnant | Wyvern Rider | 5 | `(5, 4)` | Iron Lance | — | Guard / Range |
| **`E2`** | Remnant | Wyvern Rider | 5 | `(12, 4)` | Iron Lance | — | Guard / Range |
| **`E3`** | **[Boss] Kahn** | Wyvern Rider | 6 | `(3, 2)` | Iron Lance, Vulnerary | Yes | Guard / Range |
| **`E4`** | Soldier | Wyvern Rider | 6 | `(6, 3)` | Iron Lance | — | Aggressive |
| **`E5`** | Soldier | Wyvern Rider | 6 | `(10, 3)` | Javelin | — | Aggressive |
| **`E6`** | Remnant | Archer | 6 | `(4, 4)` | Iron Bow | — | Guard / Range |
| **`E7`** | Remnant | Archer | 7 | `(11, 4)` | Steel Bow, Hand Axe | Yes | Guard / Range |
| **`E8`** | Soldier | Wyvern Rider | 7 | `(14, 2)` | Steel Lance | — | Aggressive |
| **`E9`** | **[Boss] Baldric** | Wyvern Rider | 8 | `(8, 1)` | Steel Lance | — | Guard / Range |

### Easy Mode Roster Differences

- Easy Mode roster: **7** units vs Normal/Hard baseline **9** units (`Easy -2 Lv`).

## Reinforcements & Turn Triggers

- **Turn 2 Player**: Warning.
- **Turns 3 / 5 / 7 Enemy**: Periodic plateau reinforcements.

### Detailed Reinforcement & Conditional Wave Unit Data

#### Opening Extra Holdout (Hard)

*Hard mode opening extra*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Soldier | Wyvern Rider | 7 | `(7, 1)` | Steel Lance | — | Aggressive |

#### Opening Conditional Holdout (Ch.2 `LOCAL`)

*Spawns if Ch.2 choice was `LOCAL`*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R2`** | Soldier | Wyvern Rider | 6 | `(13, 2)` | Iron Lance | — | Aggressive |

#### Turn 3 Enemy Phase — Plateau Wyvern Wave (Normal; while Baldric active)

*Easy & Normal (Easy stops after Turn 3)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R3`** | Soldier | Wyvern Rider | 5 | `(7, 0)` | Iron Lance | — | Aggressive |
| **`R4`** | Soldier | Wyvern Rider | 5 | `(8, 0)` | Iron Lance | — | Aggressive |

#### Turn 3 Enemy Phase — Plateau Wyvern & Archer Wave (Hard; while Baldric active)

*Hard mode while Baldric active*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R3`** | Soldier | Wyvern Rider | 5 | `(7, 0)` | Iron Lance | — | Aggressive |
| **`R4`** | Soldier | Wyvern Rider | 5 | `(8, 0)` | Iron Lance | — | Aggressive |
| **`R5`** | Remnant | Archer | 5 | `(6, 0)` | Iron Bow | — | Aggressive |

#### Turn 5 Enemy Phase — Plateau Wyvern Wave (Normal; while Baldric active)

*Normal mode (omitted on Easy)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R3`** | Soldier | Wyvern Rider | 6 | `(7, 0)` | Iron Lance | — | Aggressive |
| **`R4`** | Soldier | Wyvern Rider | 6 | `(8, 0)` | Iron Lance | — | Aggressive |

#### Turn 5 Enemy Phase — Plateau Wyvern & Archer Wave (Hard; while Baldric active)

*Hard mode while Baldric active*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R3`** | Soldier | Wyvern Rider | 7 | `(7, 0)` | Iron Lance | — | Aggressive |
| **`R4`** | Soldier | Wyvern Rider | 7 | `(8, 0)` | Iron Lance | — | Aggressive |
| **`R5`** | Remnant | Archer | 7 | `(6, 0)` | Iron Bow | — | Aggressive |

#### Turn 7 Enemy Phase — Plateau Wyvern Wave (Normal; while Baldric active)

*Normal mode (omitted on Easy)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R3`** | Soldier | Wyvern Rider | 7 | `(7, 0)` | Iron Lance | — | Aggressive |
| **`R4`** | Soldier | Wyvern Rider | 7 | `(8, 0)` | Iron Lance | — | Aggressive |

#### Turn 7 Enemy Phase — Plateau Wyvern & Archer Wave (Hard; while Baldric active)

*Hard mode while Baldric active*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R3`** | Soldier | Wyvern Rider | 9 | `(7, 0)` | Iron Lance | — | Aggressive |
| **`R4`** | Soldier | Wyvern Rider | 9 | `(8, 0)` | Iron Lance | — | Aggressive |
| **`R5`** | Remnant | Archer | 9 | `(6, 0)` | Iron Bow | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.2: An Empire Without an Emperor](Restoration-of-Grado-EN-Ch02) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.4: Village in Ashes](Restoration-of-Grado-EN-Ch04) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
