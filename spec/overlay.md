# MAPS Overlay：数据包与本地覆盖

> 规范版本：0.1（Draft）· 2026-11-30  
> 关键词 MUST / SHOULD / MAY 按 RFC 2119 理解。  
> Overlay 让玩家、整合包和服务器在不修改模组 jar 的情况下，增补或修正 MAPS 知识。

## 1. 定位

**Canonical 在 jar，Overlay 在外面。**

```text
mod.jar/agent/...                 作者原版
  ← modpack overlay               整合包
  ← user overlay                  玩家本地
  ← world/server overlay          世界/服务器
```

Overlay 只改 **MAPS 数据**，不改模组代码、API 行为、状态或动作。

## 2. 优先级

默认优先级从低到高：

```text
0. jar canonical
1. modpack overlay
2. user client overlay
3. world/server overlay
```

理由：世界/服务器是共享事实的权威；玩家本地覆盖可以改自己的提示和教程，但不应伪造服务器世界的事实。

如果宿主允许“本地 UI 提示优先”，MAY 对 `tip` / `presentation` 类条目提高 user overlay；MUST NOT 对标记 `authoritative: true` 的服务器条目这样做。

同一层有多个 overlay 时，按宿主的数据包/配置加载顺序，后者覆盖前者；冲突 MUST 记诊断。

## 3. 位置

### 数据包 / 世界

```text
data/<pack_namespace>/agent/overrides/<modid>/
├── occurrence.add.json
├── pitfall.patch.json
└── playbook/
    └── procedure.patch.md
```

### 玩家本地

```text
<config>/buddy/maps/overrides/<modid>/
├── occurrence.add.json
└── playbook/
```

`<config>` 由宿主定义；默认是游戏实例的 `config/`。

### 整合包

整合包 SHOULD 使用数据包目录，不直接改 jar。  
如果整合包提供额外 overlay，MAY 放在自己的命名空间：

```text
data/<pack_namespace>/agent/overrides/<modid>/
```

## 4. 文件格式

每个 overlay 文件是一个 JSON 信封：

```json
{
  "schema": 1,
  "mod": "farmersdelight",
  "layer": "world",
  "operations": [
    {
      "op": "merge",
      "id": "pitfall:pot-without-heat",
      "value": {
        "fix": "这个整合包里锅必须放在炉灶上，营火不行"
      },
      "reason": "modpack changes heat sources",
      "confidence": "medium"
    }
  ]
}
```

字段：

| 字段 | 必需 | 说明 |
|---|---|---|
| `schema` | 是 | 固定 `1` |
| `mod` | 是 | 目标模组 id |
| `layer` | 是 | `pack` / `user` / `world` |
| `operations` | 是 | 操作数组，至少一项 |
| `priority` | 否 | 同层排序，数字越小越先；宿主可忽略 |

路径本身 MUST NOT 决定优先级；优先级来自 layer、加载顺序和 `priority`。

## 5. 操作

### `add`

新增一个条目。`id` 必须不存在。

```json
{
  "op": "add",
  "id": "occurrence:tomato.river",
  "kind": "occurrence",
  "value": {
    "subject": "block:farmersdelight:tomato_crop",
    "where": { "near": ["water"] },
    "source": "user",
    "confidence": "low"
  }
}
```

### `replace`

用完整节点替换现有条目。`kind` SHOULD 与旧节点一致。

```json
{
  "op": "replace",
  "id": "example:first-meal.village.success",
  "kind": "example",
  "value": { "...": "完整新节点" }
}
```

### `merge`

按字段合并。规则：

- 对象递归合并；
- 数组默认替换；
- 需要追加时使用 `append: true`；
- `null` 删除字段。

```json
{
  "op": "merge",
  "id": "pitfall:pot-without-heat",
  "value": { "fix": "..." },
  "append": false
}
```

### `disable`

不删除 canonical，只在有效视图中隐藏：

```json
{
  "op": "disable",
  "id": "example:first-meal.village.success",
  "reason": "这个整合包没有村庄"
}
```

被 disable 的条目 MUST 在诊断里可见；SHOULD 支持重新启用（新的 `add`/`replace` 同 id）。

## 6. 不可覆盖的内容

Overlay MUST NOT 修改：

- `schema`
- 模组 `id`
- 模组 `version`
- `environment`
- `loaders`
- `requires`

Overlay MAY 修改：

- `summary` / `description`
- `one_liner`
- `knowledge` / `playbook` 条目
- `occurrence`
- `pitfalls` / `tips` / `troubleshooting`
- `examples` / `procedures`

Overlay MUST NOT：

- 执行代码；
- 修改 API/动作/状态实现；
- 伪造权限或 consent；
- 覆盖运行时事实（registry、状态、动作结果）。

## 7. 校验与安全

- UTF-8、无 BOM；
- 单文件 SHOULD 小于 256 KB；
- 路径 MUST 在 overlay 根目录内，禁止 `..`；
- `id` MUST 稳定；`add` 冲突 MUST 报错；
- 未知 `op` / `schema` MUST 拒绝并记诊断；
- 不包含密钥、令牌、玩家隐私；
- 不加载 JSON 指向的 URL 或代码；
- 合并结果 MUST 保留 provenance（哪个 layer 改了什么）。

## 8. 合并与查询

宿主 SHOULD 在启动/世界加载时建立：

```text
modId → canonical + overlays → effective nodes
```

查询时 SHOULD 返回：

```json
{
  "id": "pitfall:pot-without-heat",
  "value": { "...": "..." },
  "sources": [
    { "layer": "jar", "mod": "farmersdelight" },
    { "layer": "world", "pack": "my_pack" }
  ],
  "disabled": false,
  "conflicts": []
}
```

Agent SHOULD 能看到 `sources` / `confidence`，不要假装一个被覆盖的条目还是作者原版。

## 9. 重载

Overlay 可以在不重启游戏的情况下变化：

- 世界加载；
- `/reload`；
- 数据包启用/禁用；
- 玩家修改 config。

宿主 MUST：

1. 重新扫描 overlay；
2. 重新校验；
3. 原子替换有效视图；
4. 清掉旧的缓存；
5. 发一条 `maps.catalog.changed` 事件（如果宿主有事件面）。

扫描失败时 MUST 保留上一份有效视图，并报告错误，不能把知识树清空。

## 10. 客户端 / 服务端

- 单机：客户端与集成服务端共享数据包，扫描器可以同时看到；
- 专用服务器：数据包在服务端，客户端 Buddy 默认看不到；
- 如果 Agent 宿主在服务端：服务端扫描器负责合并；
- 如果 Agent 宿主在客户端：需要服务器通过 MSP/API 暴露 world overlay，或只使用客户端 user overlay；
- `requires_client` / `environment` 仍按 Mod Card 处理，不能因为 overlay 改变。

## 11. 最小验收

- [ ] jar canonical 不被修改
- [ ] 数据包 overlay 能被发现
- [ ] user overlay 能被发现
- [ ] add / replace / merge / disable 生效
- [ ] 非法的 identity/version/loaders 修改被拒绝
- [ ] 路径穿越被拒绝
- [ ] `/reload` 后有效视图更新，旧缓存失效
- [ ] 合并结果带 provenance
- [ ] 客户端/服务端边界有明确行为
