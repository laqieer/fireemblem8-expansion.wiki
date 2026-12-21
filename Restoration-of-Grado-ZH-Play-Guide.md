# 构建、多语言切换与游玩指南

🌐 **简体中文** | [English](Restoration-of-Grado-EN-Play-Guide) | [日本語](Restoration-of-Grado-JA-Play-Guide) · [返回攻略首页](Restoration-of-Grado-ZH)

## 1. 如何从源码构建 ROM

在 `fireemblem8-expansion` 仓库根目录执行以下命令即可构建包含**简体中文、English、日本語**三种语言的完整 32 MiB 发布版 ROM（首次构建请先运行 `./scripts/quickstart.sh` 安装 `arm-none-eabi` 工具链与 mGBA）：

```bash
# 构建默认三语主版本（primary：内置 en / ja / zh-Hans，32 MiB）
make FE8_PROJECT=restoration-of-grado -j$(nproc)
```

构建完成后，ROM 位于项目构建输出目录中（可通过 mGBA、RetroArch mGBA 核心或 GBA 烧录卡运行）。

## 2. 全部 4 种官方发布配置（Profile）

| 配置名 (`FE8_PROJECT_PROFILE`) | 内置语言 | 默认启动语言 | ROM 大小 | 适用场景 |
| --- | --- | --- | --- | --- |
| `primary`（默认推荐） | `en`, `ja`, `zh-Hans` | `en`（可游戏内随时切换） | 32 MiB | **三语完整版**，支持在游戏菜单中实时切换简中 / 英文 / 日文 |
| `zh-Hans-backup` | `en`, `zh-Hans` | `zh-Hans` | 32 MiB | 启动即默认**简体中文**的专用镜像 |
| `ja-backup` | `en`, `ja` | `ja` | 32 MiB | 启动即默认**日本語**的专用镜像 |
| `en-backup` | `en` | `en` | 32 MiB | 仅包含英文的轻量字体备份配置 |

指定备用配置的构建方式示例：

```bash
# 构建默认启动即为简体中文的版本
make FE8_PROJECT=restoration-of-grado FE8_PROJECT_PROFILE=zh-Hans-backup -j$(nproc)
```

## 3. 游戏内语言切换方法

1. 启动游戏，在标题画面或地图菜单中打开 **选项（Options / 環境設定 / 设置）** 菜单。
2. 移动至 **Language / 言語 / 语言** 选项，按左右方向键即可在 **English**、**日本語**、**简体中文** 之间实时切换。
3. 语言选择会自动保存至 GBA SRAM 偏好设置中；全 22 章剧情、UI 菜单、武器/职业/技能说明、44 组支援对话以及全结局文本均完整支持三语显示（内置全字符集 CJK 点阵字体）。

## 4. 基本操作按键

| GBA 按键 | 功能说明 |
| --- | --- |
| **十字键** | 移动光标 / 选择菜单与目标 |
| **A 键** | 确认 / 选中单位 / 对话翻页 |
| **B 键** | 取消 / 退出菜单 / 按住加快移动 |
| **L 键** | 快速切换至下一名尚未行动的我方单位 |
| **R 键** | 查看单位详细能力面板 / 查看武器与菜单说明 |
| **Select 键** | 查看全体敌方危险范围（若启用 Threat Range）或快速菜单 |
| **Start 键** | 跳过过场动画（注意：关键分支抉择点位于跳过保护边界之后，不会误跳过） |

## 5. 存档与新周目建议

- 本作使用独立存档世代 **Epoch 256**，与原版 FE8 存档互不兼容；请为《古拉德复兴录》使用全新的 `.sav` 存档文件。
- 所有重大战略抉择（如第2、6、8、10、11、13、14、15、18章）均有二次确认菜单，建议在**第18章制宪会场战前整备**单独保留一个手动存档，便于体验全部 **4 大平行国家结局**。
- 本仓库不直接分发预编译 ROM、原版游戏文件或补丁，请始终从本仓库源码自行编译游玩。

---
*本页数据自动提取自 `examples/restoration-of-grado/` 与框架数据表，与实际编译 ROM 一致。*
