# Ch.12: Prince's Shadow

🌐 [简体中文](Restoration-of-Grado-ZH-Ch12) | **English** | [日本語](Restoration-of-Grado-JA-Ch12)

⬅️ [Previous Chapter: Ch.11: Winter of Hunger](Restoration-of-Grado-EN-Ch11) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.13: Wyverns No Longer Invade](Restoration-of-Grado-EN-Ch13) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `18 × 13` (TileConfig 3) |
| **Prep Screen** | Yes |
| **Max Deployment** | 10 |
| **Victory Condition** | Defeat shadow |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+3 Lv` |
| **Player / Enemy BGM** | `SONG_CONFRONT_THE_PAST` / `SONG_ENVOY_FROM_THE_DARK` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              11111111
    012345678901234567
   +------------------+
 0 |##################|
 1 |##################|
 2 |#.C.#....B...#.C.#|
 3 |#...#........#...#|
 4 |#...#.o....o.#...#|
 5 |#................#|
 6 |#................#|
 7 |#.....o....o.....#|
 8 |#...#........#...#|
 9 |#...#..PP....#...#|
10 |#...#.PRPPRP.#.C.#|
11 |#......PPPP......#|
12 |##################|
   +------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor

## Story Summary & Key Events

Deep inside a dark sanctum, a false resurrection calling itself the 'Prince's Shadow' summons shades to lure broken citizens. Sage Saleh and his pupil Ewan join to shatter the illusion.

## Walkthrough & Tactical Strategy

1. **Saleh** (Lv.2 Sage) and **Ewan** (Lv.5 Pupil Tier 1) join automatically at chapter opening!
2. **Loot ALL 3 Chests Before Killing the Boss** (defeating Shadow ends the map immediately!):
  - `(2, 2)`: **Elysian Whip** (promotes Vanessa, Cormag, or Falk!)
  - `(15, 2)`: **Master Seal**
  - `(15, 10)`: **+1,500G**
3. Contain summoned shades on Enemy Turns 3 and 6 using Saleh's Divine tome and promoted Bishops.
4. Boss **Shadow** (Lv.8 Necromancer, 46 HP / 18 Mag / 17 Res, Nosferatu) heals on counterattacks—burst him down in one Player Phase with high-Str physical units to clear (**+1,000G**).

> 💡 Send Colm and Rein up opposite wings so all 3 chests are looted by Turn 6.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Saleh](Restoration-of-Grado-EN-Characters-Stats)** | Sage | 2 | Elfire, Divine, Mend | Joins automatically at Ch.12 opening alongside Ewan |
| **[Ewan](Restoration-of-Grado-EN-Characters-Stats)** | Pupil | 5 | Fire, Vulnerary | Joins automatically at Ch.12 opening as Lv.5 Pupil (Tier 1) alongside Saleh |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(2, 2)` | Chest | Elysian Whip | Open before killing boss |
| `(15, 2)` | Chest | **Master Seal** | Open chest |
| `(15, 10)` | Chest | +1,500G | Open chest |
| `Clear` | Clear Reward | +1,000G | Defeat Shadow |

## Enemy Roster (Normal/Hard Baseline)

| Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | ---: | --- | --- | --- | --- |
| Monster | Mogall | 12 | `(6, 5)` | Evil Eye | — | Aggressive |
| Monster | Bonewalker | 12 | `(12, 5)` | Steel Sword | — | Aggressive |
| **[Boss] Shadow** | Necromancer | 8 | `(9, 2)` | Nosferatu, Flux | Yes | Guard / Range |

## Reinforcements & Turn Triggers

- **Turns 3 & 6 Enemy Phase**: Summoned shade reinforcements.

---
⬅️ [Previous Chapter: Ch.11: Winter of Hunger](Restoration-of-Grado-EN-Ch11) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.13: Wyverns No Longer Invade](Restoration-of-Grado-EN-Ch13) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
