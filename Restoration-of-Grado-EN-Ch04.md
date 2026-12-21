# Ch.4: Village in Ashes

🌐 [简体中文](Restoration-of-Grado-ZH-Ch04) | **English** | [日本語](Restoration-of-Grado-JA-Ch04)

⬅️ [Previous Chapter: Ch.3: Wyverns Return](Restoration-of-Grado-EN-Ch03) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.5: Lyon's Library](Restoration-of-Grado-EN-Ch05) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `18 × 13` (TileConfig 1) |
| **Prep Screen** | Yes |
| **Max Deployment** | 8 |
| **Victory Condition** | Escape west |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-2 Lv` / Normal `±0` / Hard `+2 Lv` |
| **Player / Enemy BGM** | `SONG_SHADOWS_APPROACH` / `SONG_TWISTED_SHADOWS_B` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              11111111
    012345678901234567
   +------------------+
 0 |^^^.............^^|
 1 |^^.tt.tt.B..tt..^^|
 2 |^tt......=......^^|
 3 |======........C..^|
 4 |★=PP==.R...R..=...|
 5 |==PP====.V.====...|
 6 |^tPP.=.t....R=....|
 7 |^tPPt=t...t..=....|
 8 |^....=..R..t.R....|
 9 |^..t.=.........t..|
10 |^....H.t..t.t.t..^|
11 |^^..t...........^^|
12 |^^^............^^^|
   +------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor

## Story Summary & Key Events

An ash-choked village is caught between brigand boss Hagen and chasm monsters. You must escort four trapped civilians west, recruit thief Rein, grab the loot, and evacuate your entire squad.

## Walkthrough & Tactical Strategy

1. **Escape Rules**: Move all player units onto the west exit tiles `(0, 3..5)`. When the final player unit exits, the chapter ends—make sure all loot and civilians are secured first!
2. **Save 4 Civilians**: Green civilians flee west on their own, and Rescue-carrying a civilian onto `(0, 3..5)` ALSO counts immediately! Evacuating **3+ civilians** awards an **Elixir** (1–2 awards a Vulnerary).
3. **Recruit Rein**: Talk to Green Thief **Rein** `(13, 8)` with any unit. He carries a Lockpick—send him north to chest `(14, 3)` for another **Lockpick + 800G**!
4. Visit village `(9, 5)` for **+1,000G** and house `(5, 10)` for **+200G**. Hagen and chasm monsters surge starting Turn 3, so screen the rear with Duessel and Cormag.

> 💡 Cormag, Perrin, and Duessel can Rescue slow civilians and ferry them straight to `(0, 3..5)` for an easy 4/4 evacuation.

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[Rein](Restoration-of-Grado-EN-Characters-Stats)** | Thief | 3 | Iron Sword, Lockpick | Talk with **any player unit** in Ch.4 (starts as Green NPC) |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(9, 5)` | Village | +1,000G | Visit with any unit |
| `(5, 10)` | House | +200G | Visit with any unit |
| `(14, 3)` | Chest | Lockpick + 800G | Rein Lockpick or Chest Key |
| `(0, 3..5)` | Evacuation Tier | 3+ saved: Elixir / 1–2 saved: Vulnerary | Evacuate all player units west |

## Allied / Neutral NPC Units

| Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | ---: | --- | --- |
| Villager | Civilian | 1 | `(7, 4)` | — |
| Villager | Civilian | 1 | `(11, 4)` | — |
| Villager | Civilian | 1 | `(12, 6)` | — |
| Villager | Civilian | 1 | `(8, 8)` | — |
| Rein | Thief | 3 | `(13, 8)` | Iron Sword, Lockpick |

## Enemy Roster (Normal/Hard Baseline)

| Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | ---: | --- | --- | --- | --- |
| Remnant | Fighter | 6 | `(8, 2)` | Iron Axe | — | Aggressive |
| Remnant | Mercenary | 6 | `(10, 2)` | Iron Sword, Vulnerary | Yes | Aggressive |
| Remnant | Soldier | 5 | `(8, 1)` | Iron Lance | — | Guard / Range |
| Monster | Revenant | 5 | `(16, 4)` | Rotten Claw | — | Aggressive |
| Monster | Revenant | 6 | `(15, 6)` | Rotten Claw | — | Aggressive |
| Monster | Bael | 6 | `(16, 8)` | Sharp Claw | — | Aggressive |
| Monster | Mogall | 5 | `(14, 5)` | Evil Eye | — | Aggressive |
| Remnant | Archer | 6 | `(10, 1)` | Iron Bow | — | Guard / Range |
| **[Boss] Hagen** | Fighter | 9 | `(9, 1)` | Steel Axe, Hand Axe, Vulnerary | Yes | Guard / Range |

### Easy Mode Roster Differences

- Easy Mode roster: **8** units vs Normal/Hard baseline **9** units (`Easy -2 Lv`).

## Reinforcements & Turn Triggers

- **Turn 2 Player**: Warning.
- **Turns 3 / 5 / 7 Enemy**: Wave 1 pursuers (Easy: Turn 4 only).
- **Turn 4 Enemy**: Wave 2 chasm monsters (Normal/Hard).

---
⬅️ [Previous Chapter: Ch.3: Wyverns Return](Restoration-of-Grado-EN-Ch03) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.5: Lyon's Library](Restoration-of-Grado-EN-Ch05) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
