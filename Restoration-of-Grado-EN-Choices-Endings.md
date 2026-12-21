# Story Arc, Strategic Choices & All Endings

🌐 [简体中文](Restoration-of-Grado-ZH-Choices-Endings) | **English** | [日本語](Restoration-of-Grado-JA-Choices-Endings) · [Back to Grado Wiki Home](Restoration-of-Grado-EN)

## Gaiden Chapter Unlock Conditions

| Gaiden Chapter | Unlocked In | Exact Unlock Condition | Key Rewards & Impact |
| --- | --- | --- | --- |
| **Ch.5x: Unsent Letters** | Ch.5 | Open **Lyon's Research Box chest at `(8, 2)`** (`GRADO_FLAG_CH05X_OPEN = 1`) before seizing the archive. | Read Lyon's unsent letters, inspect Final Desk `(11, 2)` for an **Energy Ring (+2 Str/Mag)**, and loot `1,000G` from chest `(10, 9)`. |
| **Ch.18x: May Everyone Be Happy** | Ch.17 | Visit the **Prayer Stele at `(10, 2)`** in the Imperial Tomb (`GRADO_FLAG_CH18X_OPEN = 1`), then clear Ch.18 to enter before Ch.Final. | Step on all 5 Memory Axes, loot **Elixir + 1,500G** at `(9, 10)`, and unlock Amelia's special Ch.18x solo ending overlay! |

## Ch.18 Human Antagonist Resolutions

| Antagonist | Possible Outcomes | Exact Trigger | Endgame & Epilogue Impact |
| --- | --- | --- | --- |
| **Regent Roderich** | **Captured (`CAPTURED`)** | In Ch.18, have **Amelia** or **Duessel** **Talk** to Roderich and confirm non-lethal capture. | Clean constitutional trial; **avoids** the Ch.Final Martyr Paladin spawn. |
| | **Killed (`KILLED`)** | Defeat Roderich in combat (0 HP). | **Spawns an extra Spear Paladin (Martyr Wave) in Ch.Final!** |
| | **Exiled (`EXILED`)** | Survive Turn 10 defense without killing or capturing him. | Flees into exile; no Ch.Final penalty wave. |
| **Count Lund** | **Abandoned (`ABANDONED`)** | Keep **Elwin** alive in Ch.14 → Visit holding cell `(16, 10)` in Ch.18 to free Elwin → Elwin's testimony seals the exits from Turn 5+ when Lund tries to flee! | Exposed publicly; abandoned by his backers. |
| | **Captured / Defeated** | Defeat Lund directly on the map. | Apprehended on site. |
| | **Escaped (`ESCAPED`)** | Fail to free Elwin and let Lund reach the southeast exit `(17..18, 10..12)` on Turn 5+. | Escapes abroad, casting a shadow in the epilogue. |

## Ch.Final Concrete Consequence Waves (`FEAT-DREAM-READ`)

There is **no hidden morality meter** and **no single "True Ending."** Instead, *Dream of Empire* reads exact individual campaign flags at Ch.Final opening:

| Prior Campaign Flag | Exact Ch.Final Battlefield Consequence |
| --- | --- |
| Ch.10 **Seal Records (`TRUTH = SEALED`)** | Spawns an extra **Lv.13 Gorgon (Shadowshot)** at `(5, 5)` |
| Ch.11 **Feed Capital (`RATION = CAPITAL`)** | Spawns an extra **Lv.13 Wight (Silver Lance)** at `(14, 5)` |
| Ch.15 **Retain Research (`RAUSTEN-DATA = RETAIN`)** | Spawns an extra **Lv.15 Mogall (Crimson Eye)** at `(10, 4)` |
| Ch.18 **Roderich Killed (`RODERICH = KILLED`)** | Spawns an extra **Lv.14 Paladin (Spear)** at `(14, 9)` |
| Ch.15 **Refuse Medical Aid (`RAUSTEN-MED = REFUSE`)** | **Cancels** the allied Rausten Medical Bishop (Physic + Restore) at `(7, 11)`! |

## The 4 Parallel National Endings & Character Epilogues

1. **4 Equal Parallel National Endings**: Selected at the end of Ch.18 via `STATE-DIRECTION` (**Central Republic**, **Federated Autonomy**, **Treaty Protectorate**, or **Civic Reckoning**). Every national ending dynamically assembles **14 conditional overlay domains** reflecting delegate survival, all 9 earlier policy choices, Roderich/Lund outcomes, and core-veteran retirements.
2. **Solo & Paired Character Endings**:
   - All **26 playable characters** have authored solo endings (plus dedicated retirement cards for the 4 core veterans and permadeath epitaphs for all 21 other allies).
   - Reaching **A-Support** between any of the **44 adopted support pairs** (with both partners alive and unretired) plays their authored **Paired Ending**. Furthermore, **7 paired endings** and **24 solo ending overlays** dynamically react to your political and gaiden choices!

## 1. All 10 Major Strategic & Political Choices

### [CH02](Restoration-of-Grado-EN-Ch02) — Ch.2: Interim Legitimacy Mandate (`STATE-LEGITIMACY`)

| Option | Effects / Notes |
| --- | --- |
| **Regent's rule** | Wavering garrison turns Green immediately; Capital Armory opens Turn 2; lightest reinforcements (no Wave 2). |
| **Council rule** | Default balanced path: Capital Armory opens Turn 4; standard reinforcement waves. |
| **Local rule** | Capital Armory delayed to Turn 5; spawns an extra holdout wyvern in Ch.3. |

### [CH06](Restoration-of-Grado-EN-Ch06) — Ch.6: Renais Relief Accord (`STATE-RENAIS`)

| Option | Effects / Notes |
| --- | --- |
| **Full Accord** | Immediate **+2,000G** grant plus **+1,000G** post-prep subsidy in Ch.11; shapes diplomatic epilogue overlay. |
| **Limited Pact** | Immediate **+1,000G** grant (no Ch.11 subsidy) while preserving equal-sovereignty terms. |
| **Stand Alone** | 0G gold grant for strict self-reliance (the 4 Renais allies recruited at opening remain in your army). |

### [CH08](Restoration-of-Grado-EN-Ch08) — Ch.8: Salt Road Customs Settlement (`STATE-SALTROAD`)

| Option | Effects / Notes |
| --- | --- |
| **Direct Rule** | Centralized takeover of Salt Road; unlocks Halric's suppress solo ending variant and adds Ch.14 hostility. |
| **Shared Charter** | Balanced tax-reduction charter shared between crown and merchants. |
| **Local Guilds** | Grants regional guild autonomy; unlocks Rein solo, Rein×Reva (SUP-033), and Tana×Rein (SUP-046) ending variants. |

### [CH10](Restoration-of-Grado-EN-Ch10) — Ch.10: War-Crimes Archive Disclosure (`STATE-TRUTH`)

| Option | Effects / Notes |
| --- | --- |
| **Full Public** | Requires ≥1 surviving witness. Unlocks Vera's Truth ending variant; avoids Ch.Final Witness wave. |
| **Limited Truth** | Partial disclosure balancing stability and accountability. |
| **Seal Records** | Seals records (forced if all witnesses die): **spawns an extra Shadowshot Gorgon wave in Ch.Final!** |

### [CH11](Restoration-of-Grado-EN-Ch11) — Ch.11: Winter Famine Rationing (`STATE-RATION`)

| Option | Effects / Notes |
| --- | --- |
| **Feed Capital** | Prioritizes the capital: **spawns an extra Silver Lance Wight wave in Ch.Final!** |
| **Feed Frontier** | Prioritizes frontier famine relief; improves Ch.13 refugee resilience and epilogue welfare. |
| **Split Evenly** | Even distribution across all provinces with no Ch.Final penalty wave. |

### [CH13](Restoration-of-Grado-EN-Ch13) — Ch.13: Future of the Wyvern Corps (`STATE-WYVERN`)

| Option | Effects / Notes |
| --- | --- |
| **People's Shield** | Reforms into rescue-defense corps; grants +500G in Ch.16 and unlocks Falk & Cormag×Falk (SUP-017) ending variants. |
| **Standing Army** | Retains the corps as a formal standing national military wing. |
| **Minimal Guard** | Minimizes/disbands the corps (degraded default if Cormag retired); unlocks Falk's disband solo ending. |

### [CH14](Restoration-of-Grado-EN-Ch14) — Ch.14: Governance of Silva Village (`STATE-VILLAGE`)

| Option | Effects / Notes |
| --- | --- |
| **Local Self-Rule** | Grants village self-rule; unlocks Reva solo & Amelia×Reva (SUP-010) paired ending variants. |
| **Direct Garrison** | Establishes a direct regular garrison; unlocks Reva's garrison solo ending variant. |
| **Mediated Charter** | Establishes a mediated charter balancing local elders and central oversight. |

### [CH15](Restoration-of-Grado-EN-Ch15) — Ch.15 (Dual Choice 1): Rausten Medical Aid (`STATE-RAUSTEN-MED`)

| Option | Effects / Notes |
| --- | --- |
| **Full Medical Aid** | **+1,500G** aid, Vendor stays open, allied Physic/Restore Bishop joins Ch.Final; unlocks Artur×L'Arachel (SUP-038) variant. |
| **Bounded Medical Aid** | No extra gold, but keeps the Ch.15 Vendor open and retains the Ch.Final allied Medical Bishop. |
| **Refuse Oversight** | **Closes the Ch.15 Vendor immediately and cancels the Ch.Final Medical Bishop!** Unlocks Knoll×L'Arachel (SUP-016) variant. |

### [CH15](Restoration-of-Grado-EN-Ch15) — Ch.15 (Dual Choice 2): Dark Stone Research Custody (`STATE-RAUSTEN-DATA`)

| Option | Effects / Notes |
| --- | --- |
| **Surrender Research** | Surrenders research to Rausten; prevents extra dark-monster nodes in Ch.16 and Ch.Final. |
| **Joint Custody** | Joint Grado–Rausten custody with no Ch.16/Ch.Final penalty spawns. |
| **Retain in Grado** | Retains data in Grado: **spawns an extra Lv.5 Shadowshot Gorgon at `(16, 8)` in Ch.16 AND a Lv.15 Crimson Eye Mogall at `(10, 4)` in Ch.Final!** |

### [CH18](Restoration-of-Grado-EN-Ch18) — Ch.18: New Grado Constitutional Direction (Selects the 4 National Endings!) (`STATE-DIRECTION`)

| Option | Effects / Notes |
| --- | --- |
| **Central Republic** | Selects the **Central Republic** National Ending; unlocks Odo & Perrin Central solo variants. |
| **Federated Autonomy** | Selects the **Federated Autonomy** National Ending; unlocks Perrin Autonomy solo variant. |
| **Treaty Protectorate** | Selects the **Treaty Protectorate** National Ending; unlocks Natasha & Cormag×Tana (SUP-019) Foreign variants. |
| **Civic Reckoning** | Selects the **Civic Reckoning** National Ending; unlocks Odo Reckoning solo variant. |

## 2. The 4 Parallel National Endings (`SCN-ENDING-*`)

### Central Republic (`STATE-DIRECTION = CENTRAL`)

> The Dream of the Empire was sealed. Grado chose a strong central government. A single chain of command was established once more.

### Federated Autonomy (`STATE-DIRECTION = AUTONOMY`)

> The Dream of the Empire was sealed. Grado chose local self-rule. Power returned to the provinces, no longer held by one person.

### Treaty Protectorate (`STATE-DIRECTION = FOREIGN`)

> The Dream of the Empire was sealed. Grado chose to rebuild with foreign aid. Neighboring nations and the church held up the work of reconstruction.

### Civic Reckoning (`STATE-DIRECTION = RECKONING`)

> The Dream of the Empire was sealed. Grado chose an independent reckoning. It would reveal the truth and bear its own reparations.

## 3. State-Dependent Paired & Solo Ending Variants

| Type | ID / Character | Trigger / Unlock Condition |
| --- | --- | --- |
| Paired Ending | `SUP-010-SELF` (Amelia × Reva) | `GRADO_FLAG_CH14_SELF` |
| Paired Ending | `SUP-016-MED-REFUSE` (Knoll × L'Arachel) | `GRADO_FLAG_CH15_MED_REFUSE` |
| Paired Ending | `SUP-017-WYVERN-SHIELD` (Cormag × Falk) | `GRADO_FLAG_CH13_SHIELD` |
| Paired Ending | `SUP-019-FOREIGN` (Cormag × Tana) | `GRADO_FLAG_CH18_DIR_FOREIGN` |
| Paired Ending | `SUP-033-AUTONOMY` (Rein × Reva) | `GRADO_FLAG_CH08_AUTONOMY` |
| Paired Ending | `SUP-038-MED-FULL` (Artur × L'Arachel) | `GRADO_FLAG_CH15_MED_FULL` |
| Paired Ending | `SUP-046-AUTONOMY` (Tana × Rein) | `GRADO_FLAG_CH08_AUTONOMY` |
| Character | `AMELIA-CH18X` (Amelia) | `GRADO_FLAG_CH18X_OPEN` (set) |
| Character | `DUESSEL-RETIRED` (Duessel) | `GRADO_STATE_RETREAT_DUESSEL` (set) |
| Character | `KNOLL-RETIRED` (Knoll) | `GRADO_STATE_RETREAT_KNOLL` (set) |
| Character | `CORMAG-RETIRED` (Cormag) | `GRADO_STATE_RETREAT_CORMAG` (set) |
| Character | `NATASHA-FOREIGN` (Natasha) | `GRADO_STATE_RETREAT_NATASHA` (not set) AND `GRADO_FLAG_CH18_DIR_FOREIGN` |
| Character | `NATASHA-RETIRED` (Natasha) | `GRADO_STATE_RETREAT_NATASHA` (set) |
| Character | `ODO-CENTRAL` (Odo) | `GRADO_FLAG_CH18_DIR_CENTRAL` |
| Character | `ODO-RECKONING` (Odo) | `GRADO_FLAG_CH18_DIR_RECKONING` |
| Character | `REVA-SELF` (Reva) | `GRADO_FLAG_CH14_SELF` |
| Character | `REVA-GARRISON` (Reva) | `GRADO_FLAG_CH14_GARRISON` |
| Character | `REIN-AUTONOMY` (Rein) | `GRADO_FLAG_CH08_AUTONOMY` |
| Character | `ELNA-NATASHA-RETIRED` (Elna) | `GRADO_STATE_RETREAT_NATASHA` (set) |
| Character | `FALK-SHIELD` (Falk) | `GRADO_FLAG_CH13_SHIELD` |
| Character | `FALK-DISBAND` (Falk) | `GRADO_FLAG_CH13_DISBAND` |
| Character | `PERRIN-CENTRAL` (Perrin) | `GRADO_FLAG_CH18_DIR_CENTRAL` |
| Character | `PERRIN-AUTONOMY` (Perrin) | `GRADO_FLAG_CH18_DIR_AUTONOMY` |
| Character | `VERA-TRUTH` (Vera) | `GRADO_FLAG_CH10_FULL` |
| Character | `VERA-KNOLL-RETIRED` (Vera) | `GRADO_STATE_RETREAT_KNOLL` (set) |
| Character | `VERA-TRUTH-KNOLL-RETIRED` (Vera) | `GRADO_FLAG_CH10_FULL` AND `GRADO_STATE_RETREAT_KNOLL` (set) |
| Character | `HALRIC-SUPPRESS` (Halric) | `GRADO_FLAG_CH08_SUPPRESS` |
| Character | `VANESSA-FOREIGN` (Vanessa) | `GRADO_FLAG_CH18_DIR_FOREIGN` |
| Character | `LARACHEL-MED-FULL` (L'Arachel) | `GRADO_FLAG_CH15_MED_FULL` |
| Character | `LARACHEL-MED-REFUSE` (L'Arachel) | `GRADO_FLAG_CH15_MED_REFUSE` |
| Character | `TANA-FOREIGN` (Tana) | `GRADO_FLAG_CH18_DIR_FOREIGN` |

---
*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
