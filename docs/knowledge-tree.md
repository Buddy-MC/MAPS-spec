# MAPS 知识树

> 状态：Draft 0.1 · 2026-11-30  
> 本文把 MAPS 分成两部分：**Part I 结构化教程** 与 **Part II MAPS API**。  
> 树是索引，不是提示词；Agent 按需取节点，不把整棵树塞进上下文。

## 1. 两部分

```text
MAPS
├── Part I  Playbook / 结构化教程        ← 教 Agent「这是什么、先做什么、哪里有坑」
│   ├── MAPS-0  Card                    身份、入口、边界
│   └── MAPS-1  Knowledge               事实、分布、流程、过程、示例
│
└── Part II MAPS API                    让 Agent「看得到状态、做得了动作、收得到反馈」
    ├── MAPS-2  State & Actions
    └── MAPS-3  Feedback & Plan
```

Part I 可以由模组作者静态嵌入；Part II 通常需要运行时实现。  
两者都完成，才谈得上 L3/L4 的可玩性。

## 2. Part I 树

```text
Playbook
├── entry / orientation                 刚进世界：我在哪、这是什么、第一步
├── progression                         阶段、前置、完成判据、分支
├── facts
│   ├── recipes                         只引用 recipe provider，不复制全量合成表
│   ├── items / blocks / entities       引用 registry id
│   ├── machines / stations             机器映射与角色
│   └── occurrence                      出现条件与分布
├── procedures                          过程性指导：前提、步骤、检查、失败回退
├── examples                            成功 / 失败轨迹
├── pitfalls                            症状 → 原因 → 修复
├── tips                                效率 / 安全 / 兼容小知识
└── troubleshooting                     现象 → 诊断 → 修复
```

### `occurrence` 是什么

`occurrence` 不是 item/entity 的分类，而是一个 **relation（关系）**：

```text
subject（对象） × predicate（关系） = 一条知识
```

它可以描述：

- 作物：群系、Y、光照、土壤；
- 矿石：Y 范围、洞穴偏好；
- 结构：群系、距离、稀有度；
- 怪物：群系、光照、时间；
- 战利品：箱子类型、结构、掉落表。

所以 `occurrence` 的 subject 可以是 item、block、entity、structure、biome、loot table，甚至事件。

## 3. 文件树

```text
agent/
├── modcard.json                        MAPS-0
├── knowledge/
│   ├── facts.json                      registry / recipe provider 引用
│   └── occurrence.json                 subject × occurrence
└── playbook/
    ├── manifest.json                   逻辑树索引
    ├── entry.md                        入场说明
    ├── progression/                    阶段节点
    ├── procedures/                     过程节点
    ├── examples/                       成功/失败示例
    ├── pitfalls/                       坑
    ├── troubleshooting/                排错
    └── tips/                           小知识
```

小模组可以把同类节点合在一个文件里；大模组 SHOULD 按 id 拆分。  
Agent 按 manifest 的 id 查询，不靠猜目录。

不是所有文件都必需。最小可以只有 `modcard.json`；  
`playbook/` 是可选层，作者可以逐步补。

## 4. 知识不是上下文

完整知识树不应该直接注入 prompt。宿主应该：

```text
Card / Index  → 常驻的小索引
Query         → 按 subject + predicate + scope 检索
Entry         → 只取命中的一条/几条
Example       → 只取最接近当前状态的一两个
```

推荐先查结构化的 `subject + predicate`，再考虑自然语言/embedding。

## 5. 数据来源优先级

```text
运行时 registry / 游戏状态
  → 模组自己的 API
    → JEI / EMI / recipe provider
      → agent package overlay
        → user overlay
          → world/server overlay
            → modpack overlay
              → jar canonical facts / playbook
                → Agent 的 world experience
```

能运行时查的不要抄；查不到的才写进 MAPS。每条知识 SHOULD 带：

```text
source, version, confidence, verified_world?
```

## 5.1 Overlay

Canonical 写在 jar；玩家/整合包/服务器通过 overlay 增补或修正：

```text
data/<pack_namespace>/agent/overrides/<modid>/
<config>/buddy/maps/overrides/<modid>/
```

支持 `add` / `replace` / `merge` / `disable`。  
Overlay 只改知识，不改代码、API、状态或权限。详见 [`../spec/overlay.md`](../spec/overlay.md)。

## 6. Playability 是另一条轴

MAPS 符合度（0–3）描述模组暴露了什么；  
Playability L1–L4 描述 Agent 实际玩得多好：

- L1 会玩
- L2 熟练
- L3 能指导人
- L4 能教会另一个 Agent

完整定义、任务测试和反作弊规则见 [`../spec/playability-levels.md`](../spec/playability-levels.md)。

知识树只是 L1 的入场券；L2–L4 还需要状态、动作、反馈、经验和教学能力。

这些能力可以来自 Part II API，也可以来自 Hand 现有的 GUI 点击、状态查询、右键/菜单动作。  
**Part II 不是前提**；Agent 能像玩家一样操作时，Part I 就能支撑 L1/L2。

## 7. 示例

- [`../examples/farmers-delight/`](../examples/farmers-delight/) — Mod Card + Part I Playbook + Overlay 示例
- [`../examples/flavor-immersed-daily/`](../examples/flavor-immersed-daily/) — 父模组：厨具、屠宰、农业、数据包边界
- [`../examples/flavor-immersed-daily-argo/`](../examples/flavor-immersed-daily-argo/) — 可选 Argo：农牧渔、经济、林业、纺织
- [`../spec/playbook.md`](../spec/playbook.md) — Part I 规范
- [`../spec/playability.md`](../spec/playability.md) — Part II 规范
