# Farmer's Delight Overlay 示例

这是一个**数据包 overlay**，不是模组本体。

它演示：

- 给农夫乐事增加一条本地 `occurrence`；
- 修改一个 `pitfall` 的修复说明；
- 禁用一条不适用于这个整合包的示例。

安装：

```text
world/datapacks/farmers-delight-overlay/
├── pack.mcmeta
└── data/
    └── my_pack/
        └── agent/
            └── overrides/
                └── farmersdelight/
```

宿主必须在 `agent/overrides/<modid>/` 下扫描这些 JSON，并按
`spec/overlay.md` 合并。

这些内容不会修改 `Buddy-Mod.jar` / `farmers-delight.jar`。
