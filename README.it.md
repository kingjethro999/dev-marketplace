# Dev Marketplace

[![Skills Count](https://img.shields.io/badge/skills-216%20curated-blue.svg?style=flat-square)](https://github.com/kingjethro999/dev-marketplace)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Compatible with Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange?style=flat-square)](https://docs.anthropic.com/en/docs/claude-code)
[![Compatible with Cursor & Antigravity](https://img.shields.io/badge/Agent-Cursor%20%7C%20Antigravity%20%7C%20Codex-purple?style=flat-square)](https://github.com/kingjethro999/dev-marketplace)
[![Vercel Skills Standard](https://img.shields.io/badge/npx%20skills-ready-black?style=flat-square)](https://skills.sh)

Un marketplace open source per sviluppatori con **216+ skill curate e testate in produzione, connettori Language Server (LSP), design engine, verificatori di qualità del codice e toolkit per la sintesi video**.

Compatibile con **Claude Code**, **Cursor**, **Antigravity (`agy`)**, **Codex**, e qualsiasi piattaforma agent che segue la specifica standard `SKILL.md`.

---

## Avvio Rapido

Installa qualsiasi skill direttamente nel tuo progetto:

```bash
# Usando il runner integrato del marketplace:
npx dev-marketplace add <skill-name>

# Oppure usando lo standard aperto skills.sh:
npx skills add kingjethro999/dev-marketplace --skill <skill-name>
```

### Esempi di Installazione

```bash
# Installare le guideline di design interfaccia Apple
npx dev-marketplace add apple-design

# Installare toolkit code review e test-driven development
npx dev-marketplace add requesting-code-review test-driven-development systematic-debugging

# Installare tutte le skill Video & Motion
npx dev-marketplace add --category "Video & Motion"

# Installare tutti i connettori LSP (TypeScript, Python, Rust, Go, C++, Swift...)
npx dev-marketplace add --category "Connectors & LSP"

# Sincronizzare tutto il marketplace al tuo progetto:
npx dev-marketplace add --all

# Oppure installare globalmente nella tua directory agent (~/.agents/skills):
npx dev-marketplace add --all --global
```

---

## Comandi CLI

| Comando                                       | Descrizione                                                                                                 |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `npx dev-marketplace list`                    | Sfogliare e filtrare tutte le skill disponibili per parola chiave o categoria                               |
| `npx dev-marketplace add <nome...>`           | Copiare le skill specificate nel progetto corrente (`.agents/skills`, `.claude/skills`, o `.gemini/skills`) |
| `npx dev-marketplace add --all`               | Installare tutte le 216+ skill del marketplace in una volta                                                 |
| `npx dev-marketplace add --category "<nome>"` | Installare tutte le skill di una categoria specifica                                                        |
| `npx dev-marketplace info <nome>`             | Ispezionare descrizione completa, frontmatter e contenuto file                                              |
| `npx dev-marketplace categories`              | Elencare tutte le categorie del marketplace e i loro conteggi                                               |

---

## Catalogo Marketplace (216 Skill & Connettori)

### Code Review & Qualità (18 skill)

| Skill                            | Descrizione                                                                                    | Installazione                                            |
| -------------------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `claude-security`                | Mettere un team di agenti al lavoro come ricercatori di sicurezza                              | `npx dev-marketplace add claude-security`                |
| `pr-review-toolkit`              | Collezione completa di agenti specializzati per PR review approfondite                         | `npx dev-marketplace add pr-review-toolkit`              |
| `qc-skill`                       | Controllo qualità deterministico / validazione media                                           | `npx dev-marketplace add qc-skill`                       |
| `receiving-code-review`          | Usare quando si riceve feedback di code review                                                 | `npx dev-marketplace add receiving-code-review`          |
| `requesting-code-review`         | Usare al completamento task, prima del merge                                                   | `npx dev-marketplace add requesting-code-review`         |
| `security`                       | Revisionare codice per problemi di sicurezza                                                   | `npx dev-marketplace add security`                       |
| `security-and-hardening`         | Irrobustire codice contro vulnerabilità                                                        | `npx dev-marketplace add security-and-hardening`         |
| `systematic-debugging`           | Usare incontrando qualsiasi bug o test failure                                                 | `npx dev-marketplace add systematic-debugging`           |
| `test-driven-development`        | Usare implementando qualsiasi feature o bugfix                                                 | `npx dev-marketplace add test-driven-development`        |
| `verification-before-completion` | Usare prima di rivendicare lavoro completato                                                   | `npx dev-marketplace add verification-before-completion` |
| `leak-spots`                     | Rilevare secret trapelati in cronologia Git con Periderm CLI                                   | `npx dev-marketplace add leak-spots`                     |
| `branch-sec`                     | Forzare branch protection, signed commits, Periderm checks                                     | `npx dev-marketplace add branch-sec`                     |
| `cyber-sec`                      | Toolkit cybersecurity: threat modeling, OWASP, crypto audit                                    | `npx dev-marketplace add cyber-sec`                      |
| `repo-sec`                       | Hardening sicurezza repo: signed commits, branch protection, secret scanning, dependency audit | `npx dev-marketplace add repo-sec`                       |
| `botid`                          | Protect routes and server actions from automated bots with Vercel BotID                        | `npx dev-marketplace add botid`                          |
| `client-side-security`           | Browser security with CSP, Trusted Types, SRI, and XSS protections                             | `npx dev-marketplace add client-side-security`           |
| `vercel-firewall`                | Automatic DDoS mitigation, Vercel WAF rules, and rate limiting                                 | `npx dev-marketplace add vercel-firewall`                |
| `verification`                   | End-to-end full-story verification of built application features                               | `npx dev-marketplace add verification`                   |

### Connettori & LSP (17 skill)

| Skill               | Descrizione                                                          | Installazione                               |
| ------------------- | -------------------------------------------------------------------- | ------------------------------------------- |
| `clangd-lsp`        | C/C++ Language Server (clangd) per Claude Code                       | `npx dev-marketplace add clangd-lsp`        |
| `context7-mcp`      | Riferimenti API librerie/framework ed esempi codice                  | `npx dev-marketplace add context7-mcp`      |
| `csharp-lsp`        | C# Language Server per Claude Code                                   | `npx dev-marketplace add csharp-lsp`        |
| `gopls-lsp`         | Go Language Server per Claude Code                                   | `npx dev-marketplace add gopls-lsp`         |
| `jdtls-lsp`         | Java Language Server (Eclipse JDT.LS) per Claude Code                | `npx dev-marketplace add jdtls-lsp`         |
| `kotlin-lsp`        | Kotlin Language Server per Claude Code                               | `npx dev-marketplace add kotlin-lsp`        |
| `lua-lsp`           | Lua Language Server per Claude Code                                  | `npx dev-marketplace add lua-lsp`           |
| `mcp-server-dev`    | Skill per design e costruzione server MCP                            | `npx dev-marketplace add mcp-server-dev`    |
| `mcp-tunnels`       | Connettere Claude a server MCP in rete privata                       | `npx dev-marketplace add mcp-tunnels`       |
| `php-lsp`           | PHP Language Server (Intelephense) per Claude Code                   | `npx dev-marketplace add php-lsp`           |
| `pyright-lsp`       | Python Language Server (Pyright) per Claude Code                     | `npx dev-marketplace add pyright-lsp`       |
| `ruby-lsp`          | Ruby Language Server per Claude Code                                 | `npx dev-marketplace add ruby-lsp`          |
| `rust-analyzer-lsp` | Rust Language Server per Claude Code                                 | `npx dev-marketplace add rust-analyzer-lsp` |
| `swift-lsp`         | Swift Language Server (SourceKit-LSP) per Claude Code                | `npx dev-marketplace add swift-lsp`         |
| `typescript-lsp`    | TypeScript/JavaScript Language Server per Claude Code                | `npx dev-marketplace add typescript-lsp`    |
| `marketplace`       | Discover, install, and manage integrations via Vercel Marketplace    | `npx dev-marketplace add marketplace`       |
| `vercel-connect`    | Obtain scoped credentials for connected services with Vercel Connect | `npx dev-marketplace add vercel-connect`    |

### Design & UI (17 skill)

| Skill                 | Descrizione                                                                 | Installazione                                 |
| --------------------- | --------------------------------------------------------------------------- | --------------------------------------------- |
| `apple-design`        | Approccio Apple a interface design e fluid motion                           | `npx dev-marketplace add apple-design`        |
| `break-ui`            | Stress-test UI con dati worst-case                                          | `npx dev-marketplace add break-ui`            |
| `design-mobile-apps`  | Design screen app mobile con Sleek                                          | `npx dev-marketplace add design-mobile-apps`  |
| `emil-design-eng`     | Filosofia design-engineering di Emil Kowalski                               | `npx dev-marketplace add emil-design-eng`     |
| `figma`               | Portare Figma in video HyperFrames                                          | `npx dev-marketplace add figma`               |
| `figma-designer`      | Design in Figma con variabili reali e auto layout                           | `npx dev-marketplace add figma-designer`      |
| `firecrawl-build`     | Integrazione Firecrawl per dati web                                         | `npx dev-marketplace add firecrawl-build`     |
| `gestures`            | Costruire interazioni drag, swipe, sheet                                    | `npx dev-marketplace add gestures`            |
| `impeccable`          | Design, critique, audit, polish interfacce frontend                         | `npx dev-marketplace add impeccable`          |
| `improve`             | Survey codebase come senior advisor, produrre implementation plans          | `npx dev-marketplace add improve`             |
| `landing-page-design` | Sistema completo per landing page high-converting                           | `npx dev-marketplace add landing-page-design` |
| `learn-taste`         | Trasformare correzioni design in regole in DESIGN.md                        | `npx dev-marketplace add learn-taste`         |
| `pick-ui-library`     | Scegliere la libreria giusta per task frontend                              | `npx dev-marketplace add pick-ui-library`     |
| `prototype`           | Costruire multiple versioni UI dietro visual picker                         | `npx dev-marketplace add prototype`           |
| `frontend-design`     | Distinctive, intentional visual design direction and non-templated UI craft | `npx dev-marketplace add frontend-design`     |
| `glassmorphism`       | Frosted glass and Apple Liquid Glass UI styling with accessible contrast    | `npx dev-marketplace add glassmorphism`       |
| `micro-interaction`   | Hover/press feedback, toggles, toasts, modals, and layout transitions       | `npx dev-marketplace add micro-interaction`   |

### Developer Tools & AI (64 skill)

| Skill                            | Descrizione                                                                 | Installazione                                            |
| -------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------- |
| `artifacts-skill`                | Esecuzione e verifica local-first per artifact reali                        | `npx dev-marketplace add artifacts-skill`                |
| `ask-emil`                       | Router sulle skill in questo repo                                           | `npx dev-marketplace add ask-emil`                       |
| `ask-sonner`                     | Guida a Sonner, la libreria React toast                                     | `npx dev-marketplace add ask-sonner`                     |
| `brainstorming`                  | Usare prima di qualsiasi lavoro creativo                                    | `npx dev-marketplace add brainstorming`                  |
| `caveman`                        | Modalità voce cavernicolo concisa                                           | `npx dev-marketplace add caveman`                        |
| `choreograph`                    | Coordinare elementi che animano insieme                                     | `npx dev-marketplace add choreograph`                    |
| `claude-md-management`           | Tool per mantenere e migliorare file CLAUDE.md                              | `npx dev-marketplace add claude-md-management`           |
| `color-grading`                  | Color grading/correction deterministico                                     | `npx dev-marketplace add color-grading`                  |
| `feature-dev`                    | Workflow completo sviluppo feature                                          | `npx dev-marketplace add feature-dev`                    |
| `find-skills`                    | Scoprire e installare agent skills                                          | `npx dev-marketplace add find-skills`                    |
| `finishing-a-development-branch` | Decidere come integrare lavoro completato                                   | `npx dev-marketplace add finishing-a-development-branch` |
| `html-demo`                      | Mostrare app funzionante su pagina web via simulazione HTML                 | `npx dev-marketplace add html-demo`                      |
| `imagemagick-skill`              | Editing immagini locale ImageMagick                                         | `npx dev-marketplace add imagemagick-skill`              |
| `ingest-skill`                   | Offload camera cards e recorders safely                                     | `npx dev-marketplace add ingest-skill`                   |
| `mobile-native`                  | Far sentire web app nativa su mobile                                        | `npx dev-marketplace add mobile-native`                  |
| `product-demo`                   | Registrare video demo prodotto polished                                     | `npx dev-marketplace add product-demo`                   |
| `product-film`                   | Fare short product films                                                    | `npx dev-marketplace add product-film`                   |
| `publish-skill`                  | Upload deliverables finiti a piattaforme                                    | `npx dev-marketplace add publish-skill`                  |
| `reverse-engineer-anything`      | Reverse engineer native, managed, Electron, firmware                        | `npx dev-marketplace add reverse-engineer-anything`      |
| `skillpact`                      | Scrivere e verificare contratti SkillPact                                   | `npx dev-marketplace add skillpact`                      |
| `slide-sync-skill`               | Trovare slide changes in registrazioni, creare capitoli                     | `npx dev-marketplace add slide-sync-skill`               |
| `stepcap`                        | Lavorare con cartelle registrazione stepcap                                 | `npx dev-marketplace add stepcap`                        |
| `style-sampling`                 | Fare nuovi episodi in stili video provati                                   | `npx dev-marketplace add style-sampling`                 |
| `transcription-skill`            | Trascrivere speech in file audio/video                                      | `npx dev-marketplace add transcription-skill`            |
| `website-scroll`                 | Registrare scroll top-to-bottom di qualsiasi pagina web                     | `npx dev-marketplace add website-scroll`                 |
| `write-swift`                    | Come scrivere modern Swift bene                                             | `npx dev-marketplace add write-swift`                    |
| `writing-skills`                 | Creare, editare, verificare skill prima del deploy                          | `npx dev-marketplace add writing-skills`                 |
| `ai-gateway`                     | Vercel AI Gateway setup, model discovery, routing, and failover             | `npx dev-marketplace add ai-gateway`                     |
| `ai-sdk`                         | Vercel AI SDK for streaming chat, structured output, tools, and agents      | `npx dev-marketplace add ai-sdk`                         |
| `auth`                           | Authentication integration guidance (Clerk, Better Auth, Auth.js, Supabase) | `npx dev-marketplace add auth`                           |
| `build-agents`                   | Patterns and best practices for building production AI agents               | `npx dev-marketplace add build-agents`                   |
| `chat-sdk`                       | Multi-platform chat bot development using Vercel Chat SDK                   | `npx dev-marketplace add chat-sdk`                       |
| `create-a-backend`               | Backend architecture guidance for APIs, databases, and services             | `npx dev-marketplace add create-a-backend`               |
| `daemons`                        | Long-running containerized background workers with Vercel Daemons           | `npx dev-marketplace add daemons`                        |
| `eve`                            | Durable AI agents and workflows built with the eve framework                | `npx dev-marketplace add eve`                            |
| `flags-sdk`                      | Feature flags in Next.js and SvelteKit with the Flags SDK                   | `npx dev-marketplace add flags-sdk`                      |
| `hf-cli`                         | Hugging Face Hub CLI (`hf`) for models, datasets, spaces, and jobs          | `npx dev-marketplace add hf-cli`                         |
| `humanizer`                      | Rewrite AI-sounding text to read naturally and remove AI writing tells      | `npx dev-marketplace add humanizer`                      |
| `is-agentic`                     | Score website, domain, or MCP endpoint readiness for AI agents              | `npx dev-marketplace add is-agentic`                     |
| `knowledge-update`               | Up-to-date Vercel platform primitives beyond LLM training cutoffs           | `npx dev-marketplace add knowledge-update`               |
| `neon`                           | Overview of Neon cloud backend primitives built on Lakebase Postgres        | `npx dev-marketplace add neon`                           |
| `neon-ai-gateway`                | Unified API for LLMs and embeddings built into Neon branches                | `npx dev-marketplace add neon-ai-gateway`                |
| `neon-auth`                      | Managed authentication (Better Auth) and identity routing on Neon           | `npx dev-marketplace add neon-auth`                      |
| `neon-functions`                 | Serverless Node.js HTTP functions deployed onto Neon branches               | `npx dev-marketplace add neon-functions`                 |
| `neon-object-storage`            | S3-compatible branching object storage synced with Neon branches            | `npx dev-marketplace add neon-object-storage`            |
| `neon-postgres`                  | Lakebase Postgres on Neon best practices, pooling, and branching            | `npx dev-marketplace add neon-postgres`                  |
| `neon-realtime`                  | Live reactive SQL queries and subscriptions on Neon Postgres                | `npx dev-marketplace add neon-realtime`                  |
| `queues`                         | Durable message queues with at-least-once delivery on Vercel Queues         | `npx dev-marketplace add queues`                         |
| `react-best-practices`           | 70 React and Next.js performance rules ordered by impact                    | `npx dev-marketplace add react-best-practices`           |
| `runtime-cache`                  | Ephemeral per-region key-value caching with Vercel Runtime Cache API        | `npx dev-marketplace add runtime-cache`                  |
| `tinyfish-authenticated`         | Authenticated website automation via TinyFish profiles and Vault            | `npx dev-marketplace add tinyfish-authenticated`         |
| `tinyfish-automation`            | Goal-driven real-browser automation for forms and multi-step flows          | `npx dev-marketplace add tinyfish-automation`            |
| `tinyfish-browser`               | Remote stealth Chrome sessions controlled over CDP with TinyFish            | `npx dev-marketplace add tinyfish-browser`               |
| `tinyfish-datasets`              | Build structured multi-entity web tables with TinyFish Datasets             | `npx dev-marketplace add tinyfish-datasets`              |
| `tinyfish-monitor`               | Watch web pages or topics over time for updates and alerts                  | `npx dev-marketplace add tinyfish-monitor`               |
| `tinyfish-web`                   | Choose between free web reading and interactive TinyFish automation         | `npx dev-marketplace add tinyfish-web`                   |
| `tinyfish-websearch`             | Free web search, clean URL reading, and multi-source research               | `npx dev-marketplace add tinyfish-websearch`             |
| `vercel-agent`                   | Vercel Agent for code review, security review, and Slack/dashboard ops      | `npx dev-marketplace add vercel-agent`                   |
| `vercel-flags`                   | Feature flags, A/B testing, and gradual rollouts with Vercel Flags          | `npx dev-marketplace add vercel-flags`                   |
| `vercel-functions`               | Vercel Functions across Node.js, Bun, Python, and Fluid Compute             | `npx dev-marketplace add vercel-functions`               |
| `vercel-sandbox`                 | Ephemeral Firecracker microVMs for running untrusted code safely            | `npx dev-marketplace add vercel-sandbox`                 |
| `vercel-services`                | Configure multi-frontend and backend services on Vercel                     | `npx dev-marketplace add vercel-services`                |
| `vercel-storage`                 | Vercel Storage for Blob, Global Config, and managed databases               | `npx dev-marketplace add vercel-storage`                 |
| `workflow`                       | Durable multi-step workflows with the Vercel Workflow SDK                   | `npx dev-marketplace add workflow`                       |

### Engineering & Workflow (28 skill)

| Skill                                | Descrizione                                                                             | Installazione                                                |
| ------------------------------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| `code-modernization`                 | Modernizzare codebases legacy con proof                                                 | `npx dev-marketplace add code-modernization`                 |
| `commit-commands`                    | Streamline git workflow                                                                 | `npx dev-marketplace add commit-commands`                    |
| `diagnosing-superpowers`             | Diagnosticare perché sessione superpowers fallita                                       | `npx dev-marketplace add diagnosing-superpowers`             |
| `dispatching-parallel-agents`        | Eseguire 2+ task indipendenti in parallelo                                              | `npx dev-marketplace add dispatching-parallel-agents`        |
| `executing-plans`                    | Eseguire implementation plans inline                                                    | `npx dev-marketplace add executing-plans`                    |
| `hookify`                            | Creare custom hooks per prevenire unwanted behaviors                                    | `npx dev-marketplace add hookify`                            |
| `ralph-loop`                         | Tecnica Ralph Wiggum per iterative AI development                                       | `npx dev-marketplace add ralph-loop`                         |
| `session-report`                     | Connector e tooling per session-report                                                  | `npx dev-marketplace add session-report`                     |
| `subagent-driven-development`        | Eseguire implementation plans con independent tasks                                     | `npx dev-marketplace add subagent-driven-development`        |
| `using-git-worktrees`                | Iniziare feature work con isolation                                                     | `npx dev-marketplace add using-git-worktrees`                |
| `using-superpowers`                  | Stabilire come trovare e usare skills                                                   | `npx dev-marketplace add using-superpowers`                  |
| `writing-plans`                      | Scrivere plans prima di toccare codice                                                  | `npx dev-marketplace add writing-plans`                      |
| `launch-ready`                       | Verifica pre-lancio con scan e review Periderm CLI                                      | `npx dev-marketplace add launch-ready`                       |
| `commit-hook`                        | Git hooks con integrazione Periderm CLI                                                 | `npx dev-marketplace add commit-hook`                        |
| `ci-cd`                              | CI/CD pipeline analyzer/generator: GitHub Actions, GitLab CI, CircleCI, Azure Pipelines | `npx dev-marketplace add ci-cd`                              |
| `access-protected-vercel-deployment` | Access and test deployments protected by Vercel Auth or SSO                             | `npx dev-marketplace add access-protected-vercel-deployment` |
| `bootstrap`                          | Project bootstrapping orchestrator for Vercel-linked repositories                       | `npx dev-marketplace add bootstrap`                          |
| `cdn-caching`                        | Debug and optimize Vercel CDN caching, hit rates, and revalidation                      | `npx dev-marketplace add cdn-caching`                        |
| `custom-metrics`                     | Emit and query custom observability metrics on Vercel                                   | `npx dev-marketplace add custom-metrics`                     |
| `deployments-cicd`                   | Vercel deployments, preview promotions, and CI/CD pipelines                             | `npx dev-marketplace add deployments-cicd`                   |
| `domains`                            | Search, register, connect, transfer, and renew domains on Vercel                        | `npx dev-marketplace add domains`                            |
| `env-vars`                           | Manage Vercel environment variables and `.env` workflows safely                         | `npx dev-marketplace add env-vars`                           |
| `microfrontends`                     | Build, configure, and deploy microfrontends on Vercel                                   | `npx dev-marketplace add microfrontends`                     |
| `offload-to-sandbox`                 | Offload heavy builds, test suites, and experiments to sandboxes                         | `npx dev-marketplace add offload-to-sandbox`                 |
| `routing-middleware`                 | Vercel Routing Middleware for request interception and rewrites                         | `npx dev-marketplace add routing-middleware`                 |
| `vercel-cli`                         | Vercel CLI workflows for deploying, linking, and environment management                 | `npx dev-marketplace add vercel-cli`                         |
| `vercel-schedules`                   | Cron schedules for functions, routes, and queues on Vercel                              | `npx dev-marketplace add vercel-schedules`                   |
| `vercel-tracing`                     | OpenTelemetry instrumentation and trace querying on Vercel                              | `npx dev-marketplace add vercel-tracing`                     |

### Video & Motion (72 skill)

| Skill                          | Descrizione                                                                | Installazione                                          |
| ------------------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------ |
| `animate`                      | Costruire animazioni da zero                                               | `npx dev-marketplace add animate`                      |
| `animate-expo`                 | Costruire animazioni in React Native e Expo                                | `npx dev-marketplace add animate-expo`                 |
| `animation-performance`        | Mantenere web animations dentro frame budget                               | `npx dev-marketplace add animation-performance`        |
| `animation-vocabulary`         | Glossario reverse-lookup per motion effects                                | `npx dev-marketplace add animation-vocabulary`         |
| `audio-production`             | Deterministic audio production execution                                   | `npx dev-marketplace add audio-production`             |
| `blender-skill`                | Inspect, convert, optimize, render 3D assets                               | `npx dev-marketplace add blender-skill`                |
| `diagram-animation`            | Animare diagrammi, flowchart, charts                                       | `npx dev-marketplace add diagram-animation`            |
| `dubbing`                      | Parlare testo con TTS locale, mettere in video                             | `npx dev-marketplace add dubbing`                      |
| `explainer-video`              | Fare explainer video                                                       | `npx dev-marketplace add explainer-video`              |
| `ffmpeg-skill`                 | Edit video/audio con FFmpeg locale                                         | `npx dev-marketplace add ffmpeg-skill`                 |
| `find-animation-opportunities` | Cercare posti che dovrebbero animare                                       | `npx dev-marketplace add find-animation-opportunities` |
| `hyperframes`                  | Fare, editare, animare o rendere video con HyperFrames                     | `npx dev-marketplace add hyperframes`                  |
| `hyperframes-cli`              | HyperFrames CLI - scaffold, check, edit, render                            | `npx dev-marketplace add hyperframes-cli`              |
| `hyperframes-registry`         | 450+ blocchi HyperFrames ready-made                                        | `npx dev-marketplace add hyperframes-registry`         |
| `hyperframes-skill`            | Render video da HTML scenes con HyperFrames                                | `npx dev-marketplace add hyperframes-skill`            |
| `improve-animations`           | Audit motion code, produrre improvement plans                              | `npx dev-marketplace add improve-animations`           |
| `isometric-animation`          | Fare animazioni isometriche                                                | `npx dev-marketplace add isometric-animation`          |
| `media-analysis`               | Misurare deterministic facts su media files                                | `npx dev-marketplace add media-analysis`               |
| `media-use`                    | Ottenere o creare media per HyperFrames videos                             | `npx dev-marketplace add media-use`                    |
| `motion-graphics`              | Deterministic motion-graphics rendering                                    | `npx dev-marketplace add motion-graphics`              |
| `nle-bridge-skill`             | Passare edits a Premiere Pro o DaVinci Resolve                             | `npx dev-marketplace add nle-bridge-skill`             |
| `remotion-best-practices`      | Router per tutte le Remotion skills                                        | `npx dev-marketplace add remotion-best-practices`      |
| `remotion-captions`            | Transcribing, displaying, animating captions                               | `npx dev-marketplace add remotion-captions`            |
| `remotion-create`              | Creare nuovo Remotion video                                                | `npx dev-marketplace add remotion-create`              |
| `remotion-docs`                | Cercare Remotion documentation                                             | `npx dev-marketplace add remotion-docs`                |
| `remotion-ffmpeg-skill`        | Motion graphics su real footage con Remotion                               | `npx dev-marketplace add remotion-ffmpeg-skill`        |
| `remotion-interactivity`       | Strutturare Remotion markup per Studio editing                             | `npx dev-marketplace add remotion-interactivity`       |
| `remotion-license`             | Trovare Remotion license information                                       | `npx dev-marketplace add remotion-license`             |
| `remotion-maps`                | Remotion Map animation knowledge                                           | `npx dev-marketplace add remotion-maps`                |
| `remotion-markup`              | Content, animation e effects best practices                                | `npx dev-marketplace add remotion-markup`              |
| `remotion-multimedia`          | Interagire con Mediabunny                                                  | `npx dev-marketplace add remotion-multimedia`          |
| `remotion-render`              | Export Remotion video, still image, o OTIO timeline                        | `npx dev-marketplace add remotion-render`              |
| `remotion-saas`                | Costruire app con Remotion                                                 | `npx dev-marketplace add remotion-saas`                |
| `remotion-studio`              | Preview Remotion video                                                     | `npx dev-marketplace add remotion-studio`              |
| `remotion-to-hyperframes`      | Portare existing video code in HyperFrames                                 | `npx dev-marketplace add remotion-to-hyperframes`      |
| `remotion-upgrade`             | Upgrade Remotion e related packages                                        | `npx dev-marketplace add remotion-upgrade`             |
| `remove-animations`            | Trovare e rimuovere unnecessary animations                                 | `npx dev-marketplace add remove-animations`            |
| `reverse-any-video`            | Ricostruire qualsiasi video come progetto HyperFrames editable             | `npx dev-marketplace add reverse-any-video`            |
| `review-animations`            | Review animation e motion code                                             | `npx dev-marketplace add review-animations`            |
| `slideshow`                    | Costruire HyperFrames slideshow per present live                           | `npx dev-marketplace add slideshow`                    |
| `sound-design-skill`           | Music beds e sound effects per video                                       | `npx dev-marketplace add sound-design-skill`           |
| `subtitle-skill`               | Deterministic subtitle validation, SRT/VTT generation                      | `npx dev-marketplace add subtitle-skill`               |
| `thumbnail-skill`              | Deterministic thumbnail rendering                                          | `npx dev-marketplace add thumbnail-skill`              |
| `video-editing-skill`          | Deterministic video editing                                                | `npx dev-marketplace add video-editing-skill`          |
| `video-production-agent`       | Plan e produce video da source files                                       | `npx dev-marketplace add video-production-agent`       |
| `voice-enhance-skill`          | Clean up recorded speech con local engines                                 | `npx dev-marketplace add voice-enhance-skill`          |
| `whiteboard-animation`         | Fare whiteboard animations                                                 | `npx dev-marketplace add whiteboard-animation`         |
| `wrapped-video`                | Fare Spotify Wrapped style videos                                          | `npx dev-marketplace add wrapped-video`                |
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

## Struttura Repository

```text
dev-marketplace/
├── bin/
│   └── cli.js            # Standalone zero-dependency npx runner
├── skills/               # Standardized skill packages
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
├── registry.json         # Searchable machine-readable index
└── package.json          # npm bin definition
```

---

## Open Source & Licensing

Tutte le skill e connettori inclusi in questo registry sono open source e liberamente redistribuibili sotto le rispettive licenze open source (MIT, Apache-2.0, o compatibili).

Contributi, nuove agent skill e community connector sono benvenuti via Pull Request!

---

## Traduzioni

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
