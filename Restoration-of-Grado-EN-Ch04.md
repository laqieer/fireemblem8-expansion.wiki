# Ch.4: Village in Ashes

🌐 [简体中文](Restoration-of-Grado-ZH-Ch04) | **English** | [日本語](Restoration-of-Grado-JA-Ch04)

⬅️ [Previous Chapter: Ch.3: Wyverns Return](Restoration-of-Grado-EN-Ch03) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.5: Lyon's Library](Restoration-of-Grado-EN-Ch05) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `18 × 13` (TileConfig 1) |
| **Prep Screen** | Yes |
| **Max Deployment** | 8 |
| **Victory Condition** | Escape west |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-2 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_SHADOWS_APPROACH` / `SONG_TWISTED_SHADOWS_B` |

## Live Game Map (Annotated Units & Area Events)

![Ch.4: Village in Ashes — Live Game Map (Annotated Units & Area Events)](images/maps/CH04.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(0, 3)–(0, 5)` (1×3) | West Escape Zone (evacuate civilians & all player units) |

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(2, 4)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(3, 4)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(2, 5)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(3, 5)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(2, 6)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(3, 6)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(2, 7)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(3, 7)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              11111111
    012345678901234567
   +------------------+
 0 |MM..............MM|
 1 |^..tt.+..B..tt..MM|
 2 |..................|
 3 |=.......###...C...|
 4 |★.PP...R###R......|
 5 |=.PP....#V#.......|
 6 |..PP...t....R.....|
 7 |..PPt.t...t.......|
 8 |........R..t.R....|
 9 |...t...........t..|
10 |.....H.t..t..tt...|
11 |.M................|
12 |MM...............M|
   +------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

An ash-choked village is caught between brigand boss Hagen and chasm monsters. You must escort four trapped civilians west, recruit thief Rein, grab the loot, and evacuate your entire squad.

## Walkthrough & Tactical Strategy

1. **Escape Rules**: Move all player units onto the west exit tiles `(0, 3..5)`. When the final player unit exits, the chapter ends—make sure all loot and civilians are secured first!
2. **Save 4 Civilians**: Green civilians flee west on their own, and Rescue-carrying a civilian onto `(0, 3..5)` ALSO counts immediately! Evacuating **3+ civilians** awards an **Elixir** (1–2 awards a Vulnerary).
3. **Recruit Rein**: Talk to Green Thief **Rein** `(13, 8)` with any unit. He carries a Lockpick—send him north to chest `(14, 3)` for another **Lockpick + 800G**!
4. Visit village `(9, 5)` for **+1,000G** and house `(5, 10)` for **+200G**. Hagen and chasm monsters surge starting Turn 3, so screen the rear with Duessel and Cormag.

> 💡 Cormag, Perrin, and Duessel can Rescue slow civilians and ferry them straight to `(0, 3..5)` for an easy 4/4 evacuation.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Rein](Restoration-of-Grado-EN-Characters-Stats)** | Thief | 3 | Iron Sword, Lockpick | Talk with **any player unit** in Ch.4 (starts as Green NPC) |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(9, 5)` | Village | +1,000G | Visit with any unit |
| `(5, 10)` | House | +200G | Visit with any unit |
| `(14, 3)` | Chest | Lockpick + 800G | Rein Lockpick or Chest Key |
| `(0, 3..5)` | Evacuation Tier | 3+ saved: Elixir / 1–2 saved: Vulnerary | Evacuate all player units west |

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Villager | Civilian | 1 | `(7, 4)` | — |
| **`N2`** | Villager | Civilian | 1 | `(11, 4)` | — |
| **`N3`** | Villager | Civilian | 1 | `(12, 6)` | — |
| **`N4`** | Villager | Civilian | 1 | `(8, 8)` | — |
| **`N5`** | Rein | Thief | 3 | `(13, 8)` | Iron Sword, Lockpick |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Remnant | Fighter | 6 | `(8, 2)` | Iron Axe | — | Aggressive |
| **`E2`** | Remnant | Mercenary | 6 | `(10, 2)` | Iron Sword, Vulnerary | Yes | Aggressive |
| **`E3`** | Remnant | Soldier | 5 | `(8, 1)` | Iron Lance | — | Guard / Range |
| **`E4`** | Monster | Revenant | 5 | `(16, 4)` | Rotten Claw | — | Aggressive |
| **`E5`** | Monster | Revenant | 6 | `(15, 6)` | Rotten Claw | — | Aggressive |
| **`E6`** | Monster | Bael | 6 | `(16, 8)` | Sharp Claw | — | Aggressive |
| **`E7`** | Monster | Mogall | 5 | `(14, 5)` | Evil Eye | — | Aggressive |
| **`E8`** | Remnant | Archer | 6 | `(10, 1)` | Iron Bow | — | Guard / Range |
| **`E9`** | **[Boss] Hagen** | Fighter | 9 | `(9, 1)` | Steel Axe, Hand Axe, Vulnerary | Yes | Guard / Range |

### Easy Mode Roster Differences

- Easy Mode roster: **8** units vs Normal/Hard baseline **9** units (`Easy -2 Lv`).

## Reinforcements & Turn Triggers

- **Turn 2 Player**: Warning.
- **Turns 3 / 5 / 7 Enemy**: Wave 1 pursuers (Easy: Turn 4 only).
- **Turn 4 Enemy**: Wave 2 chasm monsters (Normal/Hard).

### Detailed Reinforcement & Conditional Wave Unit Data

#### Turns 3 / 5 / 7 Enemy Phase — Wave 1 (Normal; Easy Turn 4 only)

*Normal T3/T5/T7; Easy T4 only*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Monster | Revenant | 5 | `(17, 6)` | Rotten Claw | — | Aggressive |
| **`R2`** | Monster | Revenant | 5 | `(17, 7)` | Rotten Claw | — | Aggressive |

#### Turns 3 / 5 / 7 Enemy Phase — Wave 1 (Hard)

*Hard mode T3/T5/T7*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Monster | Revenant | 6 | `(17, 6)` | Rotten Claw | — | Aggressive |
| **`R2`** | Monster | Revenant | 6 | `(17, 7)` | Rotten Claw | — | Aggressive |
| **`R3`** | Monster | Gargoyle | 6 | `(17, 5)` | Iron Lance | — | Aggressive |

#### Turn 4 Enemy Phase — Wave 2 (Normal)

*Normal mode (omitted on Easy)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R4`** | Remnant | Fighter | 6 | `(9, 0)` | Iron Axe | — | Aggressive |
| **`R5`** | Remnant | Archer | 5 | `(10, 0)` | Iron Bow | — | Aggressive |

#### Turn 4 Enemy Phase — Wave 2 (Hard)

*Hard mode*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R4`** | Remnant | Fighter | 7 | `(9, 0)` | Iron Axe | — | Aggressive |
| **`R5`** | Remnant | Archer | 6 | `(10, 0)` | Iron Bow | — | Aggressive |
| **`R6`** | Remnant | Mercenary | 7 | `(8, 0)` | Iron Sword | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.3: Wyverns Return](Restoration-of-Grado-EN-Ch03) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.5: Lyon's Library](Restoration-of-Grado-EN-Ch05) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
