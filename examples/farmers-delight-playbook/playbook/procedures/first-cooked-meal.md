# 第一顿熟食

id: proc:first-cooked-meal
stage: stage:cooking-pot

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
- 锅不工作 → 查 pitfall:pot-without-heat
- 食材不够 → 回到采集/种植
- 食谱不匹配 → 查 recipe provider

variants:
- cheap: 营火/火 + 简单汤
- stable: 炉灶 + 多份食材

stop:
- 拿到至少一份熟食
