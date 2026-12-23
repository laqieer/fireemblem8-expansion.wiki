# Ch.9: The White Tents

🌐 [简体中文](Restoration-of-Grado-ZH-Ch09) | **English** | [日本語](Restoration-of-Grado-JA-Ch09)

⬅️ [Previous Chapter: Ch.8: Salt Road Revolt](Restoration-of-Grado-EN-Ch08) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.10: Whose Guilt](Restoration-of-Grado-EN-Ch10) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `16 × 12` (TileConfig 2) |
| **Prep Screen** | Yes |
| **Max Deployment** | 9 |
| **Victory Condition** | Defend camp |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_SHADOWS_APPROACH` / `SONG_ASSAULT` |

## Live Game Map (Annotated Units & Area Events)

![Ch.9: The White Tents — Live Game Map (Annotated Units & Area Events)](images/maps/CH09.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(8, 2)` | North Supply Depot (reclaim for Restore staff) |

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(7, 8)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(8, 8)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(6, 9)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(7, 9)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(8, 9)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(9, 9)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(6, 10)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(9, 10)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(7, 10)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              111111
    0123456789012345
   +----------------+
 0 |====...=====....|
 1 |====...=====....|
 2 |####.t.=====###.|
 3 |##V#...====B#S#.|
 4 |=====t==========|
 5 |================|
 6 |=.==============|
 7 |=.==..R==R======|
 8 |=====R=PP=R=###=|
 9 |======PPPP==###=|
10 |===t.=PP=P.=#@#=|
11 |#===============|
   +----------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

Panic and plague grip the white relief tents as an agitator mob storms the camp. Cleric Elna and Monk Artur stand beside the doctors, holding out for rescue.

## Walkthrough & Tactical Strategy

1. Objective: **Defend for 8 turns** (or **Rout** all enemies early).
2. **Recruit Elna & Artur**: On Turn 1, Talk with any units to Green Cleric **Elna** `(5, 8)` and Monk **Artur** `(10, 8)`. Protect the two Green camp doctors to earn the highest Medical Network rating (`GRADO_FLAG_CH09_MEDNET`).
3. **Relief Station Unlock**: Visit `(13, 3)` once to claim **+500G** and **unlock the Vendor on the exact same tile** (Heal, Mend, Restore, Vulnerary, Elixir, Door Key)!
4. Visit northwest village `(2, 3)` for **+1,000G**, step onto the north supply depot `(8, 2)` for a **Restore** staff, and optionally challenge the playable **Arena at `(13, 10)`** in the southeast plaza for extra gold and EXP (yield with B if HP runs low!).
5. Defeat Boss **Rioter** (Lv.12 Mercenary) and either rout the remaining enemies or hold until Turn 8.

> 💡 Buy extra Mend and Restore staves at `(13, 3)`—Ch.10 features Sleep-staff threats where Restore shines!

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Elna](Restoration-of-Grado-EN-Characters-Stats)** | Cleric | 6 | Mend, Vulnerary | Talk with **any player unit** in Ch.9 (starts as Green NPC) |
| **[Artur](Restoration-of-Grado-EN-Characters-Stats)** | Monk | 9 | Shine, Lightning | Talk with **any player unit** in Ch.9 (starts as Green NPC) |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(2, 3)` | Village | +1,000G | Visit `(2, 3)` |
| `(13, 3)` | Relief Station → Vendor | +500G and unlocks Vendor (Restore, Elixir, etc.) | Visit `(13, 3)` once to unlock shop |
| `(8, 2)` | Depot Area | Restore staff | Step on `(8, 2)` with a blue unit |
| `(13, 10)` | Arena | Wagered gold & combat EXP | Select Arena on `(13, 10)` |

### Vendor `(13, 3)`

| Item | Rank | Uses | Price |
| --- | --- | ---: | ---: |
| Heal | E | 30 | 600G |
| Mend | D | 20 | 1,000G |
| Restore | C | 10 | 2,000G |
| Vulnerary | - | 3 | 300G |
| Elixir | - | 3 | 3,000G |
| Door Key | - | 1 | 50G |

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Elna | Cleric | 6 | `(5, 8)` | Mend, Vulnerary |
| **`N2`** | Artur | Monk | 9 | `(10, 8)` | Shine, Lightning |
| **`N3`** | Doctor | Civilian | 1 | `(6, 7)` | — |
| **`N4`** | Doctor | Civilian | 1 | `(9, 7)` | — |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Brigand | Brigand | 10 | `(4, 3)` | Iron Axe | — | Aggressive |
| **`E2`** | Brigand | Fighter | 10 | `(8, 2)` | Steel Axe | — | Guard / Range |
| **`E3`** | Monster | Revenant | 11 | `(12, 4)` | Rotten Claw | — | Aggressive |
| **`E4`** | **[Boss] Rioter** | Mercenary | 12 | `(11, 3)` | Steel Sword | — | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 3 Player**: Omen scene.
- **Turn 8 Player**: Defense victory triggers automatically.

---
⬅️ [Previous Chapter: Ch.8: Salt Road Revolt](Restoration-of-Grado-EN-Ch08) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.10: Whose Guilt](Restoration-of-Grado-EN-Ch10) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
