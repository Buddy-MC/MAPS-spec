# 锅不工作

symptom:
- 锅已放下，食材已放，但没有进度

possible causes:
- 下方没有热源
- 食谱不匹配
- 容器/槽位角色不对
- 区块/机器未加载

how to verify:
- scan 锅下方方块
- 查锅状态里的 blocked 原因
- 查 recipe provider 的输入/输出

fix:
- 放热源
- 按食谱重放
- 换正确容器

prevent:
- 放锅前先确认 heat_below
- 不猜槽位，先查食谱
