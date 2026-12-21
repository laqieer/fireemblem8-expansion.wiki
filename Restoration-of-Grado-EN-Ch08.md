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

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              111111111
    0123456789012345678
   +-------------------+
 0 |XX:::::::::::::::XX|
 1 |X:::::::::::::::::X|
 2 |:::t:::t::tt...::::|
 3 |::t:::::::::...:H::|
 4 |:.::==+=====.★===::|
 5 |::::=::::=::::=::::|
 6 |~~~~=~~~~=~~~~=~~~~|
 7 |~~~~=~~~~=~~~~=~~~~|
 8 |::::=::...::::=::.:|
 9 |:.t.R.t.....t:=t:::|
10 |:..RPP..V.+.::=::::|
11 |:RPSPPR========:t::|
12 |:.PPPPP....t:::::.:|
13 |X...........::::::X|
   +-------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor

## Story Summary & Key Events

A tax revolt erupts along the desert Salt Road led by warrior Krahl. Gerik's Mercenaries (Gerik, Marisa, and Dancer Tethys) join your banner as local fighter Halric defends the trade convoy.

## Walkthrough & Tactical Strategy

1. **Gerik** (Lv.10 Mercenary), **Marisa** (Lv.5 Myrmidon, Sword rank boosted to C for her Killing Edge), and **Tethys** (Lv.1 Dancer) join automatically at chapter start!
2. **Recruit Halric**: Talk to Green Fighter **Halric** `(8, 10)` with any unit, and guard the supply convoy wagon `(6, 11)` (`GRADO_FLAG_CH08_CONVOY_SAFE`).
3. Shop at **Vendor `(3, 11)`** (Steel weapons, Hand Axe, Vulnerary, Chest Key). Visit village `(8, 10)` for **+800G** and northeast depot `(16, 3)` for **+1,000G**.
4. Defeat **Krahl** (Lv.8 Warrior, 44 HP / 18 Str — withdraws until Ch.11) and **Seize `(13, 4)`** with Amelia for **+2,000G** and your first **Master Seal**!
5. **Clear Choice (`CHOICE-SALTROAD`)**: Choose **Direct Rule**, **Shared Charter**, or **Local Guilds**.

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

| Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | ---: | --- | --- |
| Halric | Fighter | 5 | `(8, 10)` | Iron Axe, Hand Axe, Vulnerary |
| Convoy | Civilian | 1 | `(6, 11)` | — |

## Enemy Roster (Normal/Hard Baseline)

| Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | ---: | --- | --- | --- | --- |
| Brigand | Fighter | 9 | `(6, 4)` | Iron Axe | — | Guard / Range |
| Brigand | Mercenary | 9 | `(9, 5)` | Iron Sword | — | Aggressive |
| Brigand | Brigand | 9 | `(10, 10)` | Hand Axe | — | Guard / Range |
| Brigand | Archer | 9 | `(14, 4)` | Iron Bow | — | Guard / Range |
| **[Boss] Krahl** | Warrior | 8 | `(13, 4)` | Steel Axe, Iron Bow | — | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 3 Player**: Warning.
- **Turn 4 Enemy**: Salt rebel reinforcement spawns north at `(14, 1)`.

---
⬅️ [Previous Chapter: Ch.7: Glen's Old Guard](Restoration-of-Grado-EN-Ch07) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.9: The White Tents](Restoration-of-Grado-EN-Ch09) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
