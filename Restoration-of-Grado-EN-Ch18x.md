# Ch.18x: May Everyone Be Happy

🌐 [简体中文](Restoration-of-Grado-ZH-Ch18x) | **English** | [日本語](Restoration-of-Grado-JA-Ch18x)

⬅️ [Previous Chapter: Ch.18: The Regent's End](Restoration-of-Grado-EN-Ch18) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Final: A New Grado](Restoration-of-Grado-EN-ChFinal) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `18 × 13` (TileConfig 3) |
| **Prep Screen** | Yes |
| **Max Deployment** | 10 |
| **Victory Condition** | Gather all memories |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_CONFRONT_THE_PAST` / `SONG_ENVOY_FROM_THE_DARK` |

## Live Game Map (Annotated Units & Area Events)

![Ch.18x: May Everyone Be Happy — Live Game Map (Annotated Units & Area Events)](images/maps/CH18X.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(9, 2)` | Memory Tile 1 — Amelia Axis (1 of 5) |
| **`B`** | `(4, 3)` | Memory Tile 2 — Duessel Axis (2 of 5) |
| **`C`** | `(13, 3)` | Memory Tile 3 — Knoll Axis (3 of 5) |
| **`D`** | `(4, 9)` | Memory Tile 4 — Cormag Axis (4 of 5) |
| **`E`** | `(13, 9)` | Memory Tile 5 — Natasha Axis (5 of 5) |

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(9, 6)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(5, 4)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(12, 4)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(5, 8)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(12, 8)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(8, 6)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(10, 6)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(9, 7)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(7, 6)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(8, 5)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              11111111
    012345678901234567
   +------------------+
 0 |##################|
 1 |##################|
 2 |#....#...K..#....#|
 3 |#...o#......#o...#|
 4 |#....P......P....#|
 5 |#.......P........#|
 6 |#......PPPP......#|
 7 |#........P.......#|
 8 |#....P......P....#|
 9 |#...o........o...#|
10 |#.....#..C.#.....#|
11 |#.....#....#.....#|
12 |##################|
   +------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

[Gaiden] Before descending into the Southern Rift, the memories of Grado's five core heroes converge in the Memory Hall around Prince Lyon's quiet hope: 'May everyone be happy.'

## Walkthrough & Tactical Strategy

1. Objective: **Step on all 5 Memory Tiles within 9 turns** (collecting all 5 completes the chapter early; Turn 9 is the timed fallback exit).
2. **All 5 Memory Coordinates**: `(9, 2)`, `(4, 3)`, `(13, 3)`, `(4, 9)`, and `(13, 9)`. Split fliers, cavalry, and Tethys across the quadrants to clear cleanly in 5–6 turns.
3. **Loot Chest `(9, 10)` First**: Open `(9, 10)` for **Elixir + 1,500G** BEFORE stepping on the 5th memory tile!
4. Clearing Ch.18x unlocks **Amelia's special Ch.18x solo ending overlay** in the epilogue!

> 💡 Turn 6 gives a collapse warning—grab chest `(9, 10)` first, then trigger the 5th memory tile.

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(9, 10)` | Chest | Elixir + 1,500G | Open before the 5th memory tile |
| `5 Memory Tiles` | 5 Memory Axes | Records 5 core memories & unlocks Amelia Ch.18x ending overlay | Step on `(9,2),(4,3),(13,3),(4,9),(13,9)` |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Monster | Phantom | 10 | `(4, 3)` | Steel Axe | — | Aggressive |
| **`E2`** | Monster | Mogall | 11 | `(13, 3)` | Evil Eye | — | Aggressive |
| **`E3`** | Monster | Wight | 10 | `(4, 9)` | Steel Sword | — | Aggressive |
| **`E4`** | Monster | Gargoyle | 11 | `(13, 9)` | Steel Lance | — | Aggressive |
| **`E5`** | Monster | Phantom | 12 | `(9, 2)` | Killer Axe | — | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 6 Player**: Collapse warning.
- **Turn 9 Player**: Timed fallback exit.

---
⬅️ [Previous Chapter: Ch.18: The Regent's End](Restoration-of-Grado-EN-Ch18) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Final: A New Grado](Restoration-of-Grado-EN-ChFinal) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
