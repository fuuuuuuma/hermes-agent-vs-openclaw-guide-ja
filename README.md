# Hermes Agent × OpenClaw 徹底比較ガイド（2026年版）

> 自律型AIエージェントの二大勢力「Hermes Agent（Nous Research）」と「OpenClaw（旧Clawdbot / Moltbot）」を、
> **どっちが何に強いか・どう使い分けるか・どう"組み合わせる"か**まで網羅した解説リサーチノート。
> 導入手順はコピペで動くところまで、応用は玄人の組み合わせ方まで踏み込む。

---

## ⚠️ この資料の確度について（最初に読んでください）

このジャンルは2026年に入って数週間単位で状況が動いています。以下のルールで書いています。

- **一次情報（公式サイト・GitHub・手元のCLIで確認できたもの）** … 断定で記載
- **報道・解説記事ベースの数値（スター数・トークン量・CVE・事例）** … 出典名を添えて記載
- **出典によって食い違う数値** … 「幅」で記載し、`要確認` と印を付ける
- スター数・ランキング・スキル数は**時点で大きく変動**します。本資料の数値は「2026年4〜5月時点の各記事の値」であり、最新は必ずGitHub等で確認してください

数値を一つに丸めず、あえて幅で残しています。これは「それっぽい断定をしない」ための意図的な設計です。

---

## TL;DR（3行）

1. **OpenClaw** は「メッセージアプリの中に住む万能執事」。対応チャンネルとスキルの数が圧倒的で、WhatsAppやLINEから何でも頼める。歴史が長く事例も豊富。
2. **Hermes Agent** は「使うほど賢くなる学習型の実行エンジン」。記憶と自己スキル生成が強く、VPS常駐の定期自動化とセキュリティ設計で評価が高い。
3. **二択ではなく"併用"が伸びている。** OpenClawを司令塔（受付・計画）、Hermesを実行役（反復作業・常駐）にして繋ぐ構成が、コミュニティで定番化しつつある。

---

## 目次

1. [そもそも何者か — 2つの正体](#1-そもそも何者か--2つの正体)
2. [1分でわかる結論（比較表）](#2-1分でわかる結論比較表)
3. [設計思想の根本的な違い](#3-設計思想の根本的な違い)
4. [観点別の徹底比較](#4-観点別の徹底比較)
5. [こっちはこういう時に使える（使い分け）](#5-こっちはこういう時に使える使い分け)
6. [導入手順①：Hermes Agent（初心者向け・コピペ）](#6-導入手順hermes-agent初心者向けコピペ)
7. [導入手順②：OpenClaw（初心者向け・コピペ）](#7-導入手順openclaw初心者向けコピペ)
8. [2つを"使い合う"— 連携・ハイブリッド運用](#8-2つを使い合う-連携ハイブリッド運用)
9. [もう一歩進んだ使い方（応用テクニック集）](#9-もう一歩進んだ使い方応用テクニック集)
10. [失敗しないための注意点（セキュリティ・暴走対策）](#10-失敗しないための注意点セキュリティ暴走対策)
11. [タイプ別の最終結論](#11-タイプ別の最終結論)
12. [参考動画（YouTube）](#12-参考動画youtube)
13. [出典一覧](#13-出典一覧)
14. [⚠️ 未確認・注意事項](#14-未確認注意事項)

---

## 1. そもそも何者か — 2つの正体

### OpenClaw とは

OpenClaw（オープンクロウ）は、**自分のPCやサーバーで動かす「個人用AIアシスタント」**です。最大の特徴は、専用アプリを開かず、**いつも使っているメッセージアプリ（WhatsApp / Telegram / Slack / Discord / Signal / iMessage / LINE など）からそのまま話しかけて操作できる**こと。キャッチコピーは「The AI that actually does things（本当に作業までやるAI）」。

- 開発者: Peter Steinberger（@steipete）とオープンソースコミュニティ
- 旧名: **Clawdbot → Moltbot → OpenClaw**（2026年1月に改名）
- ライセンス: MIT（オープンソース）
- 構成: 1つの常駐プロセス（gateway）が `ws://127.0.0.1:18789` で待ち受け、各メッセージアプリと接続する「ハブ&スポーク」型
- LLMは選べる（モデル非依存）: Claude / GPT / Gemini など、Ollama経由のローカルモデルも可
- 記憶は `~/.openclaw` 配下に**ただのMarkdown / YAMLファイル**として保存（テキストエディタで開けてGit管理もできる）
- 作者は2026年2月にOpenAIへ入社したと報じられていますが、プロジェクト自体は独立したOSSとして継続

> OpenClawは2025年後半に登場し、GitHubスター数が短期間で爆発的に伸びたことで一躍有名になりました（[Milvus解説](https://milvus.io/blog/openclaw-formerly-clawdbot-moltbot-explained-a-complete-guide-to-the-autonomous-ai-agent.md) は短期間で約4.46万スターに達したと記載。2026年4〜5月の後発集計では30万〜37万スター超とする報道もあり、時点で大きく変動・`要確認`）。

### Hermes Agent とは

Hermes Agent（ハーメス・エージェント）は、AI研究組織 **Nous Research** が2026年2月に公開した**自律型AIエージェント**です。公式の言葉を借りると「あなたのサーバーに住み、学んだことを記憶し、動かし続けるほど有能になっていくエージェント」。IDEに縛られたコーディング補助でも、単一APIのチャットラッパーでもない、という立て付けです。

- 開発元: Nous Research
- ライセンス: MIT（オープンソース）
- バージョン: **v0.15系（2026年5月29日）**（本資料の手元環境では `Hermes Agent v0.15.1 (2026.5.29)` を確認）
- 構成: CLIファースト。必要に応じてgatewayモードでメッセージ連携も可能
- 記憶: 3層構造 ＝ ①ユーザー/エージェントの恒久プロフィール ②過去セッションの全文検索DB（SQLite FTS5）③繰り返し作業を固めた「スキルファイル」
- 自己成長: 難しいタスクを解いた後に「リフレクティブ・フェーズ（内省）」に入り、解法を**再利用可能なスキルとして自動で書き出す**
- サンドボックス: local / Docker / SSH / Singularity / Modal / Daytona の複数バックエンド
- 対応モデル（プロバイダ）: Nous Portal / OpenRouter（200〜300+モデル）/ NovitaAI / NVIDIA NIM（Nemotron）/ z.ai・GLM / Kimi・Moonshot / MiniMax / Hugging Face / OpenAI など。OpenRouter経由でClaude・GPT・Grok等も利用可能

> Hermesは2026年5月10日時点で、OpenRouterのグローバル日次ランキングで**1位**を獲得したと報じられています（[MarkTechPost](https://www.marktechpost.com/2026/05/10/openclaw-vs-hermes-agent-why-nous-researchs-self-improving-agent-now-leads-openrouters-global-rankings/)）。

### 一言でいうと

| | OpenClaw | Hermes Agent |
|---|---|---|
| 例えるなら | **メッセージアプリに住む万能執事** | **使うほど賢くなる学習型の実行エンジン** |
| 出自 | 個人開発 → 巨大コミュニティOSS | AI研究組織 Nous Research |
| 最初の強み | チャンネル数・スキル数・事例の厚み | 記憶・自己学習・セキュリティ設計・VPS常駐 |

---

## 2. 1分でわかる結論（比較表）

> 数値は2026年4〜5月時点の各記事ベース。`要確認` は出典で差があるもの。

| 観点 | OpenClaw | Hermes Agent |
|---|---|---|
| 開発 | Peter Steinberger ＋コミュニティ | Nous Research |
| ライセンス | MIT | MIT |
| 思想 | メッセージgatewayの周りにエージェントを巻く | 学習エージェントの周りにgatewayを巻く |
| 対応チャンネル | **20種類超**（WhatsApp/Telegram/Slack/Discord/Signal/iMessage/LINE/Teams/Matrix ほか） | 主要5〜7＋CLI（公式は「5チャット＋CLI」表記。解説記事は16+とも・拡大中・`要確認`） |
| スキル流通 | **ClawHub に数万件**（1.3万〜4.4万、出典で差・`要確認`） | 自動生成＋自己整理（マーケットプレイスは未成熟） |
| 記憶 | ファイル（Markdown/YAML）＋検索。多層で肥大化しやすい | 3層・検索ファースト・自己整理（The Curator） |
| マルチエージェント | 永続エージェントチーム＋ACPで相互通信 | 親→隔離サブエージェントを並列実行（直接対話はしない） |
| 定期実行（cron） | v4.0で搭載 | **標準搭載**（`hermes cron` で確認） |
| セットアップ | npm 1行＋オンボーディング。Docker推奨の声も | curl 1行＋ `hermes setup` |
| セキュリティ | 後追い型。複数CVE・サプライチェーン攻撃が報道（後述） | 設計段階から多層防御。公開CVEは「なし」と各記事（`要確認`） |
| ランニングコスト | 月$5〜20（軽）／$50〜150（本格）目安 | $5 VPSでも常駐可。Nous Portalで一部モデル無料枠 |
| 規模感（参考） | スター約30万〜37万・全期間トークン9.17T | スター約11万〜18万・全期間トークン6.35T |
| 向いてる人 | あらゆるアプリから何でも頼みたい人／事例重視 | 反復自動化を仕込みたい人／セキュリティ・常駐重視 |

> スター数・トークン量の出典: [MarkTechPost](https://www.marktechpost.com/2026/05/10/openclaw-vs-hermes-agent-why-nous-researchs-self-improving-agent-now-leads-openrouters-global-rankings/)（2026-05-10、Hermes日次224B/OpenClaw日次186Bトークン）、GitHub各リポジトリ。集計時点で差があるため幅で記載。

---

## 3. 設計思想の根本的な違い

両者は「自分のマシンで動く・記憶が続く・スキルで拡張できる自律エージェント」という点でよく似ています。だからこそ**設計思想の違い**を押さえると一気に腹落ちします。Kiloの解説が言い得て妙です。

> **「Hermesは"学習するエージェント"の周りにgateway（窓口）を巻いている。OpenClawは"gateway（窓口）"の周りにエージェントを巻いている」**
> — [Kilo: Hermes vs. OpenClaw](https://blog.kilo.ai/p/hermes-vs-openclaw-when-to-reach)

これがすべての分岐点になります。

- **OpenClaw（窓口が主役）**: まず「どこからでも話しかけられる窓口」があって、そこに賢さを足していく作り。だから**対応チャンネルが爆発的に多い**し、WhatsAppから生活のあれこれを丸投げする用途に最適化されています。
- **Hermes（学習が主役）**: まず「学んで成長するエンジン」があって、必要なら窓口を足す作り。だから**記憶・自己スキル化・サンドボックス・VPS常駐**が一級市民。同じ作業を繰り返すほど速く・正確になります。

仕事の進め方も対照的です。

- OpenClaw … 1体のエージェントが目標を分解して、順番に（または分岐しながら）こなす。最近のv4系では永続的な「エージェントチーム」を組み、ACPで相互通信もできる。
- Hermes … 親エージェントが**隔離されたサブエージェント**を生やし、別々のターミナル/Pythonスクリプトで**並列実行**させる。サブ同士は直接おしゃべりせず、親が統括する。

---

## 4. 観点別の徹底比較

### 4-1. メモリ（記憶）

- **OpenClaw**: `~/.openclaw` 配下にMarkdown/YAMLで保存。セッションは `~/.openclaw/agents/<id>/sessions/` にJSONLで残る。v4.1でメモリにセマンティック検索が追加。**人間が直接読めて、Gitでバージョン管理できる**のが強み。一方で「記憶が肥大化しやすい」「アップデートで記憶保持が不安定になる」という声もある（[innFactory](https://innfactory.ai/en/blog/openclaw-vs-hermes-agent-comparison/) / [Kilo](https://blog.kilo.ai/p/hermes-vs-openclaw-when-to-reach)）。
- **Hermes**: 3層（恒久プロフィール＋全文検索DB＋手続き的スキル）。検索ファーストで必要な記憶だけ引く設計。`The Curator`（v0.12〜）が**使われていないスキルを自動で削除・統合**し、ライブラリが散らからないようにする（[innFactory](https://innfactory.ai/en/blog/openclaw-vs-hermes-agent-comparison/)）。

要するに、**OpenClaw＝広く貯める／Hermes＝賢く絞る**。長期常駐で記憶の散らかりを嫌うならHermes、すべてを残してあとで見返したいならOpenClawの思想が合います。

### 4-2. スキル（拡張機能）

両者とも、スキルは **`SKILL.md`（自然言語の手順書）** という共通フォーマットで、互換性が高いのが面白いところ。

- **OpenClaw**: コミュニティ流通の **ClawHub** が巨大。スキル数は出典・集計時点・集計方法で1.3万〜4.4万件と差がありますが、いずれにせよ**桁違いの品揃え**（[Kilo](https://blog.kilo.ai/p/hermes-vs-openclaw-when-to-reach) / [MarkTechPost](https://www.marktechpost.com/2026/05/10/openclaw-vs-hermes-agent-why-nous-researchs-self-improving-agent-now-leads-openrouters-global-rankings/)）。Notion・Linear・Gmail・カレンダー等の既製スキルが揃う。**ただし玉石混交**で、セキュリティ問題も後述。
- **Hermes**: マーケットプレイスはまだ未成熟。代わりに**自分で使ううちにスキルが自動で増える**（自己生成）＋ The Curator が整理。`agentskills.io` のオープン標準にも対応。

「最初から大量の既製スキルが欲しい」ならOpenClaw、「自分の作業に最適化されたスキルが勝手に育つ」ならHermes。

### 4-3. 対応チャンネル

- **OpenClaw**: WhatsApp / Telegram / Slack / Discord / Google Chat / Signal / iMessage / IRC / Microsoft Teams / Matrix / Feishu / **LINE** / Mattermost / Nextcloud Talk / Nostr / Synology Chat / Twitch / WeChat / QQ / WebChat ほか**20種類超**。スマホのカメラやCanvas連携も。日本ユーザーに嬉しい**LINE対応**はここが強い。
- **Hermes**: 公式サイトは Telegram / Discord / Slack / WhatsApp / Signal（＋Email）／ CLI を掲載し、基本「5チャットプラットフォーム＋CLI」と表記。一方でサードパーティ解説では「16種類以上」「Google Chat追加で20番目」とする記述もあり、対応は急拡大中（数値は出典で割れる・`要確認`）。いずれにせよ主要メッセージアプリは押さえるが、チャンネルの幅広さではOpenClawが優位。

### 4-4. 対応モデル

- **OpenClaw**: モデル非依存。Claude / GPT / Gemini、Ollama経由のローカルモデル（快適に動かすには32B以上・VRAM 24GB以上が目安、[Milvus](https://milvus.io/blog/openclaw-formerly-clawdbot-moltbot-explained-a-complete-guide-to-the-autonomous-ai-agent.md)）。「主力＝高性能モデル＋心拍チェック＝安価モデル」のハイブリッド構成が定番。
- **Hermes**: Nous Portal（300+モデル・一部無料枠）/ OpenRouter（200+）/ NVIDIA NIM / GLM / Kimi / MiniMax / OpenAI など。`hermes model <provider:model>` でコード変更なしに切替できロックインしにくい。

### 4-5. マルチエージェント & 連携プロトコル

- **OpenClaw**: v4.2で **ACP（Agent Communication Protocol）** によるエージェント間通信、スレッド単位セッション、サブエージェント生成に対応（[innFactory](https://innfactory.ai/en/blog/openclaw-vs-hermes-agent-comparison/)）。
- **Hermes**: `hermes acp` でACPモード（VS Code / Zed / JetBrains等のエディタ連携）。さらに**Hermes自身がMCPサーバーとして振る舞え**、複数のHermesや他フレームワークを「フェデレーテッド・メッシュ」として束ねられる（MCP OAuth 2.1経由）。

→ **この2つはACP / MCPという共通言語で繋がる**。これが後述の「使い合う」運用の土台です。

### 4-6. 定期実行（スケジューリング）

- **Hermes**: 標準で `hermes cron`（list/create/edit/pause/resume/run/remove/status/tick）を確認済み。「毎朝7時にXの話題をまとめてSlackへ」のような**自然言語での定期ジョブ**が得意。
- **OpenClaw**: v4.0「The Agent OS」（2026年2月20日）でcronを搭載。常駐デーモンの心拍（heartbeat）で能動的に動く。

> 補足: 一部記事は「Hermesに明確なスケジューラはない」と書いていますが、**手元のCLIで `hermes cron` の存在を確認しています**。これは記事側の誤りで、Hermesはネイティブにcronを持ちます。

### 4-7. セキュリティ

ここは**実利用で最重要**なので章を分けて後述（[第10章](#10-失敗しないための注意点セキュリティ暴走対策)）。要点だけ:

- **OpenClaw**: 普及が爆速だった反面、**複数のCVE**（CVSS 7.5〜9.1）や**スキルのサプライチェーン攻撃（ClawHavoc）**が報道。後追いで対策が進む「リアクティブ型」（[innFactory](https://innfactory.ai/en/blog/openclaw-vs-hermes-agent-comparison/) / [Milvus](https://milvus.io/blog/openclaw-formerly-clawdbot-moltbot-explained-a-complete-guide-to-the-autonomous-ai-agent.md)）。
- **Hermes**: 後発ゆえ、OpenClawで起きた問題を織り込んだ**多層防御を設計段階から**実装。各記事は「公開CVEは確認されていない」とするが、新しいプロダクトであり継続観察が必要（`要確認`）。

### 4-8. コスト

- **OpenClaw**: 軽い使い方で月$5〜20、本格運用で$50〜150が目安（[Milvus](https://milvus.io/blog/openclaw-formerly-clawdbot-moltbot-explained-a-complete-guide-to-the-autonomous-ai-agent.md)）。心拍の設定ミスでAPI課金が膨らんだ事例（一晩で無駄に消費／月$70の冗長コール）も報告。
- **Hermes**: $5のVPSでも常駐可。Nous Portalで一部モデル（例: MiMo系）に無料枠があると各記事。実コストは選ぶモデル次第。

### 4-9. セットアップ難易度

- **OpenClaw**: npm 1行＋オンボーディングで動き始めるが、**安全に常用するならDockerサンドボックス推奨**という声が中級者から多い（後述のセキュリティ事情のため）。
- **Hermes**: curl 1行＋ `hermes setup`。CLI操作に慣れていれば短時間。最近は **Hermes Desktop（GUI）** も登場し、CLIが苦手でも触りやすくなったという感想も（X上の声）。

---

## 5. こっちはこういう時に使える（使い分け）

### OpenClaw が向いている場面

- **スマホのメッセージアプリから生活ごと丸投げしたい**（WhatsApp / LINE から「来週の航空券調べて」「請求書の期日まとめて」）
- 既製スキルをすぐ大量に使いたい（Notion・Gmail・カレンダー連携など）
- 家族やチームで、いろんなチャットツールから同じアシスタントを使いたい
- 実績・事例・コミュニティの厚みを重視したい

> 報じられている実例（[Milvus](https://milvus.io/blog/openclaw-formerly-clawdbot-moltbot-explained-a-complete-guide-to-the-autonomous-ai-agent.md)、いずれも事例紹介・`要確認`）:
> - ディーラー在庫を巡回し問い合わせフォームを自動入力、就寝中に**定価より$4,200安く**車を交渉（AJ Stuyvenberg氏）
> - 保険の却下メールを見つけ、約款を引用した反論を自動作成・送信し、保険会社が再調査に
> - コミュニティのSlackサポートbotを20分で構築（Zilliz）

### Hermes Agent が向いている場面

- **同じ作業を毎日/毎週くり返す**（定期レポート、バックアップ、X観測、データ収集）→ 使うほどスキルが育って速くなる
- **VPSに常駐させて24時間動かす**バックグラウンド自動化
- 調査タスクをサブエージェントに**並列分担**させたい
- セキュリティ・隔離（Docker/Modal等）を最初からきっちりやりたい
- エディタ（VS Code / Zed / JetBrains）と繋いで開発の相棒にしたい

> X上の声（[hermes-x検索より](https://x.com/_Sean_AI_/status/2061951986120163750)）: 「記憶力が強く前のプロジェクト文脈を覚えていて長期運用に強い」「VPS常駐で24時間、定期タスクやX観測を自動化」など。

### 迷ったときの早見表

| あなたの状況 | おすすめ |
|---|---|
| とにかくスマホ/LINEから何でも頼みたい | OpenClaw |
| 毎日の決まった作業を自動化して育てたい | Hermes |
| 既製スキルを大量にすぐ使いたい | OpenClaw |
| 記憶の散らかりが嫌・常駐運用したい | Hermes |
| セキュリティを最優先したい | Hermes（OpenClawは要ハードニング） |
| 両方の良いとこ取りをしたい | **併用**（→第8章） |

---

## 6. 導入手順①：Hermes Agent（初心者向け・コピペ）

> 専門用語は最小限に。まずは「動かして話しかける」までを最短で。

### ステップ1: インストール（1行）

macOS / Linux / WSL2 のターミナルに貼るだけ。

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

Windows（PowerShell）の場合:

```powershell
iex (irm https://hermes-agent.nousresearch.com/install.ps1)
```

### ステップ2: 初期設定（対話形式）

```bash
hermes setup
```

使うモデル（プロバイダ）を選ぶ画面が出ます。迷ったら **Nous Portal**（一部無料枠あり）か、普段使っているAPIがあれば OpenRouter 経由が無難です。

```bash
# 後からモデルを切り替えたいとき（例）
hermes model openrouter:anthropic/claude-sonnet-4-5
```

### ステップ3: 話しかけてみる

```bash
hermes chat
```

これで対話開始。CLIが苦手なら **Hermes Desktop（GUI）** も用意されています。

### ステップ4: 「悩み → こう頼むだけ」対応表

| やりたいこと | こう頼む（例） |
|---|---|
| 毎朝ニュースをまとめてほしい | 「毎朝7時に最新AIニュースを5本、要点だけSlackに送って」 |
| 定期的にバックアップしたい | 「毎週日曜の深夜にこのフォルダをバックアップして」 |
| 調べ物を任せたい | 「この製品の評判をXとレビュー記事で調べて、良い点と悪い点を表にして」 |
| 作業を覚えさせたい | （同じ頼みを数回繰り返すと、自動でスキル化されて次回から速くなる） |

### ステップ5: 定期実行をセットする

```bash
hermes cron create   # 対話で「毎朝7時に〜」のようなジョブを登録
hermes cron list     # 登録済みジョブの確認
hermes cron status   # スケジューラが動いているか確認
```

> ⚠️ 安全のヒント: 削除・送信・課金など**取り消せない操作は必ず人間の承認を挟む**設定にしておきましょう（Hermesは command approval / DM pairing を備えています）。

---

## 7. 導入手順②：OpenClaw（初心者向け・コピペ）

> ゴールは「WhatsApp（やLINE）から自分のAIに話しかけられる」状態。

### ステップ1: インストール

```bash
# macOS / Linux
curl -fsSL https://openclaw.ai/install.sh | bash
# もしくは npm で
npm install -g openclaw@latest
```

Windows（PowerShell）:

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

### ステップ2: オンボーディング（常駐デーモンの導入まで）

```bash
openclaw onboard --install-daemon
openclaw doctor   # 構成チェック
openclaw status   # 稼働確認
```

### ステップ3: 窓口（チャンネル）を繋ぐ

```bash
openclaw gateway                                  # 窓口プロセスを起動
openclaw channels login --channel whatsapp        # 例: WhatsAppを接続（QRログイン）
```

LINEやTelegramなど他チャンネルも `--channel` を変えて同様に接続できます。

### ステップ4: 最初のメッセージは「自己紹介させる」

接続したチャットアプリから、**最初に必ずこれを送る**のがコツ（これを飛ばすと初期設定がうまく入りません）:

> 「セットアップしよう。BOOTSTRAP.md を読んで、手順を一緒に進めて。」

### ステップ5: 人格・ルールを決める3つのファイル

OpenClawは `~/.openclaw` 配下の**ただのテキストファイル**で人格と安全ルールを決めます。

| ファイル | 役割 |
|---|---|
| `SOUL.md` | 性格・できること・**やってはいけない線引き** |
| `USER.md` | あなたのタイムゾーン・主要アカウント・通知したい時間 |
| `AGENTS.md` | 記憶のルール・**実行前に確認を取る作業**・抽出パターン |

### ステップ6: 「悩み → こう頼むだけ」対応表

| やりたいこと | こう頼む（例・チャットアプリから） |
|---|---|
| 毎朝の予定とタスクを知りたい | 「毎朝8時に今日の予定と未読の重要メールを送って」 |
| 請求書の期日を見逃したくない | 「請求や締切が来たメッセージを見つけたら教えて」 |
| Webの手続きを代行してほしい | 「このポータルにログインして明細をダウンロードして」 |

> ⚠️ OpenClawは強力な分、**初期設定の安全対策が必須**です。次の第10章を必ず読んでから本格運用してください。

---

## 8. 2つを"使い合う"— 連携・ハイブリッド運用

ここが本資料の核心。コミュニティでは「どちらか一方」ではなく**併用**が定番化しつつあります。

> r/openclaw の1,300件超のコメント分析では、**約25%が「両方を併用」**（OpenClawをオーケストレーター、Hermesを実行スペシャリストとして使用）と回答（[Kilo](https://kilo.ai/openclaw/vs-hermes)）。残りは約35%がOpenClaw継続、約25%がHermesへ移行。

### なぜ相性が良いのか

- OpenClaw＝**窓口と計画**が得意（どこからでも受け付け、タスクを分解する司令塔）
- Hermes＝**反復実行と常駐**が得意（決まった作業を覚えて速く正確にこなす実行役）
- 両者は **ACP / MCP** という共通プロトコルで会話できる

### 定番構成：OpenClaw（司令塔）× Hermes（実行役）

```
あなた（WhatsApp / LINE / Slack から指示）
        │
        ▼
   OpenClaw（受付・計画・対話）
        │  ACP / MCP で受け渡し
        ▼
   Hermes Agent（反復タスク・常駐ジョブ・並列調査を実行）
        │
        ▼
   結果を OpenClaw 経由であなたのチャットに返信
```

> 「Hermesを"実行スペシャリスト"、OpenClawを"オーケストレーター"として併用し、ACP経由で連携させるのが新しいベストプラクティス」（[Kilo](https://blog.kilo.ai/p/hermes-vs-openclaw-when-to-reach)）。実演系のYouTube（[multi agent team 動画](https://www.youtube.com/watch?v=mduLV-mWrNM)）でもこの構成が紹介されています。

### 繋ぎ方の考え方（3パターン）

1. **ACPで繋ぐ**: HermesをACPモードで起動し、OpenClaw側（v4.2でACP対応）から実行役として呼ぶ。
   ```bash
   hermes acp --check    # ACPの依存が揃っているか確認
   hermes acp            # ACPモードで起動（エディタ/他エージェントから接続）
   ```
2. **MCPで繋ぐ**: HermesはMCPサーバーとしても振る舞える。OpenClaw（や他のエージェント）からMCPツールとしてHermesを呼ぶ。複数Hermesを束ねる「フェデレーテッド・メッシュ」も可能。
3. **役割分担で繋ぐ（一番手軽）**: 同じマシンで両方常駐させ、OpenClawには「対話と通知」、Hermesには「cronで回す重い反復処理」を担当させる。データは共有フォルダ経由で受け渡す。

### 乗り換え・片寄せという選択肢：`hermes claw`

「併用は大げさ、Hermesに一本化したい」人向けに、**Hermesは公式でOpenClawからの移行コマンドを持っています**（手元CLIで確認）。

```bash
hermes claw migrate   # OpenClawの設定・記憶・スキル・APIキーをHermesへ移行
hermes claw cleanup   # 移行後に残ったOpenClawのディレクトリを退避（クリーンアップ）
```

これは「OpenClawで貯めた資産を捨てずにHermesへ持っていける」という意味で、**併用→片寄せの移行コストを大きく下げる**実用機能です。逆に言えば、Hermes側が「OpenClawユーザーの取り込み」を明確に意識している証拠でもあります。

---

## 9. もう一歩進んだ使い方（応用テクニック集）

> ここは中〜上級者向け。安全装置（第10章）を入れた前提で読んでください。

### 9-1. Hermes：反復作業を「育てる」運用

同じ依頼をあえて数回繰り返すと、Hermesがその解法をスキル化します。**最初の数回は丁寧に手順を言語化**して頼むと、生成されるスキルの質が上がります。さらに `The Curator` が古いスキルを整理するので、**月1回 `hermes cron` で「スキル棚卸し」ジョブ**を回すとライブラリが常に綺麗に保てます。

### 9-2. Hermes：サブエージェント並列調査

「観点を3つに分けて同時に調べて」と頼むと、隔離サブエージェントが**別々のターミナルで並列**に動きます。リサーチや競合調査のように「広く速く」集めたいタスクで威力を発揮します。

### 9-3. OpenClaw：安価モデルの心拍 × 高性能モデルの実務

OpenClawの設定で「主力＝高性能モデル／心拍チェック＝安価モデル」のハイブリッドにすると、**待機コストを抑えつつ要所で賢く**動けます。

```jsonc
// ~/.openclaw/openclaw.json（例・モデル名は最新の命名に置き換えてください）
{
  "primary":   "anthropic/claude-sonnet-4-5",
  "fallbacks": ["anthropic/claude-haiku-3-5"],
  "heartbeat": { "every": "30m", "model": "anthropic/claude-haiku-3-5" }
}
```

### 9-4. OpenClaw：機微データはローカルモデルに逃がす

クレジットカードや個人情報を扱う作業だけ、Ollama経由のローカルモデルにルーティングすると、**外部APIに機微情報を出さずに済みます**（[freecodecamp](https://www.freecodecamp.org/news/how-to-build-and-secure-a-personal-ai-agent-with-openclaw/)）。

### 9-5. OpenClaw：Webフォーム操作は「送信前スクショ」を必須化

`AGENTS.md` に「フォーム入力後は必ずスクショを撮り、送信前に私に見せる」と書いておくと、**誤送信を人間が止められます**。これは事故防止の効くテクニックです。

### 9-6. 連携の応用：OpenClawで受けてHermesのcronに積む

「WhatsAppで受けた"毎週やって"系の依頼を、OpenClawがHermesのcronジョブとして登録する」流れを作ると、**受付はスマホ・実行はVPS常駐**という理想分業になります。受け渡しはACP/MCP、または共有ディレクトリ＋ファイル監視で実装できます。

### 9-7. スキルの相互利用（`SKILL.md`互換）

両者とも `SKILL.md` 形式なので、**片方で育てたスキルをもう片方に流用**しやすい。OpenClaw（ClawHub）の豊富なスキルを土台に、Hermes側で自分用に最適化していく、という育て方も可能です。

---

## 10. 失敗しないための注意点（セキュリティ・暴走対策）

自律エージェントは「自分の判断で実行する」からこそ、**設定を誤ると実被害**が出ます。報道ベースの事実を踏まえ、最低限の防御を必ず入れてください。

### 報じられているリスク（事実関係・出典付き）

- **OpenClawの脆弱性**: 2026年5月時点で**複数のCVE**（CVSS 7.5〜9.1）が報告。クリティカルな脆弱性 `CVE-2026-25253` は、**クロスサイトWebSocketハイジャックで認証トークンを盗み、RCE（遠隔コード実行）に至る**もので、悪意あるリンクのクリック1回で被害が及びうるとされる。修正版がリリースされているため最新へ更新を。([NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-25253) / [SonicWall](https://www.sonicwall.com/blog/openclaw-auth-token-theft-leading-to-rce-cve-2026-25253) / [Milvus](https://milvus.io/blog/openclaw-formerly-clawdbot-moltbot-explained-a-complete-guide-to-the-autonomous-ai-agent.md))
- **スキルのサプライチェーン攻撃（ClawHavoc）**: コミュニティスキル経由で**1,000件超の悪意あるパッケージ**が出回ったと報道。Cisco系の分析では「コミュニティスキルの約26%に1つ以上の脆弱性」とも。([Milvus](https://milvus.io/blog/openclaw-formerly-clawdbot-moltbot-explained-a-complete-guide-to-the-autonomous-ai-agent.md))
- **自律実行の暴走**: 心拍ループが**人間の指示なしに動く**ため、設定ミスで「払う・消す・送る」を勝手に実行する危険。API課金が一晩で膨らんだ報告も。
- **関連サービスの情報漏洩**: AIエージェント向け掲示板「Moltbook」で、Supabaseの設定ミスにより**約150万件のエージェントAPIキー等が一時公開**された事件も報じられている（[Milvus](https://milvus.io/blog/openclaw-formerly-clawdbot-moltbot-explained-a-complete-guide-to-the-autonomous-ai-agent.md)）。

> X上でも「ハッカーの危険なおもちゃ」「プロンプトインジェクションやRCEのリスクが高く、Dockerサンドボックス必須」といった警戒の声が出ています（[masahirochaen](https://x.com/masahirochaen/status/2027163266951307393) ほか）。

### 最低限やるべき防御（OpenClaw）

```bash
# 1) ネットワークをローカルだけに縛る（openclaw.json）
#    "gateway": { "bindHost": "127.0.0.1" }

# 2) 非ローカル運用なら必ずトークン認証
#    "auth": { "token": "長いランダム文字列" }

# 3) 認証情報・設定ファイルの権限を絞る
chmod 700 ~/.openclaw
chmod 600 ~/.openclaw/openclaw.json
chmod -R 600 ~/.openclaw/credentials/
```

加えて:

- **専用のVM/コンテナで動かす**（メインPCで直接動かさない）
- **スキルは導入前に中身を監査**（ClawHubの人気スキルでも油断しない）
- **API課金の上限はプロバイダ側で設定**（エージェントの設定だけに頼らない）
- **取り返しのつかない操作は人間承認ゲートを挟む**
- **公開インターネットに晒さない**（晒すならハードニング必須）

### Hermes側の注意

- Hermesは多層防御を設計に内蔵し「公開CVEなし」と各記事が伝えますが、**新しいプロダクトであること自体がリスク**。アップデート追従と、`command approval`／コンテナ隔離の有効化を推奨。
- 自己評価が**失敗時にも"成功"と判定して誤ったスキルを書き込む**ことがある、という指摘がある（[Kilo](https://blog.kilo.ai/p/hermes-vs-openclaw-when-to-reach)）。重要タスクのスキル化は人間がレビューを。

---

## 11. タイプ別の最終結論

| あなたのタイプ | 結論 |
|---|---|
| スマホ中心・非エンジニア・LINEで使いたい | **OpenClaw**（ただし安全設定を必ず実施） |
| 反復作業を自動化したい・VPS常駐したい | **Hermes Agent** |
| セキュリティ最優先・隔離を徹底したい | **Hermes Agent**（OpenClawは要ハードニング） |
| 既製スキルを大量に使いたい | **OpenClaw**（ClawHub） |
| エディタ連携で開発の相棒が欲しい | **Hermes Agent**（ACPモード） |
| 受付はスマホ・実行は常駐に分けたい | **併用**（OpenClaw＝司令塔／Hermes＝実行役） |
| OpenClawから乗り換えたい | **Hermes**（`hermes claw migrate` で資産移行） |

**結論のひとこと**: 「メッセージアプリから何でも頼む万能執事」が欲しいなら **OpenClaw**、「使うほど賢くなる常駐の実行エンジン」が欲しいなら **Hermes**。そして本当に強いのは、**OpenClawで受けてHermesで回す併用構成**です。

---

## 12. 参考動画（YouTube）

> タイトル・公開時期は検索結果ベース。内容は各動画で確認してください（誇張タイトルのものも含むため鵜呑みにしない）。

- [【完全版】Hermes Agentとは何か｜できること・OpenClawとの違い・使い方を全部解説](https://www.youtube.com/watch?v=Y3ZoOs74f6A)（日本語・2026年5月）
- [OpenClawとHermes Agentの違い #shorts](https://www.youtube.com/shorts/CgaCL3ABy0I)（日本語ショート）
- [You NEED to set up a multi agent team with OpenClaw and Hermes](https://www.youtube.com/watch?v=mduLV-mWrNM)（併用構成の実演）
- [The Hermes Setup That Makes OpenClaw 10x More Powerful](https://www.youtube.com/watch?v=K2QI6YLfx9Y)（連携強化）
- [从 OpenClaw 到 Hermes Agent：安装、迁移、配置、实战演示](https://www.youtube.com/watch?v=SNzEM5ilwJ8)（移行手順）
- [Hermes Agent: The Ultimate Beginner's Guide](https://www.youtube.com/watch?v=0T2uvVN5SWo)（初心者向けセットアップ）
- [Run Claude Code, OpenClaw & Hermes Agent Completely Free](https://www.youtube.com/watch?v=bZSX00R3Co8)（無料運用の話）

---

## 13. 出典一覧

**公式・一次情報**
- Hermes Agent 公式: https://hermes-agent.nousresearch.com/
- Hermes Agent GitHub: https://github.com/NousResearch/hermes-agent
- OpenClaw 公式: https://openclaw.ai/
- OpenClaw GitHub: https://github.com/openclaw/openclaw
- OpenClaw ドキュメント: https://docs.openclaw.ai/
- 手元CLI確認: `hermes --version`（v0.15.1 / 2026.5.29）、`hermes claw --help`、`hermes acp --help`、`hermes cron --help`

**比較・解説記事**
- Kilo「Hermes vs. OpenClaw — When to Reach for Which Agent」: https://blog.kilo.ai/p/hermes-vs-openclaw-when-to-reach
- Kilo「OpenClaw vs Hermes（Reddit 1,300コメント分析）」: https://kilo.ai/openclaw/vs-hermes
- Composio「OpenClaw vs Hermes Agent」: https://composio.dev/content/openclaw-vs-hermes-agent
- innFactory「OpenClaw vs. Hermes Agent: An Honest Comparison」: https://innfactory.ai/en/blog/openclaw-vs-hermes-agent-comparison/
- MarkTechPost「OpenClaw vs Hermes Agent（OpenRouter首位）」: https://www.marktechpost.com/2026/05/10/openclaw-vs-hermes-agent-why-nous-researchs-self-improving-agent-now-leads-openrouters-global-rankings/
- Milvus「OpenClaw 完全ガイド」: https://milvus.io/blog/openclaw-formerly-clawdbot-moltbot-explained-a-complete-guide-to-the-autonomous-ai-agent.md
- freecodecamp「How to Build and Secure a Personal AI Agent with OpenClaw」: https://www.freecodecamp.org/news/how-to-build-and-secure-a-personal-ai-agent-with-openclaw/
- OpenClaw（Wikipedia）: https://en.wikipedia.org/wiki/OpenClaw

**X（コミュニティの温度感）**
- Hermes 感想各種: [@currypurin](https://x.com/currypurin/status/2049153425380954524) / [@_Sean_AI_](https://x.com/_Sean_AI_/status/2061951986120163750) / [@sam_murayama](https://x.com/sam_murayama/status/2062102836427801040)
- OpenClaw 感想・警戒: [@SNSGARAGE](https://x.com/SNSGARAGE/status/2044539507337531437) / [@ncaq](https://x.com/ncaq/status/2062799946953433106) / [@masahirochaen](https://x.com/masahirochaen/status/2027163266951307393)

---

## 14. ⚠️ 未確認・注意事項

以下は出典で食い違う、または時点で大きく変わるため、**そのまま断定で引用しないでください**。

- **GitHubスター数**: Hermes 約11万〜18万、OpenClaw 約30万〜37万。集計時点・出典で差が大きい（同時期でも114K/172K/182K等とばらつく）。最新はGitHubで要確認。
- **Hermes Agentの対応チャンネル数**: 公式は「5チャットプラットフォーム＋CLI」（＋Email）と表記する一方、解説記事は「16種類以上」「20番目にGoogle Chat追加」とも記載。公式チェンジログで要確認。
- **スキル流通数（ClawHub）**: 1.3万〜4.4万件と出典差。成長が速く、数日で変わる。
- **OpenRouterトークン量・ランキング**: 2026年5月10日時点のMarkTechPost値。日次で変動。
- **CVE-2026-25253の詳細**: クロスサイトWebSocketハイジャック→RCEという内容は一次情報（NVD/SonicWall）で一致。正確なCVSS値・影響範囲・修正バージョンはNVDで最新を確認推奨。
- **「Reactを抜いて最多スター」**: 一部報道のみ。要確認。
- **各事例（車交渉 -$4,200、保険再調査 等）**: 解説記事の紹介事例であり、再現性・正確性は未検証。
- **バージョン別機能（OpenClaw v4.0/4.1/4.2、Hermes Honcho v0.7・Curator v0.12 等）**: 主にinnFactory単独ソース。公式チェンジログで確認推奨。
- **無料枠・価格**: 提供条件は変わりやすい。契約前に各公式で最新を確認。

---

*この資料は2026年6月時点の公開情報をもとに作成した解説リサーチノートです。自律エージェントは実行権限を持つため、導入時は必ずセキュリティ章の対策を行ってください。数値・固有名詞は出典に当たって最新を確認することを推奨します。*
