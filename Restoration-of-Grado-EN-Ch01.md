# Ch.1: A Recruit Returns

🌐 [简体中文](Restoration-of-Grado-ZH-Ch01) | **English** | [日本語](Restoration-of-Grado-JA-Ch01)

⬅️ [Previous Chapter: Prologue: Funeral of an Empire](Restoration-of-Grado-EN-Ch00) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.2: An Empire Without an Emperor](Restoration-of-Grado-EN-Ch02) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `17 × 12` (TileConfig 1) |
| **Prep Screen** | Yes |
| **Max Deployment** | 6 |
| **Victory Condition** | Rout all foes |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-2 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_DETERMINATION` / `SONG_SHADOW_OF_THE_ENEMY` |

## Live Game Map (Annotated Units & Area Events)

![Ch.1: A Recruit Returns — Live Game Map (Annotated Units & Area Events)](images/maps/CH01.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(2, 2)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(2, 3)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(2, 4)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(1, 2)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(1, 3)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(1, 4)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111
    01234567890123456
   +-----------------+
 0 |M^^...........^MM|
 1 |XX^....tt..tt...M|
 2 |.PP.###..........|
 3 |.PP.###t..t.....+|
 4 |.PP.#V#........B.|
 5 |t.......H.###....|
 6 |t....t.t..###....|
 7 |..........#V#....|
 8 |.................|
 9 |.....tt..tt.....M|
10 |^MM....t......TMM|
11 |^MM...........TMM|
   +-----------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

En route to the capital, Amelia's small band clears brigands, imperial deserters, and stray monsters threatening roadside villages, reuniting with her childhood friend Reva.

## Walkthrough & Tactical Strategy

1. Prep Screen unlocks here. Brigands head straight for the villages—push forward quickly to secure both.
2. Visit the northwest village `(5, 4)` with any unit for **1,000G**, and the central house `(8, 5)` for a **Javelin**.
3. **Key Recruitment**: Send **Amelia** specifically to visit the southeast village `(11, 7)` to collect **500G** AND recruit **Reva** (Lv.2 Archer) immediately! (If missed, Reva still auto-joins at Ch.2 start.)
4. Prepare for reinforcements on Enemy Phase Turns 3 and 4 (Wave 2 skipped on Easy). Boss **Garr** (Lv.7 Brigand) charges on Turn 5—use forests and Reva's bow chip to rout the map safely.

> 💡 Combine Amelia's new Javelin with Reva's Iron Bow for safe 2-range chip XP.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Reva](Restoration-of-Grado-EN-Characters-Stats)** | Archer | 2 | Iron Bow, Vulnerary | Have **Amelia** visit the southeast village `(11, 7)` in Ch.1 (fallback auto-join at Ch.2 start if missed) |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(5, 4)` | Village | 1,000G | Visit with any unit |
| `(11, 7)` | Village | 500G + Recruit **Reva** (when visited by Amelia) | Visit with Amelia to recruit Reva |
| `(8, 5)` | House | Javelin | Visit with any unit |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Brigand | Brigand | 5 | `(7, 4)` | Iron Axe | — | Aggressive |
| **`E2`** | Brigand | Brigand | 4 | `(15, 7)` | Hand Axe | — | Aggressive |
| **`E3`** | Remnant | Mercenary | 5 | `(14, 3)` | Iron Sword | Yes | Aggressive |
| **`E4`** | Remnant | Myrmidon | 4 | `(14, 4)` | Iron Sword | — | Aggressive |
| **`E5`** | Brigand | Brigand | 4 | `(14, 5)` | Iron Axe | — | Guard / Range |
| **`E6`** | Remnant | Fighter | 3 | `(13, 5)` | Hand Axe | — | Aggressive |
| **`E7`** | Monster | Revenant | 3 | `(13, 9)` | Rotten Claw | — | Aggressive |
| **`E8`** | Monster | Revenant | 4 | `(3, 9)` | Rotten Claw | — | Aggressive |
| **`E9`** | **[Boss] Garr** | Brigand | 7 | `(15, 4)` | Steel Axe, Hand Axe, Vulnerary | Yes | Guard / Range |

### Easy Mode Roster Differences

- Easy Mode roster: **8** units vs Normal/Hard baseline **9** units (`Easy -2 Lv`).

## Reinforcements & Turn Triggers

- **Turn 2 Player Phase**: Warning.
- **Turn 3 Enemy Phase**: Wave 1 reinforcements (Easy/Normal/Hard scaled).
- **Turn 4 Enemy Phase**: Wave 2 reinforcements (Normal/Hard).
- **Turn 5 Enemy Phase**: Boss Garr switches to aggressive movement.

### Detailed Reinforcement & Conditional Wave Unit Data

#### Opening Extra Enemy (Hard)

*Hard mode opening extra*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Brigand | Brigand | 5 | `(12, 3)` | Iron Axe | — | Aggressive |

#### Turn 4 Enemy Phase — Wave 1 (Easy)

*Easy mode only (delayed to Turn 4)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R2`** | Brigand | Brigand | 3 | `(16, 3)` | Iron Axe | — | Aggressive |

#### Turn 3 Enemy Phase — Wave 1 (Normal)

*Normal mode*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R2`** | Brigand | Brigand | 4 | `(16, 3)` | Iron Axe | — | Aggressive |
| **`R3`** | Brigand | Brigand | 4 | `(15, 3)` | Iron Axe | — | Aggressive |

#### Turn 3 Enemy Phase — Wave 1 (Hard)

*Hard mode*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R2`** | Brigand | Brigand | 5 | `(16, 3)` | Iron Axe | — | Aggressive |
| **`R3`** | Brigand | Brigand | 5 | `(15, 3)` | Hand Axe | — | Aggressive |
| **`R4`** | Brigand | Brigand | 5 | `(15, 2)` | Iron Axe | — | Aggressive |

#### Turn 4 Enemy Phase — Wave 2 (Normal)

*Normal mode (omitted on Easy)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R5`** | Monster | Revenant | 3 | `(13, 10)` | Rotten Claw | — | Aggressive |
| **`R6`** | Monster | Revenant | 3 | `(12, 10)` | Rotten Claw | — | Aggressive |

#### Turn 4 Enemy Phase — Wave 2 (Hard)

*Hard mode*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R5`** | Monster | Revenant | 4 | `(13, 10)` | Rotten Claw | — | Aggressive |
| **`R6`** | Monster | Revenant | 4 | `(12, 10)` | Rotten Claw | — | Aggressive |
| **`R7`** | Monster | Mogall | 4 | `(11, 10)` | Evil Eye | — | Aggressive |


---
⬅️ [Previous Chapter: Prologue: Funeral of an Empire](Restoration-of-Grado-EN-Ch00) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.2: An Empire Without an Emperor](Restoration-of-Grado-EN-Ch02) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
