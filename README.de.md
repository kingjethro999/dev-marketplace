# Dev Marketplace

[![Skills Count](https://img.shields.io/badge/skills-216%20curated-blue.svg?style=flat-square)](https://github.com/kingjethro999/dev-marketplace)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Compatible with Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange?style=flat-square)](https://docs.anthropic.com/en/docs/claude-code)
[![Compatible with Cursor & Antigravity](https://img.shields.io/badge/Agent-Cursor%20%7C%20Antigravity%20%7C%20Codex-purple?style=flat-square)](https://github.com/kingjethro999/dev-marketplace)
[![Vercel Skills Standard](https://img.shields.io/badge/npx%20skills-ready-black?style=flat-square)](https://skills.sh)

Ein Open-Source-Entwickler-Marktplatz mit **216+ kuratierten, produktionserprobten KI-Agenten-Fähigkeiten, Language-Server-(LSP)-Connectoren, Design-Engines, Code-Qualitäts-Prüfern und Video-Synthese-Toolkits**.

Kompatibel mit **Claude Code**, **Cursor**, **Antigravity (`agy`)**, **Codex** und jeder Agenten-Plattform, der der Standard-`SKILL.md`-Spezifikation folgt.

---

## Schnellstart

Installieren Sie jede Fähigkeit direkt in Ihr Projekt:

```bash
# Mit dem integrierten Marketplace-Runner:
npx dev-marketplace add <skill-name>

# Oder mit dem offenen skills.sh-Standard:
npx skills add kingjethro999/dev-marketplace --skill <skill-name>
```

### Installationsbeispiele

```bash
# Apple Interface-Design-Richtlinien installieren
npx dev-marketplace add apple-design

# Code-Review- und Test-Driven-Development-Toolkit installieren
npx dev-marketplace add requesting-code-review test-driven-development systematic-debugging

# Alle Video & Motion Synthesis Skills installieren
npx dev-marketplace add --category "Video & Motion"

# Alle LSP-Connectors installieren (TypeScript, Python, Rust, Go, C++, Swift...)
npx dev-marketplace add --category "Connectors & LSP"

# Den gesamten Marketplace mit Ihrem Projekt synchronisieren:
npx dev-marketplace add --all

# Oder global in Ihr Home-Agent-Verzeichnis (~/.agents/skills) installieren:
npx dev-marketplace add --all --global
```

---

## CLI-Befehle

| Befehl                                        | Beschreibung                                                                                                     |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `npx dev-marketplace list`                    | Alle verfügbaren Skills nach Schlüsselwort oder Kategorie durchsuchen und filtern                                |
| `npx dev-marketplace add <name...>`           | Angegebene Skill(s) in das aktuelle Projekt kopieren (`.agents/skills`, `.claude/skills`, oder `.gemini/skills`) |
| `npx dev-marketplace add --all`               | Alle 216+ Marketplace-Skills auf einmal installieren                                                             |
| `npx dev-marketplace add --category "<name>"` | Alle Skills einer bestimmten Kategorie installieren                                                              |
| `npx dev-marketplace info <name>`             | Vollständige Skill-Beschreibung, Frontmatter und Dateiinhalte inspizieren                                        |
| `npx dev-marketplace categories`              | Alle Marketplace-Kategorien und ihre Anzahlen auflisten                                                          |

---

## Marketplace-Katalog (216 Skills & Connectors)

### Code Review & Qualität (18 Skills)

| Skill                            | Beschreibung                                                                                       | Installation                                             |
| -------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `claude-security`                | Ein Team von Agenten als Sicherheitsforscher für Ihren Codebase einsetzen                          | `npx dev-marketplace add claude-security`                |
| `pr-review-toolkit`              | Umfassende Sammlung spezialisierter Agenten für gründliche PR-Reviews                              | `npx dev-marketplace add pr-review-toolkit`              |
| `qc-skill`                       | Deterministisches Medien-Qualitätskontroll-/Validierungstool                                       | `npx dev-marketplace add qc-skill`                       |
| `receiving-code-review`          | Verwenden beim Empfangen von Code-Review-Feedback                                                  | `npx dev-marketplace add receiving-code-review`          |
| `requesting-code-review`         | Verwenden bei Aufgabenabschluss, vor dem Mergen                                                    | `npx dev-marketplace add requesting-code-review`         |
| `security`                       | Code auf Sicherheitsprobleme prüfen                                                                | `npx dev-marketplace add security`                       |
| `security-and-hardening`         | Code gegen Schwachstellen härten                                                                   | `npx dev-marketplace add security-and-hardening`         |
| `systematic-debugging`           | Verwenden bei jedem Bug oder Testfehler                                                            | `npx dev-marketplace add systematic-debugging`           |
| `test-driven-development`        | Verwenden bei Implementierung jedes Features oder Bugfixes                                         | `npx dev-marketplace add test-driven-development`        |
| `verification-before-completion` | Verwenden bevor Arbeit als abgeschlossen beansprucht wird                                          | `npx dev-marketplace add verification-before-completion` |
| `leak-spots`                     | Durchgesickerte Secrets in Git-Historie mit Periderm CLI erkennen                                  | `npx dev-marketplace add leak-spots`                     |
| `branch-sec`                     | Branch-Schutz, signierte Commits, Periderm-Checks erzwingen                                        | `npx dev-marketplace add branch-sec`                     |
| `cyber-sec`                      | Cybersicherheit-Toolkit: Bedrohungsmodellierung, OWASP, Krypto-Audit                               | `npx dev-marketplace add cyber-sec`                      |
| `repo-sec`                       | Repository-Sicherheitshärtung: signierte Commits, Branch-Schutz, Secret-Scanning, Dependency-Audit | `npx dev-marketplace add repo-sec`                       |
| `botid`                          | Protect routes and server actions from automated bots with Vercel BotID                            | `npx dev-marketplace add botid`                          |
| `client-side-security`           | Browser security with CSP, Trusted Types, SRI, and XSS protections                                 | `npx dev-marketplace add client-side-security`           |
| `vercel-firewall`                | Automatic DDoS mitigation, Vercel WAF rules, and rate limiting                                     | `npx dev-marketplace add vercel-firewall`                |
| `verification`                   | End-to-end full-story verification of built application features                                   | `npx dev-marketplace add verification`                   |

### Connectors & LSP (17 Skills)

| Skill               | Beschreibung                                                         | Installation                                |
| ------------------- | -------------------------------------------------------------------- | ------------------------------------------- |
| `clangd-lsp`        | C/C++ Language Server (clangd) für Claude Code                       | `npx dev-marketplace add clangd-lsp`        |
| `context7-mcp`      | Bibliotheks-/Framework-API-Referenzen und Code-Beispiele             | `npx dev-marketplace add context7-mcp`      |
| `csharp-lsp`        | C# Language Server für Claude Code                                   | `npx dev-marketplace add csharp-lsp`        |
| `gopls-lsp`         | Go Language Server für Claude Code                                   | `npx dev-marketplace add gopls-lsp`         |
| `jdtls-lsp`         | Java Language Server (Eclipse JDT.LS) für Claude Code                | `npx dev-marketplace add jdtls-lsp`         |
| `kotlin-lsp`        | Kotlin Language Server für Claude Code                               | `npx dev-marketplace add kotlin-lsp`        |
| `lua-lsp`           | Lua Language Server für Claude Code                                  | `npx dev-marketplace add lua-lsp`           |
| `mcp-server-dev`    | Skills für Design und Bau von MCP-Servern                            | `npx dev-marketplace add mcp-server-dev`    |
| `mcp-tunnels`       | Claude mit einem MCP-Server in Ihrem privaten Netzwerk verbinden     | `npx dev-marketplace add mcp-tunnels`       |
| `php-lsp`           | PHP Language Server (Intelephense) für Claude Code                   | `npx dev-marketplace add php-lsp`           |
| `pyright-lsp`       | Python Language Server (Pyright) für Claude Code                     | `npx dev-marketplace add pyright-lsp`       |
| `ruby-lsp`          | Ruby Language Server für Claude Code                                 | `npx dev-marketplace add ruby-lsp`          |
| `rust-analyzer-lsp` | Rust Language Server für Claude Code                                 | `npx dev-marketplace add rust-analyzer-lsp` |
| `swift-lsp`         | Swift Language Server (SourceKit-LSP) für Claude Code                | `npx dev-marketplace add swift-lsp`         |
| `typescript-lsp`    | TypeScript/JavaScript Language Server für Claude Code                | `npx dev-marketplace add typescript-lsp`    |
| `marketplace`       | Discover, install, and manage integrations via Vercel Marketplace    | `npx dev-marketplace add marketplace`       |
| `vercel-connect`    | Obtain scoped credentials for connected services with Vercel Connect | `npx dev-marketplace add vercel-connect`    |

### Design & UI (17 Skills)

| Skill                 | Beschreibung                                                                | Installation                                  |
| --------------------- | --------------------------------------------------------------------------- | --------------------------------------------- |
| `apple-design`        | Apples Ansatz für Interface-Design und flüssige Bewegung                    | `npx dev-marketplace add apple-design`        |
| `break-ui`            | UI mit Worst-Case-Daten stress-testen                                       | `npx dev-marketplace add break-ui`            |
| `design-mobile-apps`  | Mobile App-Screens mit Sleek designen                                       | `npx dev-marketplace add design-mobile-apps`  |
| `emil-design-eng`     | Emil Kowalskis Design-Engineering-Philosophie                               | `npx dev-marketplace add emil-design-eng`     |
| `figma`               | Figma in HyperFrames-Video einbringen                                       | `npx dev-marketplace add figma`               |
| `figma-designer`      | In Figma mit echten Variablen und Auto-Layout designen                      | `npx dev-marketplace add figma-designer`      |
| `firecrawl-build`     | Firecrawl-Integration für Web-Daten                                         | `npx dev-marketplace add firecrawl-build`     |
| `gestures`            | Drag-, Swipe- und Sheet-Interaktionen bauen                                 | `npx dev-marketplace add gestures`            |
| `impeccable`          | Frontend-Interfaces designen, kritisieren, auditieren, polieren             | `npx dev-marketplace add impeccable`          |
| `improve`             | Codebase als Senior-Berater prüfen, Implementierungspläne erstellen         | `npx dev-marketplace add improve`             |
| `landing-page-design` | Komplettes System für hochkonvertierende Landing Pages                      | `npx dev-marketplace add landing-page-design` |
| `learn-taste`         | Design-Korrekturen in Regeln in DESIGN.md umwandeln                         | `npx dev-marketplace add learn-taste`         |
| `pick-ui-library`     | Die richtige Bibliothek für Frontend-Aufgaben wählen                        | `npx dev-marketplace add pick-ui-library`     |
| `prototype`           | Mehrere UI-Versionen hinter einem visuellen Picker bauen                    | `npx dev-marketplace add prototype`           |
| `frontend-design`     | Distinctive, intentional visual design direction and non-templated UI craft | `npx dev-marketplace add frontend-design`     |
| `glassmorphism`       | Frosted glass and Apple Liquid Glass UI styling with accessible contrast    | `npx dev-marketplace add glassmorphism`       |
| `micro-interaction`   | Hover/press feedback, toggles, toasts, modals, and layout transitions       | `npx dev-marketplace add micro-interaction`   |

### Entwickler-Tools & KI (64 Skills)

| Skill                            | Beschreibung                                                                | Installation                                             |
| -------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------- |
| `artifacts-skill`                | Lokale Ausführung und Verifikation für reale Artefakte                      | `npx dev-marketplace add artifacts-skill`                |
| `ask-emil`                       | Router über die Skills in diesem Repo                                       | `npx dev-marketplace add ask-emil`                       |
| `ask-sonner`                     | Leitfaden zu Sonner, der React Toast Library                                | `npx dev-marketplace add ask-sonner`                     |
| `brainstorming`                  | Vor jeder kreativen Arbeit verwenden                                        | `npx dev-marketplace add brainstorming`                  |
| `caveman`                        | Knapper Caveman-Voice-Modus                                                 | `npx dev-marketplace add caveman`                        |
| `choreograph`                    | Elemente koordinieren, die zusammen animieren                               | `npx dev-marketplace add choreograph`                    |
| `claude-md-management`           | Tools zur Wartung und Verbesserung von CLAUDE.md-Dateien                    | `npx dev-marketplace add claude-md-management`           |
| `color-grading`                  | Deterministisches Color Grading / Color Correction                          | `npx dev-marketplace add color-grading`                  |
| `feature-dev`                    | Umfassender Feature-Entwicklungs-Workflow                                   | `npx dev-marketplace add feature-dev`                    |
| `find-skills`                    | Agenten-Skills entdecken und installieren                                   | `npx dev-marketplace add find-skills`                    |
| `finishing-a-development-branch` | Entscheiden, wie abgeschlossene Arbeit integriert wird                      | `npx dev-marketplace add finishing-a-development-branch` |
| `html-demo`                      | App auf Webseite via HTML-Simulation zeigen                                 | `npx dev-marketplace add html-demo`                      |
| `imagemagick-skill`              | Lokale ImageMagick-Bildbearbeitung                                          | `npx dev-marketplace add imagemagick-skill`              |
| `ingest-skill`                   | Kamerakarten und Recorder sicher entladen                                   | `npx dev-marketplace add ingest-skill`                   |
| `mobile-native`                  | Web-App auf dem Handy nativ anfühlen lassen                                 | `npx dev-marketplace add mobile-native`                  |
| `product-demo`                   | Polierte Produkt-Demo-Videos aufnehmen                                      | `npx dev-marketplace add product-demo`                   |
| `product-film`                   | Kurze Produktfilme erstellen                                                | `npx dev-marketplace add product-film`                   |
| `publish-skill`                  | Fertige Deliverables auf Plattformen hochladen                              | `npx dev-marketplace add publish-skill`                  |
| `reverse-engineer-anything`      | Native, Managed, Electron, Firmware Targets reverse-engineeren              | `npx dev-marketplace add reverse-engineer-anything`      |
| `skillpact`                      | SkillPact-Verträge schreiben und prüfen                                     | `npx dev-marketplace add skillpact`                      |
| `slide-sync-skill`               | Folienwechsel in Aufnahmen finden, Kapitel erstellen                        | `npx dev-marketplace add slide-sync-skill`               |
| `stepcap`                        | Mit stepcap-Aufzeichnungsordnern arbeiten                                   | `npx dev-marketplace add stepcap`                        |
| `style-sampling`                 | Neue Episoden in bewährten Video-Stilen erstellen                           | `npx dev-marketplace add style-sampling`                 |
| `transcription-skill`            | Sprache in Audio/Video-Dateien transkribieren                               | `npx dev-marketplace add transcription-skill`            |
| `website-scroll`                 | Top-to-Bottom-Scroll jeder Webseite aufnehmen                               | `npx dev-marketplace add website-scroll`                 |
| `write-swift`                    | Wie man modernes Swift richtig schreibt                                     | `npx dev-marketplace add write-swift`                    |
| `writing-skills`                 | Skills erstellen, bearbeiten, verifizieren vor Deployment                   | `npx dev-marketplace add writing-skills`                 |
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

### Engineering & Workflow (28 Skills)

| Skill                                | Beschreibung                                                                            | Installation                                                 |
| ------------------------------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| `code-modernization`                 | Legacy-Codebasen mit Beweis modernisieren                                               | `npx dev-marketplace add code-modernization`                 |
| `commit-commands`                    | Git-Workflow optimieren                                                                 | `npx dev-marketplace add commit-commands`                    |
| `diagnosing-superpowers`             | Diagnostizieren, warum eine Superpowers-Session schiefging                              | `npx dev-marketplace add diagnosing-superpowers`             |
| `dispatching-parallel-agents`        | 2+ unabhängige Tasks parallel ausführen                                                 | `npx dev-marketplace add dispatching-parallel-agents`        |
| `executing-plans`                    | Implementierungspläne inline ausführen                                                  | `npx dev-marketplace add executing-plans`                    |
| `hookify`                            | Benutzerdefinierte Hooks erstellen um unerwünschtes Verhalten zu verhindern             | `npx dev-marketplace add hookify`                            |
| `ralph-loop`                         | Ralph-Wiggum-Technik für iterativen KI-Entwicklung                                      | `npx dev-marketplace add ralph-loop`                         |
| `session-report`                     | Connector und Tooling für session-report                                                | `npx dev-marketplace add session-report`                     |
| `subagent-driven-development`        | Implementierungspläne mit unabhängigen Tasks ausführen                                  | `npx dev-marketplace add subagent-driven-development`        |
| `using-git-worktrees`                | Feature-Arbeit mit Isolation starten                                                    | `npx dev-marketplace add using-git-worktrees`                |
| `using-superpowers`                  | Festlegen, wie Skills gefunden und verwendet werden                                     | `npx dev-marketplace add using-superpowers`                  |
| `writing-plans`                      | Pläne schreiben bevor Code angefasst wird                                               | `npx dev-marketplace add writing-plans`                      |
| `launch-ready`                       | Pre-Launch-Verifikation mit Periderm CLI Scan & Review                                  | `npx dev-marketplace add launch-ready`                       |
| `commit-hook`                        | Git Hooks mit Periderm CLI Integration                                                  | `npx dev-marketplace add commit-hook`                        |
| `ci-cd`                              | CI/CD Pipeline Analyzer/Generator: GitHub Actions, GitLab CI, CircleCI, Azure Pipelines | `npx dev-marketplace add ci-cd`                              |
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

### Video & Motion (72 Skills)

| Skill                          | Beschreibung                                                               | Installation                                           |
| ------------------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------ |
| `animate`                      | Animationen von Grund auf bauen                                            | `npx dev-marketplace add animate`                      |
| `animate-expo`                 | Animationen in React Native und Expo bauen                                 | `npx dev-marketplace add animate-expo`                 |
| `animation-performance`        | Web-Animationen im Frame-Budget halten                                     | `npx dev-marketplace add animation-performance`        |
| `animation-vocabulary`         | Reverse-Lookup-Glossar für Motion-Effekte                                  | `npx dev-marketplace add animation-vocabulary`         |
| `audio-production`             | Deterministisches Audio-Produktions-Execution                              | `npx dev-marketplace add audio-production`             |
| `blender-skill`                | 3D-Assets inspizieren, konvertieren, optimieren, rendern                   | `npx dev-marketplace add blender-skill`                |
| `diagram-animation`            | Diagramme, Flowcharts, Charts animieren                                    | `npx dev-marketplace add diagram-animation`            |
| `dubbing`                      | Text mit lokalem TTS sprechen, in Video einfügen                           | `npx dev-marketplace add dubbing`                      |
| `explainer-video`              | Erklärvideos erstellen                                                     | `npx dev-marketplace add explainer-video`              |
| `ffmpeg-skill`                 | Video/Audio mit lokalem FFmpeg bearbeiten                                  | `npx dev-marketplace add ffmpeg-skill`                 |
| `find-animation-opportunities` | Nach Orten suchen, die animieren sollten                                   | `npx dev-marketplace add find-animation-opportunities` |
| `hyperframes`                  | Videos mit HyperFrames erstellen, bearbeiten, animieren, rendern           | `npx dev-marketplace add hyperframes`                  |
| `hyperframes-cli`              | HyperFrames CLI - scaffold, check, edit, render                            | `npx dev-marketplace add hyperframes-cli`              |
| `hyperframes-registry`         | 450+ fertige HyperFrames-Blöcke                                            | `npx dev-marketplace add hyperframes-registry`         |
| `hyperframes-skill`            | Video aus HTML-Szenen mit HyperFrames rendern                              | `npx dev-marketplace add hyperframes-skill`            |
| `improve-animations`           | Motion-Code auditieren, Verbesserungspläne erstellen                       | `npx dev-marketplace add improve-animations`           |
| `isometric-animation`          | Isometrische Animationen erstellen                                         | `npx dev-marketplace add isometric-animation`          |
| `media-analysis`               | Deterministische Fakten über Mediendateien messen                          | `npx dev-marketplace add media-analysis`               |
| `media-use`                    | Medien für HyperFrames-Videos beschaffen oder erstellen                    | `npx dev-marketplace add media-use`                    |
| `motion-graphics`              | Deterministisches Motion-Graphics-Rendering                                | `npx dev-marketplace add motion-graphics`              |
| `nle-bridge-skill`             | Edits an Premiere Pro oder DaVinci Resolve übergeben                       | `npx dev-marketplace add nle-bridge-skill`             |
| `remotion-best-practices`      | Router für alle Remotion-Skills                                            | `npx dev-marketplace add remotion-best-practices`      |
| `remotion-captions`            | Transkription, Anzeige, Animation von Untertiteln                          | `npx dev-marketplace add remotion-captions`            |
| `remotion-create`              | Neues Remotion-Video erstellen                                             | `npx dev-marketplace add remotion-create`              |
| `remotion-docs`                | Remotion-Dokumentation suchen                                              | `npx dev-marketplace add remotion-docs`                |
| `remotion-ffmpeg-skill`        | Motion Graphics auf echtem Footage mit Remotion                            | `npx dev-marketplace add remotion-ffmpeg-skill`        |
| `remotion-interactivity`       | Remotion-Markup für Studio-Editierung strukturieren                        | `npx dev-marketplace add remotion-interactivity`       |
| `remotion-license`             | Remotion-Lizenzinformationen finden                                        | `npx dev-marketplace add remotion-license`             |
| `remotion-maps`                | Remotion Map Animationswissen                                              | `npx dev-marketplace add remotion-maps`                |
| `remotion-markup`              | Best Practices für Inhalt, Animation, Effekte                              | `npx dev-marketplace add remotion-markup`              |
| `remotion-multimedia`          | Mit Mediabunny interagieren                                                | `npx dev-marketplace add remotion-multimedia`          |
| `remotion-render`              | Remotion-Video, Standbild oder OTIO-Timeline exportieren                   | `npx dev-marketplace add remotion-render`              |
| `remotion-saas`                | App mit Remotion bauen                                                     | `npx dev-marketplace add remotion-saas`                |
| `remotion-studio`              | Remotion-Video previewen                                                   | `npx dev-marketplace add remotion-studio`              |
| `remotion-to-hyperframes`      | Bestehenden Video-Code in HyperFrames bringen                              | `npx dev-marketplace add remotion-to-hyperframes`      |
| `remotion-upgrade`             | Remotion und verwandte Pakete aktualisieren                                | `npx dev-marketplace add remotion-upgrade`             |
| `remove-animations`            | Unnötige Animationen finden und entfernen                                  | `npx dev-marketplace add remove-animations`            |
| `reverse-any-video`            | Jedes Video als editierbares HyperFrames-Projekt neu aufbauen              | `npx dev-marketplace add reverse-any-video`            |
| `review-animations`            | Animations- und Motion-Code reviewen                                       | `npx dev-marketplace add review-animations`            |
| `slideshow`                    | HyperFrames-Slideshow für Live-Präsentation bauen                          | `npx dev-marketplace add slideshow`                    |
| `sound-design-skill`           | Musik-Betten und Sound-Effekte für Video                                   | `npx dev-marketplace add sound-design-skill`           |
| `subtitle-skill`               | Deterministische Untertitel-Validierung, SRT/VTT-Generierung               | `npx dev-marketplace add subtitle-skill`               |
| `thumbnail-skill`              | Deterministisches Thumbnail-Rendering                                      | `npx dev-marketplace add thumbnail-skill`              |
| `video-editing-skill`          | Deterministisches Video-Editing                                            | `npx dev-marketplace add video-editing-skill`          |
| `video-production-agent`       | Video aus Quelldateien planen und produzieren                              | `npx dev-marketplace add video-production-agent`       |
| `voice-enhance-skill`          | Aufgenommene Sprache mit lokalen Engines bereinigen                        | `npx dev-marketplace add voice-enhance-skill`          |
| `whiteboard-animation`         | Whiteboard-Animationen erstellen                                           | `npx dev-marketplace add whiteboard-animation`         |
| `wrapped-video`                | Spotify-Wrapped-Style-Videos erstellen                                     | `npx dev-marketplace add wrapped-video`                |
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

## Repository-Layout

```text
dev-marketplace/
├── bin/
│   └── cli.js            # Standalone zero-dependency npx runner
├── skills/               # Standardisierte Skill-Pakete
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
├── registry.json         # Durchsuchbarer machine-readable Index
└── package.json          # npm bin Definition
```

---

## Open Source & Lizenzierung

Alle in dieser Registry enthaltenen Skills und Connectors sind Open Source und unter ihren jeweiligen Open-Source-Lizenzen (MIT, Apache-2.0 oder kompatibel) frei weiterverteilbar.

Beiträge, neue Agenten-Skills und Community-Connectors sind via Pull Requests herzlich willkommen!

---

## Übersetzungen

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
