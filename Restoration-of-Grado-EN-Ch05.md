# Ch.5: Lyon's Library

🌐 [简体中文](Restoration-of-Grado-ZH-Ch05) | **English** | [日本語](Restoration-of-Grado-JA-Ch05)

⬅️ [Previous Chapter: Ch.4: Village in Ashes](Restoration-of-Grado-EN-Ch04) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.5x: Unsent Letters](Restoration-of-Grado-EN-Ch05x) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `17 × 12` (TileConfig 3) |
| **Prep Screen** | Yes |
| **Max Deployment** | 9 |
| **Victory Condition** | Seize archive |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_SHADOWS_APPROACH` / `SONG_ASSAULT` |

## Live Game Map (Annotated Units & Area Events)

![Ch.5: Lyon's Library — Live Game Map (Annotated Units & Area Events)](images/maps/CH05.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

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
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(3, 7)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(1, 7)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111
    01234567890123456
   +-----------------+
 0 |#################|
 1 |##....######.C###|
 2 |#..V.R#.C..#..###|
 3 |#.....#....#..###|
 4 |#........o.#..###|
 5 |#PPPo.........B★.|
 6 |#PPP.............|
 7 |#PPPo.#..o.#.o..#|
 8 |#.....#....#....#|
 9 |#.....#....#....#|
10 |#.....#....#.C..#|
11 |#################|
   +-----------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

Arsonist captain Corbin moves to torch Prince Lyon's royal library and imperial records. Race through the archive halls, recruit young mage Vera, and salvage Lyon's locked research box.

## Walkthrough & Tactical Strategy

1. **GAIDEN UNLOCK — DO NOT MISS!** Open **Lyon's Research Box chest at `(8, 2)`** (using Rein's Lockpick or a Chest Key) before seizing! This sets `GRADO_FLAG_CH05X_OPEN = 1` and unlocks **Ch.5x: Unsent Letters**.
2. **Recruit Vera**: Talk to Green Mage **Vera** `(5, 2)` with any unit (she also auto-joins at clear if she survives uncontacted).
3. Loot all other archive rewards: visit Steward's Office `(3, 2)` for **+1,000G**, open chest `(13, 1)` for **Elfire**, and open chest `(13, 10)` for **+1,500G**.
4. Contain arsonist reinforcements on Turns 4–6, defeat fast Boss **Corbin** (Lv.10 Mercenary, 13 Spd) using lance/magic advantage, and **Seize `(15, 5)`** with Amelia.

> 💡 Deploy Rein with a Lockpick so he can sweep `(8, 2)`, `(13, 1)`, and `(13, 10)` without spending gold on keys.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Vera](Restoration-of-Grado-EN-Characters-Stats)** | Mage | 3 | Fire, Vulnerary | Talk with **any player unit** in Ch.5 (or survives as Green NPC to auto-join at clear) |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(8, 2)` | Chest (Gaiden Key) | Lyon's Research Box → **Unlocks Ch.5x Gaiden** | Open before seizing |
| `(3, 2)` | Steward Office | +1,000G (Treasury archive) | Visit `(3, 2)` |
| `(13, 1)` | Chest | Elfire | Open chest |
| `(13, 10)` | Chest | +1,500G | Open chest |

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Vera | Mage | 3 | `(5, 2)` | Fire, Vulnerary |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Bandit | Soldier | 6 | `(4, 4)` | Iron Lance | — | Guard / Range |
| **`E2`** | Bandit | Fighter | 7 | `(8, 5)` | Iron Axe | — | Aggressive |
| **`E3`** | Bandit | Mercenary | 7 | `(10, 6)` | Iron Sword | — | Aggressive |
| **`E4`** | Bandit | Archer | 7 | `(12, 4)` | Iron Bow | — | Guard / Range |
| **`E5`** | Bandit | Mage | 8 | `(13, 8)` | Fire | — | Aggressive |
| **`E6`** | **[Boss] Corbin** | Mercenary | 10 | `(14, 5)` | Steel Sword, Iron Sword | — | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 3 Player**: Warning.
- **Turns 4 / 5 / 6 Enemy**: Arsonist reinforcement waves.

### Detailed Reinforcement & Conditional Wave Unit Data

#### Turn 4 (Normal/Hard), Turn 5 (Easy), Turn 6 (Hard) Enemy Phase — Arsonist Wave

*Easy: T5 only; Normal: T4; Hard: T4 & T6*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Bandit | Fighter | 7 | `(14, 9)` | Iron Axe | — | Aggressive |
| **`R2`** | Bandit | Mercenary | 7 | `(15, 8)` | Iron Sword | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.4: Village in Ashes](Restoration-of-Grado-EN-Ch04) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.5x: Unsent Letters](Restoration-of-Grado-EN-Ch05x) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
