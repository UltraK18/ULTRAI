<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**One desktop app for working with AI — chat, code, design and media,<br>on the subscriptions you already have.**

[Download](https://github.com/UltraK18/ULTRAI/releases) · [Issues](https://github.com/UltraK18/ULTRAI/issues) · [Languages](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

ULTRAI puts four kinds of AI work in one window: conversation, coding in a real project folder, page and interface design beside a live preview, and image and video generation on a canvas. It signs in to the plans you already pay for — Claude, ChatGPT, Google AI, GitHub Copilot, Grok — or takes API keys.

The app and your conversations stay on your computer. Requests go straight to the provider you connected; there is no ULTRAI server in between.

## Download

| System | Package | |
| :--- | :--- | :--- |
| Windows 11 (x64) | `.msi` | Updates itself in place |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | The app tells you when a new build is out |
| macOS (Apple silicon · Intel) | `.dmg` | Not notarized — on first launch, allow it under Privacy & Security › Open Anyway |
| Android 11 or later | `.apk` | Continues the ULTRAI on your computer — scan the QR code behind the phone button at the bottom of the sidebar |

Get it from **[Releases](https://github.com/UltraK18/ULTRAI/releases)**. Windows and Android are built for every release; Linux and macOS builds come with the larger ones, so pick the newest release that lists a package for your system.

## Four tabs

- **Chat** — Conversation with any connected model. Every chat has its own working folder, so the assistant can write and run things without touching your files. Projects, memory and deep research live here.
- **Code** — Work in a real project folder. The assistant reads and edits the actual files, and a map of the project shows where it is working and what has changed.
- **Design** — Pages and interfaces, built next to a live preview.
- **Studio** — Images and video on an infinite canvas. Generate, place, edit in layers, and open up to four canvases side by side.

The tabs share settings, models and connected tools. Switching never interrupts work running in another tab.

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

## Works with the plans you have

| You have | ULTRAI connects through |
| :--- | :--- |
| Claude Pro / Max | Claude Code on your PC |
| ChatGPT Plus / Pro | ChatGPT sign-in |
| Google account, free or with a Google AI plan | Antigravity CLI on your PC |
| GitHub Copilot | GitHub sign-in |
| SuperGrok / X Premium+ | xAI sign-in |
| API keys | Anthropic, OpenAI, Google and others, or any OpenAI-compatible server |

Connect several and pick the model per message. If nothing is connected yet, ULTRAI opens a window where you pick one; it installs what is needed and takes you to the sign-in.

## Beyond a chat window

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **Scheduled work** — Say "every weekday at 9" and it becomes a real job bound to that conversation. When it fires, the turn arrives there and the work starts.
- **Goals** — Set a goal and an independent evaluation judges each turn. The assistant cannot declare itself done.
- **Deep research** — Plans the question, searches and reads in parallel, and writes a cited report you keep as a file.
- **ULTRA** — For work that fans out in a code project: a planner, parallel workers on the models you assign, verification, then a merge.
- **Your phone** — The Android app opens the ULTRAI on your computer: the same chats, live in both places, with the phone's microphone, camera and notifications. Other phones can use the browser. Your computer has to be on, and away from home both devices need a private network such as Tailscale. With ULTRAI on several computers, the app keeps a list of them to choose from.
- **Voice** — Dictate instead of typing, have answers read aloud, or talk it through on a call. Calls need a Gemini API key.
- **Chats that hand over work** — A chat can pass a job to another one in any tab, such as a code project or a studio canvas.
- **Try another way** — Have an answer made again and keep both versions, or fork the chat from any answer; the original stays as it was.
- **Point at it** — Select a sentence in an answer and quote it in your next message. Bookmark the messages you will come back to.
- **Show it to someone** — Save a chat or a canvas as one file that opens in any browser, or as a picture. You choose what goes in and see it first, exactly as others will.
- **Your other apps** — Connect services such as Notion, Airtable, Linear and Atlassian by signing in.
- **Your own Chrome** — With the browser extension the assistant works in your real Chrome, inside a tab group of its own.
- **Your PC (beta)** — In a chat where you switch it on, the assistant opens programs on your Windows PC, clicks and types for you. It works in the background with a pointer of its own and leaves your mouse and keyboard to you. When something can't be done that way, the screen turns red to tell you first, and only for that time does it use them.
- **Memory you can read** — Memory is markdown on your disk. Every line can be read, edited or deleted in Settings, and an answer that changed it says so and lets you undo it.

## Yours to change

Agents, skills and the sections of the system prompt are plain markdown files under `~/.ultrai`. Edit them in Settings or in your own editor; the built-in ones can be restored at any time. MCP servers attach to one chat, one project, or everything.

## Privacy

Conversations and settings are stored on your computer. There is no ULTRAI account, no ULTRAI server and no telemetry. Pictures you attach lose their location and camera data before an AI sees them.

## Built with

Tauri 2 and SolidJS, with a Rust backend bundled as a single binary.

<a name="languages"></a>

## Languages

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## License

ULTRAI is freeware, free for personal and commercial use. The source code is not published; this repository distributes releases only.

ULTRAI began as a fork of [opencode](https://github.com/sst/opencode) and has been rebuilt well beyond it, but it still includes opencode code, which is MIT licensed — Copyright (c) 2025 opencode. The MIT license is quoted in full in the notices shipped with the app.
