# Final: A New Grado

🌐 [简体中文](Restoration-of-Grado-ZH-ChFinal) | **English** | [日本語](Restoration-of-Grado-JA-ChFinal)

⬅️ [Previous Chapter: Ch.18x: May Everyone Be Happy](Restoration-of-Grado-EN-Ch18x) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN)

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `20 × 15` (TileConfig 8) |
| **Prep Screen** | Yes |
| **Max Deployment** | 12 |
| **Victory Condition** | Seal the Dream |
| **Defeat Condition** | Amelia's defeat causes Game Over. The 4 core veterans (Duessel, Natasha, Knoll, Cormag) retreat wounded; all other allies suffer permadeath. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+3 Lv` |
| **Player / Enemy BGM** | `SONG_THE_FINAL_BATTLE` / `SONG_TWISTED_SHADOWS_A` |

## Live Game Map (Annotated Units & Area Events)

![Final: A New Grado — Live Game Map (Annotated Units & Area Events)](images/maps/CHFINAL.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(9, 12)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(10, 12)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(8, 12)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(11, 12)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(9, 13)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(10, 13)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(8, 13)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(11, 13)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(9, 11)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(7, 12)` |
| **`P11`** | Deployment Slot 11 (Prep Screen) | `(8, 11)` |
| **`P12`** | Deployment Slot 12 (Prep Screen) | `(10, 11)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              1111111111
    01234567890123456789
   +--------------------+
 0 |####################|
 1 |#..................#|
 2 |#.........B........#|
 3 |#..................#|
 4 |#..................#|
 5 |#....o........o....#|
 6 |#..................#|
 7 |#..................#|
 8 |#..................#|
 9 |#....o........o....#|
10 |#..................#|
11 |#......RPPP........#|
12 |#......PPPPP.......#|
13 |#.......PPPP.......#|
14 |####################|
   +--------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

At the heart of the sunken phantom city awaits the **Dream of Empire**—a dark convergence of Grado's grief, nostalgia, and unfinished choices. Gather your champions and Sacred Twins to seal it forever and usher in a New Grado!

## Walkthrough & Tactical Strategy

1. **Final Prep**: Deploy your strongest 12 units equipped with **Garm**, **Gleipnir**, **Bright Lance**, **Bishops** (Slayer ×3 vs Monsters), **Tethys** (Dance), Physic/Restore staves, and Elixirs!
2. **Allied Support & Consequence Waves (`FEAT-DREAM-READ`)**:
  - Unless you refused Rausten medical aid in Ch.15, an allied **Lv.10 Bishop (Physic + Restore)** deploys at `(7, 11)`.
  - Up to 4 concrete consequence foes spawn from earlier flags (`TRUTH=SEALED` → Shadowshot Gorgon; `RATION=CAPITAL` → Silver Lance Wight; `DATA=RETAIN` → Crimson Eye Mogall; `RODERICH=KILLED` → Spear Paladin). Prioritize eliminating long-range Gorgon/Mogall threats first!
3. **Clear the Flank Guardians**: Take out the left **Draco Zombie** (defense-ignoring Wretched Air—burst it in one turn with Garm, Bright Lance, or Slayer Bishops!) and the right **Cyclops**.
4. **Defeat Final Boss — Dream of Empire (Lv.20 Necromancer, Naglfar + Nosferatu)**:
  - Easy: `HP 66 / Mag 22 / Skl 18 / Spd 16 / Def 20 / Res 20`
  - Normal: `HP 72 / Mag 24 / Skl 20 / Spd 18 / Def 22 / Res 22`
  - Hard: `HP 78 / Mag 26 / Skl 22 / Spd 20 / Def 24 / Res 24`
  - Set up A-Support formations, then burst the boss down in a single Player Phase using Garm/Gleipnir/Silver weapons + Tethys Dance + Physic healing so Nosferatu cannot drag out the fight!
5. Defeating *Dream of Empire* seals the rift and launches your chosen **National Ending** (with 14 dynamic policy overlays) followed by all **Paired and Solo Character Endings**!

> 💡 Position A-Support pairs adjacent to each other before attacking Dream of Empire for massive Hit, Avoid, Attack, Defense, and Crit-Avoid bonuses!

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `Finale` | Campaign Ending | Seals the Dream → plays chosen National Ending + Character Epilogues | Defeat Dream of Empire |

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Villager | Bishop | 10 | `(7, 11)` | Physic, Restore |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Monster | Draco Zombie | 12 | `(6, 5)` | Wretched Air | — | Aggressive |
| **`E2`** | Monster | Cyclops | 14 | `(13, 5)` | Silver Axe | — | Aggressive |
| **`E3`** | **[Boss] Dream** | Necromancer | 20 | `(10, 2)` | Naglfar, Nosferatu | Yes | Guard / Range |

## Reinforcements & Turn Triggers

- No mid-battle turn reinforcements; opening consequence foes (0–4) depend strictly on your Ch.10/11/15/18 choices.

### Detailed Reinforcement & Conditional Wave Unit Data

#### Opening Consequence Wave 1 — Witness Echo (Ch.10 `TRUTH = SEALED`)

*Spawns when Ch.10 records were sealed*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R1`** | Monster | Gorgon | 13 | `(5, 5)` | Shadowshot | — | Aggressive |

#### Opening Consequence Wave 2 — Abandon Echo (Ch.11 `RATION = CAPITAL`)

*Spawns when Ch.11 prioritized the Capital*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R2`** | Monster | Wight | 13 | `(14, 5)` | Silver Lance | — | Aggressive |

#### Opening Consequence Wave 3 — Data Node (Ch.15 `RAUSTEN-DATA = RETAIN`)

*Spawns when Ch.15 retained Dark Stone research*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R3`** | Monster | Mogall | 15 | `(10, 4)` | Crimson Eye | — | Aggressive |

#### Opening Consequence Wave 4 — Martyr Echo (Ch.18 `RODERICH = KILLED`)

*Spawns when Regent Roderich was killed in Ch.18*

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`R4`** | Monster | Paladin | 14 | `(14, 9)` | Spear | — | Aggressive |


---
⬅️ [Previous Chapter: Ch.18x: May Everyone Be Happy](Restoration-of-Grado-EN-Ch18x) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN)

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
