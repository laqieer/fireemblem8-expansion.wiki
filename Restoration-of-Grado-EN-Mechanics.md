# Combat Formulas, Terrain, Weapon Triangle & Skills

🌐 [简体中文](Restoration-of-Grado-ZH-Mechanics) | **English** | [日本語](Restoration-of-Grado-JA-Mechanics) · [Back to Grado Wiki Home](Restoration-of-Grado-EN)

## 1. Core Combat Formulas

*Restoration of Grado* runs on the full GBA *Fire Emblem: The Sacred Stones* combat engine with every weapon, class, affinity, and terrain table active:

| Stat / Formula | Equation | Notes |
| --- | --- | --- |
| **Attack Speed (AS)** | `Spd - max(0, Weapon Wt - Con)` | Doubles when `Attacker AS >= Defender AS + 4` |
| **Physical Attack** | `Str + (Weapon Mt × Eff) + WTA + Support Atk` | Effectiveness multiplier is **×3** weapon Might in FE8 |
| **Magical Attack** | `Mag + (Tome Mt × Eff) + Magic Triangle + Support Atk` | Magic shares the `pow` stat slot |
| **Damage** | `max(0, Attack - (Def or Res + Terrain Def + Support Def))` | Critical hits multiply final damage by **×3** |
| **Hit Rate** | `Weapon Hit + (Skl × 2) + (Lck ÷ 2) + Triangle + Support Hit + S-Rank(+5)` | Uses GBA **2RN True Hit** (average of two 0–99 rolls) |
| **Avoid** | `(AS × 2) + Lck + Terrain Avo + Support Avo` | Displayed Hit = `clamp(Hit - Avo, 0, 100)` |
| **Critical Rate** | `Weapon Crit + (Skl ÷ 2) + Class Bonus + Support Crit + S-Rank(+5)` | Swordmaster & Berserker gain **+15% Crit** |
| **Critical Avoid** | `Lck + Support Dodge` | Displayed Crit = `max(0, Crit - Dodge)` |
| **Staff Healing** | `Base Staff Heal + Mag` | Heal = `10 + Mag`, Mend = `20 + Mag`, Physic = `10 + Mag` |
| **Long-Range Staves** | `max(5, Mag ÷ 2)` tiles | Applies to Physic, Warp, Rescue, and Status Staves |
| **Rescue Aid** | Foot: `Con - 1`; Male Mounted/Flier: `25 - Con`; Female Mounted/Flier: `20 - Con` | Can rescue when `Aid >= Target Con`; halves Skl & Spd while rescuing |

## 2. Class Skills & Special Actions

| Class | Skill / Action | Trigger & Effect |
| --- | --- | --- |
| **Swordmaster / Berserker** | Crit Boost | Passive **+15% Critical** rate |
| **Sniper** | Sure Shot | `Level%` activation: bypasses the hit roll for a guaranteed hit (normal damage; excluded on ballistae) |
| **Wyvern Knight** | Pierce | `Level%` activation: ignores enemy Defense completely |
| **General** | Great Shield | `Enemy Level%` activation: negates all incoming damage (0 dmg) |
| **Assassin** | Silencer | **50%** chance on a critical hit to instantly KO non-boss foes |
| **Bishop** | Slayer | **×3** weapon Might when attacking any Monster unit |
| **Summoner** | Summon | Conjures a 1-HP axe-wielding Phantom unit to bait or scout |
| **Thief / Rogue** | Steal / Pick | Steal non-weapon items from slower foes; Rogues open chests/doors **without keys** |
| **Dancer** | Dance | Refreshes an adjacent ally who has already acted |
| **Mounted / Flying** | Canto | Spend remaining movement after non-combat commands (Rescue, Trade, Visit, Chest, Shop) |

## 3. Restoration of Grado Custom Rules

1. **Amelia's Lord Authority**:
   - **Convoy (Supply)**: Unlocks from **Ch.2 onward** (including Ch.5; unavailable in Prologue & Ch.1); Amelia and any unit adjacent to her can access the Supply convoy.
   - **Seize**: Amelia can seize every chapter throne/gate; in **Ch.2**, active **Duessel** can also seize the Assembly Hall dais.
   - **Game Over Conditions**: Amelia's defeat always triggers Game Over. Chapter-specific loss conditions also apply in **Ch.11** (all grain wagons destroyed before delivery) and **Ch.15** (Rausten Envoy defeated).
2. **Core-4 Retirement vs. Permadeath**:
   - **Duessel, Natasha, Knoll, and Cormag** retreat wounded (`STATE-RETREAT-*`) instead of dying, locking them out of future deployment while altering later dialogue, choice availability (e.g. Ch.13 Cormag, Ch.15 Natasha/Knoll), and ending cards.
   - All **21 other allies** (explicitly including **L'Arachel** and **Rein**) suffer **true permadeath** with custom epilogue epitaphs if lost!
3. **3-Tier Difficulty Scaling**:
   - **Easy**: Enemies receive a `-2` to `-3` level malus (with direct bounded stat reductions on fixed-stat bosses so non-autoleveled bosses never accidentally gain stats) and fewer early reinforcements.
   - **Normal**: Balanced no-grind progression across all 22 chapters.
   - **Hard**: Enemies gain `+2` to `+3` bonus levels plus heavier reinforcement waves. Final Boss *Dream of Empire* scales across modes: Easy `HP66/Pow22/Spd16/Def20/Res20`, Normal `HP72/Pow24/Spd18/Def22/Res22`, Hard `HP78/Pow26/Spd20/Def24/Res24`.
4. **Save Compatibility Epoch 256**:
   - Uses dedicated Save Compatibility Epoch `256` within the standard 32 KiB GBA SRAM envelope (isolated from vanilla FE8 Epoch `2`) with built-in preflight state validation on normal and Suspend loads.

## 4. Weapon Triangle & Trinity of Magic (`weapontriangle.json`)

| Attacker | Defender | Hit | Atk |
| --- | --- | ---: | ---: |
| **Sword** | Lance | -15% | -1 |
| **Sword** | Axe | +15% | +1 |
| **Lance** | Axe | -15% | -1 |
| **Lance** | Sword | +15% | +1 |
| **Axe** | Sword | -15% | -1 |
| **Axe** | Lance | +15% | +1 |
| **Anima** | Dark | -15% | -1 |
| **Anima** | Light | +15% | +1 |
| **Light** | Anima | -15% | -1 |
| **Light** | Dark | +15% | +1 |
| **Dark** | Light | -15% | -1 |
| **Dark** | Anima | +15% | +1 |

## 5. Terrain Defense, Avoid & Resistance Bonuses (`terrainstats.json`)

| Terrain | Avoid | Def | Res |
| --- | ---: | ---: | ---: |
| **Plains** | +0% | +0 | +0 |
| **Road** | +0% | +0 | +0 |
| **Forest** | +20% | +1 | +0 |
| **Thicket** | +30% | +2 | +0 |
| **Mountain** | +30% | +1 | +0 |
| **Peak** | +40% | +2 | +0 |
| **Fort** | +20% | +2 | +0 |
| **Gate** | +20% | +3 | +0 |
| **Throne** | +30% | +3 | +5 |
| **Pillar** | +20% | +1 | +0 |
| **Floor** | +0% | +0 | +0 |
| **Magic Seal** | +0% | +0 | +10 |
| **Village** | +10% | +0 | +0 |
| **House** | +10% | +0 | +0 |
| **Armory** | +10% | +0 | +0 |
| **Vendor** | +10% | +0 | +0 |
| **Arena** | +10% | +0 | +0 |
| **Sand** | +5% | +0 | +0 |
| **Desert** | +5% | +0 | +0 |
| **River** | +0% | +0 | +0 |
| **Sea** | +10% | +0 | +0 |
| **Lake** | +10% | +0 | +0 |
| **Bridge** | +0% | +0 | +0 |
| **Ruins** | +0% | +0 | +0 |
| **Stairs** | +0% | +0 | +0 |
| **Chest** | +0% | +0 | +0 |
| **Wall** | +20% | +1 | +0 |
| **Cliff** | +0% | +0 | +0 |

---
*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
