<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ultrai-mark-dark.svg">
  <img src="./assets/ultrai-mark-light.svg" alt="" width="64">
</picture>

# ULTRAI

**AIと仕事をするためのデスクトップアプリ。チャット、コード、デザイン、メディアを<br>いま契約中のサブスクリプションで。**

[ダウンロード](https://github.com/UltraK18/ULTRAI/releases) · [イシュー](https://github.com/UltraK18/ULTRAI/issues) · [言語](#languages)

[![Release](https://img.shields.io/github/v/release/UltraK18/ULTRAI?style=flat&label=release&color=821c20&labelColor=2b2b2b)](https://github.com/UltraK18/ULTRAI/releases/latest)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20macOS%20%C2%B7%20Android-2b2b2b?style=flat)

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
    <img src="./assets/hero-light.png" alt="ULTRAI Studio: two canvases side by side with the chat" width="100%">
  </picture>
</p>

ULTRAIは、4種類のAI作業をひとつのウィンドウにまとめます。会話、実際のプロジェクトフォルダーでのコーディング、ライブプレビューを横に置いたページやインターフェースのデザイン、そしてキャンバス上での画像・動画生成です。すでに料金を払っているClaude、ChatGPT、Google AI、GitHub Copilot、Grokのプランにサインインして使えるほか、APIキーでも使えます。

アプリも会話も、お使いのコンピューターの中にとどまります。リクエストは接続したプロバイダーへ直接送られ、間にULTRAIのサーバーはありません。

## ダウンロード

| OS | パッケージ | |
| :--- | :--- | :--- |
| Windows 11 (x64) | `.msi` | アプリがその場で自動アップデートします |
| Linux (x64) | `.deb` · `.rpm` · `.AppImage` | 新しいビルドが出るとアプリが知らせます |
| macOS (Appleシリコン · Intel) | `.dmg` | Appleの公証を受けていないため、初回起動はブロックされます。「プライバシーとセキュリティ › このまま開く」で許可してください |
| Android 11以降 | `.apk` | コンピューターのULTRAIを、スマートフォンで続けて使えます。サイドバーのいちばん下にあるスマートフォンのボタンを押し、表示されるQRコードを読み取ってください |

**[リリース](https://github.com/UltraK18/ULTRAI/releases)** ページから入手できます。Windows版とAndroid版はすべてのリリースで用意していますが、Linux版とmacOS版は規模の大きいリリースにだけ付きます。お使いのシステム向けのパッケージが載っている、いちばん新しいリリースを選んでください。

## 4つのタブ

- **チャット** — 接続したどのモデルとも会話できます。チャットごとに専用の作業フォルダーがあるので、AIはあなたのファイルに触れずに書き込みや実行ができます。プロジェクト、メモリ、ディープリサーチもここにあります。
- **コード** — 実際のプロジェクトフォルダーで作業します。AIが実際のファイルを読んで編集し、いまどこで作業していて何が変わったのかは、プロジェクトのマップでわかります。
- **デザイン** — ページやインターフェースを、ライブプレビューの隣で作ります。
- **スタジオ** — 無限キャンバスで画像と動画を扱います。生成して配置し、レイヤーごとに編集できます。キャンバスは4つまで並べて開けます。

設定、モデル、接続したツールはすべてのタブで共通です。タブを切り替えても、別のタブで進んでいる作業は中断されません。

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

## いまのプランで使えます

| お持ちのもの | ULTRAIの接続方法 |
| :--- | :--- |
| Claude Pro / Max | PCのClaude Code |
| ChatGPT Plus / Pro | ChatGPTでサインイン |
| Googleアカウント（無料、またはGoogle AIのプラン） | PCのAntigravity CLI |
| GitHub Copilot | GitHubでサインイン |
| SuperGrok / X Premium+ | xAIでサインイン |
| APIキー | Anthropic、OpenAI、Googleなど、またはOpenAI互換の任意のサーバー |

複数を接続しておき、メッセージごとにモデルを選べます。まだ何も接続していない場合は、ULTRAIがウィンドウを開くので、そこでひとつ選びます。必要なものをインストールして、サインインまで案内します。

## チャット画面の先へ

<!-- shots:phone -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/phone-dark.png">
    <img src="./assets/phone-light.png" alt="The same chat on a phone" width="210" align="right">
  </picture>
<!-- /shots:phone -->

- **予約タスク** — 「平日は毎日9時に」と伝えると、その会話に結びついた実際のジョブになります。時間になるとその会話にタスクが届き、AIが作業を始めます。
- **目標** — 目標を設定すると、独立した評価が各ターンを判定します。AIが自分で完了を宣言することはできません。
- **ディープリサーチ** — 調べる内容を計画し、並行して検索・読解し、出典付きのレポートを書いてファイルとして残します。
- **ULTRA** — コードプロジェクトで枝分かれしていく作業向けです。プランナーが計画し、指定したモデルでワーカーが並行して動き、検証を経てマージします。
- **スマートフォン** — Androidアプリで、コンピューターのULTRAIを開けます。同じチャットが両方の画面でリアルタイムに進み、スマートフォンのマイク、カメラ、通知も使えます。ほかのスマートフォンではブラウザーから使えます。コンピューターの電源は入れたままにし、外出先では両方の端末をTailscaleのようなプライベートネットワークに接続してください。複数のコンピューターでULTRAIを使っている場合は、アプリがその一覧を保持し、そこから選べます。
- **音声** — 文字を打つ代わりに声で入力したり、回答を読み上げてもらったり、通話で話しながら進めたりできます。通話にはGemini APIキーが必要です。
- **チャットからチャットへの引き継ぎ** — チャットから別のチャットへ、タブをまたいで作業を渡せます。渡す先は、コードプロジェクトでもスタジオのキャンバスでもかまいません。
- **別の進め方を試す** — 回答を作り直して両方を残すことも、どの回答からでもチャットをフォークすることもできます。元のチャットはそのまま残ります。
- **指して伝える** — 回答の中の一文を選択して、次のメッセージに引用できます。あとで戻りたいメッセージはブックマークしておけます。
- **人に見せる** — チャットやキャンバスを、どのブラウザーでも開けるひとつのファイル、または画像として保存できます。入れる内容は自分で選び、ほかの人に見えるとおりの状態を先に確認できます。
- **お使いのアプリ** — Notion、Airtable、Linear、Atlassianなどのサービスに、サインインするだけで接続できます。
- **いつものChrome** — ブラウザー拡張機能を入れると、AIは普段お使いのChromeの中で、専用のタブグループを使って作業します。
- **お使いのPC（ベータ）** — この機能をオンにしたチャットでは、AIがお使いのWindows PCでプログラムを開き、代わりにクリックや文字入力をします。AIは専用のポインターを使って裏側で作業し、マウスとキーボードはあなたが使えるままにします。その方法ではできない操作があるときは、まず画面が赤くなって知らせ、その間だけAIがマウスとキーボードを使います。
- **読めるメモリ** — メモリはディスク上のMarkdownファイルです。すべての行を設定で読み、編集し、削除できます。メモリを変えた回答にはそのことが表示され、元に戻すこともできます。

## 自分好みに変えられます

エージェント、スキル、システムプロンプトの各セクションは、`~/.ultrai` 以下にある普通のMarkdownファイルです。設定画面でも、お使いのエディターでも編集でき、組み込みのものはいつでも元に戻せます。MCPサーバーは、ひとつのチャット、ひとつのプロジェクト、またはすべてに接続できます。

## プライバシー

会話と設定はお使いのコンピューターに保存されます。ULTRAIのアカウントも、ULTRAIのサーバーも、テレメトリーもありません。添付した写真の位置情報とカメラ情報は、AIが見る前に取り除かれます。

## 使用技術

Tauri 2とSolidJSで作られ、Rustのバックエンドを単一のバイナリとして同梱しています。

<a name="languages"></a>

## 言語

[English](./README.md) · [한국어](./README.ko.md) · [日本語](./README.ja.md) · [中文(简体)](./README.zh.md) · [中文(繁體)](./README.zht.md) · [Deutsch](./README.de.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [Português (Brasil)](./README.br.md) · [Русский](./README.ru.md) · [Polski](./README.pl.md) · [Türkçe](./README.tr.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md) · [Dansk](./README.da.md) · [Norsk](./README.no.md) · [Bosanski](./README.bs.md)

## ライセンス

ULTRAIはフリーウェアで、個人・商用を問わず無料で使えます。ソースコードは公開しておらず、このリポジトリではリリースのみを配布しています。

ULTRAIは[opencode](https://github.com/sst/opencode)のフォークとして始まり、そこから大きく作り直されてきましたが、今もopencodeのコードを含んでおり、そのコードはMITライセンスです（Copyright (c) 2025 opencode）。MITライセンスの全文は、アプリに同梱されている著作権表示に掲載しています。
