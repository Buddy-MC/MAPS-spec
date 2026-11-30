# Farmer's Delight — 示例

## E1: 村庄农田起步（成功）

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

## E2: 没有热源（失败）

scenario:
林地边缘，有锅和食材，没有炉灶/火。

actions:
- 放锅
- 放食材
- 等待

observations:
- 锅一直不工作
- 食材没有变化

outcome:
failed；浪费了等待时间。

why:
缺少热源。正确做法是先做营火/炉灶，或找村庄厨房。

failure_example:
- 看到“锅已放下”不等于“锅在工作”
- 应检查 heat_source / blocked 原因
