# Dev Marketplace

[![Skills Count](https://img.shields.io/badge/skills-216%20curated-blue.svg?style=flat-square)](https://github.com/kingjethro999/dev-marketplace)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Compatible with Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange?style=flat-square)](https://docs.anthropic.com/en/docs/claude-code)
[![Compatible with Cursor & Antigravity](https://img.shields.io/badge/Agent-Cursor%20%7C%20Antigravity%20%7C%20Codex-purple?style=flat-square)](https://github.com/kingjethro999/dev-marketplace)
[![Vercel Skills Standard](https://img.shields.io/badge/npx%20skills-ready-black?style=flat-square)](https://skills.sh)

**216+ の厳選された実戦テスト済み AI エージェントスキル、言語サーバー (LSP) コネクタ、デザインエンジン、コード品質検証ツール、ビデオ合成ツールキット** を備えたオープンソース開発者マーケットプレイス。

**Claude Code**、**Cursor**、**Antigravity (`agy`)**、**Codex**、および標準 `SKILL.md` 仕様に従うあらゆるエージェントプラットフォームと互換性があります。

---

## クイックスタート

任意のスキルを直接プロジェクトにインストール：

```bash
# 組み込みのマーケットプレイスランナーを使用：
npx dev-marketplace add <skill-name>

# またはオープンな skills.sh 標準を使用：
npx skills add kingjethro999/dev-marketplace --skill <skill-name>
```

### インストール例

```bash
# Apple インターフェースデザインガイドラインをインストール
npx dev-marketplace add apple-design

# コードレビューとテスト駆動開発ツールキットをインストール
npx dev-marketplace add requesting-code-review test-driven-development systematic-debugging

# すべての Video & Motion 合成スキルをインストール
npx dev-marketplace add --category "Video & Motion"

# すべての LSP コネクタをインストール (TypeScript, Python, Rust, Go, C++, Swift...)
npx dev-marketplace add --category "Connectors & LSP"

# マーケットプレイス全体をプロジェクトに同期：
npx dev-marketplace add --all

# またはホームエージェントディレクトリ (~/.agents/skills) にグローバルインストール：
npx dev-marketplace add --all --global
```

---

## CLI コマンド

| コマンド                                      | 説明                                                                                                     |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `npx dev-marketplace list`                    | キーワードやカテゴリで利用可能なすべてのスキルを検索・フィルタ                                           |
| `npx dev-marketplace add <name...>`           | 指定したスキルを現在のプロジェクトにコピー (`.agents/skills`, `.claude/skills`, または `.gemini/skills`) |
| `npx dev-marketplace add --all`               | すべての 216+ マーケットプレイススキルを一度にインストール                                               |
| `npx dev-marketplace add --category "<name>"` | 特定のカテゴリに属するすべてのスキルをインストール                                                       |
| `npx dev-marketplace info <name>`             | 完全なスキル説明、フロントマター、ファイル内容を検査                                                     |
| `npx dev-marketplace categories`              | すべてのマーケットプレイスカテゴリとその数を一覧                                                         |

---

## マーケットプレイスカタログ (216 スキル & コネクタ)

### コードレビューと品質 (18 スキル)

| スキル                           | 説明                                                                                           | インストール                                             |
| -------------------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `claude-security`                | エージェントチームをセキュリティ研究者としてコードベースに投入                                 | `npx dev-marketplace add claude-security`                |
| `pr-review-toolkit`              | 徹底的な PR レビューのための専門エージェントの包括的コレクション                               | `npx dev-marketplace add pr-review-toolkit`              |
| `qc-skill`                       | 決定論的メディア品質管理/検証                                                                  | `npx dev-marketplace add qc-skill`                       |
| `receiving-code-review`          | コードレビューフィードバックを受けるときに使用                                                 | `npx dev-marketplace add receiving-code-review`          |
| `requesting-code-review`         | タスク完了時、マージ前に使用                                                                   | `npx dev-marketplace add requesting-code-review`         |
| `security`                       | コードのセキュリティ問題をレビュー                                                             | `npx dev-marketplace add security`                       |
| `security-and-hardening`         | 脆弱性に対してコードを強化                                                                     | `npx dev-marketplace add security-and-hardening`         |
| `systematic-debugging`           | あらゆるバグやテスト失敗に遭遇したときに使用                                                   | `npx dev-marketplace add systematic-debugging`           |
| `test-driven-development`        | あらゆる機能やバグ修正の実装時に使用                                                           | `npx dev-marketplace add test-driven-development`        |
| `verification-before-completion` | 作業完了を主張する前に使用                                                                     | `npx dev-marketplace add verification-before-completion` |
| `leak-spots`                     | Periderm CLI で Git 履歴の漏洩シークレットを検出                                               | `npx dev-marketplace add leak-spots`                     |
| `branch-sec`                     | ブランチ保護、署名付きコミット、Periderm チェックを強制                                        | `npx dev-marketplace add branch-sec`                     |
| `cyber-sec`                      | サイバーセキュリティツールキット: 脅威モデリング, OWASP, 暗号監査                              | `npx dev-marketplace add cyber-sec`                      |
| `repo-sec`                       | リポジトリセキュリティ強化: 署名付きコミット, ブランチ保護, シークレットスキャン, 依存関係監査 | `npx dev-marketplace add repo-sec`                       |
| `botid`                          | Protect routes and server actions from automated bots with Vercel BotID                        | `npx dev-marketplace add botid`                          |
| `client-side-security`           | Browser security with CSP, Trusted Types, SRI, and XSS protections                             | `npx dev-marketplace add client-side-security`           |
| `vercel-firewall`                | Automatic DDoS mitigation, Vercel WAF rules, and rate limiting                                 | `npx dev-marketplace add vercel-firewall`                |
| `verification`                   | End-to-end full-story verification of built application features                               | `npx dev-marketplace add verification`                   |

### コネクタと LSP (17 スキル)

| スキル              | 説明                                                                 | インストール                                |
| ------------------- | -------------------------------------------------------------------- | ------------------------------------------- |
| `clangd-lsp`        | Claude Code 用 C/C++ 言語サーバー (clangd)                           | `npx dev-marketplace add clangd-lsp`        |
| `context7-mcp`      | ライブラリ/フレームワーク API リファレンスとコード例                 | `npx dev-marketplace add context7-mcp`      |
| `csharp-lsp`        | Claude Code 用 C# 言語サーバー                                       | `npx dev-marketplace add csharp-lsp`        |
| `gopls-lsp`         | Claude Code 用 Go 言語サーバー                                       | `npx dev-marketplace add gopls-lsp`         |
| `jdtls-lsp`         | Claude Code 用 Java 言語サーバー (Eclipse JDT.LS)                    | `npx dev-marketplace add jdtls-lsp`         |
| `kotlin-lsp`        | Claude Code 用 Kotlin 言語サーバー                                   | `npx dev-marketplace add kotlin-lsp`        |
| `lua-lsp`           | Claude Code 用 Lua 言語サーバー                                      | `npx dev-marketplace add lua-lsp`           |
| `mcp-server-dev`    | MCP サーバーの設計と構築のためのスキル                               | `npx dev-marketplace add mcp-server-dev`    |
| `mcp-tunnels`       | プライベートネットワーク内の MCP サーバーに Claude を接続            | `npx dev-marketplace add mcp-tunnels`       |
| `php-lsp`           | Claude Code 用 PHP 言語サーバー (Intelephense)                       | `npx dev-marketplace add php-lsp`           |
| `pyright-lsp`       | Claude Code 用 Python 言語サーバー (Pyright)                         | `npx dev-marketplace add pyright-lsp`       |
| `ruby-lsp`          | Claude Code 用 Ruby 言語サーバー                                     | `npx dev-marketplace add ruby-lsp`          |
| `rust-analyzer-lsp` | Claude Code 用 Rust 言語サーバー                                     | `npx dev-marketplace add rust-analyzer-lsp` |
| `swift-lsp`         | Claude Code 用 Swift 言語サーバー (SourceKit-LSP)                    | `npx dev-marketplace add swift-lsp`         |
| `typescript-lsp`    | Claude Code 用 TypeScript/JavaScript 言語サーバー                    | `npx dev-marketplace add typescript-lsp`    |
| `marketplace`       | Discover, install, and manage integrations via Vercel Marketplace    | `npx dev-marketplace add marketplace`       |
| `vercel-connect`    | Obtain scoped credentials for connected services with Vercel Connect | `npx dev-marketplace add vercel-connect`    |

### デザインと UI (17 スキル)

| スキル                | 説明                                                                        | インストール                                  |
| --------------------- | --------------------------------------------------------------------------- | --------------------------------------------- |
| `apple-design`        | Apple のインターフェースデザインと流動的なモーションのアプローチ            | `npx dev-marketplace add apple-design`        |
| `break-ui`            | 最悪ケースのデータで UI をストレステスト                                    | `npx dev-marketplace add break-ui`            |
| `design-mobile-apps`  | Sleek でモバイルアプリ画面をデザイン                                        | `npx dev-marketplace add design-mobile-apps`  |
| `emil-design-eng`     | Emil Kowalski のデザインエンジニアリング哲学                                | `npx dev-marketplace add emil-design-eng`     |
| `figma`               | Figma を HyperFrames ビデオに導入                                           | `npx dev-marketplace add figma`               |
| `figma-designer`      | 実際の変数とオートレイアウトで Figma 内でデザイン                           | `npx dev-marketplace add figma-designer`      |
| `firecrawl-build`     | Web データのための Firecrawl 統合                                           | `npx dev-marketplace add firecrawl-build`     |
| `gestures`            | ドラッグ、スワイプ、シートインタラクションを構築                            | `npx dev-marketplace add gestures`            |
| `impeccable`          | フロントエンドインターフェースを設計、批評、監査、磨き上げ                  | `npx dev-marketplace add impeccable`          |
| `improve`             | コードベースをシニアアドバイザーとして調査、実装計画を作成                  | `npx dev-marketplace add improve`             |
| `landing-page-design` | 高コンバージョンランディングページの完全システム                            | `npx dev-marketplace add landing-page-design` |
| `learn-taste`         | デザイン修正を DESIGN.md のルールに変換                                     | `npx dev-marketplace add learn-taste`         |
| `pick-ui-library`     | フロントエンドタスクに適したライブラリを選択                                | `npx dev-marketplace add pick-ui-library`     |
| `prototype`           | ビジュアルピッカーの背後に複数の UI バージョンを構築                        | `npx dev-marketplace add prototype`           |
| `frontend-design`     | Distinctive, intentional visual design direction and non-templated UI craft | `npx dev-marketplace add frontend-design`     |
| `glassmorphism`       | Frosted glass and Apple Liquid Glass UI styling with accessible contrast    | `npx dev-marketplace add glassmorphism`       |
| `micro-interaction`   | Hover/press feedback, toggles, toasts, modals, and layout transitions       | `npx dev-marketplace add micro-interaction`   |

### 開発者ツールと AI (64 スキル)

| スキル                           | 説明                                                                                 | インストール                                             |
| -------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| `artifacts-skill`                | 実世界の成果物のためのローカルファースト実行と検証                                   | `npx dev-marketplace add artifacts-skill`                |
| `ask-emil`                       | このリポジトリのスキルのルーター                                                     | `npx dev-marketplace add ask-emil`                       |
| `ask-sonner`                     | React トーストライブラリ Sonner のガイド                                             | `npx dev-marketplace add ask-sonner`                     |
| `brainstorming`                  | あらゆるクリエイティブワークの前に使用                                               | `npx dev-marketplace add brainstorming`                  |
| `caveman`                        | 簡潔な原人ボイスモード                                                               | `npx dev-marketplace add caveman`                        |
| `choreograph`                    | 一緒にアニメートする要素を調整                                                       | `npx dev-marketplace add choreograph`                    |
| `claude-md-management`           | CLAUDE.md ファイルの維持と改善ツール                                                 | `npx dev-marketplace add claude-md-management`           |
| `color-grading`                  | 決定論的カラーグレーディング/カラーコレクション                                      | `npx dev-marketplace add color-grading`                  |
| `feature-dev`                    | 包括的な機能開発ワークフロー                                                         | `npx dev-marketplace add feature-dev`                    |
| `find-skills`                    | エージェントスキルの発見とインストール                                               | `npx dev-marketplace add find-skills`                    |
| `finishing-a-development-branch` | 完了した作業の統合方法を決定                                                         | `npx dev-marketplace add finishing-a-development-branch` |
| `html-demo`                      | HTML シミュレーションで Web ページ上でアプリを動作表示                               | `npx dev-marketplace add html-demo`                      |
| `imagemagick-skill`              | ローカル ImageMagick 画像編集                                                        | `npx dev-marketplace add imagemagick-skill`              |
| `ingest-skill`                   | カメラカードとレコーダーを安全にオフロード                                           | `npx dev-marketplace add ingest-skill`                   |
| `mobile-native`                  | Web アプリをスマホでネイティブのように感じさせる                                     | `npx dev-marketplace add mobile-native`                  |
| `product-demo`                   | 洗練された製品デモビデオを録画                                                       | `npx dev-marketplace add product-demo`                   |
| `product-film`                   | 短い製品フィルムを作成                                                               | `npx dev-marketplace add product-film`                   |
| `publish-skill`                  | 完成した成果物をプラットフォームにアップロード                                       | `npx dev-marketplace add publish-skill`                  |
| `reverse-engineer-anything`      | ネイティブ、マネージド、Electron、ファームウェアターゲットをリバースエンジニアリング | `npx dev-marketplace add reverse-engineer-anything`      |
| `skillpact`                      | SkillPact 契約の作成とチェック                                                       | `npx dev-marketplace add skillpact`                      |
| `slide-sync-skill`               | 録画のスライド変更を見つけ、チャプターを作成                                         | `npx dev-marketplace add slide-sync-skill`               |
| `stepcap`                        | stepcap 録画フォルダで作業                                                           | `npx dev-marketplace add stepcap`                        |
| `style-sampling`                 | 実証済みのビデオスタイルで新しいエピソードを作成                                     | `npx dev-marketplace add style-sampling`                 |
| `transcription-skill`            | 音声/ビデオファイルの音声を文字起こし                                                | `npx dev-marketplace add transcription-skill`            |
| `website-scroll`                 | 任意の Web ページのトップツーボトムスクロールを録画                                  | `npx dev-marketplace add website-scroll`                 |
| `write-swift`                    | モダン Swift を正しく書く方法                                                        | `npx dev-marketplace add write-swift`                    |
| `writing-skills`                 | デプロイ前にスキルを作成、編集、検証                                                 | `npx dev-marketplace add writing-skills`                 |
| `ai-gateway`                     | Vercel AI Gateway setup, model discovery, routing, and failover                      | `npx dev-marketplace add ai-gateway`                     |
| `ai-sdk`                         | Vercel AI SDK for streaming chat, structured output, tools, and agents               | `npx dev-marketplace add ai-sdk`                         |
| `auth`                           | Authentication integration guidance (Clerk, Better Auth, Auth.js, Supabase)          | `npx dev-marketplace add auth`                           |
| `build-agents`                   | Patterns and best practices for building production AI agents                        | `npx dev-marketplace add build-agents`                   |
| `chat-sdk`                       | Multi-platform chat bot development using Vercel Chat SDK                            | `npx dev-marketplace add chat-sdk`                       |
| `create-a-backend`               | Backend architecture guidance for APIs, databases, and services                      | `npx dev-marketplace add create-a-backend`               |
| `daemons`                        | Long-running containerized background workers with Vercel Daemons                    | `npx dev-marketplace add daemons`                        |
| `eve`                            | Durable AI agents and workflows built with the eve framework                         | `npx dev-marketplace add eve`                            |
| `flags-sdk`                      | Feature flags in Next.js and SvelteKit with the Flags SDK                            | `npx dev-marketplace add flags-sdk`                      |
| `hf-cli`                         | Hugging Face Hub CLI (`hf`) for models, datasets, spaces, and jobs                   | `npx dev-marketplace add hf-cli`                         |
| `humanizer`                      | Rewrite AI-sounding text to read naturally and remove AI writing tells               | `npx dev-marketplace add humanizer`                      |
| `is-agentic`                     | Score website, domain, or MCP endpoint readiness for AI agents                       | `npx dev-marketplace add is-agentic`                     |
| `knowledge-update`               | Up-to-date Vercel platform primitives beyond LLM training cutoffs                    | `npx dev-marketplace add knowledge-update`               |
| `neon`                           | Overview of Neon cloud backend primitives built on Lakebase Postgres                 | `npx dev-marketplace add neon`                           |
| `neon-ai-gateway`                | Unified API for LLMs and embeddings built into Neon branches                         | `npx dev-marketplace add neon-ai-gateway`                |
| `neon-auth`                      | Managed authentication (Better Auth) and identity routing on Neon                    | `npx dev-marketplace add neon-auth`                      |
| `neon-functions`                 | Serverless Node.js HTTP functions deployed onto Neon branches                        | `npx dev-marketplace add neon-functions`                 |
| `neon-object-storage`            | S3-compatible branching object storage synced with Neon branches                     | `npx dev-marketplace add neon-object-storage`            |
| `neon-postgres`                  | Lakebase Postgres on Neon best practices, pooling, and branching                     | `npx dev-marketplace add neon-postgres`                  |
| `neon-realtime`                  | Live reactive SQL queries and subscriptions on Neon Postgres                         | `npx dev-marketplace add neon-realtime`                  |
| `queues`                         | Durable message queues with at-least-once delivery on Vercel Queues                  | `npx dev-marketplace add queues`                         |
| `react-best-practices`           | 70 React and Next.js performance rules ordered by impact                             | `npx dev-marketplace add react-best-practices`           |
| `runtime-cache`                  | Ephemeral per-region key-value caching with Vercel Runtime Cache API                 | `npx dev-marketplace add runtime-cache`                  |
| `tinyfish-authenticated`         | Authenticated website automation via TinyFish profiles and Vault                     | `npx dev-marketplace add tinyfish-authenticated`         |
| `tinyfish-automation`            | Goal-driven real-browser automation for forms and multi-step flows                   | `npx dev-marketplace add tinyfish-automation`            |
| `tinyfish-browser`               | Remote stealth Chrome sessions controlled over CDP with TinyFish                     | `npx dev-marketplace add tinyfish-browser`               |
| `tinyfish-datasets`              | Build structured multi-entity web tables with TinyFish Datasets                      | `npx dev-marketplace add tinyfish-datasets`              |
| `tinyfish-monitor`               | Watch web pages or topics over time for updates and alerts                           | `npx dev-marketplace add tinyfish-monitor`               |
| `tinyfish-web`                   | Choose between free web reading and interactive TinyFish automation                  | `npx dev-marketplace add tinyfish-web`                   |
| `tinyfish-websearch`             | Free web search, clean URL reading, and multi-source research                        | `npx dev-marketplace add tinyfish-websearch`             |
| `vercel-agent`                   | Vercel Agent for code review, security review, and Slack/dashboard ops               | `npx dev-marketplace add vercel-agent`                   |
| `vercel-flags`                   | Feature flags, A/B testing, and gradual rollouts with Vercel Flags                   | `npx dev-marketplace add vercel-flags`                   |
| `vercel-functions`               | Vercel Functions across Node.js, Bun, Python, and Fluid Compute                      | `npx dev-marketplace add vercel-functions`               |
| `vercel-sandbox`                 | Ephemeral Firecracker microVMs for running untrusted code safely                     | `npx dev-marketplace add vercel-sandbox`                 |
| `vercel-services`                | Configure multi-frontend and backend services on Vercel                              | `npx dev-marketplace add vercel-services`                |
| `vercel-storage`                 | Vercel Storage for Blob, Global Config, and managed databases                        | `npx dev-marketplace add vercel-storage`                 |
| `workflow`                       | Durable multi-step workflows with the Vercel Workflow SDK                            | `npx dev-marketplace add workflow`                       |

### エンジニアリングとワークフロー (28 スキル)

| スキル                               | 説明                                                                                                | インストール                                                 |
| ------------------------------------ | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| `code-modernization`                 | 証拠とともにレガシーコードベースをモダナイズ                                                        | `npx dev-marketplace add code-modernization`                 |
| `commit-commands`                    | Git ワークフローを効率化                                                                            | `npx dev-marketplace add commit-commands`                    |
| `diagnosing-superpowers`             | Superpowers セッションが失敗した理由を診断                                                          | `npx dev-marketplace add diagnosing-superpowers`             |
| `dispatching-parallel-agents`        | 2+ の独立したタスクを並列実行                                                                       | `npx dev-marketplace add dispatching-parallel-agents`        |
| `executing-plans`                    | 実装計画をインラインで実行                                                                          | `npx dev-marketplace add executing-plans`                    |
| `hookify`                            | 望ましくない動作を防ぐカスタムフックを作成                                                          | `npx dev-marketplace add hookify`                            |
| `ralph-loop`                         | 反復的 AI 開発のための Ralph Wiggum テクニック                                                      | `npx dev-marketplace add ralph-loop`                         |
| `session-report`                     | session-report のコネクタとツール                                                                   | `npx dev-marketplace add session-report`                     |
| `subagent-driven-development`        | 独立したタスクで実装計画を実行                                                                      | `npx dev-marketplace add subagent-driven-development`        |
| `using-git-worktrees`                | 分離で機能作業を開始                                                                                | `npx dev-marketplace add using-git-worktrees`                |
| `using-superpowers`                  | スキルの見つけ方と使い方を確立                                                                      | `npx dev-marketplace add using-superpowers`                  |
| `writing-plans`                      | コードに触れる前に計画を書く                                                                        | `npx dev-marketplace add writing-plans`                      |
| `launch-ready`                       | Periderm CLI スキャン & レビューによる事前検証                                                      | `npx dev-marketplace add launch-ready`                       |
| `commit-hook`                        | Periderm CLI 統合付き Git フック                                                                    | `npx dev-marketplace add commit-hook`                        |
| `ci-cd`                              | CI/CD パイプラインアナライザー/ジェネレーター: GitHub Actions, GitLab CI, CircleCI, Azure Pipelines | `npx dev-marketplace add ci-cd`                              |
| `access-protected-vercel-deployment` | Access and test deployments protected by Vercel Auth or SSO                                         | `npx dev-marketplace add access-protected-vercel-deployment` |
| `bootstrap`                          | Project bootstrapping orchestrator for Vercel-linked repositories                                   | `npx dev-marketplace add bootstrap`                          |
| `cdn-caching`                        | Debug and optimize Vercel CDN caching, hit rates, and revalidation                                  | `npx dev-marketplace add cdn-caching`                        |
| `custom-metrics`                     | Emit and query custom observability metrics on Vercel                                               | `npx dev-marketplace add custom-metrics`                     |
| `deployments-cicd`                   | Vercel deployments, preview promotions, and CI/CD pipelines                                         | `npx dev-marketplace add deployments-cicd`                   |
| `domains`                            | Search, register, connect, transfer, and renew domains on Vercel                                    | `npx dev-marketplace add domains`                            |
| `env-vars`                           | Manage Vercel environment variables and `.env` workflows safely                                     | `npx dev-marketplace add env-vars`                           |
| `microfrontends`                     | Build, configure, and deploy microfrontends on Vercel                                               | `npx dev-marketplace add microfrontends`                     |
| `offload-to-sandbox`                 | Offload heavy builds, test suites, and experiments to sandboxes                                     | `npx dev-marketplace add offload-to-sandbox`                 |
| `routing-middleware`                 | Vercel Routing Middleware for request interception and rewrites                                     | `npx dev-marketplace add routing-middleware`                 |
| `vercel-cli`                         | Vercel CLI workflows for deploying, linking, and environment management                             | `npx dev-marketplace add vercel-cli`                         |
| `vercel-schedules`                   | Cron schedules for functions, routes, and queues on Vercel                                          | `npx dev-marketplace add vercel-schedules`                   |
| `vercel-tracing`                     | OpenTelemetry instrumentation and trace querying on Vercel                                          | `npx dev-marketplace add vercel-tracing`                     |

### ビデオとモーション (72 スキル)

| スキル                         | 説明                                                                       | インストール                                           |
| ------------------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------ |
| `animate`                      | ゼロからアニメーションを構築                                               | `npx dev-marketplace add animate`                      |
| `animate-expo`                 | React Native と Expo でアニメーションを構築                                | `npx dev-marketplace add animate-expo`                 |
| `animation-performance`        | Web アニメーションをフレーム予算内に維持                                   | `npx dev-marketplace add animation-performance`        |
| `animation-vocabulary`         | モーションエフェクトの逆引き用語集                                         | `npx dev-marketplace add animation-vocabulary`         |
| `audio-production`             | 決定論的オーディオ制作実行                                                 | `npx dev-marketplace add audio-production`             |
| `blender-skill`                | 3D アセットの検査、変換、最適化、レンダリング                              | `npx dev-marketplace add blender-skill`                |
| `diagram-animation`            | 図表、フローチャート、チャートをアニメート                                 | `npx dev-marketplace add diagram-animation`            |
| `dubbing`                      | ローカル TTS でテキストを読み上げ、ビデオに挿入                            | `npx dev-marketplace add dubbing`                      |
| `explainer-video`              | 説明ビデオを作成                                                           | `npx dev-marketplace add explainer-video`              |
| `ffmpeg-skill`                 | ローカル FFmpeg でビデオ/オーディオを編集                                  | `npx dev-marketplace add ffmpeg-skill`                 |
| `find-animation-opportunities` | アニメーションすべき場所を検索                                             | `npx dev-marketplace add find-animation-opportunities` |
| `hyperframes`                  | HyperFrames でビデオを作成、編集、アニメート、レンダリング                 | `npx dev-marketplace add hyperframes`                  |
| `hyperframes-cli`              | HyperFrames CLI - スキャフォールド, チェック, 編集, レンダリング           | `npx dev-marketplace add hyperframes-cli`              |
| `hyperframes-registry`         | 450+ の即座に使える HyperFrames ブロック                                   | `npx dev-marketplace add hyperframes-registry`         |
| `hyperframes-skill`            | HyperFrames で HTML シーンからビデオをレンダリング                         | `npx dev-marketplace add hyperframes-skill`            |
| `improve-animations`           | モーションコードを監査、改善計画を作成                                     | `npx dev-marketplace add improve-animations`           |
| `isometric-animation`          | アイソメトリックアニメーションを作成                                       | `npx dev-marketplace add isometric-animation`          |
| `media-analysis`               | メディアファイルの決定論的事実を測定                                       | `npx dev-marketplace add media-analysis`               |
| `media-use`                    | HyperFrames ビデオのメディアを取得または作成                               | `npx dev-marketplace add media-use`                    |
| `motion-graphics`              | 決定論的モーショングラフィックスレンダリング                               | `npx dev-marketplace add motion-graphics`              |
| `nle-bridge-skill`             | Premiere Pro または DaVinci Resolve に編集を渡す                           | `npx dev-marketplace add nle-bridge-skill`             |
| `remotion-best-practices`      | すべての Remotion スキルのルーター                                         | `npx dev-marketplace add remotion-best-practices`      |
| `remotion-captions`            | 字幕の文字起こし、表示、アニメーション                                     | `npx dev-marketplace add remotion-captions`            |
| `remotion-create`              | 新しい Remotion ビデオを作成                                               | `npx dev-marketplace add remotion-create`              |
| `remotion-docs`                | Remotion ドキュメントを検索                                                | `npx dev-marketplace add remotion-docs`                |
| `remotion-ffmpeg-skill`        | Remotion で実映像上にモーショングラフィックス                              | `npx dev-marketplace add remotion-ffmpeg-skill`        |
| `remotion-interactivity`       | Studio 編集用に Remotion マークアップを構造化                              | `npx dev-marketplace add remotion-interactivity`       |
| `remotion-license`             | Remotion ライセンス情報を検索                                              | `npx dev-marketplace add remotion-license`             |
| `remotion-maps`                | Remotion Map アニメーション知識                                            | `npx dev-marketplace add remotion-maps`                |
| `remotion-markup`              | コンテンツ、アニメーション、エフェクトのベストプラクティス                 | `npx dev-marketplace add remotion-markup`              |
| `remotion-multimedia`          | Mediabunny と対話                                                          | `npx dev-marketplace add remotion-multimedia`          |
| `remotion-render`              | Remotion ビデオ、静止画、OTIO タイムラインをエクスポート                   | `npx dev-marketplace add remotion-render`              |
| `remotion-saas`                | Remotion でアプリを構築                                                    | `npx dev-marketplace add remotion-saas`                |
| `remotion-studio`              | Remotion ビデオをプレビュー                                                | `npx dev-marketplace add remotion-studio`              |
| `remotion-to-hyperframes`      | 既存のビデオコードを HyperFrames に導入                                    | `npx dev-marketplace add remotion-to-hyperframes`      |
| `remotion-upgrade`             | Remotion と関連パッケージをアップグレード                                  | `npx dev-marketplace add remotion-upgrade`             |
| `remove-animations`            | 不要なアニメーションを見つけて削除                                         | `npx dev-marketplace add remove-animations`            |
| `reverse-any-video`            | 任意のビデオを編集可能な HyperFrames プロジェクトとして再構築              | `npx dev-marketplace add reverse-any-video`            |
| `review-animations`            | アニメーションとモーションコードをレビュー                                 | `npx dev-marketplace add review-animations`            |
| `slideshow`                    | ライブプレゼンテーション用 HyperFrames スライドショーを構築                | `npx dev-marketplace add slideshow`                    |
| `sound-design-skill`           | ビデオ用のミュージックベッドと効果音                                       | `npx dev-marketplace add sound-design-skill`           |
| `subtitle-skill`               | 決定論的字幕検証, SRT/VTT 生成                                             | `npx dev-marketplace add subtitle-skill`               |
| `thumbnail-skill`              | 決定論的サムネイルレンダリング                                             | `npx dev-marketplace add thumbnail-skill`              |
| `video-editing-skill`          | 決定論的ビデオ編集                                                         | `npx dev-marketplace add video-editing-skill`          |
| `video-production-agent`       | ソースファイルからビデオを計画・制作                                       | `npx dev-marketplace add video-production-agent`       |
| `voice-enhance-skill`          | ローカルエンジンで録音音声をクリーンアップ                                 | `npx dev-marketplace add voice-enhance-skill`          |
| `whiteboard-animation`         | ホワイトボードアニメーションを作成                                         | `npx dev-marketplace add whiteboard-animation`         |
| `wrapped-video`                | Spotify Wrapped スタイルのビデオを作成                                     | `npx dev-marketplace add wrapped-video`                |
| `60fps-animation`              | GPU-composited 60fps CSS and FLIP animation techniques                     | `npx dev-marketplace add 60fps-animation`              |
| `accessible-animation`         | Tiered prefers-reduced-motion and WCAG 2.3.3 motion accessibility          | `npx dev-marketplace add accessible-animation`         |
| `after-effects`                | Adobe After Effects expressions, scripting, and motion workflows           | `npx dev-marketplace add after-effects`                |
| `animation-principles`         | Animation timing, easing, anticipation, and motion craft principles        | `npx dev-marketplace add animation-principles`         |
| `ascii-animation`              | Generative ASCII art, image/video/3D-to-ASCII, and terminal motion         | `npx dev-marketplace add ascii-animation`              |
| `audiogram`                    | Amplitude-driven podcast waveform videos with synced captions              | `npx dev-marketplace add audiogram`                    |
| `beat-sync-editing`            | Rhythm-synced video cuts, BPM pacing, J/L-cuts, and speed ramps            | `npx dev-marketplace add beat-sync-editing`            |
| `caption-animation`            | Word-by-word animated TikTok/karaoke subtitles synced to audio             | `npx dev-marketplace add caption-animation`            |
| `color-motion`                 | Motion design color palettes, animated gradients, and color grading        | `npx dev-marketplace add color-motion`                 |
| `countdown-video`              | Drift-free animated countdown timer videos with digit flip/roll motion     | `npx dev-marketplace add countdown-video`              |
| `gsap-web`                     | GSAP ScrollTrigger scroll animations, pinned timelines, and Lenis sync     | `npx dev-marketplace add gsap-web`                     |
| `kinetic-typography`           | Split-text headline reveals, variable font motion, and title cards         | `npx dev-marketplace add kinetic-typography`           |
| `lemo-opuscar`                 | Direct and produce code-driven short films in stylized visual themes       | `npx dev-marketplace add lemo-opuscar`                 |
| `logo-animation`               | SVG draw-on, morphing, brand reveals, stingers, and splash animations      | `npx dev-marketplace add logo-animation`               |
| `lottie-animation`             | dotLottie/lottie-web playback, scroll sync, and runtime recoloring         | `npx dev-marketplace add lottie-animation`             |
| `lower-thirds`                 | Broadcast animated lower thirds and templated speaker name overlays        | `npx dev-marketplace add lower-thirds`                 |
| `motion-art-direction`         | Creative direction, pacing, and motion language for video projects         | `npx dev-marketplace add motion-art-direction`         |
| `motion-background`            | Seamless looping CSS mesh, GLSL shader, and canvas particle backgrounds    | `npx dev-marketplace add motion-background`            |
| `page-transition-animation`    | Route transitions, crossfades, and View Transitions API patterns           | `npx dev-marketplace add page-transition-animation`    |
| `remotion-video`               | Programmatic data-driven React video compositions and headless rendering   | `npx dev-marketplace add remotion-video`               |
| `short-form-video`             | Hook-retention-loop vertical 9:16 grammar for Reels, TikTok, and Shorts    | `npx dev-marketplace add short-form-video`             |
| `shot-composition`             | Grids, safe areas, focal hierarchy, and 2D/3D camera framing               | `npx dev-marketplace add shot-composition`             |
| `svg-animation`                | SVG stroke draw-on, path morphing, motion-along-path, and animated filters | `npx dev-marketplace add svg-animation`                |
| `youtube-intro-outro`          | Channel intros, logo stingers, bumpers, and end-screen outros              | `npx dev-marketplace add youtube-intro-outro`          |

---

## リポジトリ構造

```text
dev-marketplace/
├── bin/
│   └── cli.js            # スタンドアローン ゼロ依存 npx ランナー
├── skills/               # 標準化されたスキルパッケージ
│   ├── apple-design/
│   │   └── SKILL.md
│   ├── requesting-code-review/
│   │   └── SKILL.md
│   ├── remotion-*/
│   │   └── SKILL.md
│   ├── typescript-lsp/
│   │   ├── SKILL.md
│   │   └── .claude-plugin/
│   └── ... (216+ skills)
├── registry.json         # 検索可能な機械可読インデックス
└── package.json          # npm bin 定義
```

---

## オープンソースとライセンス

このレジストリに含まれるすべてのスキルとコネクタはオープンソースであり、それぞれのオープンソースライセンス (MIT, Apache-2.0, または互換性のあるもの) の下で自由に再配布可能です。

貢献、新しいエージェントスキル、コミュニティコネクタをプルリクエストで歓迎します！

---

## 翻訳

- [English](README.md) (this file)
- [Espanol](README.es.md)
- [Francais](README.fr.md)
- [Deutsch](README.de.md)
- [Chinese](README.zh.md)
- [Japanese](README.ja.md)
- [Korean](README.ko.md)
- [Portuguese](README.pt.md)
- [Italian](README.it.md)
- [Russian](README.ru.md)
