# 汉化改动涉及的文件（共 13 个）

以作者发布的 `Compositor-src.zip`（v1.1.0-windows）为基准逐文件比对得出。

| 文件 | 大小 | 改动内容 |
| --- | --- | --- |
| `src/Compositor.Avalonia/MainWindow.axaml` | 72 KB | 主窗口菜单、工具栏、工具选项栏、状态栏文本 |
| `src/Compositor.Avalonia/MainWindow.axaml.cs` | 108 KB | 状态提示、快捷键说明、弹窗文案 |
| `src/Compositor.Avalonia/DocumentModel.cs` | 51 KB | 文档标题与提示语 |
| `src/Compositor.Avalonia/DocumentsUI.cs` | 27 KB | 文档相关对话框 |
| `src/Compositor.Avalonia/P2ExpressionUI.cs` | 41 KB | 右侧「表现力」面板（原日文） |
| `src/Compositor.Avalonia/P2Expression.cs` | 37 KB | 面板状态提示（原日文） |
| `src/Compositor.Avalonia/P1NonDestructiveUI.cs` | 27 KB | 右侧「非破坏」面板（原日文） |
| `src/Compositor.Avalonia/P1NonDestructive.cs` | 26 KB | 面板状态提示（原日文） |
| `src/Compositor.Avalonia/P0WorldBestUI.cs` | 15 KB | 右侧「世界最佳」面板（原日文） |
| `src/Compositor.Avalonia/P0WorldBest.cs` | 16 KB | 面板状态提示（原日文） |
| `src/Compositor.Avalonia/TransformHandlers.cs` | 24 KB | 变换/裁剪/变形的状态提示 |
| `src/Compositor.Avalonia/Compositor.Avalonia.csproj` | 1 KB | 仅新增 `<ApplicationIcon>` 一行 |
| `src/Compositor.Avalonia/app.ico` | 106 KB | 新增：重绘的多尺寸图标（16–256 px） |

其余文件与上游完全一致（按 MD5 逐一核对）。
