# compositor-windows-zh
Compositor 的 Windows 中文版：第三方汉化重打包（非官方，MIT）
# Compositor 使用说明（Windows 中文版 1.1.0）

**下载**：安装包见 [Releases 页](https://github.com/AWMVMW/compositor-windows-zh/releases/tag/v1.1.0-zh)，文件名 `Compositor-Setup-1.1.0-zh.exe`，约 29.8 MB。下载后可核对 SHA256：`2C1645C329488E933567CC198AE448E38B0856F30C2EDC9AADB9C63380B8E6CA`。

## 一、软件简介

Compositor 是一款面向图层与选区工作流的图像编辑器，最初由 Robbie Tilton 为 macOS 开发，设计目标是提供一套"够用即可"的合成工具，不追求复杂功能堆叠。

本安装包提供的 Windows 版本，由 Interactor 株式会社（GitHub 用户 sunaokumura）基于上游源码，采用 C# / .NET 8 与 Avalonia UI 重新实现，属于第三方移植版本，遵循上游 MIT 许可。

本版本在移植版的基础上完成了整体中文化，包括主界面、右侧调整面板、工具选项栏、对话框标题与状态提示。

## 二、作者与出处

为避免混淆，此处列出各环节的署名关系：

- 原始软件（macOS 版）：Robbie Tilton，版权归 Wonder Assembly LLC 所有。
- Windows 移植版：sunaokumura（Interactor 株式会社），仓库地址 `https://github.com/sunaokumura/Compositor`。
- 界面中文化与安装包制作：由本地完成，联系方式见第八节。

本安装包不是上述任何一方的官方发布物，仅为基于 MIT 许可的个人二次分发。

## 三、系统要求

- Windows 10 1809 及以上（64 位），或 Windows 11
- 建议 4 GB 以上内存
- 约 250 MB 磁盘空间（含运行组件）
- 无需管理员权限，按当前用户安装

程序为自包含发布，不依赖系统预装的 .NET 运行时。

## 四、安装

1. 从 [Releases 页](https://github.com/AWMVMW/compositor-windows-zh/releases/tag/v1.1.0-zh) 下载 `Compositor-Setup-1.1.0-zh.exe`。
2. 双击运行安装包。
3. 选择附加任务：可勾选创建桌面快捷方式、安装完成后立即运行。
4. 按提示完成安装，默认安装目录为 `D:\Program\Compositor`。

如需更换安装位置，可在安装向导的目录页修改；程序不写系统目录，移动后仍可正常运行。

## 五、启动与卸载

- 启动：双击桌面快捷方式，或在开始菜单中打开「Compositor」。
- 开始菜单另附「使用说明」，即本文件。
- 卸载：开始菜单「卸载 Compositor」，或控制面板 → 程序和功能 → 「Compositor 1.1.0」。

卸载会移除程序文件与快捷方式。个人工程文件（`.comp`）与导出图片不会被删除，如需清理请手动处理。

## 六、功能范围与已知限制

以下限制源于上游移植版本本身，并非汉化所致：

1. 主体移除（Subject Removal）功能尚未实现，界面中标注为"不支持"。
2. 不支持 HEIC、TIFF 格式解码，相关文件无法导入。
3. 不支持 16 位 / 32 位通道、CMYK 色彩流程等专业印刷流程。
4. 程序未做数字签名，首次运行时 Windows 可能给出 SmartScreen 提示，属正常现象。
5. 复杂滤镜与部分高级面板仍在逐步补齐，界面中标注"不支持"的按钮为占位项。

建议在正式工作中作为辅助工具使用，重要文件请保持原有工作流备份。

## 七、关于汉化

界面文本通过修改源码并重新编译实现，未采用二进制补丁方式。翻译原则如下：

- 术语统一：覆面统一为「蒙版」，層统一为「图层」，書出统一为「导出」。
- 保留英文：sRGB、JPEG、PNG、ASE、HDR、Display-P3 等格式与色彩空间名称，以及 FG / BG 等行业缩写保留原文，避免歧义。
- 快捷键提示保留原字母，因为对应的是键盘按键。

若对个别译名有不同习惯（例如更倾向"覆面""写出"等表述），可联系作者获取本地化文本，重新编译即可替换。

## 八、技术支持

使用中遇到问题、发现翻译错误，或有功能建议，欢迎通过邮件反馈：

- awmvmw@163.com
- awmvmw@gmail.com

反馈时建议附上：问题现象、复现步骤、Windows 版本，以及界面截图（如方便）。一般会在收到邮件后三个工作日内回复。

涉及程序本身的功能缺陷，也可直接在上游移植仓库 `https://github.com/sunaokumura/Compositor` 提交 issue。

## 九、免责声明

1. 本安装包为个人汉化与打包的第三方分发版本，与 Robbie Tilton、Wonder Assembly LLC 及 Interactor 株式会社均无隶属或代理关系。
2. 软件按"现状"提供，作者不对其适用性、稳定性或数据安全性作出任何明示或暗示的担保。
3. 因使用本软件导致的文件损坏、数据丢失、工作中断或其他直接、间接损失，由使用者自行承担，作者不承担责任。
4. 请勿将本软件用于违反当地法律法规的用途；软件处理内容的版权与合规责任由使用者自负。
5. 建议在处理重要文件前做好备份，并保留原始素材。
6. 本说明的解释权归打包者所有，内容如有更新，以随包发布的版本为准。

## 十、许可与转载

- 程序主体遵循 MIT 许可，原始版权归 Wonder Assembly LLC 所有。
- 第三方组件包括 Avalonia UI、SkiaSharp、HarfBuzzSharp、ANGLE、.NET 运行时等，其许可条款详见安装目录下的 `THIRD-PARTY-NOTICES.md`。
- 本中文化改动同样以 MIT 许可发布，允许二次修改与再分发。

**转载与分发要求**：欢迎转载、搬运或以其他形式分发本安装包，但请务必保留出处——包括原作者 Robbie Tilton、Windows 移植作者 sunaokumura（Interactor 株式会社）的署名，以及上游仓库地址 `https://github.com/sunaokumura/Compositor`，同时保留本说明文件。不得删除署名信息、不得改头换面冒充原创、不得用于商业售卖或捆绑推广。

## 十一、免费发布说明

本软件及本中文版安装包为**免费发布**，供个人学习与日常使用，不收取任何费用，也不包含任何形式的付费解锁、内购或授权码机制。

如您在第三方渠道为其支付了费用，说明该渠道并非官方来源，请及时申请退款并向发布者追责。

---

打包与汉化：2026 年 12 月
版本：1.1.0（Windows 移植 · 中文版）