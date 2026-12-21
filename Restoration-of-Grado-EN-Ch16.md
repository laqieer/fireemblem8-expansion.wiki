# Ch.16: The Southern Fissure

🌐 [简体中文](Restoration-of-Grado-ZH-Ch16) | **English** | [日本語](Restoration-of-Grado-JA-Ch16)

⬅️ [Previous Chapter: Ch.15: Rausten's Terms](Restoration-of-Grado-EN-Ch15) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.17: The Last of the Six](Restoration-of-Grado-EN-Ch17) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `20 × 14` (TileConfig 1) |
| **Prep Screen** | Yes |
| **Max Deployment** | 11 |
| **Victory Condition** | Escape the fissure |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+3 Lv` |
| **Player / Enemy BGM** | `SONG_SHADOWS_APPROACH` / `SONG_TWISTED_SHADOWS_B` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111111
    01234567890123456789
   +--------------------+
 0 |^^^^^^^^^^^^^^^^^^^^|
 1 |^..................^|
 2 |^..................^|
 3 |^..tt..tt...tt..A..^|
 4 |^==..R..........=..^|
 5 |^==...t...PPP...=..^|
 6 |^★===R====PPPP===B.^|
 7 |^==...t...PPPP..=..^|
 8 |^==..R..........=..^|
 9 |^...............=..^|
10 |^..tt..tt...tt..C..^|
11 |^..................^|
12 |^..................^|
13 |^^^^^^^^^^^^^^^^^^^^|
   +--------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor

## Story Summary & Key Events

A violent aftershock tears open the Southern Fissure, exposing a phantom city below. Weiss returns with high-tier monsters—raid the vault and Secret Armory before Turn 4's quake splits the center road, then escape west or rout!

## Walkthrough & Tactical Strategy

1. **Terrain Quake Alert!** After Turn 3's warning, **Turn 4 tears two impassable cliff fissures at `(8..9, 5)` and `(8..9, 7)`** flanking the center road. Position foot and cavalry units carefully so they don't get trapped!
2. **Must-Visit Secret Armory `(16, 3)`**: Stocks **Silver Sword/Lance/Axe/Bow, Elixir, Chest Key, and Master Seal**! Spend your gold here to finalize promotions and endgame Silver weaponry.
3. **Monster-Slaying Vault!** Open the southeast vault chest `(16, 10)` for a **Bright Lance** (Rank E, 60 uses, Monster-effective) + **+1,500G**!
4. Shield evacuating civilians, defeat **Weiss** (Fenrir/Nosferatu) for good, and either escape west `(1, 4..8)` or rout all foes (**+1,500G** clear).

> 💡 Retaining research in Ch.15 spawns an extra **Lv.5 Shadowshot Gorgon** at `(16, 8)` (3–10 range)—watch its long-range siege threat!
> 💡 Choosing People's Shield in Ch.13 grants an extra **+500G** at chapter start.

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(16, 10)` | Vault Chest | **Bright Lance (Monster-effective)** + 1,500G | Open chest (do not miss!) |
| `(16, 3)` | Secret Armory | All Silver weapons, Elixir, Chest Key, Master Seal (7 items) | Accessible directly at `(16, 3)` |
| `Start / Clear` | Grant / Clear | Start +500G (Wyvern Shield); Clear +1,500G | Escape west or rout |

### Secret Armory `(16, 3)`

| Item | Rank | Uses | Price |
| --- | --- | ---: | ---: |
| Silver Lance | A | 20 | 1,200G |
| Silver Sword | A | 20 | 1,500G |
| Silver Axe | A | 20 | 1,000G |
| Silver Bow | A | 20 | 1,600G |
| Elixir | - | 3 | 3,000G |
| Chest Key | - | 1 | 300G |
| Master Seal | - | 1 | 20,000G |

## Allied / Neutral NPC Units

| Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | ---: | --- | --- |
| Villager | Civilian | 1 | `(5, 4)` | — |
| Villager | Civilian | 1 | `(5, 6)` | — |
| Villager | Civilian | 1 | `(5, 8)` | — |

## Enemy Roster (Normal/Hard Baseline)

| Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | ---: | --- | --- | --- | --- |
| Monster | Wight | 6 | `(14, 4)` | Silver Lance | — | Aggressive |
| Monster | Cyclops | 5 | `(14, 10)` | Battle Axe, Hero Crest | Yes | Aggressive |
| **[Boss] Weiss** | Druid | 13 | `(17, 6)` | Fenrir, Nosferatu | Yes | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 3 Player**: Quake warning.
- **Turn 4 Player**: Twin cliff fissures open at `(8..9, 5)` and `(8..9, 7)`.

---
⬅️ [Previous Chapter: Ch.15: Rausten's Terms](Restoration-of-Grado-EN-Ch15) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.17: The Last of the Six](Restoration-of-Grado-EN-Ch17) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
