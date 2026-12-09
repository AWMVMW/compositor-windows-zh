# 汉化改动（Windows 中文版 1.1.0）

本目录只放**汉化相关的东西**，不含上游完整源码。上游源码（MIT）见：https://github.com/sunaokumura/Compositor

## 内容

| 文件 | 说明 |
| --- | --- |
| `zh-map.json` | 第一批对照表：界面英/日文原文 → 中文，274 条（主界面、菜单、工具名） |
| `zh-map2.json` | 第二批对照表：188 条（右侧面板、状态提示、对话框文案），含 `{占位符}` 的运行时字符串 |
| `changed-files.md` | 本次改动涉及的文件清单 |

两张表合计约 460 条文案，覆盖主窗口、右侧调整面板、工具选项栏、对话框与状态栏。

## 改动性质

- 只替换界面字符串：XAML 里的 `Text`/`ToolTip`、C# 里的提示语与状态文案，不改变任何逻辑分支、像素处理或文件格式代码。
- `Compositor.Avalonia.csproj` 仅新增 `<ApplicationIcon>` 一行，指向重绘的 `app.ico`。
- 术语统一：覆面 → 蒙版，層 → 图层，書出 → 导出；sRGB / JPEG / PNG / ASE / HDR / Display-P3 与 FG / BG 等保留原文。

## 未包含

完整的逐行 diff（`zh-changes.patch`，约 210 KB，由上游 `Compositor-src.zip` 与汉化版源码逐文件比对生成）没有随仓库发布，需要的话发邮件索取：awmvmw@163.com / awmvmw@gmail.com。

## 许可

上游程序 MIT（© Wonder Assembly LLC），Windows 移植 sunaokumura（Interactor 株式会社）。本汉化改动同样以 MIT 发布。
