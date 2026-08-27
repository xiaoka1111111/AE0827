# Fractal Noise Browser 预设数据包 — 可行性分析

> 对象目录：`D:\work\26\0827\fnb-extract\`
> 分析时间：2026-08-27

## 1. 项目现状（目录内容）

当前目录仅包含两类文件，是一份从 After Effects 中**导出的预设数据包**：

| 文件 | 说明 |
|---|---|
| `presets.json` | 254 个预设，每个包含 `id`、`name`，以及 `fractalParams` / `turbulentParams`（属性索引 → 值） |
| `README.md` | 目标说明：用 ExtendScript 批处理把数据还原成 AE 内置动画预设 |

**缺失文件**（README 引用但不存在于本目录）：

- `hostscript.jsx` — 作为数据来源的宿主脚本（决定属性索引语义）
- `videos/` — 254 个对应 `id` 的预览视频

## 2. 数据资产盘点

对 `presets.json` 全量扫描的结果：

- 预设总数 **254**：139 条同时含 fractal + turbulent 参数，81 条仅 Fractal，34 条仅 Turbulent
- `id` 全部唯一，无重复
- 键集合在同类记录中完全一致（Fractal 固定 24 键，Turbulent 固定 21 键），无缺失 / 多余键、无 `null`
- 值类型简单：数字、布尔、`"center"` 字符串、`[x, y]` 数组
- 属性索引与 README 描述完全对应，例如 Fractal `24`=Evolution、`28`=随机种子；Turbulent `21`=Evolution

## 3. 目标（README 所述的还原流程）

1. 读 `presets.json`
2. 建临时 comp
3. 加 Fractal / Turbulent Noise
4. 逐项 `setValue`
5. `app.executeCommand(3075)` 导出 `.ffx`
6. 放入 `User Presets/Animation Presets/Fractal Noise Browser/`
7. 在 Effects & Presets 面板中当作内置效果双击应用

## 4. 可行性结论

**部分可行（Conditionally Feasible）。** 数据准备与 AE 端参数应用是可行且可靠的；而"一键生成 254 个 `.ffx`"这一步无法做到全自动。

### 4.1 可行：数据读取 + AE 参数应用（高可行性）

ExtendScript 的 `addProperty` / `setValue` 能完整覆盖这些值：

- 数字：直接 `setValue`
- Fractal `3` / `26` 的布尔：按布尔 `setValue`
- `"center"`：需要映射为 comp 中心像素坐标 `[width/2, height/2]`，不能直接赋字符串
- `[x, y]` 数组：按二维值 `setValue`

### 4.2 风险点（需留意）

| # | 风险 | 影响 | 缓解 |
|---|---|---|---|
| R1 | `.ffx` 为 Adobe 专有、未公开格式，无可靠手工拼接方案 | 无法绕开 AE 直接构造 | 只能由 AE 导出 |
| R2 | `app.executeCommand(3075)` 只是模拟点击 "Save Animation Preset…"，会弹原生保存对话框，路径 / 文件名不可脚本化 | 254 个无法一次性无人值守批处理 | 手动逐个确认，或 OS 级自动化 / CEP 面板接管对话框 |
| R3 | 139 条同时含 fractal + turbulent 参数，且两者数值不同，数据无字段标明预设用哪种效果 | 还原时"建哪种效果"欠定 | 需人为定规则（或建两个效果 / 两层） |
| R4 | 属性索引语义来自 `hostscript.jsx`，该文件不在目录中，无法独立校验 | 若 AE 版本不同，索引可能偏移 | 在目标 AE 版本先跑一条样例验证 |
| R5 | README 引用的 `hostscript.jsx` / `videos/` 缺失 | 无法复现原始抽取过程 | 如需精确复现需补源 |

## 5. 两条可行路线

- **路线 A（严格还原为 `.ffx` 内置预设）**：必须由 AE 导出，且每份都要处理保存对话框。适合少量、可接受人工干预的场景；做不到完全自动。
- **路线 B（脚本内直接应用，推荐）**：脚本直接建 comp、加效果、`setValue`，用公开的 `layer.applyPreset()` 或脚本直接应用。完全不碰 `.ffx`，可做到全自动，且同样能浏览 / 切换 254 种效果。

## 6. 建议

1. 若目标是"可一键应用的预设浏览工具"，走路线 B，最快且稳定。
2. 若目标必须是 Effects & Presets 面板里的 `.ffx`，则需要额外开发 CEP/UXP 面板或 OS 级自动化来处理保存对话框，并先在目标版本上验证属性索引。
3. 补上 `hostscript.jsx` 与 `videos/` 可显著降低 R3 / R4 / R5 的不确定性。
