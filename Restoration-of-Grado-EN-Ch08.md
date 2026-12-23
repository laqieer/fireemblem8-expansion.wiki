# Ch.8: Salt Road Revolt

🌐 [简体中文](Restoration-of-Grado-ZH-Ch08) | **English** | [日本語](Restoration-of-Grado-JA-Ch08)

⬅️ [Previous Chapter: Ch.7: Glen's Old Guard](Restoration-of-Grado-EN-Ch07) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.9: The White Tents](Restoration-of-Grado-EN-Ch09) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `19 × 14` (TileConfig 6) |
| **Prep Screen** | Yes |
| **Max Deployment** | 10 |
| **Victory Condition** | Seize customs |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_DETERMINATION` / `SONG_ASSAULT` |

## Live Game Map (Annotated Units & Area Events)

![Ch.8: Salt Road Revolt — Live Game Map (Annotated Units & Area Events)](images/maps/CH08.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(0, 0)–(2, 2)` (3×3) | Desert Hidden Treasure A — **Killing Edge** (Thief/Rogue 100%, other blue units Luck%; retryable until found) |
| **`B`** | `(6, 1)–(8, 2)` (3×2) | Desert Hidden Treasure B — **Speedwings** (Thief/Rogue 100%, other blue units Luck%; retryable until found) |
| **`C`** | `(16, 0)–(18, 2)` (3×3) | Desert Hidden Treasure C — **Elfire** (Thief/Rogue 100%, other blue units Luck%; retryable until found) |
| **`D`** | `(0, 5)–(1, 7)` (2×3) | Desert Hidden Treasure D — **Dracoshield** (Thief/Rogue 100%, other blue units Luck%; retryable until found) |
| **`E`** | `(16, 11)–(18, 13)` (3×3) | Desert Hidden Treasure E — **Physic** (Thief/Rogue 100%, other blue units Luck%; retryable until found) |

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(4, 11)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(5, 11)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(4, 12)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(5, 12)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(3, 12)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(2, 11)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(2, 12)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(4, 10)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(5, 10)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(6, 12)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              111111111
    0123456789012345678
   +-------------------+
 0 |:::::::..:::::::::X|
 1 |:t::::::::::::.::::|
 2 |:::::::t::::###.:::|
 3 |:::::::::::.###:H::|
 4 |::::::+:::..#★#::::|
 5 |:....:::......:....|
 6 |t.~~.::......:.~~..|
 7 |..~~.:.........~~+.|
 8 |.......###.....:::+|
 9 |....R..###....:::::|
10 |...RPP.#V#+..::+.:t|
11 |.RPSPPR.....::...::|
12 |.:PPPPP....::...:::|
13 |:::::+....::...:::X|
   +-------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

A tax revolt erupts along the desert Salt Road led by warrior Krahl. Gerik's Mercenaries (Gerik, Marisa, and Dancer Tethys) join your banner as local fighter Halric defends the trade convoy.

## Walkthrough & Tactical Strategy

1. **Gerik** (Lv.10 Mercenary), **Marisa** (Lv.5 Myrmidon, Sword rank boosted to C for her Killing Edge), and **Tethys** (Lv.1 Dancer) join automatically at chapter start!
2. **Recruit Halric**: Talk to Green Fighter **Halric** `(8, 10)` with any unit, and guard the supply convoy wagon `(6, 11)` (`GRADO_FLAG_CH08_CONVOY_SAFE`).
3. Shop at **Vendor `(3, 11)`** (Steel weapons, Hand Axe, Vulnerary, Chest Key). Visit village `(8, 10)` for **+800G** and northeast depot `(16, 3)` for **+1,000G**.
4. **5 Desert Hidden Treasures (Deploy Colm / Rein!)**: Following authentic FE8 desert rules, **Thieves/Rogues discover buried items at 100%** while other player units roll **Luck%** (missed rolls stay buried for later turns): `A (0..2, 0..2)` **Killing Edge**, `B (6..8, 1..2)` **Speedwings**, `C (16..18, 0..2)` **Elfire**, `D (0..1, 5..7)` **Dracoshield**, and `E (16..18, 11..13)` **Physic**!
5. Defeat **Krahl** (Lv.8 Warrior, 44 HP / 18 Str — withdraws until Ch.11) and **Seize `(13, 4)`** with Amelia for **+2,000G** and your first **Master Seal**!
6. **Clear Choice (`CHOICE-SALTROAD`)**: Choose **Direct Rule**, **Shared Charter**, or **Local Guilds**.

> 💡 Fliers and mages ignore desert movement penalties—pair Tethys with Cormag/Vanessa/Knoll to outmaneuver the rebels.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Halric](Restoration-of-Grado-EN-Characters-Stats)** | Fighter | 5 | Iron Axe, Hand Axe, Vulnerary | Talk with **any player unit** in Ch.8 (starts as Green NPC) |
| **[Gerik](Restoration-of-Grado-EN-Characters-Stats)** | Mercenary | 10 | Steel Sword, Iron Sword, Vulnerary | Joins automatically at Ch.8 opening with Gerik's Mercenaries |
| **[Tethys](Restoration-of-Grado-EN-Characters-Stats)** | Dancer | 1 | Vulnerary | Joins automatically at Ch.8 opening (Dancer) |
| **[Marisa](Restoration-of-Grado-EN-Characters-Stats)** | Myrmidon | 5 | Killing Edge, Iron Sword, Vulnerary | Joins automatically at Ch.8 opening (Sword rank raised to C for Killing Edge) |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(8, 10)` | Village | +800G | Visit `(8, 10)` |
| `(16, 3)` | House / Stash | +1,000G | Visit `(16, 3)` |
| `(3, 11)` | Vendor | Steel weapons, Hand Axe, Vulnerary, Chest Key (7 items) | Open all chapter |
| `(13, 4)` | Seize Reward | +2,000G + **Master Seal** | Seize with Amelia |
| `A–E` | 5 Desert Treasures | Killing Edge, Speedwings, Elfire, Dracoshield, Physic | Thief/Rogue 100% / others Luck% |

### Vendor `(3, 11)`

| Item | Rank | Uses | Price |
| --- | --- | ---: | ---: |
| Steel Sword | D | 30 | 600G |
| Steel Lance | D | 30 | 480G |
| Steel Axe | E | 30 | 360G |
| Steel Bow | D | 30 | 720G |
| Hand Axe | E | 20 | 300G |
| Vulnerary | - | 3 | 300G |
| Chest Key | - | 1 | 300G |

## Chapter Strategic Choices & Consequences

### Ch.8: Salt Road Customs Settlement (`STATE-SALTROAD`)

| Option | Effects / Notes |
| --- | --- |
| **Direct Rule** | Centralized takeover of Salt Road; unlocks Halric's suppress solo ending variant and adds Ch.14 hostility. |
| **Shared Charter** | Balanced tax-reduction charter shared between crown and merchants. |
| **Local Guilds** | Grants regional guild autonomy; unlocks Rein solo, Rein×Reva (SUP-033), and Tana×Rein (SUP-046) ending variants. |

➡️ [Story Arc, Strategic Choices & All Endings](Restoration-of-Grado-EN-Choices-Endings)

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Halric | Fighter | 5 | `(8, 10)` | Iron Axe, Hand Axe, Vulnerary |
| **`N2`** | Convoy | Civilian | 1 | `(6, 11)` | — |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Brigand | Fighter | 9 | `(6, 4)` | Iron Axe | — | Guard / Range |
| **`E2`** | Brigand | Mercenary | 9 | `(9, 5)` | Iron Sword | — | Aggressive |
| **`E3`** | Brigand | Brigand | 9 | `(10, 10)` | Hand Axe | — | Guard / Range |
| **`E4`** | Brigand | Archer | 9 | `(15, 4)` | Iron Bow | — | Guard / Range |
| **`E5`** | **[Boss] Krahl** | Warrior | 8 | `(13, 4)` | Steel Axe, Iron Bow | — | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 3 Player**: Warning.
- **Turn 4 Enemy**: Salt rebel reinforcement spawns north at `(14, 1)`.

### Detailed Reinforcement & Conditional Wave Unit Data

#### Turn 4 Enemy Phase — Salt Rebel Reinforcement (Normal/Hard, while Krahl active)

*Normal & Hard while Krahl has not withdrawn*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Brigand | Fighter | 9 | `(14, 1)` | Iron Axe | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.7: Glen's Old Guard](Restoration-of-Grado-EN-Ch07) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.9: The White Tents](Restoration-of-Grado-EN-Ch09) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
