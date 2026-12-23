# Ch.7: Glen's Old Guard

🌐 [简体中文](Restoration-of-Grado-ZH-Ch07) | **English** | [日本語](Restoration-of-Grado-JA-Ch07)

⬅️ [Previous Chapter: Ch.6: Renais Envoys](Restoration-of-Grado-EN-Ch06) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.8: Salt Road Revolt](Restoration-of-Grado-EN-Ch08) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `17 × 13` (TileConfig 4) |
| **Prep Screen** | Yes |
| **Max Deployment** | 10 |
| **Victory Condition** | Defeat Delvin |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_DETERMINATION` / `SONG_ASSAULT` |

## Live Game Map (Annotated Units & Area Events)

![Ch.7: Glen's Old Guard — Live Game Map (Annotated Units & Area Events)](images/maps/CH07.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(8, 11)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(9, 11)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(7, 11)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(6, 11)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(10, 11)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(8, 10)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(7, 10)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(9, 10)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(8, 12)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(9, 12)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111
    01234567890123456
   +-----------------+
 0 |Mt.............MM|
 1 |Mt......B......MM|
 2 |Mt...+.....+...MM|
 3 |Mt......B......MM|
 4 |Mt..t.......tt.MM|
 5 |Mt....t........MM|
 6 |Mt.t........tt.MM|
 7 |Mt.............MM|
 8 |Mt....B...R....MM|
 9 |Mt....t....t...MM|
10 |Mt.....PPP.....MM|
11 |Mt....PPPPP....MM|
12 |Mt......PP.....MM|
   +-----------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

General Glen's former wyvern battalion is riled up by hardliner Delvin and Baldric. Cormag confronts old comrades Oran and Falk to rally the wavering wingmen before bloodshed escalates.

## Walkthrough & Tactical Strategy

1. **Two Key Talks**:
  1. Talk to Green Wyvern Rider **Falk** `(10, 8)` with **Cormag ONLY** to recruit him! (Talking with Amelia is rejected, though it resets so Cormag can still recruit him afterward.)
  2. Have **Cormag** Talk to **Oran** so Oran and the wavering wyverns stand down and leave the field (`GRADO_FLAG_CH07_GUARD_KEPT`).
2. Watch out for map **Ballistae** (extra on Hard)—keep Cormag, Vanessa, and Falk outside their firing radius!
3. Baldric withdraws again if defeated. Use magic (Knoll, Vera) and bows (Reva, Neimi) to pierce high-Def wyverns, then focus down Boss **Delvin** (Lv.11 Wyvern Rider, 16 Str / 15 Def) to clear and earn **+2,000G**.

> 💡 Because victory triggers immediately on defeating Delvin, make sure to recruit Falk and have Cormag talk to Oran first!

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Falk](Restoration-of-Grado-EN-Characters-Stats)** | Wyvern Rider | 7 | Iron Lance, Vulnerary | Talk with **Cormag** ONLY in Ch.7 (starts as Green NPC; Amelia's talk is rejected without locking out Cormag) |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `Clear` | Clear Reward | +2,000G | Defeat Delvin |

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Falk | Wyvern Rider | 7 | `(10, 8)` | Iron Lance, Vulnerary |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | **[Boss] Delvin** | Wyvern Rider | 11 | `(8, 3)` | Steel Lance, Javelin | Yes | Guard / Range |
| **`E2`** | **[Boss] Oran** | Wyvern Rider | 8 | `(6, 8)` | Iron Lance, Vulnerary | — | Guard / Range |
| **`E3`** | Remnant | Wyvern Rider | 8 | `(5, 7)` | Iron Lance | — | Guard / Range |
| **`E4`** | Remnant | Wyvern Rider | 8 | `(7, 7)` | Javelin | — | Guard / Range |
| **`E5`** | Soldier | Archer | 9 | `(5, 2)` | Iron Bow | — | Guard / Range |
| **`E6`** | Soldier | Archer | 9 | `(11, 2)` | Iron Bow | — | Guard / Range |
| **`E7`** | **[Boss] Baldric** | Wyvern Rider | 10 | `(8, 1)` | Steel Lance, Javelin | — | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 3 Player**: Warning.
- **Turn 4 Enemy**: Wyvern reinforcement wave.

### Detailed Reinforcement & Conditional Wave Unit Data

#### Turn 4 Enemy Phase — Wyvern Reinforcements (Normal/Hard, while Baldric active)

*Normal & Hard while Baldric has not withdrawn*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Soldier | Wyvern Rider | 9 | `(3, 1)` | Iron Lance | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.6: Renais Envoys](Restoration-of-Grado-EN-Ch06) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.8: Salt Road Revolt](Restoration-of-Grado-EN-Ch08) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
