# Ch.12: Prince's Shadow

🌐 [简体中文](Restoration-of-Grado-ZH-Ch12) | **English** | [日本語](Restoration-of-Grado-JA-Ch12)

⬅️ [Previous Chapter: Ch.11: Winter of Hunger](Restoration-of-Grado-EN-Ch11) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.13: Wyverns No Longer Invade](Restoration-of-Grado-EN-Ch13) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `18 × 13` (TileConfig 3) |
| **Prep Screen** | Yes |
| **Max Deployment** | 10 |
| **Victory Condition** | Defeat shadow |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+3 Lv` |
| **Player / Enemy BGM** | `SONG_CONFRONT_THE_PAST` / `SONG_ENVOY_FROM_THE_DARK` |

## Live Game Map (Annotated Units & Area Events)

![Ch.12: Prince's Shadow — Live Game Map (Annotated Units & Area Events)](images/maps/CH12.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(8, 10)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(9, 10)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(7, 11)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(8, 11)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(9, 11)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(10, 11)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(6, 10)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(11, 10)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(8, 9)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(7, 9)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              11111111
    012345678901234567
   +------------------+
 0 |##################|
 1 |##################|
 2 |#.C.#....B...#.C.#|
 3 |#...#........#...#|
 4 |#...#........#...#|
 5 |#................#|
 6 |#................#|
 7 |#.....o....o.....#|
 8 |#...#........#...#|
 9 |#...#..PP....#...#|
10 |#...#.PRPPRP...C.#|
11 |#......PPPP......#|
12 |##################|
   +------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

Deep inside a dark sanctum, a false resurrection calling itself the 'Prince's Shadow' summons shades to lure broken citizens. Sage Saleh and his pupil Ewan join to shatter the illusion.

## Walkthrough & Tactical Strategy

1. **Saleh** (Lv.2 Sage) and **Ewan** (Lv.5 Pupil Tier 1) join automatically at chapter opening!
2. **Loot ALL 3 Chests Before Killing the Boss** (defeating Shadow ends the map immediately!):
  - `(2, 2)`: **Elysian Whip** (promotes Vanessa, Cormag, or Falk!)
  - `(15, 2)`: **Master Seal**
  - `(15, 10)`: **+1,500G**
3. Contain summoned shades on Enemy Turns 3 and 6 using Saleh's Divine tome and promoted Bishops.
4. Boss **Shadow** (Lv.8 Necromancer, 46 HP / 18 Mag / 17 Res, Nosferatu) heals on counterattacks—burst him down in one Player Phase with high-Str physical units to clear (**+1,000G**).

> 💡 Send Colm and Rein up opposite wings so all 3 chests are looted by Turn 6.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Saleh](Restoration-of-Grado-EN-Characters-Stats)** | Sage | 2 | Elfire, Divine, Mend | Joins automatically at Ch.12 opening alongside Ewan |
| **[Ewan](Restoration-of-Grado-EN-Characters-Stats)** | Pupil | 5 | Fire, Vulnerary | Joins automatically at Ch.12 opening as Lv.5 Pupil (Tier 1) alongside Saleh |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(2, 2)` | Chest | Elysian Whip | Open before killing boss |
| `(15, 2)` | Chest | **Master Seal** | Open chest |
| `(15, 10)` | Chest | +1,500G | Open chest |
| `Clear` | Clear Reward | +1,000G | Defeat Shadow |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Monster | Mogall | 12 | `(6, 5)` | Evil Eye | — | Aggressive |
| **`E2`** | Monster | Bonewalker | 12 | `(12, 5)` | Steel Sword | — | Aggressive |
| **`E3`** | **[Boss] Shadow** | Necromancer | 8 | `(9, 2)` | Nosferatu, Flux | Yes | Guard / Range |

## Reinforcements & Turn Triggers

- **Turns 3 & 6 Enemy Phase**: Summoned shade reinforcements while Boss Shadow is alive (Turn 6 wave is suppressed if Ch.10 `STATE-TRUTH = FULL`).

### Detailed Reinforcement & Conditional Wave Unit Data

#### Turns 3 & 6 Enemy Phase — Summoned Shade Wave (Boss alive; T6 skipped if `TRUTH = FULL`)

*Requires Boss Shadow alive; Turn 6 wave is suppressed if Ch.10 choice was `STATE-TRUTH = FULL`*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Monster | Phantom | 11 | `(8, 3)` | Iron Axe | — | Aggressive |
| **`R2`** | Monster | Phantom | 11 | `(10, 3)` | Iron Axe | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.11: Winter of Hunger](Restoration-of-Grado-EN-Ch11) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.13: Wyverns No Longer Invade](Restoration-of-Grado-EN-Ch13) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
