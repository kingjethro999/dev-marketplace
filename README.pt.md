# Dev Marketplace

[![Skills Count](https://img.shields.io/badge/skills-216%20curated-blue.svg?style=flat-square)](https://github.com/kingjethro999/dev-marketplace)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Compatible with Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange?style=flat-square)](https://docs.anthropic.com/en/docs/claude-code)
[![Compatible with Cursor & Antigravity](https://img.shields.io/badge/Agent-Cursor%20%7C%20Antigravity%20%7C%20Codex-purple?style=flat-square)](https://github.com/kingjethro999/dev-marketplace)
[![Vercel Skills Standard](https://img.shields.io/badge/npx%20skills-ready-black?style=flat-square)](https://skills.sh)

Um marketplace open source para desenvolvedores com **216+ skills curadas e testadas em produção, conectores de Language Server (LSP), engines de design, verificadores de qualidade de código e toolkits de síntese de vídeo**.

Compatível com **Claude Code**, **Cursor**, **Antigravity (`agy`)**, **Codex**, e qualquer plataforma de agentes que siga a especificação padrão `SKILL.md`.

---

## Início Rápido

Instale qualquer skill diretamente no seu projeto:

```bash
# Usando o runner integrado do marketplace:
npx dev-marketplace add <skill-name>

# Ou usando o padrão aberto skills.sh:
npx skills add kingjethro999/dev-marketplace --skill <skill-name>
```

### Exemplos de Instalação

```bash
# Instalar guidelines de design de interface da Apple
npx dev-marketplace add apple-design

# Instalar toolkit de code review e test-driven development
npx dev-marketplace add requesting-code-review test-driven-development systematic-debugging

# Instalar todas as skills de Video & Motion
npx dev-marketplace add --category "Video & Motion"

# Instalar todos os conectores LSP (TypeScript, Python, Rust, Go, C++, Swift...)
npx dev-marketplace add --category "Connectors & LSP"

# Sincronizar todo o marketplace ao seu projeto:
npx dev-marketplace add --all

# Ou instalar globalmente no seu diretório de agents (~/.agents/skills):
npx dev-marketplace add --all --global
```

---

## Comandos CLI

| Comando                                       | Descrição                                                                                                |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `npx dev-marketplace list`                    | Navegar e filtrar todas as skills disponíveis por palavra-chave ou categoria                             |
| `npx dev-marketplace add <nome...>`           | Copiar skills específicas para o projeto atual (`.agents/skills`, `.claude/skills`, ou `.gemini/skills`) |
| `npx dev-marketplace add --all`               | Instalar todas as 216+ skills do marketplace de uma vez                                                  |
| `npx dev-marketplace add --category "<nome>"` | Instalar todas as skills de uma categoria específica                                                     |
| `npx dev-marketplace info <nome>`             | Inspecionar descrição completa, frontmatter e conteúdo dos arquivos                                      |
| `npx dev-marketplace categories`              | Listar todas as categorias do marketplace e suas contagens                                               |

---

## Catálogo do Marketplace (216 Skills & Conectores)

### Code Review & Qualidade (18 skills)

| Skill                            | Descrição                                                                                                         | Instalação                                               |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `claude-security`                | Colocar uma equipe de agents para trabalhar como pesquisadores de segurança                                       | `npx dev-marketplace add claude-security`                |
| `pr-review-toolkit`              | Coleção completa de agents especializados para PR review thorough                                                 | `npx dev-marketplace add pr-review-toolkit`              |
| `qc-skill`                       | Controle de qualidade determinístico / validação de mídia                                                         | `npx dev-marketplace add qc-skill`                       |
| `receiving-code-review`          | Usar ao receber feedback de code review                                                                           | `npx dev-marketplace add receiving-code-review`          |
| `requesting-code-review`         | Usar ao completar tarefas, antes de merge                                                                         | `npx dev-marketplace add requesting-code-review`         |
| `security`                       | Revisar código para problemas de segurança                                                                        | `npx dev-marketplace add security`                       |
| `security-and-hardening`         | Endurecer código contra vulnerabilidades                                                                          | `npx dev-marketplace add security-and-hardening`         |
| `systematic-debugging`           | Usar ao encontrar qualquer bug ou falha de teste                                                                  | `npx dev-marketplace add systematic-debugging`           |
| `test-driven-development`        | Usar ao implementar qualquer feature ou bugfix                                                                    | `npx dev-marketplace add test-driven-development`        |
| `verification-before-completion` | Usar antes de reivindicar que o trabalho está completo                                                            | `npx dev-marketplace add verification-before-completion` |
| `leak-spots`                     | Detectar secrets vazados no histórico Git usando Periderm CLI                                                     | `npx dev-marketplace add leak-spots`                     |
| `branch-sec`                     | Forçar proteção de branches, commits assinados, checks Periderm                                                   | `npx dev-marketplace add branch-sec`                     |
| `cyber-sec`                      | Toolkit de cibersegurança: threat modeling, OWASP, crypto audit                                                   | `npx dev-marketplace add cyber-sec`                      |
| `repo-sec`                       | Hardening de segurança de repositório: commits assinados, proteção de branches, secret scanning, dependency audit | `npx dev-marketplace add repo-sec`                       |
| `botid`                          | Protect routes and server actions from automated bots with Vercel BotID                                           | `npx dev-marketplace add botid`                          |
| `client-side-security`           | Browser security with CSP, Trusted Types, SRI, and XSS protections                                                | `npx dev-marketplace add client-side-security`           |
| `vercel-firewall`                | Automatic DDoS mitigation, Vercel WAF rules, and rate limiting                                                    | `npx dev-marketplace add vercel-firewall`                |
| `verification`                   | End-to-end full-story verification of built application features                                                  | `npx dev-marketplace add verification`                   |

### Conectores & LSP (17 skills)

| Skill               | Descrição                                                            | Instalação                                  |
| ------------------- | -------------------------------------------------------------------- | ------------------------------------------- |
| `clangd-lsp`        | Language Server C/C++ (clangd) para Claude Code                      | `npx dev-marketplace add clangd-lsp`        |
| `context7-mcp`      | Referências de API de bibliotecas/frameworks e exemplos de código    | `npx dev-marketplace add context7-mcp`      |
| `csharp-lsp`        | Language Server C# para Claude Code                                  | `npx dev-marketplace add csharp-lsp`        |
| `gopls-lsp`         | Language Server Go para Claude Code                                  | `npx dev-marketplace add gopls-lsp`         |
| `jdtls-lsp`         | Language Server Java (Eclipse JDT.LS) para Claude Code               | `npx dev-marketplace add jdtls-lsp`         |
| `kotlin-lsp`        | Language Server Kotlin para Claude Code                              | `npx dev-marketplace add kotlin-lsp`        |
| `lua-lsp`           | Language Server Lua para Claude Code                                 | `npx dev-marketplace add lua-lsp`           |
| `mcp-server-dev`    | Skills para design e construção de servidores MCP                    | `npx dev-marketplace add mcp-server-dev`    |
| `mcp-tunnels`       | Conectar Claude a um servidor MCP na sua rede privada                | `npx dev-marketplace add mcp-tunnels`       |
| `php-lsp`           | Language Server PHP (Intelephense) para Claude Code                  | `npx dev-marketplace add php-lsp`           |
| `pyright-lsp`       | Language Server Python (Pyright) para Claude Code                    | `npx dev-marketplace add pyright-lsp`       |
| `ruby-lsp`          | Language Server Ruby para Claude Code                                | `npx dev-marketplace add ruby-lsp`          |
| `rust-analyzer-lsp` | Language Server Rust para Claude Code                                | `npx dev-marketplace add rust-analyzer-lsp` |
| `swift-lsp`         | Language Server Swift (SourceKit-LSP) para Claude Code               | `npx dev-marketplace add swift-lsp`         |
| `typescript-lsp`    | Language Server TypeScript/JavaScript para Claude Code               | `npx dev-marketplace add typescript-lsp`    |
| `marketplace`       | Discover, install, and manage integrations via Vercel Marketplace    | `npx dev-marketplace add marketplace`       |
| `vercel-connect`    | Obtain scoped credentials for connected services with Vercel Connect | `npx dev-marketplace add vercel-connect`    |

### Design & UI (17 skills)

| Skill                 | Descrição                                                                   | Instalação                                    |
| --------------------- | --------------------------------------------------------------------------- | --------------------------------------------- |
| `apple-design`        | Abordagem da Apple para design de interface e motion fluido                 | `npx dev-marketplace add apple-design`        |
| `break-ui`            | Stress-test UI com dados de pior caso                                       | `npx dev-marketplace add break-ui`            |
| `design-mobile-apps`  | Design de telas de apps mobile com Sleek                                    | `npx dev-marketplace add design-mobile-apps`  |
| `emil-design-eng`     | Filosofia de design-engineering de Emil Kowalski                            | `npx dev-marketplace add emil-design-eng`     |
| `figma`               | Trazer Figma para vídeo HyperFrames                                         | `npx dev-marketplace add figma`               |
| `figma-designer`      | Design no Figma com variáveis reais e auto layout                           | `npx dev-marketplace add figma-designer`      |
| `firecrawl-build`     | Integração Firecrawl para dados web                                         | `npx dev-marketplace add firecrawl-build`     |
| `gestures`            | Construir interações drag, swipe e sheet                                    | `npx dev-marketplace add gestures`            |
| `impeccable`          | Design, crítica, auditoria, polimento de interfaces frontend                | `npx dev-marketplace add impeccable`          |
| `improve`             | Survey codebase como advisor sênior, produzir planos de implementação       | `npx dev-marketplace add improve`             |
| `landing-page-design` | Sistema completo para landing pages de alta conversão                       | `npx dev-marketplace add landing-page-design` |
| `learn-taste`         | Transformar correções de design em regras no DESIGN.md                      | `npx dev-marketplace add learn-taste`         |
| `pick-ui-library`     | Escolher a biblioteca certa para tarefas frontend                           | `npx dev-marketplace add pick-ui-library`     |
| `prototype`           | Construir múltiplas versões de UI atrás de um picker visual                 | `npx dev-marketplace add prototype`           |
| `frontend-design`     | Distinctive, intentional visual design direction and non-templated UI craft | `npx dev-marketplace add frontend-design`     |
| `glassmorphism`       | Frosted glass and Apple Liquid Glass UI styling with accessible contrast    | `npx dev-marketplace add glassmorphism`       |
| `micro-interaction`   | Hover/press feedback, toggles, toasts, modals, and layout transitions       | `npx dev-marketplace add micro-interaction`   |

### Developer Tools & AI (64 skills)

| Skill                            | Descrição                                                                   | Instalação                                               |
| -------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------- |
| `artifacts-skill`                | Execução e verificação local-first para artefatos reais                     | `npx dev-marketplace add artifacts-skill`                |
| `ask-emil`                       | Router sobre as skills neste repo                                           | `npx dev-marketplace add ask-emil`                       |
| `ask-sonner`                     | Guia do Sonner, a biblioteca React toast                                    | `npx dev-marketplace add ask-sonner`                     |
| `brainstorming`                  | Usar antes de qualquer trabalho criativo                                    | `npx dev-marketplace add brainstorming`                  |
| `caveman`                        | Modo voz cavernícola conciso                                                | `npx dev-marketplace add caveman`                        |
| `choreograph`                    | Coordenar elementos que animam juntos                                       | `npx dev-marketplace add choreograph`                    |
| `claude-md-management`           | Ferramentas para manter e melhorar arquivos CLAUDE.md                       | `npx dev-marketplace add claude-md-management`           |
| `color-grading`                  | Color grading/correção determinística                                       | `npx dev-marketplace add color-grading`                  |
| `feature-dev`                    | Workflow abrangente de desenvolvimento de feature                           | `npx dev-marketplace add feature-dev`                    |
| `find-skills`                    | Descobrir e instalar skills de agents                                       | `npx dev-marketplace add find-skills`                    |
| `finishing-a-development-branch` | Decidir como integrar trabalho completado                                   | `npx dev-marketplace add finishing-a-development-branch` |
| `html-demo`                      | Mostrar app funcionando em página web via simulação HTML                    | `npx dev-marketplace add html-demo`                      |
| `imagemagick-skill`              | Edição de imagem local com ImageMagick                                      | `npx dev-marketplace add imagemagick-skill`              |
| `ingest-skill`                   | Offload de cartões de câmera e recorders com segurança                      | `npx dev-marketplace add ingest-skill`                   |
| `mobile-native`                  | Fazer web app sentir nativo no celular                                      | `npx dev-marketplace add mobile-native`                  |
| `product-demo`                   | Gravar videos demo de produto polidos                                       | `npx dev-marketplace add product-demo`                   |
| `product-film`                   | Fazer curtas-metragens de produto                                           | `npx dev-marketplace add product-film`                   |
| `publish-skill`                  | Upload de deliverables finalizados para plataformas                         | `npx dev-marketplace add publish-skill`                  |
| `reverse-engineer-anything`      | Reverse engineer native, managed, Electron, firmware targets                | `npx dev-marketplace add reverse-engineer-anything`      |
| `skillpact`                      | Escrever e verificar contratos SkillPact                                    | `npx dev-marketplace add skillpact`                      |
| `slide-sync-skill`               | Encontrar mudanças de slides em gravações, criar capítulos                  | `npx dev-marketplace add slide-sync-skill`               |
| `stepcap`                        | Trabalhar com pastas de gravação stepcap                                    | `npx dev-marketplace add stepcap`                        |
| `style-sampling`                 | Fazer novos episódios em estilos de vídeo comprovados                       | `npx dev-marketplace add style-sampling`                 |
| `transcription-skill`            | Transcrever fala em arquivos audio/video                                    | `npx dev-marketplace add transcription-skill`            |
| `website-scroll`                 | Gravar scroll top-to-bottom de qualquer página web                          | `npx dev-marketplace add website-scroll`                 |
| `write-swift`                    | Como escrever Swift moderno corretamente                                    | `npx dev-marketplace add write-swift`                    |
| `writing-skills`                 | Criar, editar, verificar skills antes do deploy                             | `npx dev-marketplace add writing-skills`                 |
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

### Engineering & Workflow (28 skills)

| Skill                                | Descrição                                                                                  | Instalação                                                   |
| ------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------ |
| `code-modernization`                 | Modernizar codebases legados com prova                                                     | `npx dev-marketplace add code-modernization`                 |
| `commit-commands`                    | Simplificar workflow git                                                                   | `npx dev-marketplace add commit-commands`                    |
| `diagnosing-superpowers`             | Diagnosticar por que uma sessão superpowers falhou                                         | `npx dev-marketplace add diagnosing-superpowers`             |
| `dispatching-parallel-agents`        | Executar 2+ tasks independentes em paralelo                                                | `npx dev-marketplace add dispatching-parallel-agents`        |
| `executing-plans`                    | Executar planos de implementação inline                                                    | `npx dev-marketplace add executing-plans`                    |
| `hookify`                            | Criar hooks customizados para prevenir comportamentos indesejados                          | `npx dev-marketplace add hookify`                            |
| `ralph-loop`                         | Técnica Ralph Wiggum para desenvolvimento AI iterativo                                     | `npx dev-marketplace add ralph-loop`                         |
| `session-report`                     | Connector e tooling para session-report                                                    | `npx dev-marketplace add session-report`                     |
| `subagent-driven-development`        | Executar planos de implementação com tasks independentes                                   | `npx dev-marketplace add subagent-driven-development`        |
| `using-git-worktrees`                | Iniciar trabalho de feature com isolamento                                                 | `npx dev-marketplace add using-git-worktrees`                |
| `using-superpowers`                  | Estabelecer como encontrar e usar skills                                                   | `npx dev-marketplace add using-superpowers`                  |
| `writing-plans`                      | Escrever planos antes de tocar código                                                      | `npx dev-marketplace add writing-plans`                      |
| `launch-ready`                       | Verificação pré-lançamento com scan e review Periderm CLI                                  | `npx dev-marketplace add launch-ready`                       |
| `commit-hook`                        | Git hooks com integração Periderm CLI                                                      | `npx dev-marketplace add commit-hook`                        |
| `ci-cd`                              | Analisador/gerador de pipeline CI/CD: GitHub Actions, GitLab CI, CircleCI, Azure Pipelines | `npx dev-marketplace add ci-cd`                              |
| `access-protected-vercel-deployment` | Access and test deployments protected by Vercel Auth or SSO                                | `npx dev-marketplace add access-protected-vercel-deployment` |
| `bootstrap`                          | Project bootstrapping orchestrator for Vercel-linked repositories                          | `npx dev-marketplace add bootstrap`                          |
| `cdn-caching`                        | Debug and optimize Vercel CDN caching, hit rates, and revalidation                         | `npx dev-marketplace add cdn-caching`                        |
| `custom-metrics`                     | Emit and query custom observability metrics on Vercel                                      | `npx dev-marketplace add custom-metrics`                     |
| `deployments-cicd`                   | Vercel deployments, preview promotions, and CI/CD pipelines                                | `npx dev-marketplace add deployments-cicd`                   |
| `domains`                            | Search, register, connect, transfer, and renew domains on Vercel                           | `npx dev-marketplace add domains`                            |
| `env-vars`                           | Manage Vercel environment variables and `.env` workflows safely                            | `npx dev-marketplace add env-vars`                           |
| `microfrontends`                     | Build, configure, and deploy microfrontends on Vercel                                      | `npx dev-marketplace add microfrontends`                     |
| `offload-to-sandbox`                 | Offload heavy builds, test suites, and experiments to sandboxes                            | `npx dev-marketplace add offload-to-sandbox`                 |
| `routing-middleware`                 | Vercel Routing Middleware for request interception and rewrites                            | `npx dev-marketplace add routing-middleware`                 |
| `vercel-cli`                         | Vercel CLI workflows for deploying, linking, and environment management                    | `npx dev-marketplace add vercel-cli`                         |
| `vercel-schedules`                   | Cron schedules for functions, routes, and queues on Vercel                                 | `npx dev-marketplace add vercel-schedules`                   |
| `vercel-tracing`                     | OpenTelemetry instrumentation and trace querying on Vercel                                 | `npx dev-marketplace add vercel-tracing`                     |

### Video & Motion (72 skills)

| Skill                          | Descrição                                                                  | Instalação                                             |
| ------------------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------ |
| `animate`                      | Construir animações do zero                                                | `npx dev-marketplace add animate`                      |
| `animate-expo`                 | Construir animações no React Native e Expo                                 | `npx dev-marketplace add animate-expo`                 |
| `animation-performance`        | Manter animações web dentro do orçamento de frames                         | `npx dev-marketplace add animation-performance`        |
| `animation-vocabulary`         | Glossário reverso para efeitos de motion                                   | `npx dev-marketplace add animation-vocabulary`         |
| `audio-production`             | Execução determinística de produção de áudio                               | `npx dev-marketplace add audio-production`             |
| `blender-skill`                | Inspecionar, converter, otimizar, renderizar assets 3D                     | `npx dev-marketplace add blender-skill`                |
| `diagram-animation`            | Animar diagramas, flowcharts, charts                                       | `npx dev-marketplace add diagram-animation`            |
| `dubbing`                      | Falar texto com TTS local, colocar no vídeo                                | `npx dev-marketplace add dubbing`                      |
| `explainer-video`              | Fazer vídeos explicativos                                                  | `npx dev-marketplace add explainer-video`              |
| `ffmpeg-skill`                 | Editar vídeo/áudio com FFmpeg local                                        | `npx dev-marketplace add ffmpeg-skill`                 |
| `find-animation-opportunities` | Buscar lugares que deveriam animar                                         | `npx dev-marketplace add find-animation-opportunities` |
| `hyperframes`                  | Fazer, editar, animar ou renderizar vídeo com HyperFrames                  | `npx dev-marketplace add hyperframes`                  |
| `hyperframes-cli`              | HyperFrames CLI - scaffold, check, edit, render                            | `npx dev-marketplace add hyperframes-cli`              |
| `hyperframes-registry`         | 450+ blocos HyperFrames prontos                                            | `npx dev-marketplace add hyperframes-registry`         |
| `hyperframes-skill`            | Renderizar vídeo de cenas HTML com HyperFrames                             | `npx dev-marketplace add hyperframes-skill`            |
| `improve-animations`           | Auditar código de motion, produzir planos de melhoria                      | `npx dev-marketplace add improve-animations`           |
| `isometric-animation`          | Fazer animações isométricas                                                | `npx dev-marketplace add isometric-animation`          |
| `media-analysis`               | Medir fatos determinísticos sobre arquivos de mídia                        | `npx dev-marketplace add media-analysis`               |
| `media-use`                    | Obter ou criar mídia para vídeos HyperFrames                               | `npx dev-marketplace add media-use`                    |
| `motion-graphics`              | Renderização determinística de motion graphics                             | `npx dev-marketplace add motion-graphics`              |
| `nle-bridge-skill`             | Passar edições para Premiere Pro ou DaVinci Resolve                        | `npx dev-marketplace add nle-bridge-skill`             |
| `remotion-best-practices`      | Router para todas as skills Remotion                                       | `npx dev-marketplace add remotion-best-practices`      |
| `remotion-captions`            | Transcrição, exibição, animação de legendas                                | `npx dev-marketplace add remotion-captions`            |
| `remotion-create`              | Criar novo vídeo Remotion                                                  | `npx dev-marketplace add remotion-create`              |
| `remotion-docs`                | Buscar documentação Remotion                                               | `npx dev-marketplace add remotion-docs`                |
| `remotion-ffmpeg-skill`        | Motion graphics em footage real com Remotion                               | `npx dev-marketplace add remotion-ffmpeg-skill`        |
| `remotion-interactivity`       | Estruturar markup Remotion para edição no Studio                           | `npx dev-marketplace add remotion-interactivity`       |
| `remotion-license`             | Encontrar informações de licença Remotion                                  | `npx dev-marketplace add remotion-license`             |
| `remotion-maps`                | Conhecimento de animação Remotion Map                                      | `npx dev-marketplace add remotion-maps`                |
| `remotion-markup`              | Melhores práticas de conteúdo, animação e efeitos                          | `npx dev-marketplace add remotion-markup`              |
| `remotion-multimedia`          | Interagir com Mediabunny                                                   | `npx dev-marketplace add remotion-multimedia`          |
| `remotion-render`              | Exportar vídeo Remotion, imagem estática, ou timeline OTIO                 | `npx dev-marketplace add remotion-render`              |
| `remotion-saas`                | Construir app com Remotion                                                 | `npx dev-marketplace add remotion-saas`                |
| `remotion-studio`              | Preview de vídeo Remotion                                                  | `npx dev-marketplace add remotion-studio`              |
| `remotion-to-hyperframes`      | Trazer código de vídeo existente para HyperFrames                          | `npx dev-marketplace add remotion-to-hyperframes`      |
| `remotion-upgrade`             | Atualizar Remotion e pacotes relacionados                                  | `npx dev-marketplace add remotion-upgrade`             |
| `remove-animations`            | Encontrar e remover animações desnecessárias                               | `npx dev-marketplace add remove-animations`            |
| `reverse-any-video`            | Reconstruir qualquer vídeo como projeto HyperFrames editável               | `npx dev-marketplace add reverse-any-video`            |
| `review-animations`            | Revisar código de animação e motion                                        | `npx dev-marketplace add review-animations`            |
| `slideshow`                    | Construir slideshow HyperFrames para apresentar ao vivo                    | `npx dev-marketplace add slideshow`                    |
| `sound-design-skill`           | Music beds e sound effects para vídeo                                      | `npx dev-marketplace add sound-design-skill`           |
| `subtitle-skill`               | Validação determinística de legendas, geração SRT/VTT                      | `npx dev-marketplace add subtitle-skill`               |
| `thumbnail-skill`              | Renderização determinística de thumbnails                                  | `npx dev-marketplace add thumbnail-skill`              |
| `video-editing-skill`          | Edição de vídeo determinística                                             | `npx dev-marketplace add video-editing-skill`          |
| `video-production-agent`       | Planejar e produzir vídeo a partir de arquivos fonte                       | `npx dev-marketplace add video-production-agent`       |
| `voice-enhance-skill`          | Limpar voz gravada com engines locais                                      | `npx dev-marketplace add voice-enhance-skill`          |
| `whiteboard-animation`         | Fazer animações de whiteboard                                              | `npx dev-marketplace add whiteboard-animation`         |
| `wrapped-video`                | Fazer vídeos estilo Spotify Wrapped                                        | `npx dev-marketplace add wrapped-video`                |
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

## Estrutura do Repositório

```text
dev-marketplace/
├── bin/
│   └── cli.js            # Runner standalone zero-dependency npx
├── skills/               # Pacotes de skills padronizados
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
├── registry.json         # Índice machine-readable pesquisável
└── package.json          # Definição npm bin
```

---

## Open Source & Licenciamento

Todas as skills e conectores incluídos neste registry são open source e livremente redistribuíveis sob suas respectivas licenças open source (MIT, Apache-2.0, ou compatíveis).

Contribuições, novas skills de agents e conectores da comunidade são bem-vindos via Pull Requests!

---

## Traduções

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
