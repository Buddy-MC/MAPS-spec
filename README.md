# MAPS

## Mod Agent Playability Specification

### 模组智能体可玩性规范

<p align="center">
  <img src="assets/maps.png" alt="MAPS — Mod Agent Playability Specification" width="420">
</p>

<p align="center">
  <a href="#"><img alt="status" src="https://img.shields.io/badge/status-Draft%200.1-orange"></a>
  <a href="spec/playability.md"><img alt="levels" src="https://img.shields.io/badge/levels-MAPS--0%20%E2%86%92%20MAPS--3-36d6d0"></a>
  <a href="LICENSE-docs"><img alt="docs license" src="https://img.shields.io/badge/docs-CC%20BY%204.0-lightgrey"></a>
  <a href="LICENSE-code"><img alt="code license" src="https://img.shields.io/badge/code-MIT-green"></a>
  <a href="https://github.com/Buddy-MC/MAPS-spec"><img alt="repository" src="https://img.shields.io/badge/repo-Buddy--MC%2FMAPS--spec-24292f"></a>
</p>

> 状态：Draft 0.1 · 2026-11-27
> 维护者：Buddy-MC
> 参考实现：Buddy（[`../Buddy-mod`](../Buddy-mod)）
> 目的：让模组不只对人可玩，也对 Agent 可读、可操作、可排错、可规划。

## 一句话

**MAPS 是一份"模组对 Agent 可玩"的最低接口面约定。** 它不要求模组内置 AI，也不要求模组为某一个宿主写死；它要求模组把"是什么、能做什么、现在是什么状态、为什么不行"用机器可读的方式说出来。

## 给 Agent 看的模组地图

**MAPS 不是攻略，是给 Agent 看的模组地图。** 它不教 Agent 背通关流程，而是把模组画成一张可查询的地图：入口在哪、路怎么走、现在站在哪、哪条路被什么挡住。

| MAPS 层 | 地图类比 | 回答的问题 |
|---|---|---|
| **MAPS-0 Card** | 图钉 / 图例 | 这是什么模组？入口在哪？边界在哪？ |
| **MAPS-1 Knowledge** | 路线 / 地标 | 从目标到操作怎么走？配方、机器、工序是什么？ |
| **MAPS-2 State & Actions** | 当前位置 + 可走边 | 现在在哪？能做什么？哪条路被什么挡住？ |
| **MAPS-3 Feedback & Plan** | 导航 / 重规划 | 走到哪了？能不能先试算？失败怎么绕？ |

这张地图是分层的：只做 **MAPS-0** 的模组只有"图钉"，Agent 知道它存在，但不知道路怎么走；做到 **MAPS-2** 才有实时位置和可走边；做到 **MAPS-3** 才像导航，能试算、报进度、失败重规划。宿主启动时扫描已加载模组的 jar，读取名片并合并成"已装模组地图"，再用运行时注册表校正缺失的入口。

一句话对外介绍：

> **MAPS 给每个模组画一张 Agent 能读的地图：入口、路线、当前位置、可行动作和此路不通的原因。**

## 问题

现在的模组对 Agent 的第一手信息来自三处：

- 加载器元数据（`neoforge.mods.toml` / `fabric.mod.json`）：只有 id、版本、依赖；
- 平台页面（Modrinth / CurseForge）：给人看的营销文案，且不在玩家机器上；
- 游戏内表现：要玩到才知道，状态多半藏在 GUI、BlockEntity、客户端动画里。

Agent 面对装了上百个模组的整合包，第一步不是读配方，而是决定先看哪个模组。然后才是"怎么做、现在怎么样、能不能做、做完会怎样"。

## 模型

```
MAPS-0  Card              这是什么？入口在哪？边界在哪？
MAPS-1  Knowledge         怎么做？机器怎么搭？工序是什么？
MAPS-2  State & Actions   现在是什么状态？能做哪些语义动作？失败码是什么？
MAPS-3  Feedback & Plan   进度、事件、试算、权限、审计
```

MAPS-0 是入口；MAPS-1 是现实的教程层；MAPS-2/3 是可选 API 扩展。  
一个模组可以只做 MAPS-0/1，不提供任何运行时 API；这不等于不可玩。

## 两部分

MAPS 分成 **Part I 结构化教程** 和 **Part II MAPS API**：

```text
Part I  Playbook
├── MAPS-0  Card              身份、入口、边界
└── MAPS-1  Knowledge         事实、occurrence、流程、过程、示例、坑、技巧

Part II MAPS API
├── MAPS-2  State & Actions   状态快照、语义动作、类型化失败
└── MAPS-3  Feedback & Plan   试算、进度、权限、审计
```

Part I 由模组作者静态嵌入，任何宿主都能读；  
Part II 通常需要运行时实现，宿主负责状态、动作和反馈。

> **Part I 是现实主路径，Part II 是可选加分。**  
> 不要求每个模组改源码提供 API。只要 Agent 能像玩家一样点击 GUI、查询状态、执行右键/菜单动作，
> 结构化文本就能指导很多系统；Part II 只用于提升可靠性、效率和自动化程度。

- 知识树：[`docs/knowledge-tree.md`](docs/knowledge-tree.md)
- Part I 规范：[`spec/playbook.md`](spec/playbook.md)
- Part I 示例：[`examples/farmers-delight/playbook/`](examples/farmers-delight/playbook/)
- 烟火凡人心（父模组）示例：[`examples/flavor-immersed-daily/`](examples/flavor-immersed-daily/)
- 东篱南山居（Argo）示例：[`examples/flavor-immersed-daily-argo/`](examples/flavor-immersed-daily-argo/)
- Overlay 规范：[`spec/overlay.md`](spec/overlay.md)
- Overlay 示例：[`examples/farmers-delight/overlay/`](examples/farmers-delight/overlay/)
- Playability L1–L4：[`spec/playability-levels.md`](spec/playability-levels.md)
- 没有 MAPS 会怎样：[`docs/without-maps.md`](docs/without-maps.md)

## Playability

MAPS 符合度描述“模组暴露了什么”；Playability 描述“Agent 实际玩得多好”：

| 等级 | 名称 | 核心判据 |
|---|---|---|
| L1 | 会玩 | 无逐步指挥下完成最小闭环 |
| L2 | 熟练 | 资源/时间约束、替代路线、失败恢复 |
| L3 | 能指导人 | 人类只靠它的指南完成新世界任务 |
| L4 | 能教会另一个 Agent | 被教者达到 L2，并能诊断未知故障 |

完整定义、测试方法和反作弊规则见 [`spec/playability-levels.md`](spec/playability-levels.md)。

## Overlay

Canonical 数据在 jar 内；玩家/整合包/服务器可以通过 overlay 增补或修正知识，不修改 jar。

```text
jar canonical
  ← modpack overlay
  ← world/server overlay
  ← user overlay
  ← agent package overlay
```

Overlay 只改 MAPS 数据，不改模组代码、API 行为、状态或动作。  
详见 [`spec/overlay.md`](spec/overlay.md) 和 [`schema/overlay.schema.json`](schema/overlay.schema.json)。

## 符合级别

| 级别 | 名称 | MUST | 典型成本 |
|---|---|---|---|
| **MAPS-0** | Card | jar 内 `agent/modcard.json`：身份、介绍、入口（可为空）、边界 | 一份 JSON |
| **MAPS-1** | Knowledge | 配方/用途/说明，或机器映射；或者一份结构化技能（SKILL.md） | 数据或文档 |
| **MAPS-2** | State & Actions（可选） | 状态快照 + 语义动作 + 类型化失败码 | 代码 |
| **MAPS-3** | Planning & Feedback（可选） | 试算/干跑、进度事件、权限与审计 | 代码 |

MAPS-2/3 是加分项，不是合规门槛。缺少它们时，Agent 仍应能通过 Part I + 玩家等价动作来玩和指导。

> 关键词 MUST / SHOULD / MAY 按 RFC 2119 理解。

## 仓库结构

```
MAPS/
├── README.md                     ← 本文件：定位、模型、级别
├── assets/maps.png               ← 项目图标
├── spec/
│   ├── mod-card.md               ← MAPS-0：Mod Card 规范
│   ├── playbook.md               ← MAPS-1：Part I 结构化教程
│   ├── playability.md            ← MAPS-2/3：状态、动作、反馈
│   └── overlay.md                ← 数据包/本地覆盖规范
├── schema/
│   ├── modcard.schema.json       ← Mod Card 的 JSON Schema（schema = 1）
│   └── overlay.schema.json       ← Overlay 的 JSON Schema（schema = 1）
├── examples/
│   ├── create/                   ← Create：目前只有 Mod Card
│   ├── farmers-delight/          ← 完整示例：Mod Card + Playbook + Overlay
│   │   ├── modcard.json
│   │   ├── knowledge/
│   │   ├── playbook/
│   │   └── overlay/
│   ├── flavor-immersed-daily/     ← 父模组：厨具、屠宰、农业、数据包边界
│   └── flavor-immersed-daily-argo/ ← 可选 Argo：农牧渔、经济、林业、纺织
└── docs/
    ├── agent-friendly-mods.md    ← 设计笔记（背景、案例、反模式）
    ├── knowledge-tree.md         ← 知识树与两部分
    └── without-maps.md           ← 无 MAPS 的影响推断与 A/B 验证方案
```

> `examples/` 里的入口与动词可以是**提议中的**集成；规范允许名片先描述目标，宿主在运行时校正阶段会把未实现的入口标为缺失。

## 采用方式

### 模组作者

1. **MAPS-0**：在 jar 里放 `agent/modcard.json`（或 `assets/<modid>/agent/modcard.json`），按 [`spec/mod-card.md`](spec/mod-card.md) 填写；用 [`schema/modcard.schema.json`](schema/modcard.schema.json) 校验。
2. **MAPS-1**：如果没有代码 API，至少写一份结构化技能，说明这个模组的典型任务流程、配方与机器映射、常见失败。
3. **MAPS-2**：给机器/方块加状态快照和语义动词；所有 GUI 操作都要有等价动作；失败返回错误码而不是沉默。
4. **MAPS-3**：加试算/干跑、进度事件、权限与审计。

### 宿主 / Agent

1. 启动时扫描已加载模组的 jar，读取 `agent/modcard.json`，合并成"已装模组目录"；不要执行模组代码。
2. 把名片里的 `verbs/state/knowledge` 与运行时注册表对一遍；缺失的记诊断。
3. 先读 MAPS-0 决定看哪个模组，再按 MAPS-1/2 调用；MAPS-3 用于规划和失败恢复。

## 与 Buddy 的关系

- Buddy 是 MAPS 的**第一个参考实现**：`buddy.api(...)`、`Questions.BLOCK/ITEM/CLICK/PERMIT`、`knowledgeSource(...)`、`Stations`、`registerForClientMod` 在设计上对应 MAPS-0/1/2 的入口。
- 名片扫描与 `buddy.mod.card(...)` 目前是**提议**，尚未在 Buddy 中实现；设计笔记第 6.4 节描述了接入方式。
- MAPS 本身**不绑定 Buddy**：其他宿主可以定义自己的入口语法；名片里的 `entrypoints` 是宿主可解释的字符串。
- Buddy 侧的对接示例见 [`docs/agent-friendly-mods.md`](docs/agent-friendly-mods.md) 第 5–6 节。

## 版本

- 名片 `schema`：当前为 `1`；不兼容变更必须递增。
- 规范版本：`0.1`（Draft）。在 1.0 之前字段可以增删，但会记录变更。
- 兼容性原则：新增可选字段是兼容变更；删除/重命名必需字段是不兼容变更。

## License

- 规范文本（`README.md`、`spec/`、`docs/`）：**CC BY 4.0**，见 [`LICENSE-docs`](LICENSE-docs)。
- schema 与示例（`schema/`、`examples/`）：**MIT**，见 [`LICENSE-code`](LICENSE-code)。
- 引用时请注明 "MAPS — Mod Agent Playability Specification"（本仓库，Draft 0.1）与版权人。
- 版权人：Copyright (c) 2026 Buddy-MC。
