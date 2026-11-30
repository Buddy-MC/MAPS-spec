# Farmer's Delight Playbook 示例

这是一个 **Part I（结构化教程）** 示例，不是权威数据。

- 配方不在这里复制，`facts.json` 只引用 recipe provider / JEI；
- `occurrence` 标了 `confidence` 和 `source`，运行时仍应 `scan/locate` 验证；
- 坐标、世界条件、模组版本只作示例；
- 不同整合包/版本可能不同。

阅读顺序：

```text
modcard.json
  → playbook/manifest.json
    → entry.md
    → progression/00-tools.json …
    → procedures/first-cooked-meal.md …
    → examples/… （按 id / procedure）
    → pitfalls/… （按 id）
    → troubleshooting/… （按症状）
    → tips/early-game.md
    → knowledge/occurrence.json
    → knowledge/facts.json
```

Agent 按 `manifest.json` 里的 `id` 查询；目录只是存储，逻辑关系在
`next / requires / stage / pitfalls / examples / applies_to` 里。

Mod Card 见 [`../../farmers-delight.modcard.json`](../../farmers-delight.modcard.json)。
