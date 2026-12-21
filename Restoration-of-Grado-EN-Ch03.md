# Ch.3: Wyverns Return

🌐 [简体中文](Restoration-of-Grado-ZH-Ch03) | **English** | [日本語](Restoration-of-Grado-JA-Ch03)

⬅️ [Previous Chapter: Ch.2: An Empire Without an Emperor](Restoration-of-Grado-EN-Ch02) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.4: Village in Ashes](Restoration-of-Grado-EN-Ch04) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `17 × 13` (TileConfig 1) |
| **Prep Screen** | Yes |
| **Max Deployment** | 7 |
| **Victory Condition** | Rout / Persuade |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-2 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_FOLLOW_ME` / `SONG_SHADOW_OF_THE_ENEMY` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111
    01234567890123456
   +-----------------+
 0 |^^^....+......^^^|
 1 |^^...TT.B.TT...^^|
 2 |^..B====★====+..^|
 3 |........=........|
 4 |........=........|
 5 |.T.t..=====..t.T.|
 6 |.T......=......T.|
 7 |........=........|
 8 |^...t...=...t...^|
 9 |^^......R......^^|
10 |^^^....PPP....^^^|
11 |^^^^...PPP...^^^^|
12 |^^^^^.......^^^^^|
   +-----------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor

## Story Summary & Key Events

On a sunset mountain plateau, the surviving Grado Wyvern Corps is split: Baldric urges fanatical resistance while returning rider Cormag tries to persuade wavering officer Kahn to stand down.

## Walkthrough & Tactical Strategy

1. **Cormag** (Lv.9 Wyvern Rider) joins automatically at chapter start, and **Knoll** is now deployable—his dark magic shreds low-Res wyverns!
2. **Key Persuasion**: Have **Cormag or Amelia** Talk to **Kahn** so the wavering wyvern squad stands down peacefully, slashing enemy pressure and recording preserved wyverns (`GRADO_FLAG_CH03_WYVERN_KEPT`).
3. Reva's bow deals **×3 flier effectiveness** against holdout wyverns; protect her with Odo and Duessel.
4. Baldric withdraws upon defeat for later chapters. Stepping on the banner at `(8, 2)` triggers the banner omen and faction-switch event (it does NOT clear the chapter)—**rout all remaining enemies** to win and earn **+1,500G**.

> 💡 If you chose `LOCAL` in Ch.2, expect one extra holdout wyvern—position Reva and Knoll accordingly.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Cormag](Restoration-of-Grado-EN-Characters-Stats)** | Wyvern Rider | 9 | Steel Lance, Vulnerary | Joins automatically at Ch.3 opening |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(8, 2)` | Banner Event | Triggers banner omen & wavering-faction switch event (does not clear chapter) | Step on `(8, 2)` with a blue unit |
| `Clear` | Clear Reward | +1,500G | Rout all remaining enemies |

## Enemy Roster (Normal/Hard Baseline)

| Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | ---: | --- | --- | --- | --- |
| Soldier | Wyvern Rider | 6 | `(6, 3)` | Iron Lance | — | Aggressive |
| Soldier | Wyvern Rider | 6 | `(10, 3)` | Javelin | — | Aggressive |
| Remnant | Archer | 6 | `(4, 4)` | Iron Bow | — | Guard / Range |
| Remnant | Archer | 7 | `(11, 4)` | Steel Bow, Hand Axe | Yes | Guard / Range |
| Soldier | Wyvern Rider | 7 | `(14, 2)` | Steel Lance | — | Aggressive |
| **[Boss] Baldric** | Wyvern Rider | 8 | `(8, 1)` | Steel Lance | — | Guard / Range |

### Easy Mode Roster Differences

- Easy Mode roster: **4** units vs Normal/Hard baseline **6** units (`Easy -2 Lv`).

## Reinforcements & Turn Triggers

- **Turn 2 Player**: Warning.
- **Turns 3 / 5 / 7 Enemy**: Periodic plateau reinforcements.

---
⬅️ [Previous Chapter: Ch.2: An Empire Without an Emperor](Restoration-of-Grado-EN-Ch02) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.4: Village in Ashes](Restoration-of-Grado-EN-Ch04) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
