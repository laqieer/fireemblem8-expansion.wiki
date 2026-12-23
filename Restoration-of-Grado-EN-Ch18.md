# Ch.18: The Regent's End

🌐 [简体中文](Restoration-of-Grado-ZH-Ch18) | **English** | [日本語](Restoration-of-Grado-JA-Ch18)

⬅️ [Previous Chapter: Ch.17: The Last of the Six](Restoration-of-Grado-EN-Ch17) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.18x: May Everyone Be Happy](Restoration-of-Grado-EN-Ch18x) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `20 × 14` (TileConfig 3) |
| **Prep Screen** | Yes |
| **Max Deployment** | 12 |
| **Victory Condition** | Defend the Hall (10t) |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+3 Lv` |
| **Player / Enemy BGM** | `SONG_TRUTH_DESPAIR_AND_HOPE` / `SONG_TWISTED_SHADOWS_A` |

## Live Game Map (Annotated Units & Area Events)

![Ch.18: The Regent's End — Live Game Map (Annotated Units & Area Events)](images/maps/CH18.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(17, 10)–(18, 12)` (2×3) | Count Lund Escape Zone (Turn 5+ exit unless Elwin was freed) |

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(9, 4)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(10, 4)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(8, 4)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(11, 4)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(9, 5)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(10, 5)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(8, 5)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(11, 5)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(9, 3)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(7, 4)` |
| **`P11`** | Deployment Slot 11 (Prep Screen) | `(8, 3)` |
| **`P12`** | Deployment Slot 12 (Prep Screen) | `(10, 3)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111111
    01234567890123456789
   +--------------------+
 0 |####################|
 1 |####################|
 2 |#..#......K.....#..#|
 3 |#..#.o..PPP...o.#..#|
 4 |#......PPPPP.......#|
 5 |#....RR.PPPP.RR....#|
 6 |#..................#|
 7 |#....o........o....#|
 8 |#..................#|
 9 |#..................#|
10 |#.........B.....V..#|
11 |#..............B...#|
12 |#..................#|
13 |####################|
   +--------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

As the Constitutional Convention opens, Regent Roderich and Count Lund launch a desperate coup. Defend the four delegates, resolve Roderich and Lund's fates, and cast the historic vote that defines New Grado's national ending!

## Walkthrough & Tactical Strategy

1. Objective: **Defend the Hall for 10 turns** (or **Rout**). Shield the **4 Green delegates** on the flanks (delegate survival determines Smooth / Mixed / Conflict transition tone).
2. **Non-Lethal Capture of Roderich (Recommended!)**: Move **Amelia or Duessel** next to **Roderich** (Lv.15 General, Silver Lance + Tomahawk) and choose **Talk** to **capture** him peacefully! Capturing him removes him cleanly AND **prevents the Ch.Final Martyr Paladin spawn** triggered by killing him.
3. **Trap Count Lund (if Elwin survived Ch.14)**: Visit the southeast holding room `(16, 10)` **before Turn 5** to free **Elwin**. His testimony seals the hall exits so Lund's Turn 5+ escape fails (`ABANDONED`)! Otherwise, defeat Lund before he exits `(17..18, 10..12)`.
4. Clear awards **+2,000G** and opens the **4-Way National Direction Vote (`STATE-DIRECTION`)**: **Central Republic**, **Federated Autonomy**, **Treaty Protectorate**, or **Civic Reckoning**. Advances to **Ch.18x** if unlocked in Ch.17, else **Ch.Final**!

> 💡 Keep a separate save slot at Ch.18 Prep so you can easily experience all 4 National Endings afterward!

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(16, 10)` | Holding Room | Free Elwin → traps Lund on Turn 5+ escape | Elwin survived Ch.14 & visit `(16, 10)` |
| `Talk Roderich` | Non-Lethal Capture | Captures Roderich & avoids Ch.Final Martyr wave | Amelia or Duessel talks to Roderich |
| `Clear` | Clear Reward | +2,000G + 4-Way National Direction Vote | Defend 10 turns or rout coup forces |

## Chapter Strategic Choices & Consequences

### Ch.18: New Grado Constitutional Direction (Selects the 4 National Endings!) (`STATE-DIRECTION`)

| Option | Effects / Notes |
| --- | --- |
| **Central Republic** | Selects the **Central Republic** National Ending; unlocks Odo & Perrin Central solo variants. |
| **Federated Autonomy** | Selects the **Federated Autonomy** National Ending; unlocks Perrin Autonomy solo variant. |
| **Treaty Protectorate** | Selects the **Treaty Protectorate** National Ending; unlocks Natasha & Cormag×Tana (SUP-019) Foreign variants. |
| **Civic Reckoning** | Selects the **Civic Reckoning** National Ending; unlocks Odo Reckoning solo variant. |

➡️ [Story Arc, Strategic Choices & All Endings](Restoration-of-Grado-EN-Choices-Endings)

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Villager | Civilian | 1 | `(5, 5)` | — |
| **`N2`** | Villager | Civilian | 1 | `(6, 5)` | — |
| **`N3`** | Villager | Civilian | 1 | `(13, 5)` | — |
| **`N4`** | Villager | Civilian | 1 | `(14, 5)` | — |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Soldier | Paladin | 11 | `(6, 10)` | Silver Lance | — | Aggressive |
| **`E2`** | Soldier | Hero | 11 | `(13, 10)` | Silver Sword | — | Aggressive |
| **`E3`** | **[Boss] Lund** | Sage | 10 | `(15, 11)` | Elfire | — | Guard / Range |
| **`E4`** | **[Boss] Roderich** | General | 15 | `(10, 10)` | Silver Lance, Tomahawk | Yes | Aggressive |

## Reinforcements & Turn Triggers

- **Turns 5–10 Enemy**: Count Lund attempts to flee toward `(17..18, 10..12)` (intercepted if Elwin was freed).
- **Turn 10 Player**: Defense clear and 4-way constitutional vote.

---
⬅️ [Previous Chapter: Ch.17: The Last of the Six](Restoration-of-Grado-EN-Ch17) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.18x: May Everyone Be Happy](Restoration-of-Grado-EN-Ch18x) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
