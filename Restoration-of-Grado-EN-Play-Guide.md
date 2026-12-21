# How to Build, Switch Languages & Play

🌐 [简体中文](Restoration-of-Grado-ZH-Play-Guide) | **English** | [日本語](Restoration-of-Grado-JA-Play-Guide) · [Back to Grado Wiki Home](Restoration-of-Grado-EN)

## 1. Building the ROM from Source

From the root of `fireemblem8-expansion` (after running `./scripts/quickstart.sh` once to install the modern `arm-none-eabi` toolchain and mGBA), build the complete trilingual 32 MiB ROM with:

```bash
# Build the default trilingual primary release (en, ja, zh-Hans; 32 MiB)
make FE8_PROJECT=restoration-of-grado -j$(nproc)
```

Launch the resulting `.gba` ROM in mGBA, RetroArch (mGBA core), or GBA flashcart hardware.

## 2. Supported Build Profiles

| Profile (`FE8_PROJECT_PROFILE`) | Included Locales | Default Locale | ROM Size | Purpose |
| --- | --- | --- | --- | --- |
| `primary` *(default)* | `en`, `ja`, `zh-Hans` | `en` (switchable in-game) | 32 MiB | **Full trilingual release** supporting live switching between English, Japanese, and Simplified Chinese |
| `zh-Hans-backup` | `en`, `zh-Hans` | `zh-Hans` | 32 MiB | Boots directly into **Simplified Chinese** |
| `ja-backup` | `en`, `ja` | `ja` | 32 MiB | Boots directly into **Japanese** |
| `en-backup` | `en` | `en` | 32 MiB | English-only profile without CJK font tables |

Example building a specific backup profile:

```bash
make FE8_PROJECT=restoration-of-grado FE8_PROJECT_PROFILE=ja-backup -j$(nproc)
```

## 3. Switching Languages In-Game

1. Open the **Options** menu from the map menu or title/prep screen.
2. Scroll to **Language** and press Left/Right to toggle live between **English**, **日本語 (Japanese)**, and **简体中文 (Simplified Chinese)**.
3. Your choice persists in SRAM preferences. Every chapter title, UI label, weapon/class description, story scene, choice prompt, all 132 support conversations, and all ending scripts render natively in all three languages using the project's full-corpus CJK fonts.

## 4. Controls Quick Reference

| GBA Input | Action |
| --- | --- |
| **D-Pad** | Move cursor / navigate menus and targets |
| **A** | Confirm / select unit / advance dialogue |
| **B** | Cancel / back out / hold to speed up cursor & animations |
| **L** | Cycle to the next unacted player unit |
| **R** | Inspect unit stat screen / item & UI help boxes |
| **Select** | Map quick actions / danger zone toggle |
| **Start** | Skip cutscenes (major political choices sit safely after the skip boundary so you will never accidentally skip a decision) |

## 5. Save & Playthrough Tips

- *Restoration of Grado* uses **Save Compatibility Epoch 256** (separate from vanilla FE8 Epoch 2). Start with a clean `.sav` file rather than loading a vanilla Sacred Stones save.
- Keep a dedicated save file before **Ch.18** so you can easily replay the 4-way constitutional choice and view all **4 parallel National Endings** (`Central Republic`, `Federated Autonomy`, `Treaty Protectorate`, `Civic Reckoning`).
- In accordance with repository policy, prebuilt ROMs and patches are not distributed here—always compile cleanly from source.

---
*Data on this page is generated directly from `examples/restoration-of-grado/` and framework tables to match the compiled ROM.*
