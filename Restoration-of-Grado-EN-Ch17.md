# Ch.17: The Last of the Six

🌐 [简体中文](Restoration-of-Grado-ZH-Ch17) | **English** | [日本語](Restoration-of-Grado-JA-Ch17)

⬅️ [Previous Chapter: Ch.16: The Southern Fissure](Restoration-of-Grado-EN-Ch16) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.18: The Regent's End](Restoration-of-Grado-EN-Ch18) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `20 × 14` (TileConfig 3) |
| **Prep Screen** | Yes |
| **Max Deployment** | 11 |
| **Victory Condition** | Defeat all phantoms |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+3 Lv` |
| **Player / Enemy BGM** | `SONG_LAND_OF_PROMISE` / `SONG_TWISTED_SHADOWS_A` |

## Live Game Map (Annotated Units & Area Events)

![Ch.17: The Last of the Six — Live Game Map (Annotated Units & Area Events)](images/maps/CH17.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(9, 11)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(10, 11)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(8, 11)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(11, 11)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(9, 12)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(10, 12)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(8, 12)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(11, 12)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(9, 10)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(7, 11)` |
| **`P11`** | Deployment Slot 11 (Prep Screen) | `(8, 10)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111111
    01234567890123456789
   +--------------------+
 0 |####################|
 1 |#..................#|
 2 |#..C......V.....C..#|
 3 |#........B.........#|
 4 |#.........B.....B..#|
 5 |#..............B...#|
 6 |#...B..........B...#|
 7 |#..................#|
 8 |##..#..............#|
 9 |.#..#..............#|
10 |%#%%###.PP.........#|
11 |.%~~###PPPPP....C..#|
12 |.%~~~~#.PPPP.......#|
13 |.#~~~~#%############|
   +--------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

Inside the Imperial Crypt, Regent Roderich attempts to claim Grado's Sacred Twins, awakening phantoms of the five fallen Imperial Generals—Valter, Selena, Caellach, Riev, and Glen! The last of the Six must lay them to rest.

## Walkthrough & Tactical Strategy

1. **GAIDEN UNLOCK — DO NOT MISS!** Visit the **Prayer Stele at `(10, 2)`** before defeating the last phantom! This sets `GRADO_FLAG_CH18X_OPEN = 1` and unlocks **Ch.18x: May Everyone Be Happy** after Ch.18.
2. **Claim Both Grado Sacred Twins Before Clearing**:
  - Chest `(3, 2)`: **Garm** (+5 Spd S-rank Axe, Monster-effective)!
  - Chest `(16, 2)`: **Gleipnir** (+5 Skl S-rank Dark Tome)!
  - Chest `(16, 11)`: **Master Seal + 3,000G**!
3. **Tackle the Five Fallen Generals One by One**:
  - **Valter** (Wyvern Knight Lv.13, Pierce): snipe with bows/magic immediately.
  - **Selena** (Mage Knight Lv.13, 17 Res): hit with physical lances/axes.
  - **Caellach** (Hero Lv.13): bait with lance/magic.
  - **Riev** (Bishop Lv.13, 21 Skl / 19 Spd): burst physically.
  - **Glen** (Wyvern Lord Lv.14, 18 Def / 5 Res): delete with magic!
4. Roderich withdraws for Ch.18; once the stele and all 3 chests are secured, finish the final phantom to clear.

> 💡 Garm (Duessel/Dozla/Halric), Gleipnir (Knoll/Ewan), and Ch.16's Bright Lance (Amelia/Cormag/Tana) are your premier weapons for Ch.Final!
> 💡 The southwest sunken water basin `(2..5, 11..13)` is traversable only by fliers—Pegasus and Wyvern units can use it to flank or shelter rescued allies from ground foes.

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(10, 2)` | Prayer Stele (Gaiden Key) | **Unlocks Ch.18x: May Everyone Be Happy** | Visit `(10, 2)` before routing |
| `(3, 2)` | Chest | **Garm (Sacred Twin Axe)** | Open chest |
| `(16, 2)` | Chest | **Gleipnir (Sacred Twin Dark Tome)** | Open chest |
| `(16, 11)` | Chest | **Master Seal** + 3,000G | Open chest |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | **[Boss] Valter** | Wyvern Kn. | 13 | `(15, 5)` | Killer Lance | — | Aggressive |
| **`E2`** | **[Boss] Selena** | Mage Knight | 13 | `(16, 4)` | Elfire | — | Aggressive |
| **`E3`** | **[Boss] Caellach** | Hero | 13 | `(4, 6)` | Silver Axe | — | Aggressive |
| **`E4`** | **[Boss] Riev** | Bishop | 13 | `(15, 6)` | Aura | — | Aggressive |
| **`E5`** | **[Boss] Glen** | Wyvern Lord | 14 | `(10, 4)` | Silver Lance | — | Guard / Range |
| **`E6`** | **[Boss] Roderich** | General | 12 | `(9, 3)` | Spear | — | Guard / Range |

## Reinforcements & Turn Triggers

- No turn-based reinforcements—lure and defeat each of the five fallen generals methodically.

---
⬅️ [Previous Chapter: Ch.16: The Southern Fissure](Restoration-of-Grado-EN-Ch16) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.18: The Regent's End](Restoration-of-Grado-EN-Ch18) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
