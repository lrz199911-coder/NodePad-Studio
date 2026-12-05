# NodePad Studio

在 Windows 上把模块、连线和便笺排在无限画板上的本地桌面应用。可建立多张画板、对齐排版、导出图像，存档只保存在本机。

当前版本 **V30.0**。

## 功能

- **节点画板**：在画板上新增模块、连线、便笺，自由拖动和缩放；支持多张画板（「我的画板」中的 A/B/C 等），并可把附加画板切为主画板。
- **画板切换（V30）**：切换「我的画板」时会保留当前左侧菜单栏的显示或隐藏状态；画板选择窗口保持打开，方便连续切换。
- **便笺（V30）**：锤子便签风格的暖米白纸张、细米灰横线、淡红棕页边线和简洁标题栏，默认文字为柔和深棕。支持双击输入、拖动、调整大小、复制、删除、保存，以及 SVG / 4K PNG 导出。
- **顶栏时钟（V30）**：在画板内部顶栏右键，可「显示当前时间／关闭当前时间」。以 24 小时制 `HH:mm` 显示本机时间，字号、字重、颜色和字体与顶栏日期一致；每分钟更新文字，不重绘画板，回到窗口后立即刷新。开关随每张画板保存。
- **扩展固定夹（沿用 V29）**：画板左右两侧可放置可扩展的固定夹，用于固定常用内容。
- **排版与外观**：纵向 / 横向排版、一键对齐、自适应窗口、连线样式、网格、阴影和投影等。V30 已去掉「纸张、绿草地、浅木纹」背景，以及独立的 iPhone 画板格式入口和无界边框按钮；标准画板自定义尺寸、夹子自由拓展与其他背景仍保留。旧版 iPhone 固定画板会按原来的宽高读成自定义固定尺寸；旧背景在打开时转为默认背景，不会删除模块或连线。
- **本地存档**：自动保存在 `%APPDATA%\AI_Node_Manager\autosave.json`。首次用 V30 保存低于 v30 的旧存档时，会尝试备份为 `autosave_before_nodepad_v30.json`。升级前建议先在软件里单独「导出 JSON」留一份副本。

## 界面预览

我的画板（画板库）：

![我的画板](docs/screenshots/board-library.png)

顶栏时钟与锤子风格便笺：

![时钟与便笺](docs/screenshots/clock-and-note.png)

扩展固定夹：

![扩展固定夹](docs/screenshots/expandable-clamps.png)

## 系统要求

- Windows 64 位（本发布包为 Windows x64）
- 需要已安装 Microsoft Edge（用于以应用窗口方式打开界面）。若系统找不到 Edge，将改用默认浏览器。
- 解压后双击运行，无需安装，也无需安装 Go 或 Python。

## 下载与安装

请到本仓库的 [Releases](../../releases/latest) 页面下载 `NodePad-Studio-V30-win-x64.zip`（建议标签 `v30.0`）。

1. 解压压缩包，进入 `NodePad-Studio` 文件夹，双击 `NodePad_Studio_V30.exe` 即可运行。程序是独立可执行文件，界面资源已内嵌在 exe 中，无需再附带 `app.html`。
2. 建议升级到 V30 之前，先导出一份 JSON 备份。

**验证说明：** 本版本已在 Linux 容器中完成交互和保存恢复测试，并已交叉编译 Windows x64 可执行文件、注入图标，但 **尚未在 Windows 11 实机上验证**。

## 源码说明

本软件为闭源项目。本仓库只提供产品介绍、界面截图和发布说明，**不包含源代码**。

## License / 版权

Copyright © 2026 lrz199911-coder. All rights reserved. 版权所有，保留所有权利。

Free for personal, non-commercial evaluation only. Redistribution, modification, reverse engineering and commercial use are prohibited without written permission. See [LICENSE](LICENSE).
