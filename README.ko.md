<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**AI와 일하는 데스크톱 앱 하나 — 채팅, 코드, 디자인, 미디어를<br>이미 쓰고 있는 구독으로.**

[다운로드](https://github.com/UltraK18/ULTRAI/releases) · [이슈](https://github.com/UltraK18/ULTRAI/issues) · [언어](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

ULTRAI는 네 가지 AI 작업을 한 창에 담았습니다. 대화, 실제 프로젝트 폴더에서 하는 코딩, 실시간 미리보기 옆에서 하는 페이지·인터페이스 디자인, 그리고 캔버스 위의 이미지·영상 생성입니다. 이미 결제하고 있는 Claude, ChatGPT, Google AI, GitHub Copilot, Grok 요금제로 로그인하거나, API 키를 넣어 쓸 수 있습니다.

앱과 대화는 내 컴퓨터에 남습니다. 요청은 연결한 공급자에게 곧바로 가며, 중간에 ULTRAI 서버는 없습니다.

## 다운로드

| 운영체제 | 패키지 | |
| :--- | :--- | :--- |
| Windows 11 (x64) | `.msi` | 앱 안에서 바로 업데이트됩니다 |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | 새 빌드가 나오면 앱이 알려 줍니다 |
| macOS (Apple 실리콘 · Intel) | `.dmg` | Apple 공증을 받지 않아 첫 실행이 막힙니다 — 개인정보 보호 및 보안 › 그래도 열기로 허용하세요 |
| Android 11 이상 | `.apk` | 내 컴퓨터의 ULTRAI를 이어서 씁니다 — 사이드바 맨 아래 폰 단추의 QR 코드를 찍으세요 |

**[릴리스](https://github.com/UltraK18/ULTRAI/releases)** 페이지에서 받을 수 있습니다. Windows와 Android 빌드는 모든 릴리스에 나오고, Linux와 macOS 빌드는 규모가 큰 릴리스에만 함께 나옵니다. 내 시스템용 패키지가 있는 가장 최근 릴리스를 고르세요.

## 네 개의 탭

- **채팅** — 연결한 어떤 모델과도 대화합니다. 채팅마다 전용 작업 폴더가 있어, AI가 내 파일을 건드리지 않고 무언가를 쓰고 실행할 수 있습니다. 프로젝트, 메모리, 딥리서치도 여기에 있습니다.
- **코드** — 실제 프로젝트 폴더에서 작업합니다. AI가 실제 파일을 읽고 고치며, 지금 어디를 만지고 있고 무엇이 바뀌었는지는 프로젝트 지도에서 한눈에 보입니다.
- **디자인** — 실시간 미리보기 옆에서 페이지와 인터페이스를 만듭니다.
- **스튜디오** — 무한 캔버스에서 이미지와 영상을 다룹니다. 생성하고, 배치하고, 레이어로 고치고, 캔버스를 네 개까지 나란히 펼칩니다.

네 탭은 설정, 모델, 연결된 도구를 함께 씁니다. 탭을 옮겨도 다른 탭에서 돌아가는 작업은 끊기지 않습니다.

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

## 지금 쓰는 요금제 그대로

| 가지고 있는 것 | ULTRAI 연결 방식 |
| :--- | :--- |
| Claude Pro / Max | 내 PC의 Claude Code |
| ChatGPT Plus / Pro | ChatGPT 로그인 |
| Google 계정(무료 또는 Google AI 요금제) | 내 PC의 Antigravity CLI |
| GitHub Copilot | GitHub 로그인 |
| SuperGrok / X Premium+ | xAI 로그인 |
| API 키 | Anthropic, OpenAI, Google 등, 또는 OpenAI 호환 서버라면 어디든 |

여러 곳을 연결해 두고 메시지마다 모델을 고를 수 있습니다. 아직 연결한 것이 없으면 안내 창이 뜹니다. 하나를 고르면 필요한 것을 설치하고 로그인 화면까지 열어 줍니다.

## 채팅 창 그 이상

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **예약 작업** — "평일 9시마다"라고 말하면 그 대화에 묶인 실제 작업이 됩니다. 시간이 되면 같은 대화로 일이 들어오고 AI가 작업을 시작합니다.
- **목표** — 목표를 정하면 독립된 평가가 매 턴을 판정합니다. AI는 스스로 끝났다고 선언할 수 없습니다.
- **딥리서치** — 질문을 계획하고, 여러 곳을 동시에 검색해 읽은 뒤, 출처를 단 보고서를 파일로 남깁니다.
- **ULTRA** — 코드 프로젝트에서 여러 갈래로 나뉘는 작업용입니다. 플래너가 계획을 세우고, 지정한 모델로 작업자들이 나란히 일하고, 검증을 거쳐 병합합니다.
- **내 휴대폰** — 안드로이드 앱이 내 컴퓨터의 ULTRAI를 엽니다. 같은 채팅이 양쪽에서 실시간으로 이어지고, 휴대폰의 마이크, 카메라, 알림을 씁니다. 다른 휴대폰은 브라우저로 쓸 수 있습니다. 컴퓨터는 켜져 있어야 하고, 집 밖에서는 두 기기를 Tailscale 같은 사설 네트워크로 이어야 합니다. 여러 컴퓨터에서 ULTRAI를 쓴다면 앱의 목록에서 골라 들어갑니다.
- **음성** — 말로 쓰고, 답을 소리로 듣고, 통화하듯 이야기합니다. 통화에는 Gemini API 키가 필요합니다.
- **일을 넘기는 채팅** — 한 채팅이 다른 탭의 채팅에 일을 넘길 수 있습니다. 코드 프로젝트로도, 스튜디오 캔버스로도 보냅니다.
- **다른 길로 가 보기** — 답을 다시 만들어 두 가지를 다 남겨 두거나, 어느 답에서든 채팅을 포크해 다르게 이어 갑니다. 원래 채팅은 그대로 남습니다.
- **콕 집어 말하기** — 답의 한 문장을 드래그해 다음 말에 인용합니다. 다시 볼 자리는 북마크해 둡니다.
- **보여 주기** — 채팅이나 캔버스를 어느 브라우저에서나 열리는 파일 하나, 또는 그림으로 저장합니다. 넣을 것을 고르고, 남에게 보일 모습을 그대로 미리 봅니다.
- **내가 쓰는 앱** — Notion, Airtable, Linear, Atlassian 같은 서비스를 로그인만으로 연결합니다.
- **내 Chrome** — 브라우저 확장 프로그램을 쓰면 AI가 내가 평소 쓰는 Chrome 안의 전용 탭 그룹에서 일합니다.
- **내 PC (베타)** — 켜 둔 채팅의 AI가 내 Windows PC의 프로그램을 대신 열고, 누르고, 글을 넣습니다. 뒤에서 자기 화살표로 움직이고, 내 마우스와 키보드는 나에게 남겨 둡니다. 뒤에서 할 수 없는 일이면 화면이 붉게 바뀌며 먼저 알리고, 그동안만 마우스와 키보드를 씁니다.
- **읽을 수 있는 메모리** — 메모리는 내 디스크에 있는 마크다운 파일입니다. 설정에서 모든 줄을 읽고, 고치고, 지울 수 있습니다. 메모리를 바꾼 답에는 그 표시가 붙고, 거기서 되돌릴 수 있습니다.

## 원하는 대로 바꾸기

에이전트, 스킬, 시스템 프롬프트의 각 섹션은 `~/.ultrai` 아래에 있는 일반 마크다운 파일입니다. 설정에서 고치거나 평소 쓰는 편집기로 고칠 수 있고, 기본 제공 항목은 언제든 되돌릴 수 있습니다. MCP 서버는 채팅 하나, 프로젝트 하나, 또는 전체에 붙일 수 있습니다.

## 개인정보 보호

대화와 설정은 내 컴퓨터에 저장됩니다. ULTRAI 계정도, ULTRAI 서버도, 사용 기록 수집도 없습니다. 붙인 사진의 위치와 카메라 정보는 AI에게 가기 전에 지워집니다.

## 사용 기술

Tauri 2와 SolidJS로 만들었으며, Rust 백엔드를 실행 파일 하나로 함께 묶었습니다.

<a name="languages"></a>

## 언어

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## 라이선스

ULTRAI는 프리웨어이며, 개인·상업 용도 모두 무료로 쓸 수 있습니다. 소스 코드는 공개하지 않으며, 이 저장소는 릴리스만 배포합니다.

ULTRAI는 [opencode](https://github.com/sst/opencode)의 포크로 시작해 원본을 훨씬 넘어서도록 다시 만들어졌지만, 여전히 opencode 코드를 포함하고 있고 이 코드는 MIT 라이선스입니다 — Copyright (c) 2025 opencode. MIT 라이선스 전문은 앱과 함께 배포되는 고지 파일에 실려 있습니다.
