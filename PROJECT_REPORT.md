# Fractal Noise Browser 预设数据包 — 项目报告

## 一、项目简介

`fnb-extract` 是一份从 After Effects 中导出的 Fractal / Turbulent Noise **预设数据包**，包含 254 个预设。数据以扁平 JSON 存储，每个预设对应一个 `id`，参数以"属性索引 → 值"的方式记录，语义与宿主脚本 `hostscript.jsx` 保持一致。

## 二、目录结构

```
fnb-extract/
├── presets.json            # 254 个预设数据
├── README.md               # 说明文档
├── FEASIBILITY_ANALYSIS.md # 可行性分析
├── PROJECT_REPORT.md       # 本报告
└── LICENSE                 # MIT 许可
```

> 注：README 提到的 `hostscript.jsx` 与 `videos/` 目前不在数据包中。

## 三、数据统计

| 口径 | 数量 |
|---|---|
| 预设总数 | 254 |
| 双效果（fractal + turbulent） | 139 |
| 仅 Fractal | 81 |
| 仅 Turbulent | 34 |
| 重复 `id` | 0 |
| 键集合不一致（同类） | 0 |

## 四、参数语义（与 `hostscript.jsx` 对应）

- `params["13"] === "center"`：Offset Turbulence 取合成中心
- Fractal Noise 属性索引：1-6, 8-14, 16, 18-22, 24, 26-28, 30, 31
- Turbulent Noise 属性索引：1-6, 8-14, 16, 18, 19, 21, 23, 24, 26, 27
- 关键属性：`26`=Cycle Evolution、`27`=Cycle Revolutions、`24`(Fractal) / `21`(Turbulent)=Evolution、`28`(Fractal) / `24`(Turbulent)=随机种子

## 五、用途与使用方式

1. 作为预设浏览 / 应用工具的数据源（脚本内直接应用，全自动）。
2. 用于在 AE 中生成 `.ffx` 内置预设（需人工处理保存对话框 / CEP 面板，详见可行性分析）。

## 六、状态与里程碑

| 阶段 | 状态 |
|---|---|
| 数据抽取（presets.json） | 已完成 |
| 数据校验 | 已完成（254 条、结构一致） |
| 可行性分析 | 已完成 |
| AE 应用脚本 | 未完成 |
| `.ffx` 批量导出 | 未完成 |
| 预览视频 `videos/` | 缺失 |

## 七、许可

本项目以 MIT 许可证发布，详见 [LICENSE](LICENSE)。
