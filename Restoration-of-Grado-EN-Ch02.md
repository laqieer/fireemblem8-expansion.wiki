# Ch.2: An Empire Without an Emperor

🌐 [简体中文](Restoration-of-Grado-ZH-Ch02) | **English** | [日本語](Restoration-of-Grado-JA-Ch02)

⬅️ [Previous Chapter: Ch.1: A Recruit Returns](Restoration-of-Grado-EN-Ch01) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.3: Wyverns Return](Restoration-of-Grado-EN-Ch03) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `16 × 12` (TileConfig 5) |
| **Prep Screen** | Yes |
| **Max Deployment** | 7 |
| **Victory Condition** | Seize the dais |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-2 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_TRUTH_DESPAIR_AND_HOPE` / `SONG_SHADOW_OF_THE_ENEMY` |

## Live Game Map (Annotated Units & Area Events)

![Ch.2: An Empire Without an Emperor — Live Game Map (Annotated Units & Area Events)](images/maps/CH02.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(5, 10)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(4, 10)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(6, 10)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(7, 10)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(3, 10)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(8, 10)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(9, 10)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              111111
    0123456789012345
   +----------------+
 0 |########%%%#####|
 1 |########...###★#|
 2 |##...........B..|
 3 |##.#..#.#.......|
 4 |##.#..#R#...####|
 5 |##.#..#.#%%%#HC.|
 6 |##.#..#.#.......|
 7 |####R.###.......|
 8 |####..#####.....|
 9 |=#=#..#=########|
10 |=ARPPPPRPP######|
11 |================|
   +----------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

At the ruined Imperial Assembly Hall, Regent Roderich asserts authority and withdraws north, leaving Commander Drus to crush dissent. On Turn 2, you face the campaign's first major political mandate choice.

## Walkthrough & Tactical Strategy

1. You receive **+1,500G** at chapter start (and Reva joins automatically if missed in Ch.1).
2. **Recruit Odo & Perrin**: Have **Amelia or Duessel** Talk to Green Knight **Odo** `(7, 4)` and Cavalier **Perrin** `(4, 7)`. Odo carries a **Heavy Spear**—the perfect answer to Armor Knight boss Drus!
3. **Turn 2 Major Choice (`CHOICE-LEGITIMACY`)**:
  - **Regent's rule (`CENTRAL`)**: Wavering garrison immediately turns Green, Armory `(1, 10)` opens immediately, and reinforcements are lightest.
  - **Council rule (`COUNCIL`)**: Balanced default; Armory opens Turn 4.
  - **Local rule (`LOCAL`)**: Armory delayed to Turn 5 and adds an extra holdout wyvern in Ch.3.
4. Visit the Civic Hall at `(13, 5)` for **+500G**, buy a Chest Key at Armory `(1, 10)`, and open chest `(14, 5)` for an **Angelic Robe (+7 Max HP)**!
5. Break through Boss **Drus** (Lv.8 Armor Knight, 14 Def) using Odo's Heavy Spear, then **Seize `(14, 1)`** with **Amelia or active Duessel**. **Knoll** (Lv.9 Shaman) joins automatically upon clearing!

> 💡 Stock 1–2 Chest Keys and extra Iron/Steel weapons at Capital Armory `(1, 10)` once it unlocks.
> 💡 Roderich and his escort withdraw north during Turn 2's scene and are not meant to be fought here.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Knoll](Restoration-of-Grado-EN-Characters-Stats)** | Shaman | 9 | Flux, Vulnerary | Joins automatically upon clearing Ch.2 |
| **[Odo](Restoration-of-Grado-EN-Characters-Stats)** | Knight | 4 | Iron Lance, Heavy Spear, Vulnerary | Talk with **Amelia** or **Duessel** in Ch.2 (starts as Green NPC) |
| **[Perrin](Restoration-of-Grado-EN-Characters-Stats)** | Cavalier | 3 | Iron Sword, Iron Lance, Vulnerary | Talk with **Amelia** or **Duessel** in Ch.2 (starts as Green NPC) |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `Opening` | Stipend | +1,500G | Granted at chapter start |
| `(13, 5)` | Civic Hall | +500G | Visit with any unit |
| `(14, 5)` | Chest | Angelic Robe (+7 Max HP) | Open with Chest Key |
| `(1, 10)` | Armory | Capital Armory (10 items incl. Heavy Spear & Chest Key) | Opens Turn 2 (CENTRAL) / Turn 4 (COUNCIL) / Turn 5 (LOCAL) |

### Armory `(1, 10)`

| Item | Rank | Uses | Price |
| --- | --- | ---: | ---: |
| Iron Sword | E | 46 | 460G |
| Iron Lance | E | 45 | 360G |
| Iron Axe | E | 45 | 270G |
| Steel Sword | D | 30 | 600G |
| Steel Lance | D | 30 | 480G |
| Steel Axe | E | 30 | 360G |
| Heavy Spear | D | 16 | 1,200G |
| Vulnerary | - | 3 | 300G |
| Door Key | - | 1 | 50G |
| Chest Key | - | 1 | 300G |

## Chapter Strategic Choices & Consequences

### Ch.2: Interim Legitimacy Mandate (`STATE-LEGITIMACY`)

| Option | Effects / Notes |
| --- | --- |
| **Regent's rule** | Wavering garrison turns Green immediately; Capital Armory opens Turn 2; lightest reinforcements (no Wave 2). |
| **Council rule** | Default balanced path: Capital Armory opens Turn 4; standard reinforcement waves. |
| **Local rule** | Capital Armory delayed to Turn 5; spawns an extra holdout wyvern in Ch.3. |

➡️ [Story Arc, Strategic Choices & All Endings](Restoration-of-Grado-EN-Choices-Endings)

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Ingrid | Civilian | 1 | `(2, 10)` | — |
| **`N2`** | Odo | Knight | 4 | `(7, 4)` | Iron Lance, Heavy Spear, Vulnerary |
| **`N3`** | Perrin | Cavalier | 3 | `(4, 7)` | Iron Sword, Iron Lance, Vulnerary |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Soldier | Soldier | 5 | `(9, 4)` | Iron Lance | — | Guard / Range |
| **`E2`** | Soldier | Cavalier | 5 | `(9, 2)` | Iron Lance | — | Guard / Range |
| **`E3`** | Soldier | Fighter | 6 | `(10, 3)` | Hand Axe | — | Aggressive |
| **`E4`** | Soldier | Archer | 5 | `(5, 6)` | Iron Bow | — | Guard / Range |
| **`E5`** | Thief | Thief | 4 | `(10, 6)` | Iron Sword, Chest Key | Yes | Aggressive |
| **`E6`** | **[Boss] Drus** | Knight | 8 | `(14, 1)` | Vulnerary, Steel Lance | Yes | Guard / Range |

### Easy Mode Roster Differences

- Easy Mode roster: **5** units vs Normal/Hard baseline **6** units (`Easy -2 Lv`).

## Reinforcements & Turn Triggers

- **Turn 3 Enemy Phase**: Wave 1 (single-unit wave on `CENTRAL` or Easy; fuller waves on Normal/Hard).
- **Turns 4–5 Player Phase**: Wave 2 reinforcements spawn only on `LOCAL` (Easy: Turn 4 only; never on `COUNCIL`), alongside Armory unlock notices (`COUNCIL` Turn 4, `LOCAL` Turn 5).

### Detailed Reinforcement & Conditional Wave Unit Data

#### Turn 3 Enemy Phase — Wave 1 (`CENTRAL` or Easy)

*Light single-unit wave when `CENTRAL` chosen or on Easy*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Brigand | Brigand | 4 | `(14, 11)` | Iron Axe | — | Aggressive |

#### Turn 3 Enemy Phase — Wave 1 (Normal, `COUNCIL`/`LOCAL`)

*Normal mode with `COUNCIL` or `LOCAL`*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Brigand | Brigand | 4 | `(14, 11)` | Iron Axe | — | Aggressive |
| **`R2`** | Brigand | Brigand | 4 | `(13, 11)` | Iron Axe | — | Aggressive |

#### Turn 3 Enemy Phase — Wave 1 (Hard, `COUNCIL`/`LOCAL`)

*Hard mode with `COUNCIL` or `LOCAL`*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Brigand | Brigand | 4 | `(14, 11)` | Iron Axe | — | Aggressive |
| **`R2`** | Brigand | Brigand | 4 | `(13, 11)` | Iron Axe | — | Aggressive |
| **`R3`** | Brigand | Brigand | 4 | `(12, 11)` | Hand Axe | — | Aggressive |

#### Turns 4 / 5 Player Phase — Wave 2 (Normal, `LOCAL` only)

*Spawns only when `STATE-LEGITIMACY = LOCAL` (Easy: T4 only; never on `COUNCIL`)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R4`** | Brigand | Brigand | 4 | `(0, 10)` | Iron Axe | — | Aggressive |
| **`R5`** | Brigand | Brigand | 4 | `(0, 11)` | Iron Axe | — | Aggressive |

#### Turns 4 / 5 Player Phase — Wave 2 (Hard, `LOCAL` only)

*Hard mode only when `STATE-LEGITIMACY = LOCAL` (never on `COUNCIL`)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R4`** | Brigand | Brigand | 4 | `(0, 10)` | Iron Axe | — | Aggressive |
| **`R5`** | Brigand | Brigand | 4 | `(0, 11)` | Iron Axe | — | Aggressive |
| **`R6`** | Brigand | Brigand | 4 | `(1, 11)` | Hand Axe | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.1: A Recruit Returns](Restoration-of-Grado-EN-Ch01) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.3: Wyverns Return](Restoration-of-Grado-EN-Ch03) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
