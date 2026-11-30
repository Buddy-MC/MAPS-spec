# MAPS Part I：Playbook / 结构化教程

> 规范版本：0.1（Draft）· 2026-11-30  
> 关键词 MUST / SHOULD / MAY 按 RFC 2119 理解。  
> 本文定义 **Part I**：模组作者嵌入、任何 Agent 可读的结构化教程。  
> Part II（状态、动作、反馈）见 [`playability.md`](playability.md)。

## 1. 定位

Playbook 不是人类攻略，也不是 JEI 的替代品。它回答：

- 这个模组是什么？
- 刚进世界先做什么？
- 通常先做 A 还是 B？
- 哪里会出现什么？
- 常见坑是什么？
- 失败了怎么查？

它 MUST 是静态、可校验、宿主无关的数据；MUST NOT 要求 Agent 执行模组代码。

## 2. 文件布局

Playbook 位于 jar 内。**manifest 是索引，文件是节点**：

```text
agent/
├── modcard.json
├── knowledge/
│   ├── facts.json
│   └── occurrence.json
└── playbook/
    ├── manifest.json
    ├── entry.md
    ├── progression/
    │   ├── 00-tools.json
    │   ├── 10-find-crops.json
    │   └── 20-cooking-pot.json
    ├── procedures/
    │   ├── first-cooked-meal.md
    │   └── find-first-mod-crop.md
    ├── examples/
    │   ├── first-cooked-meal.village.success.md
    │   └── first-cooked-meal.no-heat.failure.md
    ├── pitfalls/
    │   ├── pot-without-heat.json
    │   └── cutting-board-wrong-tool.json
    ├── troubleshooting/
    │   ├── pot-not-working.md
    │   └── crops-not-found.md
    └── tips/
        └── early-game.md
```

小模组 MAY 把 `progression`、`pitfalls` 等保持为单个 JSON 文件；  
大模组 SHOULD 按 id 拆分，避免出现几千行的 `procedures.md`。

回退位置：`assets/<modid>/agent/...`，与 Mod Card 相同。

约束：

- UTF-8、无 BOM；
- 不包含可执行代码、密钥、玩家数据；
- 单文件 SHOULD 小于 256 KB；大表应拆分并按需读取；
- `manifest.json` MUST 存在，列出实际存在的文件与逻辑关系；
- 目录层级 SHOULD 控制在 1–2 层，不要按内容话题无限嵌套。

## 3. manifest.json

`manifest.json` 是逻辑树的索引。文件路径只是存储位置，关系写在 `next` / `requires` / `pitfalls` / `examples` / `refs` 里。

```json
{
  "schema": 1,
  "mod": "farmersdelight",
  "part": "playbook",
  "entry": "entry.md",
  "entries": [
    {
      "id": "stage:tools",
      "kind": "stage",
      "path": "progression/00-tools.json",
      "next": ["stage:find-crops"]
    },
    {
      "id": "proc:first-cooked-meal",
      "kind": "procedure",
      "path": "procedures/first-cooked-meal.md",
      "stage": "stage:cooking",
      "pitfalls": ["pitfall:pot-without-heat"],
      "examples": [
        "example:first-meal.village.success",
        "example:first-meal.no-heat.failure"
      ]
    },
    {
      "id": "pitfall:pot-without-heat",
      "kind": "pitfall",
      "path": "pitfalls/pot-without-heat.json",
      "applies_to": ["proc:first-cooked-meal"]
    },
    {
      "id": "fact:tomato-occurrence",
      "kind": "occurrence",
      "path": "../knowledge/occurrence.json"
    }
  ]
}
```

所有路径相对于 `manifest.json`。  
缺失的文件不是错误；宿主 SHOULD 按能力降级。  
Agent SHOULD 按 `id` 查询，不靠猜目录。

## 4. entry：入场

`entry.md` 应该让 Agent 在进入世界后知道：

- 这个模组新增了什么；
- 核心循环；
- 第一目标；
- 前 2–4 个具体动作；
- 值得找的地标；
- 常见死胡同；
- 什么时候该去查详细知识。

建议模板：

```text
adds:
core_loop:
first_goal:
first_actions:
landmarks:
starter_items:
dead_ends:
ask_when:
```

长度 SHOULD 控制在 200–600 字；它不是攻略全文。

## 5. progression：阶段图

`progression/` 下每个阶段一个 JSON（小模组也可用一个 `progression.json` 汇总）：

```json
{
  "stages": [
    {
      "id": "collect-wood",
      "goal": "拿到第一批木头和工具",
      "requires": [],
      "actions": ["dig_tree", "craft_wooden_pickaxe"],
      "done_when": "有至少 8 个木板和一把木镐",
      "next": ["find-food"],
      "pitfalls": ["no-tool"]
    }
  ]
}
```

字段：

- `id`：稳定 id；
- `goal`：阶段目标；
- `requires`：前置阶段/事实；
- `actions`：语义动作，不写具体坐标；
- `done_when`：可验证完成判据；
- `next`：下一阶段；
- `optional_next`：分支；
- `pitfalls`：坑的引用。

## 6. facts：事实与引用

`facts.json` 不复制 registry/recipe 全量。

```json
{
  "facts": [
    {
      "subject": "item:farmersdelight:tomato",
      "predicate": "acquisition",
      "source": "recipe_provider",
      "provider": "jei",
      "query": {"output": "farmersdelight:tomato"},
      "confidence": "high"
    },
    {
      "subject": "block:farmersdelight:cooking_pot",
      "predicate": "processing",
      "requires": ["heat_below", "container"],
      "source": "mod_api",
      "confidence": "high"
    }
  ]
}
```

规则：

- 能运行时查的 MUST 用 `source` + `query` 引用，不抄全量；
- 静态事实 MUST 带 `source`、`version`、`confidence`；
- 不确定的 MUST 标低置信度，不能在运行时覆盖事实。

## 7. occurrence：出现条件与分布

```json
{
  "occurrences": [
    {
      "subject": "block:farmersdelight:tomato_crop",
      "where": {
        "biomes": ["plains", "meadow"],
        "light": ">=9",
        "soil": ["grass_block", "farmland"],
        "structures": ["village"]
      },
      "frequency": "uncommon",
      "source": "curated",
      "version": "1.21.1",
      "confidence": "medium",
      "verify": "scan_blocks"
    }
  ]
}
```

`subject` 不限于 item/entity；可以是 block、structure、biome、loot table。  
`occurrence` 只描述“通常在哪”，运行时仍 SHOULD 用 scan/locate 验证。

## 8. procedures：过程性指导

`procedures/` 下每条过程一个文件。每条过程 MUST 包含：

```text
id:
when:
preconditions:
inputs:
steps:
checks:
failure:
variants:
stop:
```

建议：

- 步骤用语义动作，不写死坐标；
- 每步有验证；
- 失败有回退；
- 提供 cheap / stable / fast 变体；
- 明确“什么时候不该用”。

### 8.1 过程条目的交互字段

很多模组的“怎么做”取决于交互入口，而不是配方。Procedure SHOULD 能表达：

```text
trigger:
  kind: use | useOn | interact | interactAt | attack | menuButton | tick | packet
  target: air | block | entity | menu | item
  hand: main | off | either
  sneak: any | required | forbidden
  hold_ticks: <number>          # 需要长按/蓄力的长度
  cadence: <ticks>              # 需要重复右键/事件的最小间隔
  event: <platform event/phase> # 如 RightClickBlock@HIGH
  side: client | server | both

player:
  type: Player | ServerPlayer
  fake_player: supported | unsupported | untested
  requires_client: true | false

automation:
  menu: none | required
  inventory_capability: none | Container | ItemHandler | custom
  server_thread: required | optional
  tick_dependent: true | false

observe:
  success: [...]
  failure: [...]

source:
  path: <relative source path>
  methods: [...]
confidence: low | medium | high
notes: |
  可以写长文本，不必把所有东西都塞进结构化字段。
```

字段不是全必需；但涉及：

- 主/副手差异；
- 潜行/长按/重复事件；
- 客户端预测；
- 菜单/槽位；
- FakePlayer；
- 随机刻/冷却；
- 服务端权威

时 SHOULD 写清楚。

**文本和结构可以混用。**  
`notes`、`why`、`failure_example` 允许自然语言；只要触发、观察和边界可执行/可验证即可。

### 8.2 菜单、兼容与数据入口

涉及 GUI 的过程 SHOULD 描述菜单语义，而不是只写“打开 GUI”：

```text
menu:
  id: flavor_immersed_daily_argo:chicken_coop_menu
  slots:
    - index: 0
      role: hatch
      accepts: [egg]
      may_place: mapped_egg_only
    - index: 1..9
      role: collect
  buttons:
    - id: 0
      action: toggle_open
  sync: server_menu
```

涉及父模组/可选依赖时 SHOULD 写：

```text
compat:
  requires: [flavor_immersed_daily, fidworkblock]
  bridges:
    - kind: reflection
      target: flavor_immersed_daily:woodbasin
      fallback: disable
  versions:
    - minecraft: 1.21.1
      loaders: [neoforge]
    - minecraft: 1.20.1
      loaders: [forge]
      notes: NBT/codec incompatible
```

涉及数据驱动扩展时 SHOULD 写：

```text
data:
  paths:
    - data/<namespace>/economic_product/
    - data/<namespace>/fishing_handbook/
  reload: server
  notes: resource reload is not the same as server data reload
```

这些字段不是每个模组都需要；但一旦有 GUI、父模组桥或数据包目录，不写会让 Agent 误判。

## 9. examples：示例

`examples/` 下每个示例一个文件；成功和失败分开：

```text
scenario:
initial_state:
goal:
actions:
observations:
outcome:
why:
failure_example:
```

示例 MUST 标：

- 模组/版本；
- 初始状态；
- 世界条件；
- 成功或失败；
- 为什么。

示例是参考，不是死脚本。

## 10. pitfalls / tips / troubleshooting

### pitfalls

```json
{
  "pitfalls": [
    {
      "id": "pot-without-heat",
      "symptom": "锅不工作",
      "cause": "下方没有热源",
      "fix": "在锅下放火/炉灶",
      "severity": "high",
      "irreversible": false
    }
  ]
}
```

### tips

每条带标签：`efficiency` / `safety` / `compatibility` / `version`。

### troubleshooting

```text
symptom → possible causes → how to verify → fix → prevent
```

## 11. Overlay

作者写 canonical；玩家、整合包和服务器 SHOULD 通过 overlay 增补或修正，不直接改 jar。

- 数据包：`data/<pack_namespace>/agent/overrides/<modid>/...`
- 玩家本地：`<config>/buddy/maps/overrides/<modid>/...`
- 操作：`add` / `replace` / `merge` / `disable`
- 优先级与合并规则见 [`overlay.md`](overlay.md)

Overlay 只能改 MAPS 数据，不能改代码、API、状态或权限。

## 12. 检索与上下文

宿主 MUST 支持按需读取，不能默认全量注入。

推荐查询：

```text
playbook.entry(mod)
playbook.progression(mod, stage)
playbook.facts(subject, predicate)
playbook.occurrence(subject, scope)
playbook.procedure(goal, constraints)
playbook.example(procedure, variant)
playbook.pitfall(symptom)
```

返回 SHOULD 是摘要 + id；全文按 id 再取。  
同一会话 SHOULD 缓存已读条目。

## 13. 版本、来源与安全

- `manifest.schema` 不兼容变更 MUST 递增；
- 每条知识 SHOULD 带 `version`、`source`、`confidence`；
- 运行时事实优先于静态知识；
- 不执行 Playbook 中的任何内容；
- 不包含隐私、密钥、服务器地址；
- 示例中的坐标/玩家名 SHOULD 是占位符。

## 14. 最小验收

- [ ] `agent/modcard.json` 可读
- [ ] `playbook/manifest.json` 可读
- [ ] `entry` 能让 Agent 说出第一目标
- [ ] `progression` 至少有一个可验证阶段
- [ ] `occurrence` 至少一条带 source/confidence
- [ ] `pitfalls` 至少一条带 symptom/cause/fix
- [ ] 不复制全量 registry/JEI，能引用就引用
- [ ] 宿主可以只读 `entry`，不加载全部
