# 与原版《圣魔之光石》的主要区别

🌐 **简体中文** | [English](Restoration-of-Grado-EN-Differences) | [日本語](Restoration-of-Grado-JA-Differences) · [返回攻略首页](Restoration-of-Grado-ZH)

如果你熟悉 GBA 官方原版《火焰之纹章：圣魔之光石》（FE8），游玩《古拉德复兴录》前请务必重点关注以下改动！本作基于原版引擎构建，但从战役结构、主角权限、阵亡规则、角色平衡、支援系统到分支结局均进行了深度重制。

## 1. 核心系统与流程差异总览

| 维度 | 官方原版《圣魔之光石》（FE8） | 《古拉德复兴录》（Restoration of Grado） | 玩家注意事项 |
| --- | --- | --- | --- |
| **战役与地图** | 序章 + 第1～20章 + 终章（含第8章后艾瑞柯/艾弗拉姆双路线分歧）；开放自由遭遇战、维尔尼之塔与拉格杜遗迹 | **全 22 章原创战后主线**（序章 + 第1～18章 + **第5章外传** + **第18章外传** + 终章），22 张按圣魔原版图块拼接规则精制的多地形原创地图（完整 3×3 / 3×2 城门村落、室内王城回廊、沙漠绿洲、皇陵下沉水池等），无双线分歧与塔/遗迹刷级 | 属于紧凑的**无刷级设计**，请合理分配经验、善用商店与宝箱，并务必拿齐两个外传触发点！ |
| **主角与制压** | 艾瑞柯 / 艾弗拉姆；运输队随主帅出击自动解锁 | **阿米莉娅**为唯一领主（`CA_LORD`），自**第2章**起兼任**运输队**（含第5章，本人及相邻队友均可存取），负责全章制压；**第2章**活跃杜塞尔亦可制压 | 不要把阿米莉娅当作原版脆弱的“新人兵”雪藏——她是本作唯一不能阵亡的主角且开局就很强！ |
| **败北与阵亡判定** | 艾瑞柯/艾弗拉姆阵亡 Game Over；海因斯、拉切尔、梅尔等多名重要角色战败仅负伤隐退 | 仅**阿米莉娅**阵亡直接 Game Over（另：第11章粮车全灭、第15章特使阵亡亦败北）；**仅核心4将（杜塞尔、娜塔莎、克诺鲁、科玛古）负伤隐退**；**拉切尔、莱因（占用海因斯栏位）及全部其余 19 人均为永久阵亡！** | **特别警告**：拉切尔在本作会永久死亡！而核心4将隐退虽不 Game Over，但会永久剥夺出击权并导致第13/15/18章选项降级或关闭。 |
| **支援系统** | 原版角色支援表；相邻成长极慢（通常需 40～80+ 回合达到 A 级），部分配对无双人结局 | **完全清除原版支援**，重制为 **44 组互惠支援（132 段全新三语对话）**；核心5将每人 5 位对象，其余 21 人每人 3 位；成长极快（`15/+8` 需 9/19/29 回合，后期角色 `25/+15` 仅需 **4/10/16 回合**！），**44 组全部拥有双人结局** | 原版中如阿米莉娅×弗朗茨/梅米/尤恩等配对已不存在；请按本作[支援表](Restoration-of-Grado-ZH-Supports)规划站位，很容易在通关前刷出多组 A 级支援！ |
| **抉择与结局** | 单一线性主结局（无政策选项）；除双主角路线外无重大政治分支 | **10 项重大政策抉择**（带防误跳过边界与二次确认）直接影响商店开闭、友军/敌军配置、终章 4 组实名因果波（`FEAT-DREAM-READ`）、**4 大平行国家结局**（各含 14 组动态段落）与 31 项角色结局差分 | 本作**没有唯一“真结局”或隐藏善恶总分**；建议在第18章整备单独留档体验全部 4 种国家结局。 |
| **Boss 特殊互动** | Boss 仅能击杀或剧情撤退 | 新增**第 18 章非致命捕缚 Boss**（阿米莉娅或杜塞尔与摄政罗德里希对话捕缚，可避免终章殉道者圣骑士增援）、**第 14→18 章救出埃尔文封锁伦德逃跑**、以及第3/7/13章战地说得动摇敌将机制 | 第 18 章千万别直接砍死罗德里希，先看清是否想用对话捕缚！ |
| **难度平衡机制** | 简单模式部分固定数值 Boss 因原版 `UnitAutolevelPenalty` 机制可能出现意外强化 | 修复了固定数值 Boss 的简单模式降级逻辑，确保三档难度（简单 `-2/-3` < 普通 < 困难 `+2/+3`）全程单调递增，且早期章节增援波次按难度精细分级 | 困难模式前期增援显著更凶猛（如第1/3章额外敌兵、第4/5章多波增援），注意查看每章攻略的增援数据表。 |
| **特殊地形/商店机制** | 商店固定开放；地图变化以普通开门/毁村为主 | 第2章武器店按合法性抉择延迟开放（T2/T4/T5）；第9章 `(13,3)` 需先**访问**救护站才在同格解锁道具店；第15章若拒绝医疗会**立即关闭** `(4,2)` 道具店；第16章第4回合地震会撕裂中路悬崖，`(16,3)` 秘密武器店**无需会员卡**直接进入！ | 留意各章攻略中的商店解锁/关闭条件与第16章第4回合地形剧变。 |
| **语言与存档** | 单一语言 16 MiB ROM（日/美/欧分版）；存档世代 Epoch 2 | 单一 **32 MiB 三语 ROM**（选项菜单实时切换**简体中文 / English / 日本語**）；独立存档世代 **Epoch 256** 并内置读档/中断状态预检 | **切勿**将原版 FE8 的 `.sav` 存档直接用于本作，请使用全新存档文件。 |

## 2. 回归角色数值、职业与加入等级变动（对比原版 `src/data/characters.json`）

| 角色 | 原版 FE8 默认数据 | 本作《古拉德复兴录》数据 |
| --- | --- | --- |
| **[阿米莉娅](Restoration-of-Grado-ZH-Characters-Stats)** | 新人士兵 Lv.1 · HP 16, 力/魔 4, 技 3, 速 4, 运 6, 守 2, 魔防 3, 体格 6 · 成长率 270% (60/35/40/40/50/30/15) · 枪 E | 新人士兵 Lv.1 (CH00) · HP 20, 力/魔 7, 技 7, 速 8, 运 8, 守 5, 魔防 4, 体格 7 · 成长率 335% (70/45/50/55/55/35/25) · 枪 D · `CA_LORD` |
| **[杜塞尔](Restoration-of-Grado-ZH-Characters-Stats)** | 重骑士 Lv.8 (艾弗拉姆篇) / Lv.10 (艾瑞柯篇) · HP 41, 力/魔 17, 速 12, 魔防 9 · 成长率 305% (85/55/40/30/20/45/30) | 重骑士 Lv.8 (CH00) · HP 40, 力/魔 12, 速 7, 魔防 10 · 成长率 395% (85/75/45/85/25/45/35) |
| **[克诺鲁](Restoration-of-Grado-ZH-Characters-Stats)** | 巫师 Lv.10 | 巫师 Lv.9 (CH02) |
| **[科玛古](Restoration-of-Grado-ZH-Characters-Stats)** | 龙骑士 Lv.9 (艾弗拉姆篇) / Lv.11 (艾瑞柯篇) | 龙骑士 Lv.9 (CH03) |
| **[玛莉卡](Restoration-of-Grado-ZH-Characters-Stats)** | 剑士 Lv.5 · 剑 D | 剑士 Lv.5 (CH08) · 剑 C |
| **[瓦内萨](Restoration-of-Grado-ZH-Characters-Stats)** | 天马骑士 Lv.1 | 天马骑士 Lv.6 (CH06) |
| **[弗朗茨](Restoration-of-Grado-ZH-Characters-Stats)** | 轻骑士 Lv.1 | 轻骑士 Lv.6 (CH06) |
| **[梅米](Restoration-of-Grado-ZH-Characters-Stats)** | 弓箭手 Lv.1 | 弓箭手 Lv.5 (CH06) |
| **[科曼](Restoration-of-Grado-ZH-Characters-Stats)** | 盗贼 Lv.2 | 盗贼 Lv.5 (CH06) |
| **[塞勒夫](Restoration-of-Grado-ZH-Characters-Stats)** | 贤者 Lv.1 (艾瑞柯篇) / Lv.4 (艾弗拉姆篇) | 贤者 Lv.2 (CH12) |
| **[尤恩](Restoration-of-Grado-ZH-Characters-Stats)** | 见习魔法师 Lv.1 · HP 15, 力/魔 3, 技 2, 速 5, 守 0 | 见习魔法师 Lv.5 (CH12) · HP 19, 力/魔 4, 技 5, 速 7, 守 3 |
| **[阿斯雷](Restoration-of-Grado-ZH-Characters-Stats)** | 修道士 Lv.2 | 修道士 Lv.9 (CH09) |
| **[拉切尔](Restoration-of-Grado-ZH-Characters-Stats)** | 神官骑士 Lv.3 · HP 18, 力/魔 6, 技 6, 速 10, 守 5, 魔防 8, 体格 5 · 杖 D · 原版负伤隐退 | 女武神 Lv.3 (CH15) · HP 22, 力/魔 9, 技 8, 速 12, 守 7, 魔防 11, 体格 6 · 杖 C / 光 C · 永久阵亡 |
| **[多兹拉](Restoration-of-Grado-ZH-Characters-Stats)** | 狂战士 Lv.1 | 狂战士 Lv.5 (CH15) |
| **[塔娜](Restoration-of-Grado-ZH-Characters-Stats)** | 天马骑士 Lv.4 · HP 20, 力/魔 7, 技 9, 速 13, 守 6, 魔防 7, 体格 5 · 枪 D | 隼骑士 Lv.3 (CH13) · HP 26, 力/魔 9, 技 11, 速 15, 守 8, 魔防 9, 体格 6 · 剑 E / 枪 A |

## 3. 全 8 名古拉德原创角色一览（取代未回归的原版角色栏位）

| 角色 | 头像 | 加入章节 | 职业 | Lv | 替换的原版栏位 | 角色简介 / 说明 |
| --- | :---: | --- | --- | ---: | --- | --- |
| **[奥多](Restoration-of-Grado-ZH-Characters-Stats)** | ![奥多](images/portraits/odo_full.gif) | [CH02](Restoration-of-Grado-ZH-Ch02) | 重甲骑士 | 4 | `CHARACTER_GILLIAM` (吉利安姆) | 镇守古拉德帝都城门的重甲老兵。忠厚守职，心系旧日秩序。 |
| **[蕾娃](Restoration-of-Grado-ZH-Characters-Stats)** | ![蕾娃](images/portraits/reva_full.gif) | [CH01](Restoration-of-Grado-ZH-Ch01) | 弓箭手 | 2 | `CHARACTER_ROSS` (罗斯) | 古拉德内陆矿镇的年轻女猎手。言辞直率，务实重情，守护乡邻。 |
| **[莱因](Restoration-of-Grado-ZH-Characters-Stats)** | ![莱因](images/portraits/rein_full.gif) | [CH04](Restoration-of-Grado-ZH-Ch04) | 盗贼 | 3 | `CHARACTER_INNES` (希尼亚斯) | 熟悉古拉德小道与开锁的盗贼。嘴上刻薄，却愿搭手救人。 |
| **[艾尔娜](Restoration-of-Grado-ZH-Characters-Stats)** | ![艾尔娜](images/portraits/elna_full.gif) | [CH09](Restoration-of-Grado-ZH-Ch09) | 修女 | 6 | `CHARACTER_MOULDER` (摩达) | 在白色帐篷下照料难民的古拉德随军医师。 |
| **[法尔克](Restoration-of-Grado-ZH-Characters-Stats)** | ![法尔克](images/portraits/falk_full.gif) | [CH07](Restoration-of-Grado-ZH-Ch07) | 龙骑士 | 7 | `CHARACTER_KYLE` (凯尔) | 只愿追随科玛古归队的格伦旧部飞龙骑士。 |
| **[佩兰](Restoration-of-Grado-ZH-Characters-Stats)** | ![佩兰](images/portraits/perrin_full.gif) | [CH02](Restoration-of-Grado-ZH-Ch02) | 轻骑士 | 3 | `CHARACTER_FORDE` (弗鲁迪) | 守卫古拉德边境军镇的年轻骑兵。渴求安稳秩序，拒绝伪造与枷锁。 |
| **[薇拉](Restoration-of-Grado-ZH-Characters-Stats)** | ![薇拉](images/portraits/vera_full.gif) | [CH05](Restoration-of-Grado-ZH-Ch05) | 魔法师 | 3 | `CHARACTER_SYRENE` (西蕾尼) | 在火海中抢救宫廷档案的古拉德年轻魔道士。 |
| **[哈里克](Restoration-of-Grado-ZH-Characters-Stats)** | ![哈里克](images/portraits/halric_full.gif) | [CH08](Restoration-of-Grado-ZH-Ch08) | 战士 | 5 | `CHARACTER_GARCIA` (加西亚) | 为守护乡里盐路商队而举斧作战的盐工。 |

## 4. 与原版《圣魔之光石》保持一致的底层机制

为了让《圣魔之光石》老玩家能够无缝上手，以下经典核心引擎规则**完全保留与原版一致**：

- **全部战斗计算公式**：2RN 真实命中、攻速 `速 - max(0, 重 - 体)`、追击阈值 `+4`、特效 `×3`、必杀 `×3`、治疗与远疗公式 `1–max(5, 魔÷2)`。
- **武器相克与魔法三角**：剑/枪/斧与理/光/暗均保持 `±15% 命中 / ±1 威力`。
- **基础职业树、上限与职业特技**：除角色自带属性微调外，所有基础与上位职业的转职分支（`gPromoJidLut`）、转职加成、能力上限、地形回避/防御加成以及职业特技（剑圣/狂战 +15% 必杀、狙击必中、龙骑统帅贯通、将军大盾、暗杀瞬杀、司祭魔物克星、召唤师召唤、盗贼/游侠开锁偷窃、舞者再行动、骑飞再移动）均与原版一致。
- **标准武器与道具属性**：除部分双圣器与特效武器的获取章节重新分布外，武器威力、命中、必杀、重量、耐久与价格均沿用 `src/data/items.json` 原版标准表。

---
*本页数据自动提取自 `examples/restoration-of-grado/` 与框架数据表，与实际编译 ROM 一致。*
