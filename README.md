# 雷索纳斯 · 日常挂机

[![Release](https://img.shields.io/github/v/release/DADiDiDiDA/Resonance?label=release)](https://github.com/DADiDiDiDA/Resonance/releases/latest)
[![License](https://img.shields.io/github/license/DADiDiDiDA/Resonance?label=license)](LICENSE)
[![MaaFramework](https://img.shields.io/badge/framework-MaaFramework-blueviolet)](https://github.com/MaaXYZ/MaaFramework)
![Platform](https://img.shields.io/badge/platform-Windows%20%2B%20Android-3ddc84)

> 个人自用存档：基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 把《雷索纳斯》的日常任务自动化。
> 任务逻辑都写在 `assets/` 里，欢迎直接 copy 改造，无需询问，也无需另行告知。
> 模拟器仅在 MuMu 模拟器上测试过；若运行在 PC 端，则仅在官方服（官服）测试过。

## 它能做什么

基于 `assets/interface.json` 共提供 **6 项任务**，**默认全部勾选**；在 MAA 启动器（MFAAvalonia）的任务列表中勾选 / 取消对应项，即可自定义要运行的任务。

| 任务 | 说明 | 默认勾选 | 相关选项 |
| --- | --- | --- | --- |
| **🚀 登录游戏** | 进入游戏并回到主界面 | 是 | — |
| **⚔️ 刷行动汇总第一次** | 按选项扫荡行动关卡（仅使用扫荡方式） | 是 | 关卡类型、具体关卡 |
| **📬 派遣委托** | 自动派遣委托任务 | 是 | — |
| **⚔️ 刷行动汇总第二次** | 按选项扫荡行动关卡（仅使用扫荡方式） | 是 | 关卡类型、具体关卡 |
| **📘 环游手册奖励领取** | 领取环游手册中的奖励 | 是 | — |
| **🎯 每日活跃度** | 领取每日活跃度奖励 | 是 | — |

## 任务选项

| 适用任务 | 选项 | 可选值 | 默认 |
| --- | --- | --- | --- |
| ⚔️ 刷行动汇总第一次、⚔️ 刷行动汇总第二次 | 关卡类型 | 利刃围剿 / 全境特供 / 私贩追缴 | 利刃围剿 |
| 同上 | └ 具体关卡（选「利刃围剿」后出现） | 特殊订单 / 利刃行动 / 挑灯看剑 / 武器材质分析 / 骑士小说 / 我思我在 / 所知所闻 / 大的 / 总体围剿 | 特殊订单 |
| 同上 | └ 具体关卡（选「全境特供」后出现） | 默认第一个关卡 | 默认第一个关卡 |
| 同上 | └ 具体关卡（选「私贩追缴」后出现） | 特供盲盒 | 特供盲盒 |

- **关卡类型**：选择「刷行动汇总」要扫荡的关卡类型，默认利刃围剿。
- **具体关卡**：选择利刃围剿下的具体关卡，默认特殊订单。
- **具体关卡**：全境特供仅提供第一个关卡，无需额外选择。
- **具体关卡**：私贩追缴仅提供特供盲盒关卡，无需额外选择。

> 两次「刷行动汇总」任务使用同一套选项，默认刷取「利刃围剿 → 特殊订单」。

## 使用前准备

- **控制器**：桌面端（Windows，窗口标题含「雷索纳斯」或「Resonance」，`PrintWindow` 截图）或安卓端（ADB，`display_short_side: 720`）
- **模拟器**：MuMu 模拟器，分辨率建议 **1920 × 1080**
- 确保「行动汇总」里**所有关卡都可以扫荡**（前几个难度能扫荡也行），否则会卡住

## 安装与运行

### 下载发布包（推荐）

1. 前往 [Releases](https://github.com/DADiDiDiDA/Resonance/releases/latest)，按操作系统与架构下载对应压缩包：
    - Windows 通常选择 `Resonance-win-x86_64-v*.zip`（ARM 设备选 `aarch64`）
    - macOS / Linux / Android 同理，按 `<os>-<arch>` 选择
2. 解压后运行目录中的 MFAAvalonia 启动器（Windows 为 `MFAAvalonia.exe`）。
    - 启动器为非自包含发布，若提示缺少运行时，请先安装 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
    - Android 平台压缩包不含桌面启动器，仅包含 MaaFramework 资源文件
3. 按「使用前准备」完成模拟器 / PC 端与游戏设置，在启动器中勾选任务后开始运行

### 从源码运行与打包

本仓库基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 模板：本地调试与构建流程见 [开发文档](docs/zh_cn/develop/how_to_develop.md)；推送 `v*` 标签后由 [install 工作流](.github/workflows/install.yml) 自动打包并发布 Release。

## 项目结构

```text
assets/
├── interface.json      # 任务、选项与控制器定义（Project Interface V2）
└── resource/
    ├── pipeline/       # 任务流水线
    ├── image/          # 图像模板
    └── model/          # OCR 等模型
agent/                  # Python 自定义动作 / 识别器
docs/zh_cn/develop/     # 开发与打包说明
```

## 说明

- 自用稳定，日常够用；遇到问题会更新修复。
- 长期不更新，即视为弃坑。
- 本项目以 [MIT License](LICENSE) 开源，仅供学习与个人使用；请遵守游戏用户协议，使用脚本产生的账号风险由使用者自行承担。
