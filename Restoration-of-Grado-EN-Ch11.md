# Ch.11: Winter of Hunger

🌐 [简体中文](Restoration-of-Grado-ZH-Ch11) | **English** | [日本語](Restoration-of-Grado-JA-Ch11)

⬅️ [Previous Chapter: Ch.10: Whose Guilt](Restoration-of-Grado-EN-Ch10) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.12: Prince's Shadow](Restoration-of-Grado-EN-Ch12) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `20 × 13` (TileConfig 1) |
| **Prep Screen** | Yes |
| **Max Deployment** | 10 |
| **Victory Condition** | Escort grain |
| **Defeat Condition** | Amelia is defeated, OR all grain wagons are destroyed before delivery. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_RISE_ABOVE` / `SONG_ASSAULT` |

## Live Game Map (Annotated Units & Area Events)

![Ch.11: Winter of Hunger — Live Game Map (Annotated Units & Area Events)](images/maps/CH11.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(17, 5)–(19, 7)` (3×3) | East Grain Delivery Zone (escort or Rescue-carry ≥1 grain wagon here) |

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(2, 6)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(2, 7)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(1, 5)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(1, 6)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(1, 7)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(1, 8)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(2, 5)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(2, 8)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(1, 4)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(3, 6)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111111
    01234567890123456789
   +--------------------+
 0 |XX......X~.......MMM|
 1 |..H.....~~........MM|
 2 |.....tt.~~...tt....M|
 3 |.....t...~....t.....|
 4 |.P.......~~....t....|
 5 |.PP......~~.........|
 6 |.PPPR...t=tB......★.|
 7 |.PP.R....~..........|
 8 |.PP.....~~.....t....|
 9 |.....tt.~~...tt.....|
10 |......t..~..........|
11 |MM.......~.......H..|
12 |MMM.....~~........^M|
   +--------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

A brutal winter famine strikes Grado as Krahl returns to ambush the relief grain convoy. Escort the wagons safely to the eastern depot, end Krahl's threat, and decide how to ration scarce grain.

## Walkthrough & Tactical Strategy

1. **Special Loss Condition**: If **all Green grain wagons** are destroyed before reaching the eastern delivery zone, you lose immediately! Clear the road ahead or **Rescue-carry** a wagon straight into the delivery zone.
2. If you signed **Full Accord** with Renais in Ch.6, you receive a **+1,000G** post-prep famine relief subsidy here.
3. Send fliers to visit both relief houses: Peninsula `(2, 1)` and South `(17, 11)` to record regional relief flags.
4. Defeat **Krahl** permanently, confirm grain delivery in the east zone, and **Seize `(18, 6)`** with Amelia for **+2,000G**.
5. **Clear Choice (`CHOICE-RATION`)**: Picking **Feed Frontier** or **Split Evenly** avoids the Ch.Final Wight penalty wave caused by **Feed Capital**.

> 💡 Watch for enemy Longbow range around the central road so fragile grain wagons aren't sniped.

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `Opening` | Renais Subsidy | +1,000G (Ch.6 Full Accord only) | Ch.6 Full Accord (`STATE-RENAIS = FULL`) |
| `(2, 1) / (17, 11)` | Relief Houses (×2) | Records Peninsula & South famine-relief flags | Visit both houses |
| `(18, 6)` | Clear Reward | +2,000G | Deliver grain & seize with Amelia |

## Chapter Strategic Choices & Consequences

### Ch.11: Winter Famine Rationing (`STATE-RATION`)

| Option | Effects / Notes |
| --- | --- |
| **Feed Capital** | Prioritizes the capital: **spawns an extra Silver Lance Wight wave in Ch.Final!** |
| **Feed Frontier** | Prioritizes frontier famine relief; improves Ch.13 refugee resilience and epilogue welfare. |
| **Split Evenly** | Even distribution across all provinces with no Ch.Final penalty wave. |

➡️ [Story Arc, Strategic Choices & All Endings](Restoration-of-Grado-EN-Choices-Endings)

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Wagon | Civilian | 1 | `(4, 6)` | — |
| **`N2`** | Wagon | Civilian | 1 | `(4, 7)` | — |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Brigand | Brigand | 12 | `(8, 4)` | Steel Axe | — | Aggressive |
| **`E2`** | Monster | Revenant | 12 | `(12, 9)` | Rotten Claw | — | Aggressive |
| **`E3`** | **[Boss] Krahl** | Warrior | 10 | `(11, 6)` | Steel Axe, Longbow, Knight Crest | Yes | Guard / Range |

## Reinforcements & Turn Triggers

- Focus on breaking Krahl's ambush line and escorting at least one grain wagon into the eastern delivery area before seizing.

---
⬅️ [Previous Chapter: Ch.10: Whose Guilt](Restoration-of-Grado-EN-Ch10) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.12: Prince's Shadow](Restoration-of-Grado-EN-Ch12) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
