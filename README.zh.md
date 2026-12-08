<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**一个与 AI 协作的桌面应用——对话、代码、设计与媒体，<br>沿用你已有的订阅。**

[下载](https://github.com/UltraK18/ULTRAI/releases) · [问题反馈](https://github.com/UltraK18/ULTRAI/issues) · [语言](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI" width="100%">
  </picture>
</p>

ULTRAI 把四类 AI 工作放进同一个窗口：对话、在真实的项目文件夹中编写代码、在实时预览旁设计页面和界面，以及在画布上生成图像和视频。它可以登录你已经付费的套餐——Claude、ChatGPT、Google AI、GitHub Copilot、Grok——也可以使用 API 密钥。

应用和你的对话都保留在你的电脑上。请求直接发送给你连接的服务商，中间没有任何 ULTRAI 服务器。

## 下载

| 系统 | 安装包 | |
| :--- | :--- | :--- |
| Windows 10 / 11 (x64) | `.msi` | 可自行原地更新 |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | 有新版本时应用会提醒你 |
| macOS (Apple 芯片 · Intel) | `.dmg` | 未经 Apple 公证，首次启动会被 macOS 阻止——请在“隐私与安全性 › 仍要打开”中允许 |

请从 **[发布页面](https://github.com/UltraK18/ULTRAI/releases)** 下载。每次发布都会构建 Windows 版；Linux 和 macOS 版只随较大的版本一起发布，因此请选择列出了你所用系统安装包的最新版本。

## 四种模式

- **对话** — 与任意已连接的模型交谈。每个对话都有独立的工作文件夹，助手可以在其中写入和运行内容，不会碰到你的文件。项目、记忆和深度研究也都在这里。
- **代码** — 在真实的项目文件夹中工作。助手读取并修改实际的文件，改动由你来审阅。
- **设计** — 在实时预览旁构建页面和界面。
- **工作室** — 在无限画布上处理图像和视频。生成、摆放、重新排列，并不断打磨已有的内容。

各模式共享设置、模型和已连接的工具。切换模式不会打断其他模式中正在运行的工作。

<!-- shots:modes -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/code-dark.png">
    <img src="./assets/code-light.png" alt="Code mode" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/canvas-dark.png">
    <img src="./assets/canvas-light.png" alt="Canvas" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/design-dark.png">
    <img src="./assets/design-light.png" alt="Design mode" width="32%">
  </picture>
</p>
<!-- /shots:modes -->

## 沿用你已有的订阅

| 你已拥有 | ULTRAI 的连接方式 |
| :--- | :--- |
| Claude Pro / Max | 你电脑上的 Claude Code |
| ChatGPT Plus / Pro | 登录 ChatGPT |
| Google AI 订阅 | 你电脑上的 Antigravity CLI |
| GitHub Copilot | 登录 GitHub |
| SuperGrok / X Premium+ | 登录 xAI |
| API 密钥 | Anthropic、OpenAI、Google 等，或任何兼容 OpenAI 的服务器 |

可以同时连接多个，并为每条消息单独选择模型。

## 不止是聊天窗口

- **定时任务** — 说一句“每个工作日 9 点”，它就会成为绑定在这个对话上的真实任务。时间一到，任务会出现在同一个对话里，工作随即开始。
- **目标** — 设定目标后，由独立的评估来判断每一轮。助手不能自行宣布完成。
- **深度研究** — 规划问题，并行搜索和阅读，写出带引用的报告，并以文件形式保存。
- **ULTRA** — 适用于在代码项目中需要分头推进的工作：规划者、使用你指定模型并行工作的执行者、验证，最后合并。
- **会话互通** — 一个会话可以把工作交给另一个会话，不限模式。在对话模式中，也可以把任务交给代码项目，或送到工作室的画布上。
- **你的手机** — 开启服务器后，在手机浏览器中打开同一个应用。同样的对话，两边实时同步。
- **你自己的 Chrome** — 借助浏览器扩展，助手在你平时使用的 Chrome 中、在它专属的标签页组里工作。
- **看得见的记忆** — 记忆就是你磁盘上的 Markdown 文件。每一行都可以在设置中查看、编辑或删除。

## 随你修改

智能体、技能以及系统提示词的各个部分，都是 `~/.ultrai` 下的普通 Markdown 文件。你可以在设置中编辑，也可以用自己的编辑器修改；内置的版本随时可以恢复。MCP 服务器可以接入单个对话、单个项目，或全部。

## 隐私

对话和设置都保存在你的电脑上。没有 ULTRAI 账号，没有 ULTRAI 服务器，也没有遥测。

## 技术栈

基于 Tauri 2 和 SolidJS 构建，Rust 后端打包为单个二进制文件。

<a name="languages"></a>

## 语言

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## 许可证

ULTRAI 是免费软件，个人和商业用途均可免费使用。源代码不公开，本仓库仅用于分发发布版本。

ULTRAI 最初从 [opencode](https://github.com/sst/opencode) 分叉而来，此后经过大幅重建，早已远远超出原项目，但仍包含 opencode 的代码，这部分代码采用 MIT 许可证（Copyright (c) 2025 opencode）。MIT 许可证全文完整收录在随应用附带的声明文件中。
