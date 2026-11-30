# 找不到作物

symptom:
- 按 occurrence 探索，但没有找到目标作物

possible causes:
- 群系不对
- 版本/整合包改了 worldgen
- 只在村庄农田出现
- 探索范围太小

how to verify:
- 检查当前 biome
- 查 occurrence 的 source/version/confidence
- scan 附近农田/草地

fix:
- 扩大范围
- 找村庄
- 换群系
- 运行时 scan/locate 验证

prevent:
- occurrence 只当先验，不当事实
- 先规划探索路线，不要随机走
