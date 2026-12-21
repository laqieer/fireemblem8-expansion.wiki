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
 6 |#........%%........#|
 7 |#........%%........#|
 8 |#........%%........#|
 9 |#....o........o....#|
10 |#........%%........#|
11 |#......RPPP........#|
12 |#......PPPPP.......#|
13 |#.......PPPP.......#|
14 |####################|
   +--------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor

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

| Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | ---: | --- | --- |
| Villager | Bishop | 10 | `(7, 11)` | Physic, Restore |

## Enemy Roster (Normal/Hard Baseline)

| Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | ---: | --- | --- | --- | --- |
| Monster | Draco Zombie | 12 | `(6, 5)` | Wretched Air | — | Aggressive |
| Monster | Cyclops | 14 | `(13, 5)` | Silver Axe | — | Aggressive |
| **[Boss] Dream** | Necromancer | 20 | `(10, 2)` | Naglfar, Nosferatu | Yes | Guard / Range |

## Reinforcements & Turn Triggers

- No mid-battle turn reinforcements; opening consequence foes (0–4) depend strictly on your Ch.10/11/15/18 choices.

---
⬅️ [Previous Chapter: Ch.18x: May Everyone Be Happy](Restoration-of-Grado-EN-Ch18x) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN)

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
