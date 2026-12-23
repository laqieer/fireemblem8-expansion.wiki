# Ch.13: Wyverns No Longer Invade

🌐 [简体中文](Restoration-of-Grado-ZH-Ch13) | **English** | [日本語](Restoration-of-Grado-JA-Ch13)

⬅️ [Previous Chapter: Ch.12: Prince's Shadow](Restoration-of-Grado-EN-Ch12) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.14: Amelia's Village](Restoration-of-Grado-EN-Ch14) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `18 × 13` (TileConfig 1) |
| **Prep Screen** | Yes |
| **Max Deployment** | 10 |
| **Victory Condition** | Defeat all foes |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+3 Lv` |
| **Player / Enemy BGM** | `SONG_FOLLOW_ME` / `SONG_FROM_THE_DARKNESS` |

## Live Game Map (Annotated Units & Area Events)

![Ch.13: Wyverns No Longer Invade — Live Game Map (Annotated Units & Area Events)](images/maps/CH13.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(12, 3)` | Quake-Cracked Ruin (step to permanently seal Turn 4 & 7 monster surges) |

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(3, 9)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(4, 9)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(5, 9)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(6, 9)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(3, 10)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(4, 10)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(5, 10)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(6, 10)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(4, 8)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(2, 9)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              11111111
    012345678901234567
   +------------------+
 0 |.###..MM^^MM...^MM|
 1 |.###.............M|
 2 |.#V#..........B...|
 3 |.....t......+.....|
 4 |......t...........|
 5 |.......t.tt.......|
 6 |.............t....|
 7 |........RRR...tt..|
 8 |..R.P.............|
 9 |..PPPPPt..........|
10 |...PPPP.t.t....MMM|
11 |MM............MMMM|
12 |MMM..........^MMMM|
   +------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

Gargoyles pour from a quake-cracked mountain ruin as Princess Tana swoops in to aid refugees. Baldric makes his final stand while Cormag proves Grado's wyverns now fly only to shield the living.

## Walkthrough & Tactical Strategy

1. **Tana** (Lv.3 Falcon Knight, Lance Rank A, Silver Lance + Javelin + Elixir) joins automatically at chapter start!
2. **Seal the Ruin Fast**: Fly Tana or Cormag onto `(12, 3)` to seal the quake-cracked ruin and stop the Turn 4 and Turn 7 monster surges!
3. **Cormag Persuasion**: Have **Cormag** Talk to Old-Guard Wyverns to flip them Green so they help defend the refugees.
4. Visit northwest village `(2, 2)` for **+1,000G**, defeat **Baldric** permanently, and rout all foes (**+1,000G** clear).
5. **Clear Choice (`CHOICE-WYVERN`)**: Choose **People's Shield** (grants +500G in Ch.16), **Standing Army**, or **Minimal Guard** (degraded if Cormag retired).

> 💡 Choosing Frontier relief in Ch.11 helps the mountain refugees survive more easily here.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Tana](Restoration-of-Grado-EN-Characters-Stats)** | Falcoknight | 3 | Silver Lance, Javelin, Elixir | Joins automatically at Ch.13 opening as Lv.3 Falcon Knight (Lance rank A) |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(2, 2)` | Village | +1,000G | Visit `(2, 2)` |
| `(12, 3)` | Ruin Seal | Permanently halts Turn 4 & 7 monster surges | Step on `(12, 3)` with a blue unit |
| `Clear` | Clear Reward | +1,000G | Rout all foes |

## Chapter Strategic Choices & Consequences

### Ch.13: Future of the Wyvern Corps (`STATE-WYVERN`)

| Option | Effects / Notes |
| --- | --- |
| **People's Shield** | Reforms into rescue-defense corps; grants +500G in Ch.16 and unlocks Falk & Cormag×Falk (SUP-017) ending variants. |
| **Standing Army** | Retains the corps as a formal standing national military wing. |
| **Minimal Guard** | Minimizes/disbands the corps (degraded default if Cormag retired); unlocks Falk's disband solo ending. |

➡️ [Story Arc, Strategic Choices & All Endings](Restoration-of-Grado-EN-Choices-Endings)

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Villager | Civilian | 1 | `(8, 7)` | — |
| **`N2`** | Villager | Civilian | 1 | `(9, 7)` | — |
| **`N3`** | Villager | Civilian | 1 | `(10, 7)` | — |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Remnant | Wyvern Rider | 14 | `(8, 3)` | Steel Lance | — | Aggressive |
| **`E2`** | Remnant | Wyvern Rider | 14 | `(10, 3)` | Javelin | — | Aggressive |
| **`E3`** | Monster | Gargoyle | 13 | `(12, 4)` | Steel Lance | — | Aggressive |
| **`E4`** | **[Boss] Baldric** | Wyvern Lord | 13 | `(14, 2)` | Spear, Orion's Bolt | Yes | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 3 Player**: Omen scene.
- **Turns 4 & 7 Enemy**: Monster surge from `(12, 3)` unless sealed.

### Detailed Reinforcement & Conditional Wave Unit Data

#### Turns 4 & 7 Enemy Phase — Quake-Ruin Monster Surge

*Spawns on T4 & T7 unless ruin `(12, 3)` is sealed*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Monster | Gargoyle | 12 | `(12, 3)` | Iron Lance | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.12: Prince's Shadow](Restoration-of-Grado-EN-Ch12) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.14: Amelia's Village](Restoration-of-Grado-EN-Ch14) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
