# Fire Emblem 8 Expansion

🌐 **English** | [日本語](Home-JA) | [简体中文](Home-ZH)

Welcome to the project wiki for [`fireemblem8-expansion`](https://github.com/laqieer/fireemblem8-expansion), a **GitHub template repository** and modern GCC/AAPCS framework for building your own Fire Emblem: The Sacred Stones expansion projects.

> **Documentation policy:** for the core framework, the versioned Markdown files in the repository (`docs/`, `docs/ja/`, `docs/zh-Hans/`) remain the authoritative technical documentation and are checked by CI across **English**, **Japanese**, and **Simplified Chinese**. For the playable example campaign (**Restoration of Grado**), this wiki also hosts complete trilingual player walkthroughs and game data generated directly from the repository's live game sources.

## Example Project Player Wiki — Restoration of Grado

Complete chapter-by-chapter walkthroughs (22 chapters), character recruitment, base stats, growth rates & Lv.20 averages, class caps & promotions, weapons & items, shops & chests, supports, combat formulas, branching choices, and all endings in all **3 supported in-game languages**:

| Language | Player Wiki Portal | Direct Highlights |
| --- | --- | --- |
| **简体中文 (Simplified Chinese)** | [《古拉德复兴录》攻略与资料首页](Restoration-of-Grado-ZH) | [与原版区别](Restoration-of-Grado-ZH-Differences) · [人物加入](Restoration-of-Grado-ZH-Characters-Recruitment) · [全武器道具](Restoration-of-Grado-ZH-Items) · [分支与结局](Restoration-of-Grado-ZH-Choices-Endings) |
| **English** | [Restoration of Grado — Walkthrough & Data Home](Restoration-of-Grado-EN) | [Differences vs FE8](Restoration-of-Grado-EN-Differences) · [Recruitment](Restoration-of-Grado-EN-Characters-Recruitment) · [Weapons & Items](Restoration-of-Grado-EN-Items) · [Choices & Endings](Restoration-of-Grado-EN-Choices-Endings) |
| **日本語 (Japanese)** | [『グラド復興記』攻略＆データベース トップ](Restoration-of-Grado-JA) | [原作との違い](Restoration-of-Grado-JA-Differences) · [仲間加入表](Restoration-of-Grado-JA-Characters-Recruitment) · [武器・アイテム](Restoration-of-Grado-JA-Items) · [分岐・ED一覧](Restoration-of-Grado-JA-Choices-Endings) |

## Start your own project (Template repository)

[`fireemblem8-expansion`](https://github.com/laqieer/fireemblem8-expansion) is configured as a **GitHub template repository** for building your own Fire Emblem: The Sacred Stones ROM hack or campaign. Click **[Use this template](https://github.com/laqieer/fireemblem8-expansion/generate)** (**Create a new repository**) on GitHub, or create and initialize your repository with the GitHub CLI:

```bash
gh repo create my-fe8-project --template laqieer/fireemblem8-expansion --public --clone
cd my-fe8-project
git submodule update --init --recursive
./scripts/quickstart.sh
```

Pass `--private` instead of `--public` for a private repository (fork only when contributing back to the framework itself). Next, customize `EXPANSION_ROM_TITLE`, `EXPANSION_ROM_GAME_CODE`, `EXPANSION_ROM_MAKER_CODE`, and `EXPANSION_SAVE_COMPAT_EPOCH` in `config.mk`, persist optional features/locales with `./configure`, and author your content directly or as an isolated `FE8_PROJECT` profile. See the [quick-start & template guide](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/quickstart.md), keep copyrighted ROMs/saves/patches out of Git (`python3 scripts/artifact_guard.py --revision HEAD`), and share finished work in [Projects Built on Fire Emblem 8 Expansion](Projects-Built-on-FE8-Expansion).

## Quick start (Framework)

From a repository checkout:

```bash
./scripts/quickstart.sh
```

This installs or verifies the supported modern toolchain, builds the release ROM, and runs the deterministic boot check. The original agbcc build remains available only through the explicit archival path.

- [Full quick-start guide](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/quickstart.md)
- [Supported hosts, toolchains, and targets](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/framework-support.md)
- [Repository README](https://github.com/laqieer/fireemblem8-expansion/blob/master/README.md)

## Contributor paths

| Goal | Authoritative guide |
| --- | --- |
| Start your own project from this GitHub template | [Quick-start & template guide](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/quickstart.md) |
| Understand the framework | [Architecture](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/architecture.md) |
| Author characters, classes, items, chapters, and events | [Generated-data tutorial](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/generated_data_tutorial.md) |
| Enable or extend starter mechanics and Threat Range | [Starter features](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/starter_features.md) |
| Author expansion UI text and locale catalogs | [Localization](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/localization.md) |
| Keep README, docs, and Wiki synchronized across EN / JA / ZH-Hans | [Multilingual documentation sync](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/multilingual_docs.md) |
| Debug or add deterministic runtime scenarios | [Debug tools](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/debugtools.md) and [gba-playtest](https://github.com/laqieer/fireemblem8-expansion/blob/master/tools/gba-playtest/README.md) |
| Contribute code or documentation | [Contribution guide](https://github.com/laqieer/fireemblem8-expansion/blob/master/CONTRIBUTING.md) |
| Perform archival byte-matching work | [Archival decomp guide](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/archival-decomp.md) |

## Supported and archival lanes

- **Supported:** modern `arm-none-eabi` GCC with AAPCS. A bare `make` builds and boot-verifies this lane.
- **Archival:** agbcc matching through `make legacy` or `./scripts/quickstart.sh --legacy`. It is not a release framework lane.

See the [documentation index](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/README.md) for every maintained guide and subsystem reference.

Explore community and example works in [Projects Built on Fire Emblem 8 Expansion](Projects-Built-on-FE8-Expansion) — built something on this framework? Feel free to add your project!

## Legal and release boundary

The build requires no original ROM. A legally obtained `baserom.gba` is optional and used only for archival disassembly comparison. Do not distribute ROMs, saves, savestates, patches, generated binary outputs, or unapproved game assets.

The repository currently publishes source development on `master`; a public versioned release remains subject to the repository's provenance and human approval gates.

- [Project governance](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/project-governance.md)
- [Issue resolution policy](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/issue-resolution-policy.md)
- [Multilingual documentation sync](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/multilingual_docs.md)
