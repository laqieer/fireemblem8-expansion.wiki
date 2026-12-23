# Ch.10: Whose Guilt

🌐 [简体中文](Restoration-of-Grado-ZH-Ch10) | **English** | [日本語](Restoration-of-Grado-JA-Ch10)

⬅️ [Previous Chapter: Ch.9: The White Tents](Restoration-of-Grado-EN-Ch09) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.11: Winter of Hunger](Restoration-of-Grado-EN-Ch11) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `17 × 12` (TileConfig 3) |
| **Prep Screen** | Yes |
| **Max Deployment** | 9 |
| **Victory Condition** | Protect trial |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_TRUTH_DESPAIR_AND_HOPE` / `SONG_FROM_THE_DARKNESS` |

## Live Game Map (Annotated Units & Area Events)

![Ch.10: Whose Guilt — Live Game Map (Annotated Units & Area Events)](images/maps/CH10.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(8, 5)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(7, 2)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(9, 2)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(8, 3)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(6, 2)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(10, 2)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(7, 3)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(9, 3)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(6, 3)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111
    01234567890123456
   +-----------------+
 0 |#################|
 1 |#.C.#########.C.#|
 2 |#...#.PPKPP.#...#|
 3 |#...#RPPPP.R#...#|
 4 |#...#...R...#...#|
 5 |#.......P.......#|
 6 |#.....o...o.....#|
 7 |#...............#|
 8 |#...#.......#...#|
 9 |#...#.o.B.o.#...#|
10 |#...#.......#...#|
11 |#################|
   +-----------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

During the capital's war-crimes trial, dark druid Weiss unleashes assassins to silence key witnesses. Protect the tribunal and decide how much of Grado's dark history to reveal.

## Walkthrough & Tactical Strategy

1. Objective: **Defend 10 turns** (or **Rout**). Protect the Green **trial witnesses**—if all witnesses die, you lose access to Full Public disclosure!
2. Boss **Weiss** (Lv.5 Druid) carries a **Sleep** staff, so deploy Natasha or Elna with **Restore**! Weiss withdraws upon defeat and returns in Ch.16.
3. Loot both north vault chests with Rein or Colm: `(2, 1)` holds a **Guiding Ring** (promotes Knoll, Vera, Artur, Natasha, or Elna) and `(14, 1)` holds **+1,500G**.
4. Clear grants **+500G** and triggers **`CHOICE-TRUTH`**: pick **Full Public** or **Limited Truth** to avoid spawning an extra Shadowshot Gorgon in Ch.Final.

> 💡 Between Ch.8's Master Seal and Ch.10's Guiding Ring, start promoting your top combat units and healers!

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(2, 1)` | Chest | Guiding Ring | Open chest |
| `(14, 1)` | Chest | +1,500G | Open chest |
| `Clear` | Clear Reward | +500G | Survive 10 turns or rout |

## Chapter Strategic Choices & Consequences

### Ch.10: War-Crimes Archive Disclosure (`STATE-TRUTH`)

| Option | Effects / Notes |
| --- | --- |
| **Full Public** | Requires ≥1 surviving witness. Unlocks Vera's Truth ending variant; avoids Ch.Final Witness wave. |
| **Limited Truth** | Partial disclosure balancing stability and accountability. |
| **Seal Records** | Seals records (forced if all witnesses die): **spawns an extra Shadowshot Gorgon wave in Ch.Final!** |

➡️ [Story Arc, Strategic Choices & All Endings](Restoration-of-Grado-EN-Choices-Endings)

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Witness | Civilian | 1 | `(5, 3)` | — |
| **`N2`** | Witness | Civilian | 1 | `(11, 3)` | — |
| **`N3`** | Witness | Civilian | 1 | `(8, 4)` | — |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Bandit | Myrmidon | 11 | `(2, 6)` | Steel Sword | — | Aggressive |
| **`E2`** | Bandit | Shaman | 11 | `(14, 6)` | Flux | — | Aggressive |
| **`E3`** | **[Boss] Weiss** | Druid | 5 | `(8, 9)` | Flux, Sleep | — | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 4 Player**: Phantom-naming story event.
- **Turn 10 Player**: Defense victory.

---
⬅️ [Previous Chapter: Ch.9: The White Tents](Restoration-of-Grado-EN-Ch09) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.11: Winter of Hunger](Restoration-of-Grado-EN-Ch11) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
