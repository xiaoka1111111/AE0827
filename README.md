# Fractal Noise Browser — 预设数据包（254 个）

**仅限个人学习/自用**）。

## 内容

| 文件 | 说明 |
|---|---|
| `presets.json` | 254 个预设，每个含 `id`、`name`、`fractalParams` / `turbulentParams`（属性索引 → 值，与 hostscript.jsx 的索引语义一致） |
| `README.md` | 本说明 |

## 数据统计

- 预设总数：**254**（139 个双效果，81 个仅 Fractal，34 个仅 Turbulent）
- 与 `videos/` 目录 254 个预览视频**一一对应**（id 即视频文件名）
- 平铺结构，无内置分类

## 参数语义（对应 hostscript.jsx）

- `params["13"] === "center"`：Offset Turbulence 取合成中心
- Fractal Noise 属性索引：1-6, 8-14, 16, 18-22, 24, 26-28, 30, 31（跳过 7,15,17,23,25,29,32 组头/分隔线）
- Turbulent Noise 属性索引：1-6, 8-14, 16, 18, 19, 21, 23, 24, 26, 27
- 关键属性：`26`=Cycle Evolution、`27`=Cycle Revolutions、`24`(fractal)/`21`(turbulent)=Evolution、`28`(fractal)/`24`(turbulent)=随机种子

## 用法提示

写一个 ExtendScript 批处理：读 `presets.json` → 建临时 comp → 加 Fractal/Turbulent Noise → 逐项 `setValue` → `app.executeCommand(3075)` 导出 `.ffx` → 放进 `User Presets/Animation Presets/Fractal Noise Browser/`，即可在 Effects & Presets 面板中作为"内置效果"双击应用（`.ffx` 为专有二进制，必须由 AE 生成，无法手工构造）。

## 文档

- [FEASIBILITY_ANALYSIS.md](FEASIBILITY_ANALYSIS.md)：可行性分析
- [PROJECT_REPORT.md](PROJECT_REPORT.md)：项目报告
- [LICENSE](LICENSE)：MIT 许可证
