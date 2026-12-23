# Ch.15: Rausten's Terms

🌐 [简体中文](Restoration-of-Grado-ZH-Ch15) | **English** | [日本語](Restoration-of-Grado-JA-Ch15)

⬅️ [Previous Chapter: Ch.14: Amelia's Village](Restoration-of-Grado-EN-Ch14) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.16: The Southern Fissure](Restoration-of-Grado-EN-Ch16) ➡️

## Chapter Overview

| | |
| --- | --- |
| **Map Dimensions** | `18 × 12` (TileConfig 2) |
| **Prep Screen** | Yes |
| **Max Deployment** | 11 |
| **Victory Condition** | Escort envoy (8 turns) |
| **Defeat Condition** | Amelia OR the Rausten Envoy is defeated. |
| **Difficulty Scaling** | Easy `-3 Lv` / Normal `±0` / Hard `+3 Lv` |
| **Player / Enemy BGM** | `SONG_TRUTH_DESPAIR_AND_HOPE` / `SONG_FROM_THE_DARKNESS` |

## Live Game Map (Annotated Units & Area Events)

![Ch.15: Rausten's Terms — Live Game Map (Annotated Units & Area Events)](images/maps/CH15.png)

> Map Markers: Blue circle `1..` = Player start/deploy (`P#`), Green circle `1..` = Allied/Neutral NPC (`N#`), Red circle `1..` = Initial Enemy (`E#`), Solid Red/Gold circle = Boss, Amber circle `R1..` = Reinforcement/Conditional spawn (`R#`), Red box `A, B..` = Area Event zone.

### Area Events Index (Red Boxes A, B...)

| # | Rect Coords (W×H) | Area Event Effect |
| --- | --- | --- |
| **`A`** | `(14, 4)–(16, 6)` (3×3) | Temple Arrival Zone (escort Rausten Envoy here to unlock Seize at `(15, 5)`) |

### Player Starting / Deployment Positions (Blue P#)

> Prep-screen chapters assign living deployed allies sequentially to these coordinates (Slot 1 is always Amelia; remaining slots are arranged freely on the Prep screen).

| # | Deployment Slot | Coords |
| --- | --- | --- |
| **`P1`** | Slot 1 (Amelia / Party Leader) | `(2, 5)` |
| **`P2`** | Deployment Slot 2 (Prep Screen) | `(3, 5)` |
| **`P3`** | Deployment Slot 3 (Prep Screen) | `(2, 4)` |
| **`P4`** | Deployment Slot 4 (Prep Screen) | `(3, 4)` |
| **`P5`** | Deployment Slot 5 (Prep Screen) | `(2, 6)` |
| **`P6`** | Deployment Slot 6 (Prep Screen) | `(3, 6)` |
| **`P7`** | Deployment Slot 7 (Prep Screen) | `(4, 5)` |
| **`P8`** | Deployment Slot 8 (Prep Screen) | `(4, 6)` |
| **`P9`** | Deployment Slot 9 (Prep Screen) | `(1, 5)` |
| **`P10`** | Deployment Slot 10 (Prep Screen) | `(1, 4)` |
| **`P11`** | Deployment Slot 11 (Prep Screen) | `(1, 6)` |

## Tactical Terrain Map (Decoded from Live Game Map)

```text
              11111111
    012345678901234567
   +------------------+
 0 |#====##==.===#####|
 1 |===###=======#...#|
 2 |#==#S#=======#C..#|
 3 |#====.=======#...#|
 4 |#PPP=.=======#.###|
 5 |=PPPPRR======#.★.#|
 6 |=PPPPR=..====#...#|
 7 |==.==========#...#|
 8 |#===.========##.##|
 9 |=======t===####%##|
10 |==.=====.==###.=..|
11 |#===.======...====|
   +------------------+
```

> **Map Legend:** `.` Plains/Floor `=` Road/Bridge `t` Forest `^` Mountain `+` Fort `o` Pillar `~` Water `#` Wall/Roof `X` Cliff | `P` Start `B` Boss `★` Seize/Goal `R` Recruit/Key NPC `V` Village `H` House `C` Chest `A` Armory `S` Vendor `@` Arena

## Story Summary & Key Events

Princess L'Arachel, Dozla, and a Rausten Envoy arrive to negotiate medical aid and custody of Grado's dark-stone research. Escort the Envoy safely to the temple hall through Holk's ambush and make a critical dual sovereignty choice.

## Walkthrough & Tactical Strategy

1. Your final 2 allies join automatically at opening: **L'Arachel** (Lv.3 Valkyrie, Staff & Light C) and **Dozla** (Lv.5 Berserker)—completing all 26 playable characters!
2. **Special Loss Condition**: If the Green **Rausten Envoy** dies, it is instant Game Over! Escort the Envoy into the temple zone `(14..16, 4..6)` to enable Seize at `(15, 5)` (or hold 9 turns / rout all foes).
3. **Dual Choice (Turn 2 / Talk to Envoy / Temple Arrival)**:
  1. **Medical Aid (`STATE-RAUSTEN-MED`)**: **Full** (+1,500G, keeps Vendor & Ch.Final Medical Bishop), **Limited** (keeps Vendor & Bishop), **Refuse** (**immediately closes Vendor `(4, 2)` and cancels Ch.Final Medical Bishop!**).
  2. **Research Data (`STATE-RAUSTEN-DATA`)**: **Surrender** or **Joint Custody** avoid extra monsters; **Retain** spawns an extra Lv.5 Shadowshot Gorgon at `(16, 8)` in Ch.16 and a Lv.15 Crimson Eye Mogall at `(10, 4)` in Ch.Final!
4. Buy **Physic, Restore, and Elixirs** at Vendor `(4, 2)` (while open), loot chest `(14, 2)` for **Physic + 1,200G**, and defeat Boss **Holk** (Lv.7 Warrior, 50 HP / 20 Str). Clear grants **+800G**.

> 💡 Even if you plan to Refuse medical oversight, shop at `(4, 2)` on Turn 1 BEFORE the Turn 2 negotiation closes it!

## Recruitments & Talk Events

| Character | Class | Lv | Starting / Equipped Items | Recruitment Method |
| --- | --- | ---: | --- | --- |
| **[L'Arachel](Restoration-of-Grado-EN-Characters-Stats)** | Valkyrie | 3 | Mend, Restore, Divine | Joins automatically at Ch.15 opening as Lv.3 Valkyrie (Staff & Light rank C) |
| **[Dozla](Restoration-of-Grado-EN-Characters-Stats)** | Berserker | 5 | Battle Axe, Elixir | Joins automatically at Ch.15 opening as Lv.5 Berserker alongside L'Arachel |

## Villages, Houses, Chests & Shops

| Coords | Type | Contents / Reward | Trigger / Unlock Condition |
| --- | --- | --- | --- |
| `(14, 2)` | Chest | Physic + 1,200G | Open chest |
| `(4, 2)` | Vendor | Physic, Restore, Mend, Shine, Elixir (8 items) | Closes immediately if `MED = REFUSE` |
| `Talk / Clear` | Aid / Clear | Full Medical +1,500G; Clear +800G | Escort Envoy and clear chapter |

### Vendor `(4, 2)`

| Item | Rank | Uses | Price |
| --- | --- | ---: | ---: |
| Heal | E | 30 | 600G |
| Mend | D | 20 | 1,000G |
| Physic | B | 15 | 3,750G |
| Restore | C | 10 | 2,000G |
| Lightning | E | 35 | 630G |
| Shine | D | 30 | 900G |
| Vulnerary | - | 3 | 300G |
| Elixir | - | 3 | 3,000G |

## Chapter Strategic Choices & Consequences

### Ch.15 (Dual Choice 1): Rausten Medical Aid (`STATE-RAUSTEN-MED`)

| Option | Effects / Notes |
| --- | --- |
| **Full Medical Aid** | **+1,500G** aid, Vendor stays open, allied Physic/Restore Bishop joins Ch.Final; unlocks Artur×L'Arachel (SUP-038) variant. |
| **Bounded Medical Aid** | No extra gold, but keeps the Ch.15 Vendor open and retains the Ch.Final allied Medical Bishop. |
| **Refuse Oversight** | **Closes the Ch.15 Vendor immediately and cancels the Ch.Final Medical Bishop!** Unlocks Knoll×L'Arachel (SUP-016) variant. |

### Ch.15 (Dual Choice 2): Dark Stone Research Custody (`STATE-RAUSTEN-DATA`)

| Option | Effects / Notes |
| --- | --- |
| **Surrender Research** | Surrenders research to Rausten; prevents extra dark-monster nodes in Ch.16 and Ch.Final. |
| **Joint Custody** | Joint Grado–Rausten custody with no Ch.16/Ch.Final penalty spawns. |
| **Retain in Grado** | Retains data in Grado: **spawns an extra Lv.5 Shadowshot Gorgon at `(16, 8)` in Ch.16 AND a Lv.15 Crimson Eye Mogall at `(10, 4)` in Ch.Final!** |

➡️ [Story Arc, Strategic Choices & All Endings](Restoration-of-Grado-EN-Choices-Endings)

## Allied / Neutral NPC Units

| # | Character | Class | Lv | Coords | Starting / Equipped Items |
| --- | --- | --- | ---: | --- | --- |
| **`N1`** | Envoy | Bishop | 6 | `(6, 5)` | Mend |

## Enemy Roster (Normal/Hard Baseline)

| # | Character | Class | Lv | Coords | Starting / Equipped Items | Drop | AI Behavior |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| **`E1`** | Soldier | Fighter | 16 | `(11, 3)` | Steel Axe | — | Aggressive |
| **`E2`** | Soldier | Archer | 16 | `(12, 8)` | Steel Bow | — | Aggressive |
| **`E3`** | **[Boss] Holk** | Warrior | 7 | `(15, 5)` | Silver Axe, Steel Bow | Yes | Guard / Range |

## Reinforcements & Turn Triggers

- **Turn 2 Player**: Dual negotiation prompt.
- **Turn 4 Player**: Omen scene.
- **Turn 9 Player**: Timed defense clear.

---
⬅️ [Previous Chapter: Ch.14: Amelia's Village](Restoration-of-Grado-EN-Ch14) · 🏠 [Back to Grado Wiki Home](Restoration-of-Grado-EN) · [Next Chapter: Ch.16: The Southern Fissure](Restoration-of-Grado-EN-Ch16) ➡️

*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
