# 找到第一批模组作物

id: proc:find-first-mod-crop
stage: stage:find-crops

when:
- 目标包含种植/烹饪
- 背包里没有模组作物或种子

preconditions:
- 有基础移动能力
- 有安全的光照/食物

steps:
1. 查 occurrence（当前群系/版本）
2. 先看附近村庄农田
3. 没有就沿草甸/平原/水边探索
4. 找到后用 scan 确认方块 id
5. 采集并记录坐标

checks:
- 方块 id 与 occurrence 匹配
- 采集后有种子/作物
- 不在危险地形（悬崖/岩浆/水下）

failure:
- 找不到 → 扩大范围或换群系
- 找到了但不能采 → 检查工具/权限

stop:
- 至少拿到一种模组作物或种子
