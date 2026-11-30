# 东篱南山居 / Flavor Immersed Daily Argo — MAPS 字段试验

这是一次**局部重写试验**：拿 2026-11-27 的源码扫描指南，检验 MAPS 现有字段够不够。

不是完整重写：原文有数百个注册项、菜单、事件和时序分支；这里只选 6 个代表性系统：

- 镰刀收割（方块事件 + 成熟判据）
- 洒水壶（重复右键 + 10 tick 重置 + 60 进度）
- 牧场食槽（随机刻 + SimpleContainer 边界）
- 鸡窝（ServerPlayer 菜单 + 孵化 tick）
- 南山钓竿（客户端战斗输入 + 假玩家边界）
- 银行卡/ATM（菜单、卡主、账户与纸币分离）

## 文件

```text
flavor-immersed-daily-argo/
├── modcard.json
├── knowledge/
│   ├── facts.json
│   └── occurrence.json
├── playbook/
│   ├── manifest.json
│   ├── entry.md
│   ├── progression/
│   ├── procedures/
│   ├── examples/
│   ├── pitfalls/
│   └── troubleshooting/
└── api/
    └── manifest.json
```

## 试验发现的字段缺口

当前 MAPS 能表达“是什么、先做什么、有哪些坑”，但这份指南暴露了几类缺口：

1. **交互触发器**：右键空气/方块/实体、主手/副手、潜行、长按、重复右键、事件阶段、客户端/服务端。
2. **玩家类型与假玩家**：Player vs ServerPlayer、FakePlayer 能不能完成、是否需要客户端输入。
3. **自动化边界**：是否需要菜单、是否是 Container/ItemHandler、是否依赖 tick、是否服务端线程。
4. **观察与验证**：服务端成功信号、客户端预测、掉落/库存/状态差量。
5. **时序**：冷却、随机刻、长按 tick、重复事件间隔、概率。
6. **来源与置信度**：源码路径/方法、版本、是否实测、`confidence`。
7. **每能力 requires_client**：Mod Card 只有一个布尔值，无法表达“钓鱼要客户端，种植不用”。
8. **兼容/桥接**：父模组反射、可选依赖、1.20/1.21 差异。
9. **数据驱动入口**：`data/...` 下各重载目录、资源路径、reload 行为。
10. **长文本**：`notes` / `why` / `failure_example` 应该允许自然语言，不必把所有细节都做成字段。

这些字段已经补进：

- `spec/playbook.md` 8.1（交互/玩家/自动化/观察/来源）
- `spec/playbook.md` 8.2（菜单/兼容/数据入口）
- `spec/playability.md` 4.4（Part II 交互描述符）

本示例使用它们；但不是完整指南的替代品。
