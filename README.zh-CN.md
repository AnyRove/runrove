<div align="center">

# Runrove

**所有 AI 编程 Agent，一个工作台管起来 —— 在电脑上执行，用手机掌控。**

[English](README.md) · [简体中文](README.zh-CN.md)

[![最新版本](https://img.shields.io/github/v/release/AnyRove/runrove?label=%E6%9C%80%E6%96%B0%E7%89%88&color=7c5cff)](../../releases/latest)
[![下载量](https://img.shields.io/github/downloads/AnyRove/runrove/total?label=%E4%B8%8B%E8%BD%BD&color=22c1c3)](../../releases)
![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-macOS%20%7C%20Windows%20%7C%20Android%20%7C%20iPhone%20(%E7%BD%91%E9%A1%B5)-555)
![价格](https://img.shields.io/badge/%E9%A2%84%E8%A7%88%E6%9C%9F-%E5%85%8D%E8%B4%B9-brightgreen)

[**下载**](../../releases/latest) · [看 5 分钟介绍视频](https://github.com/AnyRove/runrove/releases/download/v0.1.58/Runrove-intro.mp4) · [快速开始](#快速开始) · [反馈](../../issues)

<img src="docs/images/tour.gif" alt="Runrove 功能一览" width="820">

</div>

> **预览版。** 目前免费使用。提供方可能随时调整或结束免费。完整条款见 [LICENSE](LICENSE)。

## 为什么需要 Runrove

AI 编程已经从「补全」走到了「Agent」：Claude Code、Codex、Kiro、Cursor……它们能自己读代码、跑命令、改文件。但用得越多，麻烦越多：

- **窗口一多，全靠脑子记。** 每个 Agent、每个项目各开一个终端，转头就忘了刚才让谁做什么。
- **人一离开，任务就卡住。** Agent 在等你批准，而你在开会、在地铁上。
- **额度突然用完。** 活干到一半，只能干等。

Runrove 把所有 Agent 收进电脑上的一个工作台，再把同一个工作台放到你的手机上。

<div align="center"><img src="docs/images/how-it-works.jpg" alt="Runrove 工作方式" width="820"></div>

**代码留在你的电脑上。** 代码、Git、终端和 Agent 账号都只在本机。电脑只做出站连接，不开端口；云端只负责设备配对和消息转发，不执行代码。手机只是一块远程屏幕。

## 功能亮点

| | |
|---|---|
| 🧩 **多 Agent，统一工作台** | 自动发现十几种 Agent 及其版本和登录状态。计划、命令、Diff、审批拆成一张张清晰的卡片，不再是满屏日志。 |
| 📱 **手机远程控制** | 扫码配对。随时看进度、新建会话、语音下指令，Agent 还在跑也能排队追加要求。 |
| ✅ **审批中心，人在环** | 高风险操作先停下问你。先出计划，你批准了才动文件。就算开了「全部批准」，危险命令也一定再问。 |
| 🔁 **额度用完，一键切换** | 哪个额度满了、几点恢复一目了然。换个 Agent 接着干，交接说明自动写好，不调用模型、不花额度。 |
| 🖥️ **手机上的远程桌面** | 看屏幕、点鼠标、打字、双指缩放。能不能看、能不能控只由电脑决定，电脑上一直有停止按钮。 |
| 🧾 **交付验收，有据可查** | 每一轮结束都有一张交付卡：本次指令、改动文件、检查结果。Agent 说「做完了」不等于「通过了」。 |

## 功能介绍

### 多 Agent 统一工作台

自动发现本机的 Agent；没装的一键安装，没登录的一键登录，在手机上也能登。模型可以从列表里选，也可以手填模型 ID。

<div align="center"><img src="docs/images/workbench.jpg" alt="多 Agent 统一工作台" width="820"></div>

### 手机就是遥控器

用一次性配对码连接。安卓应用和 iPhone 网页版都能收到推送。新建会话、用说的代替打字、Agent 运行中继续补充要求。就算一时连不上，聊天记录也能离线翻看。

<div align="center"><img src="docs/images/phone.jpg" alt="手机远程控制" width="820"></div>

### 审批中心

高风险操作会停下来，等你在手机上点「拒绝 / 批准一次 / 始终允许」。「先计划后批准」模式下，Agent 只读、只出计划，你批准之后才开始改文件。

<div align="center"><img src="docs/images/approvals.jpg" alt="审批中心" width="820"></div>

### 手机上的远程桌面

有些时候 Agent 就差你在真实窗口里点一下。支持只看单个窗口、剪贴板互通、断线自动重连。权限只能在电脑上设置：关闭、仅查看、查看和控制。

<div align="center"><img src="docs/images/remote-desktop.jpg" alt="手机上的远程桌面" width="820"></div>

### 额度用完，换个 Agent 继续

<div align="center"><img src="docs/images/handoff.jpg" alt="额度用完一键切换" width="820"></div>

### 交付卡

<div align="center"><img src="docs/images/delivery.jpg" alt="交付卡" width="820"></div>

### 还有这些

<table>
<tr>
<td width="50%"><img src="docs/images/history.jpg" alt="指令记录"><br><b>指令记录和全局搜索</b><br>每个会话都记着你说过什么。一个搜索框，搜遍所有 Agent 的会话。</td>
<td width="50%"><img src="docs/images/files.jpg" alt="手机上看文件"><br><b>Agent 做的文件，手机直接看</b><br>视频、音频、PDF、图片、浏览器截图。分块下载、断点续传；同一个 Wi‑Fi 下走局域网直传。</td>
</tr>
<tr>
<td><img src="docs/images/catalog.jpg" alt="Skills 和 MCP 目录"><br><b>Skills 和 MCP 目录</b><br>浏览官方 Skills 和远程 MCP，预览后一键装进 Agent。一份 MCP 配置可以共享给多个 Agent。</td>
<td><img src="docs/images/tray.jpg" alt="托盘控制中心"><br><b>系统级提醒</b><br>菜单栏托盘就是控制中心：运行中、失败、待批准，点一下就跳过去。</td>
</tr>
<tr>
<td><img src="docs/images/away.jpg" alt="离开电脑依然在线"><br><b>离开电脑，依然在线</b><br>开机自启、防休眠、合盖运行、任务看板，电脑和手机都在后台自动更新。</td>
<td valign="top"><br><b>以及</b><br>
• 一部手机同时管几台电脑，电脑之间也能互相指挥<br>
• 在别处开的会话（终端、Agent 应用）也会同步到手机<br>
• 跨 Agent 只读复审，看到的是真实的 Git Diff<br>
• 记事本和待办：电脑手机各一份，到点提醒<br>
• Memory / Rules / Skills 统一管理，可以团队共享<br>
• 团队项目按需申请准入</td>
</tr>
</table>

## 支持的 Agent

Claude Code · Codex · Kiro · Cursor · Gemini CLI · GitHub Copilot CLI · Kimi Code · Qwen Code · OpenCode · Qoder CLI · CodeBuddy · Aider · Amp

不同 Agent 的接入深度不一样：有的走官方的程序化接口，有的走 CLI 兼容层，结构化卡片会少一些。Runrove 会在每个 Agent 旁边标明接入级别。所有 Agent 都在你自己的电脑上、**用你自己的账号**登录。

## 下载

到 [**Releases**](../../releases/latest) 下载最新版本。

> 新版本正在准备中，安装包很快会重新放到 Releases 页面。

| 平台 | 文件 |
|------|------|
| macOS · Apple 芯片 | `Runrove-<版本>-arm64.dmg` |
| macOS · Intel | `Runrove-<版本>-x64.dmg` |
| Windows | `Runrove-Setup-<版本>.exe` |
| Android | `Runrove-<版本>.apk` |
| iPhone | 不用安装：在电脑端「设备」里配对，然后把网页版添加到主屏幕 |

## 快速开始

1. **在电脑上安装** —— 下载上面的 macOS 或 Windows 安装包并打开。
2. **连接你的 Agent** —— 在这台电脑上安装并登录一个编程 Agent（Claude Code、Codex、Kiro、Kimi、Copilot……），**用你自己的账号**。代码和 Agent 账号都留在你的电脑上。
3. **配对手机** —— 打开 Runrove 的「设备」，用二维码或一次性配对码连接手机（安卓装 `.apk`，iPhone 把网页版添加到主屏幕）。

就这样：在电脑上开一个会话，手机揣兜里，走到哪儿都能看进度、点批准。

## 安装说明

**macOS** —— 应用是临时签名（ad‑hoc）。首次打开时 macOS 可能提示「无法打开，因为无法验证开发者」。在「应用程序」里右键点击应用选择 **打开**，或者执行一次：

```
xattr -dr com.apple.quarantine /Applications/Runrove.app
```

**Windows** —— 首次运行 SmartScreen 可能拦截，选择 **更多信息 → 仍要运行**。

**Android** —— 允许浏览器或文件管理器安装应用，然后打开 `.apk`。

## 校验下载文件

每个版本都附带 `SHA256SUMS.txt`。以 macOS 为例：

```
shasum -a 256 -c SHA256SUMS.txt
```

## 常见问题

**我的代码会上传到云端吗？** 不会。Agent 在你的电脑上、用你自己的账号运行。中转服务只做设备配对，以及在电脑和手机之间转发消息。

**需要开端口或者配 VPN 吗？** 不需要。电脑只做出站连接。

**它是 IDE 吗？** 不是。Runrove 不替代你的编辑器，它管理的是在编辑器旁边干活的那些 Agent。

**收费吗？** 预览期免费。详见 [LICENSE](LICENSE)。

## 反馈

在 Runrove 应用内直接发送反馈（回复会显示在应用里），或者在本仓库[提 issue](../../issues)。
