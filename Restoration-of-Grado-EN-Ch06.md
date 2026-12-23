# Ch.6: Renais Envoys

🌐 [简体中文](Restoration-of-Grado-ZH-Ch06) | **English** | [日本語](Restoration-of-Grado-JA-Ch06)

⬅️ [Previous Chapter: Ch.5x: Unsent Letters](Restoration-of-Grado-EN-Ch05x) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.7: Glen's Old Guard](Restoration-of-Grado-EN-Ch07) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `19 × 12` (TileConfig 2) |
| **Prep Screen** | Yes |
| **Max Deployment** | 10 |
| **Victory Condition** | Reach station |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_RISE_ABOVE` / `SONG_ASSAULT` |

## Live Game Map (Annotated Units & Area Events)

![Ch.6: Renais Envoys — Live Game Map (Annotated Units & Area Events)](images/maps/CH06.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(2, 6)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(3, 6)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(2, 5)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(2, 7)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(1, 6)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(3, 5)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(3, 7)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(1, 5)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(1, 7)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(4, 6)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              111111111
    0123456789012345678
   +-------------------+
 0 |...=====.==...==###|
 1 |.######====...==#..|
 2 |=#S##V#=========#..|
 3 |=..===.====t====#..|
 4 |==.==========.==#..|
 5 |=RPR============###|
 6 |=PPPP======.===B#★.|
 7 |=RPR=.=======.=##..|
 8 |==.====.=======##%%|
 9 |#========.==###..==|
10 |#====.=====.#V#====|
11 |####========.======|
   +-------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

Renais dispatches envoys Franz, Vanessa, Neimi, and Colm to the border station. After fighting through ambusher captain Selas, you decide how far Grado will accept Renais's relief treaty.

## Walkthrough & Tactical Strategy

1. Four returning allies join immediately at chapter start: **Franz** (Lv.6 Cavalier), **Vanessa** (Lv.6 Pegasus Knight), **Neimi** (Lv.5 Archer), and **Colm** (Lv.5 Thief).
2. Restock magic, Heal staves, and Door Keys at **Vendor `(2, 2)`** right near your start!
3. Fly Vanessa or Cormag to North Village `(5, 2)` for **+1,000G**, and secure South Village `(13, 10)` for a **Mend** staff.
4. Handle Turn 4 reinforcements, then trap Bow Boss **Selas** (Lv.11 Archer) at 1-range where he cannot counterattack. Seize `(17, 6)` with Amelia.
5. **Clear Choice (`CHOICE-RENAIS`)**: **Full Accord** (+2,000G now + 1,000G in Ch.11), **Limited Pact** (+1,000G now, no Ch.11 subsidy), or **Stand Alone** (0G; all 4 Renais allies stay regardless).

> 💡 Full Accord (3,000G total including Ch.11's 1,000G subsidy) or Limited Pact (1,000G) provides valuable mid-game liquidity for Silver weapons and promotion seals.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Vanessa](Restoration-of-Grado-EN-Characters-Stats)** | Pegasus Kn. | 6 | Slim Lance, Javelin, Vulnerary | Joins automatically at Ch.6 opening with the Renais envoys |
| **[Franz](Restoration-of-Grado-EN-Characters-Stats)** | Cavalier | 6 | Iron Lance, Iron Sword, Vulnerary | Joins automatically at Ch.6 opening with the Renais envoys |
| **[Neimi](Restoration-of-Grado-EN-Characters-Stats)** | Archer | 5 | Iron Bow, Vulnerary | Joins automatically at Ch.6 opening with the Renais envoys |
| **[Colm](Restoration-of-Grado-EN-Characters-Stats)** | Thief | 5 | Iron Sword, Lockpick | Joins automatically at Ch.6 opening with the Renais envoys |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(5, 2)` | North Village | +1,000G | Visit `(5, 2)` |
| `(13, 10)` | South Village | Mend | Visit `(13, 10)` |
| `(2, 2)` | Vendor | Tomes, Heal, Vulnerary, Door Key (6 items) | Open all chapter |
| `Clear Choice` | Treaty Grant | Full:+2,000G / Limited:+1,000G / Decline:0G | Chosen after seizing `(17, 6)` |

### Vendor `(2, 2)`

| Item | Rank | Uses | Price |
| --- | --- | ---: | ---: |
| Fire | E | 40 | 560G |
| Lightning | E | 35 | 630G |
| Flux | D | 45 | 900G |
| Heal | E | 30 | 600G |
| Vulnerary | - | 3 | 300G |
| Door Key | - | 1 | 50G |

## Chapter Strategic Choices & Consequences

### Ch.6: Renais Relief Accord (`STATE-RENAIS`)

| Option | Effects / Notes |
| --- | --- |
| **Full Accord** | Immediate **+2,000G** grant plus **+1,000G** post-prep subsidy in Ch.11; shapes diplomatic epilogue overlay. |
| **Limited Pact** | Immediate **+1,000G** grant (no Ch.11 subsidy) while preserving equal-sovereignty terms. |
| **Stand Alone** | 0G gold grant for strict self-reliance (the 4 Renais allies recruited at opening remain in your army). |

➡️ [Story Arc, Strategic Choices & All Endings](Restoration-of-Grado-EN-Choices-Endings)

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Bandit | Mercenary | 8 | `(7, 5)` | Iron Sword | — | Aggressive |
| **`E2`** | Bandit | Cavalier | 8 | `(10, 6)` | Iron Lance | — | Aggressive |
| **`E3`** | Monster | Revenant | 8 | `(12, 6)` | Rotten Claw | — | Aggressive |
| **`E4`** | **[Boss] Selas** | Archer | 11 | `(15, 6)` | Steel Bow | — | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 3 Player**: Warning.
- **Turn 4 Enemy**: Border ambusher reinforcements.

### Detailed Reinforcement & Conditional Wave Unit Data

#### Turn 4 Enemy Phase — Border Ambusher Wave (Normal/Hard)

*Normal & Hard (omitted on Easy)*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Bandit | Cavalier | 8 | `(15, 2)` | Iron Lance | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.5x: Unsent Letters](Restoration-of-Grado-EN-Ch05x) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.7: Glen's Old Guard](Restoration-of-Grado-EN-Ch07) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
