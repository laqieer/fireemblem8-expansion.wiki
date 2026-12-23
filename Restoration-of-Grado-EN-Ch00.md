# Prologue: Funeral of an Empire

🌐 [简体中文](Restoration-of-Grado-ZH-Ch00) | **English** | [日本語](Restoration-of-Grado-JA-Ch00)

🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.1: A Recruit Returns](Restoration-of-Grado-EN-Ch01) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `16 × 12` (TileConfig 5) |
| **Prep Screen** | No |
| **Max Deployment** | 3 |
| **Victory Condition** | Defeat the captain |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-2 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_CONFRONT_THE_PAST` / `SONG_SHADOW_OF_THE_ENEMY` |

## Live Game Map (Annotated Units & Area Events)

![Prologue: Funeral of an Empire — Live Game Map (Annotated Units & Area Events)](images/maps/CH00.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(3, 3)–(5, 4)` (3×2) | Memorial Altar Omen Zone (records `GRADO_FLAG_CH00_OMEN`) |

### Player Starting / Deployment Positions (Blue P#)

| # | Character | Coords |
| --- | --- | --- |
| **`P1`** | Amelia | `(2, 5)` |
| **`P2`** | Duessel | `(2, 4)` |
| **`P3`** | Natasha | `(2, 6)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              111111
    0123456789012345
   +----------------+
 0 |############DD##|
 1 |############%%##|
 2 |#########......#|
 3 |##.#K#.###.o..o#|
 4 |##P....###.....#|
 5 |#.P.....##.o..B#|
 6 |#.P.....##.....#|
 7 |###...####.....#|
 8 |###...####.o..o#|
 9 |...............#|
10 |################|
11 |################|
   +----------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

Six months after the War of the Stones, Amelia, General Duessel, and Cleric Natasha escort the imperial funeral cortege for Emperor Vigarde and Prince Lyon when fanatical banner-guard raiders ambush the memorial chamber.

## Walkthrough & Tactical Strategy

1. You start with 3 fixed units and no Prep Screen (**1,500G** starting funds). Use **Duessel** as a classic Jagen—chip enemies with his **Steel Sword** so Lv.1 **Amelia** can safely claim kills with her Slim Lance and Javelin.
2. Protect the 3 Green funeral cortege NPCs on the west side. Losing a mourner never causes Game Over, but keeping the cortege intact awards an **Elixir** at chapter end (otherwise downgraded to a Vulnerary).
3. Step into the memorial altar area `(3..5, 3..4)` to trigger the Prologue omen scene.
4. Watch for the Turn 2 reinforcement warning: flanking reinforcements arrive on Enemy Phase Turns 3 and 4, and remaining enemies turn aggressive on Turn 4.
5. Weaken the Captain (Lv.6 Fighter) with Duessel, heal with **Natasha**, and let Amelia finish him to clear the Prologue.

> 💡 Duessel and Natasha are Core-4 veterans: if defeated, they permanently retire wounded and lock out future story paths—keep everyone healthy!
> 💡 Amelia carries the Supply convoy; adjacent allies can access it on any turn.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Amelia](Restoration-of-Grado-EN-Characters-Stats)** | Recruit | 1 | Slim Lance, Javelin, Vulnerary | Joins automatically at Prologue opening (Lord, Convoy carrier, Seizer) |
| **[Duessel](Restoration-of-Grado-EN-Characters-Stats)** | Great Knight | 8 | Steel Sword, Steel Axe, Silver Lance, Vulnerary | Joins automatically at Prologue opening (can also Seize in Ch.2 if active) |
| **[Natasha](Restoration-of-Grado-EN-Characters-Stats)** | Cleric | 1 | Heal | Joins automatically at Prologue opening |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(3..5, 3..4)` | Event Area | Records Prologue Omen (`GRADO_FLAG_CH00_OMEN`) | Any blue unit enters altar zone |
| `Clear` | Clear Reward | Elixir (cortege intact) or Vulnerary (cortege damaged) | Defeat Captain |

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Cortege | Civilian | 1 | `(1, 5)` | — |
| **`N2`** | Cortege | Civilian | 1 | `(1, 6)` | — |
| **`N3`** | Cortege | Civilian | 1 | `(3, 7)` | — |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Soldier | Fighter | 3 | `(12, 4)` | Iron Axe | — | Aggressive |
| **`E2`** | Soldier | Fighter | 3 | `(10, 3)` | Iron Axe | — | Aggressive |
| **`E3`** | Soldier | Fighter | 2 | `(13, 5)` | Hand Axe | — | Aggressive |
| **`E4`** | Soldier | Fighter | 4 | `(12, 6)` | Iron Axe | — | Aggressive |
| **`E5`** | Soldier | Myrmidon | 3 | `(13, 6)` | Iron Sword | — | Aggressive |
| **`E6`** | Soldier | Archer | 2 | `(13, 7)` | Iron Bow | — | Guard / Range |
| **`E7`** | Soldier | Fighter | 2 | `(13, 4)` | Iron Axe | — | Aggressive |
| **`E8`** | **[Boss] Captain** | Fighter | 6 | `(14, 5)` | Iron Axe, Hand Axe, Vulnerary | Yes | Guard / Range |

### Easy Mode Roster Differences

- Easy Mode roster: **7** units vs Normal/Hard baseline **8** units (`Easy -2 Lv`).

## Reinforcements & Turn Triggers

- **Turn 2 Player Phase**: Reinforcement warning.
- **Turn 3 Enemy Phase**: Wave 1 reinforcements (scaled for Easy / Normal / Hard).
- **Turn 4 Enemy Phase**: Wave 2 reinforcements (Normal / Hard) and remaining foes switch to aggressive AI.

### Detailed Reinforcement & Conditional Wave Unit Data

#### Turn 4 Enemy Phase — Wave 1 (Easy)

*Easy mode only (delayed to Turn 4)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Soldier | Fighter | 2 | `(12, 1)` | Iron Axe | — | Aggressive |

#### Turn 3 Enemy Phase — Wave 1 (Normal)

*Normal mode*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Soldier | Fighter | 2 | `(12, 1)` | Iron Axe | — | Aggressive |
| **`R2`** | Soldier | Fighter | 2 | `(13, 1)` | Iron Axe | — | Aggressive |

#### Turn 3 Enemy Phase — Wave 1 (Hard)

*Hard mode*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Soldier | Fighter | 2 | `(12, 1)` | Iron Axe | — | Aggressive |
| **`R2`** | Soldier | Fighter | 2 | `(13, 1)` | Iron Axe | — | Aggressive |
| **`R3`** | Soldier | Fighter | 2 | `(12, 2)` | Hand Axe | — | Aggressive |

#### Turn 4 Enemy Phase — Wave 2 (Normal)

*Normal mode (omitted on Easy)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R4`** | Soldier | Fighter | 2 | `(13, 9)` | Iron Axe | — | Aggressive |
| **`R5`** | Soldier | Archer | 3 | `(12, 9)` | Iron Bow | — | Aggressive |

#### Turn 4 Enemy Phase — Wave 2 (Hard)

*Hard mode*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R4`** | Soldier | Fighter | 2 | `(13, 9)` | Iron Axe | — | Aggressive |
| **`R5`** | Soldier | Archer | 3 | `(12, 9)` | Iron Bow | — | Aggressive |
| **`R6`** | Soldier | Myrmidon | 3 | `(11, 9)` | Iron Sword | — | Aggressive |


---
🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.1: A Recruit Returns](Restoration-of-Grado-EN-Ch01) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
