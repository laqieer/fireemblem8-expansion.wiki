# Ch.1: A Recruit Returns

🌐 [简体中文](Restoration-of-Grado-ZH-Ch01) | **English** | [日本語](Restoration-of-Grado-JA-Ch01)

⬅️ [Previous Chapter: Prologue: Funeral of an Empire](Restoration-of-Grado-EN-Ch00) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.2: An Empire Without an Emperor](Restoration-of-Grado-EN-Ch02) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `17 × 12` (TileConfig 1) |
| **Prep Screen** | Yes |
| **Max Deployment** | 6 |
| **Victory Condition** | Rout all foes |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-2 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_DETERMINATION` / `SONG_SHADOW_OF_THE_ENEMY` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111
    01234567890123456
   +-----------------+
 0 |^^^t..........^^^|
 1 |^^....tt...ttt.^^|
 2 |.PP=............^|
 3 |.PP=.....tt.....+|
 4 |.PP=.V.==....==B.|
 5 |t..=....H....=...|
 6 |t..=t.tt=....=...|
 7 |...=....===V.=...|
 8 |...=.............|
 9 |.....tt..tt.....^|
10 |^......tt.....^^^|
11 |^^^.t........^^^^|
   +-----------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor

## Story Summary & Key Events

En route to the capital, Amelia's small band clears brigands, imperial deserters, and stray monsters threatening roadside villages, reuniting with her childhood friend Reva.

## Walkthrough & Tactical Strategy

1. Prep Screen unlocks here. Brigands head straight for the villages—push forward quickly to secure both.
2. Visit the northwest village `(5, 4)` with any unit for **1,000G**, and the central house `(8, 5)` for a **Javelin**.
3. **Key Recruitment**: Send **Amelia** specifically to visit the southeast village `(11, 7)` to collect **500G** AND recruit **Reva** (Lv.2 Archer) immediately! (If missed, Reva still auto-joins at Ch.2 start.)
4. Prepare for reinforcements on Enemy Phase Turns 3 and 4 (Wave 2 skipped on Easy). Boss **Garr** (Lv.7 Brigand) charges on Turn 5—use forests and Reva's bow chip to rout the map safely.

> 💡 Combine Amelia's new Javelin with Reva's Iron Bow for safe 2-range chip XP.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Reva](Restoration-of-Grado-EN-Characters-Stats)** | Archer | 2 | Iron Bow, Vulnerary | Have **Amelia** visit the southeast village `(11, 7)` in Ch.1 (fallback auto-join at Ch.2 start if missed) |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(5, 4)` | Village | 1,000G | Visit with any unit |
| `(11, 7)` | Village | 500G + Recruit **Reva** (when visited by Amelia) | Visit with Amelia to recruit Reva |
| `(8, 5)` | House | Javelin | Visit with any unit |

## Enemy Roster (Normal/Hard Baseline)

| Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | ---: | --- | --- | --- | --- |
| Brigand | Brigand | 5 | `(7, 4)` | Iron Axe | — | Aggressive |
| Brigand | Brigand | 4 | `(10, 7)` | Hand Axe | — | Aggressive |
| Remnant | Mercenary | 5 | `(14, 3)` | Iron Sword | Yes | Aggressive |
| Remnant | Myrmidon | 4 | `(14, 4)` | Iron Sword | — | Aggressive |
| Brigand | Brigand | 4 | `(14, 5)` | Iron Axe | — | Guard / Range |
| Remnant | Fighter | 3 | `(13, 5)` | Hand Axe | — | Aggressive |
| Monster | Revenant | 3 | `(13, 9)` | Rotten Claw | — | Aggressive |
| Monster | Revenant | 4 | `(3, 9)` | Rotten Claw | — | Aggressive |
| **[Boss] Garr** | Brigand | 7 | `(15, 4)` | Steel Axe, Hand Axe, Vulnerary | Yes | Guard / Range |

### Easy Mode Roster Differences

- Easy Mode roster: **8** units vs Normal/Hard baseline **9** units (`Easy -2 Lv`).

## Reinforcements & Turn Triggers

- **Turn 2 Player Phase**: Warning.
- **Turn 3 Enemy Phase**: Wave 1 reinforcements (Easy/Normal/Hard scaled).
- **Turn 4 Enemy Phase**: Wave 2 reinforcements (Normal/Hard).
- **Turn 5 Enemy Phase**: Boss Garr switches to aggressive movement.

---
⬅️ [Previous Chapter: Prologue: Funeral of an Empire](Restoration-of-Grado-EN-Ch00) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.2: An Empire Without an Emperor](Restoration-of-Grado-EN-Ch02) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
