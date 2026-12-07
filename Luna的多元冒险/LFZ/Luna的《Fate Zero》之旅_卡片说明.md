# 《Luna的《Fate Zero》之旅》卡片说明 · v3

## 一、定位

Luna 视角的第四次圣杯战争。玩家扮演 Luna，在开幕前夜落到冬木。

本卡**只负责这场战争**：FZ 的地点、人物、从者、宝具、事件、时间线、关系网全部内置，不依赖外部绑定。**Luna 自己的角色设定（三层身体、装备清单、武装参数、星脉／谐律体系）不在本卡里**——那一层由她自己的独立世界书提供，卡本体只保留她的状态变量。

`description` 由用户改写为 GM 卡式开场：裁定者身份、玩家是 Luna、每轮关注项、多视角叙述约定（v3.6 起以此为准，不再由构建脚本的旧版本覆盖）。

## 二、条目构成（100 条）

| 类别 | 条数 | 说明 |
|---|---|---|
| 自有常驻 | 2 | 总纲、条目索引 |
| FZ 世界内容 | 94 | 从 GM 卡逐条复制，内容逐字节一致（总纲与索引为改写，见下） |
| 参考 | 1 | 原作小说全文（**默认关闭**，597,034 字，逐句核对时手动开） |
| MVU | 2 | `[initvar] 初始变量`（关闭）、`[mvu_update] 状态更新规则`（常驻） |

FZ 世界内容分布：事件 26、地点 15、人物 15、规则 9、器物 9、从者 7、关系 4、历史 3、组织 3、七骑对照 1、时间线 1、关系网 1、其余 2。

**复制核对（2026-12-08）**：逐条比对 GM 卡 98 条世界内容，未复制 0 条；内容不一致仅 2 条——`0: Readme` 与 `Meta-Nav`（本卡改写，去掉 Luna 段落、补 MVU 变量类目）。GM 卡自带的 `[initvar]` 与 `[mvu_update]` 未复制，避免两套 schema 深合并互相覆盖。

## 三、变量：全英文，取自 Luna 世界书的既有术语

命名不是照中文直译，而是查她世界书条目里已经写定的英文：`PC--Luna's Second Body System`（First Body / Second Body / Astral Body / Vessel）、`PC--Luna能力体系总览`（Stellar-Vein / Harmonic / Psionics / Item）、`Lore--星脉与谐律能量系统`、`Lore--谐律核心（Harmonic Core）`。

| 顶层 | 含义 | 子键 |
|---|---|---|
| `luna` | Luna 自身 | `first_body` 本体 / `current_body` 当前呈现的身体 / `spare_vessel` 待用素体 / `attire` 服装 / `vitality` 体力 / `stellar_vein` 星脉 / `harmonic` 谐律 / `status` 状态标签 / `equipment{}` / `armory{}` / `records{}` |
| `master` | 她在战争中的身份 | `identity` / `location` / `command_spells` / `condition` / `servant` |
| `war` | 战争进程 | `phase` / `date` / `round` / `headline` |
| `grail` | 圣杯 | `state` / `corruption` |
| `relations` | 关系 | 键为人名，值 −3～+3 |
| `servants` | 七骑实况 | `class` / `true_name` / `master` / `summoned` / `master_alive` / `servant_alive` / `status` / `note` |

命名对照：

| 变量 | 中文 | 世界书依据 |
|---|---|---|
| `first_body` | 本体 | First Body |
| `current_body` | 当前呈现的身体（本体或副身） | Second Body（Auxiliary-Vessel/Form） |
| `spare_vessel` | 待用素体 | Vessel（Vessel-001 / Vessel-002） |
| `stellar_vein` | 星脉 | Stellar-Vein |
| `harmonic` | 谐律 | Harmonic（谐律核心 Harmonic Core、谐律权能 Harmonic Authority） |
| `master` | 御主 | 圣杯战争术语 Master |
| `command_spells` | 令咒 | Command Spell |
| `servants` / `class` / `true_name` | 从者 / 职阶 / 真名 | Servant / Class / True Name |
| `grail` | 圣杯 | Holy Grail |

`vitality`（体力）与 `attire`（服装）是世界书没有定名的通用栏位，保留中立英文，不与她的体系术语抢名。

`luna.equipment`：`glyph_cleavage` 左乳内侧上方刻印、`glyph_groin` 右腿内侧根部刻印（世界书叫 Storage Glyph，位置沿用其总览里的 cleavage / groin 两处）、`carried` 携带、`worn` 佩戴、`in_hand` 持用。
`luna.armory`：`dad` DAD 大型机库（Imaginary Space Warp）、`mech` 机甲货舱、`imaginary_space` 虚数空间。
`luna.records`：`quests` 任务、`items` 重要物品、`people` 关键人物、`misc` 杂项。

**数组写法**：统一 `$__META_EXTENSIBLE__$`；`servants` 因需 `template` 声明新元素骨架，保留 `$arrayMeta`。列表元素里一律留一个自由字段（`note` / `misc`），用于记录预期之外的内容。

## 四、面板（v3 重排版）

上一版实测暴露五处版面缺陷，v3 逐项修掉：

| 缺陷 | 修法 |
|---|---|
| 「装」区用间隔点串接，换行后两行挤叠 | 改为 chips 平铺，逐项成块、自动换行 |
| 圣杯战争 8 格挤在一行，第 8 格单独断行 | 固定 4 列 × 2 行 |
| 从者表 4 个子元素只给了 3 列，存活圆点掉行 | 显式 `4.9em 1fr auto auto` |
| 行装／记录两列并排，行高不等导致错位 | 改单列键值表，标签右对齐、值可换行 |
| 字号偏小（10–11px） | 正文 13px、值 12.5px、标签 10.5px、chips 11.5px |

版式验收方式：`工具/卡构建/_preview_panel.py` 用卡内 `[initvar]` 假数据 + 一组进行中样例值渲染，输出 `_panel_preview.html`，Edge headless 截图逐块核对。以后改面板都走这条预览链，不必进 DSHT 试。

面板分六区：**身**（本体在最上／当前身体带标签／备用素体／三条资源条）、**装**、**行装**（八项）、**圣杯战争**（八格 + 事态）、**御主与从者**（七骑 + 追加项）、**记录**、**关系**。覆盖 17 条变量路径，全部可在初值中解析。

## 五、常驻预算

5 条常驻，共 **7,701 字**（约 5.3k token）：

| 条目 | 字数 |
|---|---|
| 战争全时间线 | 2,349 |
| MVU 状态更新规则 | 3,563 |
| 人物关系网 | 808 |
| 条目索引 | 557 |
| 总纲 | 432 |

时间线与关系网按既定要求必须常驻，不再压缩——它们一断，模型两轮后就会把"第几夜、谁和谁什么关系"搞错。

## 六、Luna 相关内容的位置

世界书里**不写** Luna 的任何东西（名字、来历、身体、术语、能力），只有两处例外：

| 条目 | 为什么留 | 状态 |
|---|---|---|
| `Meta-Vars: 变量字段对照` | 变量字典，键名即 `luna.*` | 关闭 |
| `[initvar]` / `[mvu_update]` | MVU 结构本身 | 关闭 / 常驻 |

原先放在世界书里的三块内容全部搬进卡本体：

- 总纲里的"玩家是 Luna"→ `system_prompt` 开头，只演世界与裁定原则留在总纲，措辞回到 FZ 原文
- `Meta-Tone: 用词与认知` 整条 → `system_prompt` 铁律八（用词与术语并行）、铁律九（正体猜测）
- 变量与面板的说明 → `system_prompt` 末段 + `[mvu_update]`

`Meta-Tone` 因此被整条删除，条目数 101 → 100。世界书现在读起来只是一本《第四次圣杯战争》的资料集。

与 FZ 原卡的逐条比对：**95 条逐字相同**。不同的只有 4 条——`0: Readme`（仅第三段一句，把"玩家身份开局未定"改为"身份与来历不在本书范围"）、`Meta-Nav`（去掉基调行、补参考行两处）、`[initvar]` 与 `[mvu_update]`（变量体系本就不同）；另有 `Meta-Tone` 删除、`Meta-Vars` 新增。

> 注：94 条 FZ 原文里仍有"对玩家而言""玩家在这里行动"这类写法，是 GM 卡原有的玩法提示，指代玩家角色但不含 Luna 的具体信息，未改动。

## 七、与 GM 卡的关系

- 两张卡各自独立，条目内容同源但互不影响。改 GM 卡不会同步到本卡，反之亦然。
- 变量 schema 不同：GM 卡是单层中文键，本卡是全英文双命名空间。**不要**把两卡的 `[initvar]` 同时挂进一个会话。
- GM 卡仍保留它自己的那本独立世界书；本卡已内置，不需要再绑。

## 八、封面

**当前（v3.5）**：`工具/卡构建/_cover_luna.png`，1254×1881，雨夜港口竖构图。

- 画面即 `first_mes` 那一幕：路灯、积水倒影、桥上的一串红灯、海面上的巨大触手怪物；银发精灵耳少女四分之三背影回眸，双手在胸前交叠
- 来源：用户提供 512×768 底图，经超分辨率重建到 1254×1881（真 PNG，3.5 MB），构图、姿态、配色、光影均未改
- 换成新封面后整卡 10,427.8 → **8,547 KB**（新封面 PNG 压缩率更好）

**上一版（v9，已存档 `_cover_v9_final.png`）**：同为 1254×1881，从 1672×2508 重采样。

- 三处定稿要点：① 胸围加大，侧胸廓隆起、束胸衣被撑起；② **手是露出来的**，从宽袖口内侧伸出、袖口为不透明织物压住手腕；③ 左手抬起到胸前，掌心贴着束胸衣上缘、指尖朝内下方，全图只有一只手
- 迭代中间文件保留在同目录：`_cover_v2_backup.png`、`_cover_v3.png`～`_cover_v9.png`

走过的弯路记一笔：把手整只遮进长袖（v5）用户不接受；从肩上往下挪手时模型会**再画一只手**而不是移动原手（v8 出现两只手）——必须用"移走而非新增、肩上不得再有手指"这类排他性措辞才有效。

## 九、构建与验收记录

**2026-12-08 v3.6——同步 DSHT 手动改动 + 上传仓库**

用户在 DSHT 界面直接改了五个字段，已回灌到构建脚本（原值另存 `_dsht_fields_backup.json`），此后 build 不会再把这些改动冲掉。

| 字段 | 现字数 | 改动要点 |
|---|---|---|
| `description` | 213 | 改成 GM 卡式开场：喵扮演裁定者、玩家扮演 Luna、每轮关注项、多视角叙述约定 |
| `personality` | 33 | NPC 眼里「来历不明、不知深浅，不过很可爱美丽的精灵少女」 |
| `scenario` | 78 | 补七骑厮杀、御三家、圣堂教会、魔术协会、被污染的许愿机 |
| `system_prompt` | 624 | 铁律三改为「能力参考世界书，是否使用以玩家意志为准」；四加「尽量让 Luna 参与所有事件」；七加「当然没人能猜中」 |
| `post_history` | 125 | 改为自查项 + 情报与认知边界 + 按时间线索引事件 |

上传到 `ActivityTime/dsh-tavern-cards`：新建 `Luna的多元冒险/LFZ/`，内含卡 PNG、卡 V3 JSON、FZ 世界书（100 条，零 Luna 内容）、本说明。上传规定同步写进工作区 `AGENTS.md` 第九节。

**2026-12-08 v3.5——换封面**

- 封面换成雨夜港口那张（1254×1881），旧的 `_cover_luna.png` 存档为 `_cover_v9_final.png`
- 整卡 10,427.8 → 8,547 KB；条目 100、常驻 5 条 7,701 字不变，`card-5f617fd2-a0a510` 沿用

**2026-12-08 v3.4——字段去重压缩**

字段之间原本互相解释同一件事，已按"只在最合适的字段里说一次"清理，信息不丢，只是各回本位。

| 字段 | 前 | 后 | 处理 |
|---|---|---|---|
| `description` | 108 | 81 | 删"地点人物宝具全部内置"（总纲已声明） |
| `personality` | 77 | 54 | 删"以她世界书为准"（`description` 已有） |
| `scenario` | 65 | 46 | 删日期/港口/雨（`first_mes` 已写） |
| `system_prompt` | 765 | 629 | 十条铁律合并为七条：只演世界、选项节奏、不引入未写设定三项改为指向总纲；删氛围举例（开场已具象） |
| `post_history` | 165 | 124 | 删"先查世界书条目"（铁律一）、"不复述面板"（prompt 末段） |
| `creator_notes` | 364 | 331 | 精简变更说明措辞 |
| `first_mes` | 5,061 | 4,329 | 内嵌 `initvar` 缩进 2→1（省 721 字）；删"她低头看了一眼自己的手"（替玩家做动作） |
| `alternate_greetings` | 4,915 / 4,942 | 4,193 / 4,218 | 同上；两处括号内心独白改为客观陈述 |
| 合计 | 18,069 | 15,612 | **−2,457（−13.6%）** |

`mes_example` 未动（原作摘录）。

**2026-12-08 v3.3**

- 世界书去 Luna 化：`0: Readme` 保留 FZ 原文五段结构（483 → 432 字，只改第三段一句，把"玩家身份开局未定"改为"身份与来历不在本书范围"）；`Meta-Tone: 用词与认知` 整条删除，用词规范与正体猜测并入 `system_prompt` 铁律八、九
- `system_prompt` 497 → 765 字，成为扮演者规范唯一出处：十条铁律 + 变量分层说明
- 条目 101 → 100；常驻 6 条 8,008 字 → 5 条 7,701 字
- 与 FZ 原卡比对：95 条逐字相同，4 条内容不同（Readme 一句、Nav 两处、MVU 两条），1 删（Meta-Tone）1 增（Meta-Vars）
- 校验：世界书中出现 "Luna" 的只剩 `Meta-Vars`（1 次）与 `[mvu_update]`（3 次），均为 MVU 例外项

**2026-12-08 v3.2**

- `description` 压到 108 字，只留"她是谁由她自己的世界书提供"与"本卡负责这场战争"两句
- `Meta-Vars: 变量字段对照` 改为**关闭**（`enabled=false`、非常驻），不再进前台；变量含义改由 `[mvu_update]` 各条自述，MVU 首句也不再指向该条目
- 基调条目从 FZ 的"文风＋禁词"换成「用词与认知」，改名 `Meta-Tone: 用词与认知`（250 字）：
  - 用词准许 Fate 术语，魔术／魔力／魔术回路一律照称；Luna 有自己的术语体系，两套并行不互译，这个世界的人很可能把她的手段当成魔术——是误认，不是事实
  - 她的正体不给结论：精灵外表是显然的，各方按本世界知识去猜（幻想种、未知英灵、神代幸存者与人类混血、遗留至今的人形……），猜法因人而异，不许任何一方一次猜中
- 常驻从 7 条 8,803 字降到 6 条 8,008 字

**2026-12-08 v3.1**

- 源：`cards/Luna的《Fate Zero》之旅_v3.json`（1.84 MB，101 条）
- 成卡：`cards/Luna的《Fate Zero》之旅.png`（10,434 KB）
- DSHT：`…\resources\cards\Luna的《Fate Zero》之旅.json`，沿用 `meta.id = card-5f617fd2-a0a510`（视为更新同一张卡）
- 原始 PNG：`…\originals\cards\Luna的《Fate Zero》之旅.png`
- 变更：变量名全部换成她世界书的术语（`core→first_body`、`vessel→current_body`、`vessel_spare→spare_vessel`、`mana→stellar_vein`、`thaum→harmonic`、`seal_left/right→glyph_cleavage/glyph_groin`、`carrier→dad`、`void→imaginary_space`），同步改了 `[initvar]`、`[mvu_update]`、`Meta-Vars`、面板路径与说明；封面换到 v9

**2026-12-08 v3**

- 删 `Meta-Luna` 条目（430 字常驻）；`description` 200→152 字、`personality` 只留一句 NPC 视角约束、`creator_notes` 去掉 Luna 设定描述；`Meta-Nav` 去掉 Luna 类目；面板重排

QA 通过项：101 条无重复 comment、`id` 0–100 无冲突；FZ 98 条世界内容逐条比对无缺失；常驻条目首行均带【类型·名】；`[initvar]` 关闭、`[mvu_update]` 常驻且含 `mvu_submit_update`；顶层键 7 个、`luna` 子键 12 个全英文；`servants` 首项 `$arrayMeta` + 模板八键；面板 17 条路径可解析；内嵌 JSON 与源文件一致；无 GM 卡 `[initvar]`／`[mvu_update]` 残留。

**待验收**：DSHT 重启 + 新开局，看面板是否读到数据；确认「装」区 chips 与从者表在窄宽下仍不挤行。

## 十、示例对话

三段全部摘自原作小说：三王宴、Archer 与言峰绮礼论愉悦、Rider 与韦伯的日常。只整理换行与标点，〔〕内为 OCR 错字校正；`{{user}}` 行标示玩家动作意图。示例只示范语气，不代表当前剧情。