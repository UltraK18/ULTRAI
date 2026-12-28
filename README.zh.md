<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**一个与 AI 协作的桌面应用——对话、代码、设计与媒体，<br>沿用你已有的订阅。**

[下载](https://github.com/UltraK18/ULTRAI/releases) · [问题反馈](https://github.com/UltraK18/ULTRAI/issues) · [语言](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

ULTRAI 把四类 AI 工作放进同一个窗口：对话、在真实的项目文件夹中编写代码、在实时预览旁设计页面和界面，以及在画布上生成图像和视频。它可以登录你已经付费的套餐——Claude、ChatGPT、Google AI、GitHub Copilot、Grok——也可以使用 API 密钥。

应用和你的对话都保留在你的电脑上。请求直接发送给你连接的服务商，中间没有任何 ULTRAI 服务器。

## 下载

| 系统 | 安装包 | |
| :--- | :--- | :--- |
| Windows 11 (x64) | `.msi` | 可在应用内直接更新 |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | 有新版本时应用会提醒你 |
| macOS (Apple 芯片 · Intel) | `.dmg` | 未经 Apple 公证，首次启动会被 macOS 阻止——请在“隐私与安全性 › 仍要打开”中允许 |
| Android 11 及以上 | `.apk` | 在手机上接着使用电脑上的 ULTRAI——点侧边栏最下方的手机按钮，扫描二维码即可 |

请从 **[发布页面](https://github.com/UltraK18/ULTRAI/releases)** 下载。每次发布都有 Windows 版和 Android 版；Linux 和 macOS 版只随较大的版本一起发布，因此请选择列出了你所用系统安装包的最新版本。

## 四个标签页

- **对话** — 与任意已连接的模型交谈。每个对话都有独立的工作文件夹，助手可以在其中写入和运行内容，不会碰到你的文件。项目、记忆和深度研究也都在这里。
- **代码** — 在真实的项目文件夹中工作。助手读取并修改实际的文件，项目地图会显示它正在哪里工作、哪些地方有改动。
- **设计** — 在实时预览旁构建页面和界面。
- **工作室** — 在无限画布上处理图像和视频。生成、摆放、分图层编辑，最多可以并排打开四个画布。

各标签页共享设置、模型和已连接的工具。切换标签页不会打断其他标签页中正在运行的工作。

<!-- shots:modes -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/chat-dark.png">
    <img src="./assets/chat-light.png" alt="Chat" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/code-dark.png">
    <img src="./assets/code-light.png" alt="Code" width="32%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/design-dark.png">
    <img src="./assets/design-light.png" alt="Design" width="32%">
  </picture>
</p>
<!-- /shots:modes -->

## 沿用你已有的订阅

| 你已拥有 | ULTRAI 的连接方式 |
| :--- | :--- |
| Claude Pro / Max | 你电脑上的 Claude Code |
| ChatGPT Plus / Pro | 登录 ChatGPT |
| Google 账号（免费版，或订有 Google AI 套餐） | 你电脑上的 Antigravity CLI |
| GitHub Copilot | 登录 GitHub |
| SuperGrok / X Premium+ | 登录 xAI |
| API 密钥 | Anthropic、OpenAI、Google 等，或任何兼容 OpenAI 的服务器 |

可以同时连接多个，并为每条消息单独选择模型。如果还什么都没有连接，ULTRAI 会打开一个窗口让你挑选一个；它会安装所需的内容，并带你去登录。

## 不止是聊天窗口

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **定时任务** — 说一句“每个工作日 9 点”，它就会成为绑定在这个对话上的真实任务。时间一到，任务会出现在同一个对话里，工作随即开始。
- **目标** — 设定目标后，由独立的评估来判断每一轮。助手不能自行宣布完成。
- **深度研究** — 先拟定研究计划，再并行搜索和阅读，写出带引用的报告，并以文件形式保存。
- **ULTRA** — 适用于在代码项目中需要分头推进的工作：先由规划者制定计划，再由执行者用你指定的模型并行工作，验证之后合并。
- **你的手机** — Android 应用打开的就是你电脑上的 ULTRAI：同样的对话，两边实时同步，还能使用手机的麦克风、摄像头和通知。其他手机可以用浏览器打开。电脑需要保持开机；出门在外时，两台设备都要连上 Tailscale 这样的私有网络。如果你在多台电脑上使用 ULTRAI，应用会保存一份电脑列表供你选择。
- **语音** — 可以用说话代替打字，听助手朗读回答，也可以像打电话一样直接聊。通话需要 Gemini API 密钥。
- **对话之间交接工作** — 一个对话可以把任务交给任意标签页中的另一个对话，比如某个代码项目，或工作室的画布。
- **换个方向试试** — 让回答重新生成一次，两个版本都保留；或者从任意一条回答分叉出新的对话。原来的对话保持不变。
- **指着说** — 选中回答里的一句话，在下一条消息中引用。以后还要回看的消息，可以加上书签。
- **拿给别人看** — 把对话或画布保存为一个任何浏览器都能打开的文件，或保存为图片。放进哪些内容由你选择，并且可以先看到别人将看到的样子，分毫不差。
- **你常用的其他应用** — 登录即可连接 Notion、Airtable、Linear、Atlassian 等服务。
- **你自己的 Chrome** — 借助浏览器扩展，助手在你平时使用的 Chrome 中、在它专属的标签页组里工作。
- **你的电脑（测试版）** — 在开启此功能的对话中，助手会在你的 Windows 电脑上打开程序，替你点击、输入。它用自己的指针在后台工作，鼠标和键盘仍留给你。遇到无法这样完成的操作时，屏幕会先变红提醒你，只有在那段时间里它才使用你的鼠标和键盘。
- **看得见的记忆** — 记忆就是你磁盘上的 Markdown 文件。每一行都可以在设置中查看、编辑或删除；改动过记忆的回答会注明这一点，并可让你撤销。

## 随你修改

智能体、技能以及系统提示词的各个部分，都是 `~/.ultrai` 下的普通 Markdown 文件。你可以在设置中编辑，也可以用自己的编辑器修改；内置的版本随时可以恢复。MCP 服务器可以接入单个对话、单个项目，或全部。

## 隐私

对话和设置都保存在你的电脑上。没有 ULTRAI 账号，没有 ULTRAI 服务器，也没有遥测。你附加的照片在交给 AI 之前，会去掉位置和相机信息。

## 技术栈

基于 Tauri 2 和 SolidJS 构建，Rust 后端打包为单个二进制文件。

<a name="languages"></a>

## 语言

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## 许可证

ULTRAI 是免费软件，个人和商业用途均可免费使用。源代码不公开，本仓库仅用于分发发布版本。

ULTRAI 最初从 [opencode](https://github.com/sst/opencode) 分叉而来，此后经过大幅重建，早已远远超出原项目，但仍包含 opencode 的代码，这部分代码采用 MIT 许可证（Copyright (c) 2025 opencode）。MIT 许可证全文完整收录在随应用附带的声明文件中。
