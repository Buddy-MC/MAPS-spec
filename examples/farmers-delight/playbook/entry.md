# Farmer's Delight — 入场

adds:
- 农业：几种作物、野生作物、村庄农田
- 处理：砧板、锅、煎锅、炉灶
- 食物：简单料理、汤、盛宴

core_loop:
找作物 → 种/收 → 砧板处理 → 锅烹饪 → 吃/分享

first_goal:
拿到第一批可种植作物，并做出一顿简单食物。

first_actions:
1. 检查背包和附近：有没有工具、木头、村庄农田
2. 做基础工具，砍树
3. 找野生作物或村庄农田；没有就探索附近群系
4. 做砧板；有热源后再做锅

landmarks:
- 村庄农田
- 野生作物
- 河流/湖泊附近（部分作物）
- 有热源的营地/村庄厨房

starter_items:
- 小麦/胡萝卜/马铃薯等原版作物仍可用
- 模组作物种子/作物
- 刀（砧板需要）

dead_ends:
- 没有热源就放锅：锅不会工作
- 用错工具切砧板：不会掉落处理结果
- 只找一种作物：食谱选择会很少

ask_when:
- 不知道某道菜要什么 → 查 facts / recipe provider
- 不知道作物在哪 → 查 occurrence，然后 scan/locate
- 锅不工作 → 查 troubleshooting / pot-without-heat
