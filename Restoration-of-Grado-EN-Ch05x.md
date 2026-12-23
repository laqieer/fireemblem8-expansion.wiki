# Ch.5x: Unsent Letters

🌐 [简体中文](Restoration-of-Grado-ZH-Ch05x) | **English** | [日本語](Restoration-of-Grado-JA-Ch05x)

⬅️ [Previous Chapter: Ch.5: Lyon's Library](Restoration-of-Grado-EN-Ch05) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.6: Renais Envoys](Restoration-of-Grado-EN-Ch06) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `15 × 11` (TileConfig 3) |
| **Prep Screen** | Yes |
| **Max Deployment** | 9 |
| **Victory Condition** | Rout phantoms |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_CONFRONT_THE_PAST` / `SONG_TWISTED_SHADOWS_B` |

## Live Game Map (Annotated Units & Area Events)

![Ch.5x: Unsent Letters — Live Game Map (Annotated Units & Area Events)](images/maps/CH05X.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(11, 2)` | Lyon's Final Desk (Energy Ring + Lyon's Wish flag) |

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(2, 5)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(2, 6)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(1, 5)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(1, 6)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(3, 5)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(3, 6)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(2, 7)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(1, 7)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(3, 7)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              11111
    012345678901234
   +---------------+
 0 |###############|
 1 |###############|
 2 |#..C.#....BK..#|
 3 |#....#.o......#|
 4 |#.............#|
 5 |#PPP..........#|
 6 |#PPPo.........#|
 7 |#PPP.......o..#|
 8 |#......H......#|
 9 |#.........C...#|
10 |###############|
   +---------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

[Gaiden] Following clues inside Lyon's research box, the party enters a dark-echo-haunted royal study to recover Prince Lyon's unsent letters before the echoes consume them.

## Walkthrough & Tactical Strategy

1. Objective is **Rout all phantoms** with **no reinforcements**—take your time to grab every collectible before killing the last enemy!
2. Collect all 4 spots before routing:
  1. Chest `(3, 2)`: Letter A.
  2. House/desk `(7, 8)`: Letter B.
  3. Chest `(10, 9)`: **+1,000G**.
  4. Final Desk `(11, 2)`: step on tile for Lyon's final letter + **Energy Ring (+2 Str/Mag)**!
3. Boss **Echo** (Lv.9 Shaman, 10 Res) is vulnerable to physical attackers like Cormag, Duessel, and Amelia.

> 💡 Leave one enemy alive until you have stepped on `(11, 2)` for the Energy Ring and opened `(10, 9)` so you don't end the map early!

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(3, 2)` | Chest | Unsent Letter A (story flag) | Open chest |
| `(7, 8)` | Study Desk | Unsent Letter B (story flag) | Visit `(7, 8)` |
| `(10, 9)` | Chest | +1,000G | Open chest |
| `(11, 2)` | Final Desk | Energy Ring (+2 Str/Mag) + Lyon's Wish | Step on `(11, 2)` with any blue unit |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Monster | Shaman | 7 | `(5, 4)` | Flux | — | Aggressive |
| **`E2`** | Monster | Bonewalker | 7 | `(8, 5)` | Iron Sword | — | Aggressive |
| **`E3`** | Monster | Mogall | 8 | `(9, 7)` | Evil Eye | — | Aggressive |
| **`E4`** | **[Boss] Echo** | Shaman | 9 | `(10, 2)` | Flux, Shine | — | Guard / Range |

## Reinforcements & Turn Triggers

- No reinforcements in this chapter.

---
⬅️ [Previous Chapter: Ch.5: Lyon's Library](Restoration-of-Grado-EN-Ch05) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.6: Renais Envoys](Restoration-of-Grado-EN-Ch06) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
