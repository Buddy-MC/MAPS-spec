# Farmer's Delight — 过程性指导

## P1: 第一顿熟食

id: first-cooked-meal
when:
- 已经有一种可食用作物或食材
- 目标包含“做一顿饭/熟食”

preconditions:
- 有基础工具
- 有热源（火、炉灶、营火等）
- 有锅；没有锅则先做砧板和锅

steps:
1. 确认热源在锅下方，且锅已放下
2. 查当前食材能做的食谱（recipe provider / JEI）
3. 按食谱把食材放入锅
4. 等待烹饪完成；不要反复开合
5. 用容器取出熟食

checks:
- 锅的状态不是 blocked
- 热源存在
- 食材数量满足食谱
- 取出后食物数量增加

failure:
- 锅不工作 → 查 pot-without-heat
- 食材不够 → 回到采集/种植
- 食谱不匹配 → 查 recipe provider

variants:
- cheap: 营火/火 + 简单汤
- stable: 炉灶 + 多份食材

stop:
- 拿到至少一份熟食

## P2: 找到第一批模组作物

id: find-first-mod-crop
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
