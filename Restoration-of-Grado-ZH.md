# 火焰之纹章：古拉德复兴录

*Fire Emblem: Restoration of Grado — 玩家攻略与全资料 Wiki*

🌐 **简体中文** | [English](Restoration-of-Grado-EN) | [日本語](Restoration-of-Grado-JA) · [返回框架 Wiki 首页](Home-ZH)

## 游戏简介

| | |
| --- | --- |
| **作品名称** | 《火焰之纹章：古拉德复兴录》（Fire Emblem: Restoration of Grado） |
| **平台 / 架构** | Game Boy Advance（基于 `fireemblem8-expansion` 现代 `arm-none-eabi` GCC/AAPCS 框架） |
| **支持语言** | **简体中文（zh-Hans）**、**English（en）**、**日本語（ja）**（单 32 MiB ROM 内置三语实时切换） |
| **章节规模** | 全 **22 章**（序章 + 第1～18章 + 第5章外传 + 第18章外传 + 终章） |
| **可操作角色** | 全 **26 名**（核心5将 + 古拉德原创8人 + 圣魔回归13人），共 **44 组支援 / 132 段 C/B/A 对话** |
| **分支与结局** | **10 项重大政治/战略抉择**、2 名人类反派多结局判定、**4 大国家平行结局** + 全员个人/双人结局 |
| **ROM 容量 / 存档** | 32 MiB（`GRADO RESTOR`），独立存档世代 Epoch 256（与原版圣魔存档隔离） |
| **作品定位** | 承接《圣魔之光石》战后半年的续篇故事：以年轻新兵**阿米莉娅**、老将**杜塞尔**与圣女**娜塔莎**等为核心，在废墟与饥荒中直面帝国遗骸、旧部叛乱、邻国博弈与“帝国之梦”的残响，重塑古拉德的未来。 |

## 与原版《圣魔之光石》的核心区别（必读）

- **主角与运输队变更**：**阿米莉娅**（新人兵 Lv1）取代艾瑞柯/艾弗拉姆成为唯一领主（`CA_LORD`），亲自兼任**运输队（Supply）**与全章**制压者**（第2章活跃状态的**杜塞尔**亦可制压）。
- **阵亡与隐退规则大改（老玩家必看！）**：仅核心4将（**杜塞尔、娜塔莎、克诺鲁、科玛古**）战败触发负伤隐退；原版可隐退的**拉切尔**与占用海因斯栏位的**莱因**在内，其余 21 人均为**永久阵亡（Permadeath）**！
- **角色数值重做与新角色**：阿米莉娅大幅强化为开局主力（HP 20 / 力 7 / 速 8 / 枪 D / 总成长 335%），杜塞尔调整为开局即入队的经典老将（Jagen）但拥有惊人的 395% 总成长（力 75% / 速 85%）；新增 8 名古拉德原创角色，塔娜/拉切尔/尤恩等回归角色以更高职业或等级加入。
- **全新支援与多结局系统**：完全替换原版支援表为 **44 组古拉德专属支援**（极快成长：`15/+8` 与 `25/+15`），全配对均有双人结局；新增 **10 项重大政治抉择**、第18章非致命捕缚 Boss、2 章可解锁外传与 **4 大平行国家结局**；无原版双主角分线与维尔尼塔/拉格杜遗迹刷级。
- **三语实时切换与独立存档**：单 32 MiB ROM 内置简中 / 英文 / 日文实时切换，采用独立存档世代 **Epoch 256**（与原版 FE8 存档互不兼容）。

➡️ **[与原版《圣魔之光石》的主要区别](Restoration-of-Grado-ZH-Differences)**

## 全22章流程攻略

### 第一部：帝国余烬（序章 ～ 第4章）

| 章节 | 章节名称 | 胜利条件 | 地图 | 出击数 | 加入角色 |
| --- | --- | --- | --- | ---: | --- |
| **CH00** | [序章 帝国的葬礼](Restoration-of-Grado-ZH-Ch00) | 击破护旗队长 | `16×12` | 3 | 阿米莉娅, 杜塞尔, 娜塔莎 |
| **CH01** | [第1章 新兵归乡](Restoration-of-Grado-ZH-Ch01) | 歼灭全部敌军 | `17×12` | 6 | 蕾娃 |
| **CH02** | [第2章 没有皇帝的帝国](Restoration-of-Grado-ZH-Ch02) | 制压裁决台 | `16×12` | 7 | 克诺鲁, 奥多, 佩兰 |
| **CH03** | [第3章 飞龙归来](Restoration-of-Grado-ZH-Ch03) | 歼灭或说得 | `17×13` | 7 | 科玛古 |
| **CH04** | [第4章 灰烬中的村庄](Restoration-of-Grado-ZH-Ch04) | 全员西撤 | `18×13` | 8 | 莱因 |

### 第二部：重建之路（第5章 ～ 第8章，含第5章外传）

| 章节 | 章节名称 | 胜利条件 | 地图 | 出击数 | 加入角色 |
| --- | --- | --- | --- | ---: | --- |
| **CH05** | [第5章 利昂的书库](Restoration-of-Grado-ZH-Ch05) | 制压书库 | `17×12` | 9 | 薇拉 |
| **CH05X** `外传` | [第5章外传 未寄出的信](Restoration-of-Grado-ZH-Ch05x) | 歼灭幻影 | `15×11` | 9 | — |
| **CH06** | [第6章 鲁内斯使节](Restoration-of-Grado-ZH-Ch06) | 护送至驿站 | `19×12` | 10 | 瓦内萨, 弗朗茨, 梅米, 科曼 |
| **CH07** | [第7章 格伦的旧部](Restoration-of-Grado-ZH-Ch07) | 击破德尔文 | `17×13` | 10 | 法尔克 |
| **CH08** | [第8章 盐路叛乱](Restoration-of-Grado-ZH-Ch08) | 制压税关 | `19×14` | 10 | 哈里克, 杰斯特, 特缇斯, 玛莉卡 |

### 第三部：危机与清算（第9章 ～ 第12章）

| 章节 | 章节名称 | 胜利条件 | 地图 | 出击数 | 加入角色 |
| --- | --- | --- | --- | ---: | --- |
| **CH09** | [第9章 白色帐篷](Restoration-of-Grado-ZH-Ch09) | 守卫医疗营 | `16×12` | 9 | 艾尔娜, 阿斯雷 |
| **CH10** | [第10章 谁的罪](Restoration-of-Grado-ZH-Ch10) | 保护审判证人 | `17×12` | 9 | — |
| **CH11** | [第11章 饥荒之冬](Restoration-of-Grado-ZH-Ch11) | 护送粮车抵达 | `20×13` | 10 | — |
| **CH12** | [第12章 王子的影子](Restoration-of-Grado-ZH-Ch12) | 击破王子之影 | `18×13` | 10 | 塞勒夫, 尤恩 |

### 第四部：裂痕与新政（第13章 ～ 终章，含第18章外传）

| 章节 | 章节名称 | 胜利条件 | 地图 | 出击数 | 加入角色 |
| --- | --- | --- | --- | ---: | --- |
| **CH13** | [第13章 飞龙不再为侵略而飞](Restoration-of-Grado-ZH-Ch13) | 全灭敌军 | `18×13` | 10 | 塔娜 |
| **CH14** | [第14章 阿米莉娅的村庄](Restoration-of-Grado-ZH-Ch14) | 制压据点 | `19×13` | 10 | — |
| **CH15** | [第15章 罗斯顿的条件](Restoration-of-Grado-ZH-Ch15) | 护送使节 | `18×12` | 11 | 拉切尔, 多兹拉 |
| **CH16** | [第16章 南方的裂痕](Restoration-of-Grado-ZH-Ch16) | 全军撤离 | `20×14` | 11 | — |
| **CH17** | [第17章 最后的六将](Restoration-of-Grado-ZH-Ch17) | 击破五将幻影 | `20×14` | 11 | — |
| **CH18** | [第18章 摄政的终点](Restoration-of-Grado-ZH-Ch18) | 守卫制宪会场 | `20×14` | 12 | — |
| **CH18X** `外传` | [第18章外传 希望大家都能幸福](Restoration-of-Grado-ZH-Ch18x) | 收集记忆汇合 | `18×13` | 10 | — |
| **CHFINAL** | [终章 新的古拉德](Restoration-of-Grado-ZH-ChFinal) | 封闭帝国之梦 | `20×15` | 12 | — |

## 详细游戏资料

| 详细游戏资料 | 剧情、重大抉择与多结局 / 游玩、构建与多语言指南 |
| --- | --- |
| [与原版《圣魔之光石》的主要区别](Restoration-of-Grado-ZH-Differences) | [全章节商店、宝箱与村庄报酬一览](Restoration-of-Grado-ZH-Shops-Chests) |
| [人物加入与角色一览](Restoration-of-Grado-ZH-Characters-Recruitment) | [支援关系表、属性加成与支援对话一览](Restoration-of-Grado-ZH-Supports) |
| [人物初期能力与武器熟练度](Restoration-of-Grado-ZH-Characters-Stats) | [计算公式、地形、武器相克与特技系统](Restoration-of-Grado-ZH-Mechanics) |
| [人物成长率与20级期待值](Restoration-of-Grado-ZH-Characters-Growths) | [全剧情路线、分支抉择与全结局条件](Restoration-of-Grado-ZH-Choices-Endings) |
| [职业基本能力、上限与转职表](Restoration-of-Grado-ZH-Classes) | [全章节 Boss 与强敌资料](Restoration-of-Grado-ZH-Bosses) |
| [全武器、杖与道具一览](Restoration-of-Grado-ZH-Items) | [构建、多语言切换与游玩指南](Restoration-of-Grado-ZH-Play-Guide) |

---
*本页数据自动提取自 `examples/restoration-of-grado/` 与框架数据表，与实际编译 ROM 一致。*
