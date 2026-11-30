# 示例：村庄农田起步（成功）

id: example:first-meal.village.success
procedure: proc:first-cooked-meal
outcome: success

scenario:
平原村庄附近，空手，目标是第一顿熟食。

initial_state:
- inventory: []
- nearby: oak trees, village farm, village houses
- biome: plains
- time: day

goal:
找到作物 → 做砧板 → 做锅 → 做一份熟食。

actions:
1. 砍树，做木镐/木斧
2. 进村庄农田，scan 作物
3. 采集作物和种子
4. 做砧板，切食材
5. 找村庄炉灶/营火作为热源
6. 放锅，按食谱烹饪
7. 取出熟食

observations:
- 第一次把锅放在普通草地上：不工作
- 移到炉灶上：开始烹饪

outcome:
success；约 15 分钟；拿到熟食。

why:
锅必须要有下方热源；村庄农田是最稳定的早期作物来源。
