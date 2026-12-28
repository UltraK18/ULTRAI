<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**一個與 AI 協作的桌面應用程式——對話、程式碼、設計與媒體，<br>沿用你現有的訂閱。**

[下載](https://github.com/UltraK18/ULTRAI/releases) · [問題回報](https://github.com/UltraK18/ULTRAI/issues) · [語言](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

ULTRAI 把四種 AI 工作放進同一個視窗：對話、在真實的專案資料夾裡寫程式、在即時預覽旁設計頁面與介面，以及在畫布上生成圖片與影片。它可以登入你已經付費的方案——Claude、ChatGPT、Google AI、GitHub Copilot、Grok——也能使用 API 金鑰。

應用程式和你的對話都留在你的電腦上。請求會直接送往你連接的服務供應商，中間沒有任何 ULTRAI 伺服器。

## 下載

| 系統 | 安裝檔 | |
| :--- | :--- | :--- |
| Windows 11 (x64) | `.msi` | 可在應用程式內直接更新 |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | 有新版本時，應用程式會通知你 |
| macOS (Apple 晶片 · Intel) | `.dmg` | 未經 Apple 公證，首次開啟時會被 macOS 擋下——請在「隱私權與安全性 › 強制打開」中允許 |
| Android 11 以上 | `.apk` | 在手機上接續使用電腦裡的 ULTRAI——按側邊欄最下方的手機按鈕，掃描 QR 碼即可 |

請從 **[發布頁面](https://github.com/UltraK18/ULTRAI/releases)** 下載。每次發布都會提供 Windows 版和 Android 版；Linux 和 macOS 版只隨較大的版本一起推出，請選擇有列出你系統安裝檔的最新版本。

## 四個分頁

- **對話** — 與任何已連接的模型交談。每段對話都有自己的工作資料夾，助理可以在裡面寫入和執行內容，不會動到你的檔案。專案、記憶和深度研究也都在這裡。
- **程式碼** — 在真實的專案資料夾裡工作。助理會讀取並修改實際的檔案，專案地圖會顯示它正在哪裡工作、哪些地方有變動。
- **設計** — 在即時預覽旁打造頁面與介面。
- **工作室** — 在無限畫布上處理圖片與影片。生成、擺放、分圖層編輯，最多可以並排開啟四個畫布。

各分頁共用設定、模型和已連接的工具。切換分頁時，其他分頁中正在進行的工作不會中斷。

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

## 沿用你現有的訂閱

| 你已擁有的 | ULTRAI 的連接方式 |
| :--- | :--- |
| Claude Pro / Max | 你電腦上的 Claude Code |
| ChatGPT Plus / Pro | 登入 ChatGPT |
| Google 帳號（免費版，或訂有 Google AI 方案） | 你電腦上的 Antigravity CLI |
| GitHub Copilot | 登入 GitHub |
| SuperGrok / X Premium+ | 登入 xAI |
| API 金鑰 | Anthropic、OpenAI、Google 等，或任何相容 OpenAI 的伺服器 |

可以同時連接多個，並為每則訊息挑選模型。如果還沒有連接任何一個，ULTRAI 會開啟一個視窗讓你挑選；它會安裝需要的東西，並帶你去登入。

## 不只是聊天視窗

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **排程工作** — 說一句「每個平日 9 點」，它就會變成綁定在這段對話上的實際排程。時間一到，任務會出現在同一段對話裡，工作隨即開始。
- **目標** — 設定目標後，由獨立的評估來判定每一輪。助理無法自行宣告完成。
- **深度研究** — 先擬定研究計畫，再平行搜尋和閱讀，寫出附有引用來源的報告，並存成檔案。
- **ULTRA** — 適用於在程式碼專案中需要分頭進行的工作：先由規劃者擬定計畫，再由執行者以你指定的模型平行工作，驗證之後合併。
- **你的手機** — Android 應用程式開啟的就是你電腦上的 ULTRAI：同樣的對話，兩邊即時同步，也能使用手機的麥克風、相機和通知。其他手機可以用瀏覽器開啟。電腦必須保持開機；出門在外時，兩台裝置都要連上 Tailscale 這類私人網路。如果你在多台電腦上使用 ULTRAI，應用程式會保留一份電腦清單供你選擇。
- **語音** — 可以用說的代替打字，聽助理朗讀回答，也可以像講電話一樣直接聊。通話需要 Gemini API 金鑰。
- **對話之間交接工作** — 一段對話可以把工作交給任何分頁裡的另一段對話，例如某個程式碼專案，或工作室的畫布。
- **換個方向試試** — 讓回答重新生成一次，兩個版本都保留；或者從任何一則回答分出新的對話。原本的對話維持不變。
- **指著說** — 選取回答中的一句話，在下一則訊息中引用。之後還想回頭看的訊息，可以加上書籤。
- **拿給別人看** — 把對話或畫布存成一個任何瀏覽器都能開啟的檔案，或存成圖片。要放進哪些內容由你選擇，而且能先看到別人將看到的樣子，一模一樣。
- **你常用的其他應用程式** — 登入就能連接 Notion、Airtable、Linear、Atlassian 等服務。
- **你自己的 Chrome** — 透過瀏覽器擴充功能，助理會在你平常使用的 Chrome 裡、在它專屬的分頁群組中工作。
- **你的電腦（測試版）** — 在開啟這項功能的對話中，助理會在你的 Windows 電腦上開啟程式，替你點按、輸入。它用自己的指標在背景工作，滑鼠和鍵盤仍留給你。遇到無法這樣完成的操作時，螢幕會先變紅提醒你，只有在那段時間裡它才使用你的滑鼠和鍵盤。
- **看得見的記憶** — 記憶就是你磁碟上的 Markdown 檔案。每一行都能在設定中檢視、編輯或刪除；改動過記憶的回答會標明，也能讓你復原。

## 隨你修改

代理程式、技能和系統提示詞的各個區段，都是 `~/.ultrai` 底下的一般 Markdown 檔案。可以在設定中編輯，也可以用你慣用的編輯器修改；內建的版本隨時都能還原。MCP 伺服器可以掛載到單一對話、單一專案，或全部。

## 隱私

對話和設定都儲存在你的電腦上。沒有 ULTRAI 帳號、沒有 ULTRAI 伺服器，也沒有遙測。你附加的照片在交給 AI 之前，會先移除位置與相機資訊。

## 技術架構

以 Tauri 2 和 SolidJS 打造，Rust 後端封裝成單一二進位檔一起提供。

<a name="languages"></a>

## 語言

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## 授權

ULTRAI 是免費軟體，個人與商業用途皆可免費使用。原始碼不公開，這個儲存庫只用來發布版本。

ULTRAI 最初從 [opencode](https://github.com/sst/opencode) 分叉而來，之後經過大幅重建，早已遠遠超出原本的專案，但仍包含 opencode 的程式碼，這部分程式碼採用 MIT 授權（Copyright (c) 2025 opencode）。MIT 授權的全文完整收錄在隨應用程式附帶的聲明文件中。
