# Fire Emblem 8 Expansion

🌐 [English](Home) | [日本語](Home-JA) | **简体中文**

欢迎访问 [`fireemblem8-expansion`](https://github.com/laqieer/fireemblem8-expansion) 项目 Wiki。这是一个基于现代 GCC/AAPCS 工具链构建《火焰之纹章：圣魔之光石》扩展作品的开发框架。

> **文档策略：** 对于核心框架，仓库中受版本控制的 Markdown 文件（`docs/`、`docs/ja/`、`docs/zh-Hans/`）始终是权威技术文档，并由 CI 强制校验**英文、日文与简体中文**内容同步。对于内置可游玩示例战役（**《古拉德复兴录》 / Restoration of Grado**），本 Wiki 同时托管直接从仓库源码数据生成的完整三语玩家攻略与资料库。

## 示例作品玩家 Wiki — 《古拉德复兴录》(Restoration of Grado)

包含全部 22 章图文攻略、角色加入条件、初始能力、成长率与 Lv.20 期望值、职业上限与转职加成、武器道具、商店宝箱、支援对话、战斗公式、剧情分支及全部结局，完整支持**游戏内置全部 3 种语言**：

| 语言 | 玩家 Wiki 首页 | 常用直达入口 |
| --- | --- | --- |
| **简体中文 (Simplified Chinese)** | [《古拉德复兴录》攻略与资料首页](Restoration-of-Grado-ZH) | [与原版区别](Restoration-of-Grado-ZH-Differences) · [人物加入](Restoration-of-Grado-ZH-Characters-Recruitment) · [全武器道具](Restoration-of-Grado-ZH-Items) · [分支与结局](Restoration-of-Grado-ZH-Choices-Endings) |
| **English** | [Restoration of Grado — Walkthrough & Data Home](Restoration-of-Grado-EN) | [Differences vs FE8](Restoration-of-Grado-EN-Differences) · [Recruitment](Restoration-of-Grado-EN-Characters-Recruitment) · [Weapons & Items](Restoration-of-Grado-EN-Items) · [Choices & Endings](Restoration-of-Grado-EN-Choices-Endings) |
| **日本語 (Japanese)** | [『グラド復興記』攻略＆データベース トップ](Restoration-of-Grado-JA) | [原作との違い](Restoration-of-Grado-JA-Differences) · [仲間加入表](Restoration-of-Grado-JA-Characters-Recruitment) · [武器・アイテム](Restoration-of-Grado-JA-Items) · [分岐・ED一覧](Restoration-of-Grado-JA-Choices-Endings) |

## 快速开始（框架）

在仓库根目录运行：

```bash
./scripts/quickstart.sh
```

该脚本会自动安装或验证受支持的现代工具链，构建 Release ROM，并执行确定性启动检查。原版 agbcc 构建仅作为显式的归档路径保留。

- [完整快速开始指南](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/quickstart.md)
- [支持的主机、工具链与构建目标](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/framework-support.md)
- [仓库 README（简体中文）](https://github.com/laqieer/fireemblem8-expansion/blob/master/README.zh-Hans.md)

## 贡献者指引

| 目标 | 权威文档 |
| --- | --- |
| 了解框架整体架构 | [架构概览](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/architecture.md) |
| 编写角色、职业、道具、章节与事件数据 | [生成数据教程](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/generated_data_tutorial.md) |
| 启用或扩展入门机制与危险范围显示 | [入门特性](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/starter_features.md) |
| 编写扩展 UI 文本与多语言目录 | [本地化指南](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/localization.md) |
| 保持 README、文档与 Wiki 的英/日/中三语同步 | [多语言文档同步指南](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/multilingual_docs.md) |
| 调试或编写确定性运行时测试场景 | [调试工具](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/debugtools.md) 与 [gba-playtest](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/gba-playtest.md) |
| 贡献代码或文档 | [贡献指南](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/CONTRIBUTING.md) |
| 执行归档用字节一致反编译匹配工作 | [归档反编译指南](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/archival-decomp.md) |

## 受支持路径与归档路径

- **受支持路径：** 采用 AAPCS 的现代 `arm-none-eabi` GCC。直接运行 `make` 即可构建并完成启动验证。
- **归档路径：** 通过 `make legacy` 或 `./scripts/quickstart.sh --legacy` 执行 agbcc 字节匹配构建，不属于发布框架路径。

所有受维护指南与子系统参考请查阅[文档索引](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/README.md)。

查看内置示例与社区作品请访问[基于 Fire Emblem 8 Expansion 构建的项目列表](Projects-Built-on-FE8-Expansion-ZH) — 欢迎将你基于本框架构建的项目加入展示！

## 法律与发布边界

构建过程不需要原版 ROM。合法获取的 `baserom.gba` 为可选项，仅用于归档反汇编对比。请勿分发 ROM、存档、即时存档、补丁、生成二进制产物或未经批准的游戏资源。

本仓库当前在 `master` 分支进行源码开发；公开版本发布仍受仓库来源验证与人工审批门槛约束。

- [项目治理](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/project-governance.md)
- [Issue 解决策略](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/issue-resolution-policy.md)
- [多语言文档同步指南](https://github.com/laqieer/fireemblem8-expansion/blob/master/docs/zh-Hans/multilingual_docs.md)
