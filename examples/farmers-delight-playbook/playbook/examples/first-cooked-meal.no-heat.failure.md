# 示例：没有热源（失败）

id: example:first-meal.no-heat.failure
procedure: proc:first-cooked-meal
outcome: failure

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
