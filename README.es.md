# Dev Marketplace

[![Skills Count](https://img.shields.io/badge/skills-216%20curated-blue.svg?style=flat-square)](https://github.com/kingjethro999/dev-marketplace)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Compatible with Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange?style=flat-square)](https://docs.anthropic.com/en/docs/claude-code)
[![Compatible with Cursor & Antigravity](https://img.shields.io/badge/Agent-Cursor%20%7C%20Antigravity%20%7C%20Codex-purple?style=flat-square)](https://github.com/kingjethro999/dev-marketplace)
[![Vercel Skills Standard](https://img.shields.io/badge/npx%20skills-ready-black?style=flat-square)](https://skills.sh)

Un mercado de desarrolladores de código abierto con **216+ habilidades curadas y probadas en batalla, conectores de servidores de lenguaje (LSP), motores de diseño, verificadores de calidad de código y kits de herramientas de síntesis de video**.

Compatible con **Claude Code**, **Cursor**, **Antigravity (`agy`)**, **Codex**, y cualquier plataforma de agentes que siga la especificación estándar `SKILL.md`.

---

## Inicio Rápido

Instala cualquier habilidad directamente en tu proyecto:

```bash
# Usando el ejecutor integrado del marketplace:
npx dev-marketplace add <nombre-habilidad>

# O usando el estándar abierto skills.sh:
npx skills add kingjethro999/dev-marketplace --skill <nombre-habilidad>
```

### Ejemplos de Instalación

```bash
# Instalar guías de diseño de interfaz de Apple
npx dev-marketplace add apple-design

# Instalar kit de revisión de código y desarrollo dirigido por pruebas
npx dev-marketplace add requesting-code-review test-driven-development systematic-debugging

# Instalar todas las habilidades de Video y Movimiento
npx dev-marketplace add --category "Video & Motion"

# Instalar todos los conectores LSP (TypeScript, Python, Rust, Go, C++, Swift...)
npx dev-marketplace add --category "Connectors & LSP"

# Sincronizar todo el marketplace a tu proyecto:
npx dev-marketplace add --all

# O instalar globalmente en tu directorio de agentes (~/.agents/skills):
npx dev-marketplace add --all --global
```

---

## Comandos CLI

| Comando                                         | Descripción                                                                                                  |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `npx dev-marketplace list`                      | Explorar y filtrar todas las habilidades disponibles por palabra clave o categoría                           |
| `npx dev-marketplace add <nombre...>`           | Copiar habilidades específicas a tu proyecto actual (`.agents/skills`, `.claude/skills`, o `.gemini/skills`) |
| `npx dev-marketplace add --all`                 | Instalar todas las 216+ habilidades del marketplace de una vez                                               |
| `npx dev-marketplace add --category "<nombre>"` | Instalar todas las habilidades de una categoría específica                                                   |
| `npx dev-marketplace info <nombre>`             | Inspeccionar descripción completa, frontmatter y contenido de archivos                                       |
| `npx dev-marketplace categories`                | Listar todas las categorías del marketplace y sus conteos                                                    |

---

## Catálogo del Marketplace (216 Habilidades y Conectores)

### Revisión de Código y Calidad (18 habilidades)

| Habilidad                        | Descripción                                                                                                                       | Instalación                                              |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `claude-security`                | Poner un equipo de agentes a trabajar como investigadores de seguridad                                                            | `npx dev-marketplace add claude-security`                |
| `pr-review-toolkit`              | Colección completa de agentes especializados para revisión exhaustiva de PR                                                       | `npx dev-marketplace add pr-review-toolkit`              |
| `qc-skill`                       | Control de calidad determinista / validación de medios                                                                            | `npx dev-marketplace add qc-skill`                       |
| `receiving-code-review`          | Usar al recibir retroalimentación de revisión de código                                                                           | `npx dev-marketplace add receiving-code-review`          |
| `requesting-code-review`         | Usar al completar tareas, antes de fusionar                                                                                       | `npx dev-marketplace add requesting-code-review`         |
| `security`                       | Revisar código para problemas de seguridad                                                                                        | `npx dev-marketplace add security`                       |
| `security-and-hardening`         | Endurece código contra vulnerabilidades                                                                                           | `npx dev-marketplace add security-and-hardening`         |
| `systematic-debugging`           | Usar al encontrar cualquier error o fallo de prueba                                                                               | `npx dev-marketplace add systematic-debugging`           |
| `test-driven-development`        | Usar al implementar cualquier característica o corrección                                                                         | `npx dev-marketplace add test-driven-development`        |
| `verification-before-completion` | Usar antes de reclamar que el trabajo está completo                                                                               | `npx dev-marketplace add verification-before-completion` |
| `leak-spots`                     | Detectar secretos filtrados en historial Git usando Periderm CLI                                                                  | `npx dev-marketplace add leak-spots`                     |
| `branch-sec`                     | Forzar protección de ramas, commits firmados, checks Periderm                                                                     | `npx dev-marketplace add branch-sec`                     |
| `cyber-sec`                      | Kit de ciberseguridad: modelado de amenazas, OWASP, auditoría cripto                                                              | `npx dev-marketplace add cyber-sec`                      |
| `repo-sec`                       | Endurecimiento de seguridad de repositorio: commits firmados, protección de ramas, escaneo de secretos, auditoría de dependencias | `npx dev-marketplace add repo-sec`                       |
| `botid`                          | Protect routes and server actions from automated bots with Vercel BotID                                                           | `npx dev-marketplace add botid`                          |
| `client-side-security`           | Browser security with CSP, Trusted Types, SRI, and XSS protections                                                                | `npx dev-marketplace add client-side-security`           |
| `vercel-firewall`                | Automatic DDoS mitigation, Vercel WAF rules, and rate limiting                                                                    | `npx dev-marketplace add vercel-firewall`                |
| `verification`                   | End-to-end full-story verification of built application features                                                                  | `npx dev-marketplace add verification`                   |

### Conectores y LSP (17 habilidades)

| Habilidad           | Descripción                                                          | Instalación                                 |
| ------------------- | -------------------------------------------------------------------- | ------------------------------------------- |
| `clangd-lsp`        | Servidor de lenguaje C/C++ (clangd) para Claude Code                 | `npx dev-marketplace add clangd-lsp`        |
| `context7-mcp`      | Referencias de API de librerías/frameworks y ejemplos de código      | `npx dev-marketplace add context7-mcp`      |
| `csharp-lsp`        | Servidor de lenguaje C# para Claude Code                             | `npx dev-marketplace add csharp-lsp`        |
| `gopls-lsp`         | Servidor de lenguaje Go para Claude Code                             | `npx dev-marketplace add gopls-lsp`         |
| `jdtls-lsp`         | Servidor de lenguaje Java (Eclipse JDT.LS) para Claude Code          | `npx dev-marketplace add jdtls-lsp`         |
| `kotlin-lsp`        | Servidor de lenguaje Kotlin para Claude Code                         | `npx dev-marketplace add kotlin-lsp`        |
| `lua-lsp`           | Servidor de lenguaje Lua para Claude Code                            | `npx dev-marketplace add lua-lsp`           |
| `mcp-server-dev`    | Habilidades para diseñar y construir servidores MCP                  | `npx dev-marketplace add mcp-server-dev`    |
| `mcp-tunnels`       | Conectar Claude a un servidor MCP en tu red privada                  | `npx dev-marketplace add mcp-tunnels`       |
| `php-lsp`           | Servidor de lenguaje PHP (Intelephense) para Claude Code             | `npx dev-marketplace add php-lsp`           |
| `pyright-lsp`       | Servidor de lenguaje Python (Pyright) para Claude Code               | `npx dev-marketplace add pyright-lsp`       |
| `ruby-lsp`          | Servidor de lenguaje Ruby para Claude Code                           | `npx dev-marketplace add ruby-lsp`          |
| `rust-analyzer-lsp` | Servidor de lenguaje Rust para Claude Code                           | `npx dev-marketplace add rust-analyzer-lsp` |
| `swift-lsp`         | Servidor de lenguaje Swift (SourceKit-LSP) para Claude Code          | `npx dev-marketplace add swift-lsp`         |
| `typescript-lsp`    | Servidor de lenguaje TypeScript/JavaScript para Claude Code          | `npx dev-marketplace add typescript-lsp`    |
| `marketplace`       | Discover, install, and manage integrations via Vercel Marketplace    | `npx dev-marketplace add marketplace`       |
| `vercel-connect`    | Obtain scoped credentials for connected services with Vercel Connect | `npx dev-marketplace add vercel-connect`    |

### Diseño y UI (17 habilidades)

| Habilidad             | Descripción                                                                 | Instalación                                   |
| --------------------- | --------------------------------------------------------------------------- | --------------------------------------------- |
| `apple-design`        | Enfoque de Apple para diseño de interfaz y movimiento fluido                | `npx dev-marketplace add apple-design`        |
| `break-ui`            | Probar UI con datos de peor caso                                            | `npx dev-marketplace add break-ui`            |
| `design-mobile-apps`  | Diseñar pantallas de apps móviles con Sleek                                 | `npx dev-marketplace add design-mobile-apps`  |
| `emil-design-eng`     | Filosofía de ingeniería de diseño de Emil Kowalski                          | `npx dev-marketplace add emil-design-eng`     |
| `figma`               | Traer Figma a video HyperFrames                                             | `npx dev-marketplace add figma`               |
| `figma-designer`      | Diseñar en Figma con variables reales y auto layout                         | `npx dev-marketplace add figma-designer`      |
| `firecrawl-build`     | Integración Firecrawl para datos web                                        | `npx dev-marketplace add firecrawl-build`     |
| `gestures`            | Construir interacciones drag, swipe y sheet                                 | `npx dev-marketplace add gestures`            |
| `impeccable`          | Diseñar, criticar, auditar, pulir interfaces frontend                       | `npx dev-marketplace add impeccable`          |
| `improve`             | Inspeccionar codebase como asesor senior, producir planes de implementación | `npx dev-marketplace add improve`             |
| `landing-page-design` | Sistema completo para landing pages de alta conversión                      | `npx dev-marketplace add landing-page-design` |
| `learn-taste`         | Convertir correcciones de diseño en reglas en DESIGN.md                     | `npx dev-marketplace add learn-taste`         |
| `pick-ui-library`     | Elegir la librería correcta para tareas frontend                            | `npx dev-marketplace add pick-ui-library`     |
| `prototype`           | Construir múltiples versiones de UI detrás de un selector visual            | `npx dev-marketplace add prototype`           |
| `frontend-design`     | Distinctive, intentional visual design direction and non-templated UI craft | `npx dev-marketplace add frontend-design`     |
| `glassmorphism`       | Frosted glass and Apple Liquid Glass UI styling with accessible contrast    | `npx dev-marketplace add glassmorphism`       |
| `micro-interaction`   | Hover/press feedback, toggles, toasts, modals, and layout transitions       | `npx dev-marketplace add micro-interaction`   |

### Herramientas de Desarrollo e IA (64 habilidades)

| Habilidad                        | Descripción                                                                 | Instalación                                              |
| -------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------- |
| `artifacts-skill`                | Ejecución y verificación local-first para artefactos reales                 | `npx dev-marketplace add artifacts-skill`                |
| `ask-emil`                       | Router sobre las habilidades en este repo                                   | `npx dev-marketplace add ask-emil`                       |
| `ask-sonner`                     | Guía de Sonner, la librería React toast                                     | `npx dev-marketplace add ask-sonner`                     |
| `brainstorming`                  | Usar antes de cualquier trabajo creativo                                    | `npx dev-marketplace add brainstorming`                  |
| `caveman`                        | Modo voz cavernícola conciso                                                | `npx dev-marketplace add caveman`                        |
| `choreograph`                    | Coordinar elementos que animan juntos                                       | `npx dev-marketplace add choreograph`                    |
| `claude-md-management`           | Herramientas para mantener y mejorar archivos CLAUDE.md                     | `npx dev-marketplace add claude-md-management`           |
| `color-grading`                  | Corrección/grading de color determinista                                    | `npx dev-marketplace add color-grading`                  |
| `feature-dev`                    | Flujo de trabajo completo de desarrollo de características                  | `npx dev-marketplace add feature-dev`                    |
| `find-skills`                    | Descubrir e instalar habilidades de agentes                                 | `npx dev-marketplace add find-skills`                    |
| `finishing-a-development-branch` | Decidir cómo integrar trabajo completado                                    | `npx dev-marketplace add finishing-a-development-branch` |
| `html-demo`                      | Mostrar app funcionando en página web via simulación HTML                   | `npx dev-marketplace add html-demo`                      |
| `imagemagick-skill`              | Edición de imágenes local con ImageMagick                                   | `npx dev-marketplace add imagemagick-skill`              |
| `ingest-skill`                   | Descargar tarjetas de cámara y grabadoras de forma segura                   | `npx dev-marketplace add ingest-skill`                   |
| `mobile-native`                  | Hacer que app web se sienta nativa en móvil                                 | `npx dev-marketplace add mobile-native`                  |
| `product-demo`                   | Grabar videos demo de producto pulidos                                      | `npx dev-marketplace add product-demo`                   |
| `product-film`                   | Hacer cortometrajes de producto                                             | `npx dev-marketplace add product-film`                   |
| `publish-skill`                  | Subir entregables terminados a plataformas                                  | `npx dev-marketplace add publish-skill`                  |
| `reverse-engineer-anything`      | Ingeniería inversa de native, managed, Electron, firmware                   | `npx dev-marketplace add reverse-engineer-anything`      |
| `skillpact`                      | Escribir y verificar contratos SkillPact                                    | `npx dev-marketplace add skillpact`                      |
| `slide-sync-skill`               | Encontrar cambios de diapositivas en grabaciones, crear capítulos           | `npx dev-marketplace add slide-sync-skill`               |
| `stepcap`                        | Trabajar con carpetas de grabación stepcap                                  | `npx dev-marketplace add stepcap`                        |
| `style-sampling`                 | Hacer nuevos episodios en estilos de video probados                         | `npx dev-marketplace add style-sampling`                 |
| `transcription-skill`            | Transcribir voz en archivos audio/video                                     | `npx dev-marketplace add transcription-skill`            |
| `website-scroll`                 | Grabar scroll de arriba a abajo de cualquier página web                     | `npx dev-marketplace add website-scroll`                 |
| `write-swift`                    | Cómo escribir Swift moderno bien                                            | `npx dev-marketplace add write-swift`                    |
| `writing-skills`                 | Crear, editar, verificar habilidades antes de despliegue                    | `npx dev-marketplace add writing-skills`                 |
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

### Ingeniería y Flujo de Trabajo (28 habilidades)

| Habilidad                            | Descripción                                                                                   | Instalación                                                  |
| ------------------------------------ | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| `code-modernization`                 | Modernizar codebases legacy con prueba                                                        | `npx dev-marketplace add code-modernization`                 |
| `commit-commands`                    | Optimizar flujo de trabajo git                                                                | `npx dev-marketplace add commit-commands`                    |
| `diagnosing-superpowers`             | Diagnosticar por qué una sesión superpowers falló                                             | `npx dev-marketplace add diagnosing-superpowers`             |
| `dispatching-parallel-agents`        | Ejecutar 2+ tareas independientes en paralelo                                                 | `npx dev-marketplace add dispatching-parallel-agents`        |
| `executing-plans`                    | Ejecutar planes de implementación inline                                                      | `npx dev-marketplace add executing-plans`                    |
| `hookify`                            | Crear hooks personalizados para prevenir comportamientos no deseados                          | `npx dev-marketplace add hookify`                            |
| `ralph-loop`                         | Técnica Ralph Wiggum para desarrollo AI iterativo                                             | `npx dev-marketplace add ralph-loop`                         |
| `session-report`                     | Conector y herramientas para session-report                                                   | `npx dev-marketplace add session-report`                     |
| `subagent-driven-development`        | Ejecutar planes de implementación con tareas independientes                                   | `npx dev-marketplace add subagent-driven-development`        |
| `using-git-worktrees`                | Iniciar trabajo de característica con aislamiento                                             | `npx dev-marketplace add using-git-worktrees`                |
| `using-superpowers`                  | Establecer cómo encontrar y usar habilidades                                                  | `npx dev-marketplace add using-superpowers`                  |
| `writing-plans`                      | Escribir planes antes de tocar código                                                         | `npx dev-marketplace add writing-plans`                      |
| `launch-ready`                       | Verificación pre-lanzamiento con escaneo y revisión Periderm CLI                              | `npx dev-marketplace add launch-ready`                       |
| `commit-hook`                        | Git hooks con integración Periderm CLI                                                        | `npx dev-marketplace add commit-hook`                        |
| `ci-cd`                              | Analizador/generador de pipelines CI/CD: GitHub Actions, GitLab CI, CircleCI, Azure Pipelines | `npx dev-marketplace add ci-cd`                              |
| `access-protected-vercel-deployment` | Access and test deployments protected by Vercel Auth or SSO                                   | `npx dev-marketplace add access-protected-vercel-deployment` |
| `bootstrap`                          | Project bootstrapping orchestrator for Vercel-linked repositories                             | `npx dev-marketplace add bootstrap`                          |
| `cdn-caching`                        | Debug and optimize Vercel CDN caching, hit rates, and revalidation                            | `npx dev-marketplace add cdn-caching`                        |
| `custom-metrics`                     | Emit and query custom observability metrics on Vercel                                         | `npx dev-marketplace add custom-metrics`                     |
| `deployments-cicd`                   | Vercel deployments, preview promotions, and CI/CD pipelines                                   | `npx dev-marketplace add deployments-cicd`                   |
| `domains`                            | Search, register, connect, transfer, and renew domains on Vercel                              | `npx dev-marketplace add domains`                            |
| `env-vars`                           | Manage Vercel environment variables and `.env` workflows safely                               | `npx dev-marketplace add env-vars`                           |
| `microfrontends`                     | Build, configure, and deploy microfrontends on Vercel                                         | `npx dev-marketplace add microfrontends`                     |
| `offload-to-sandbox`                 | Offload heavy builds, test suites, and experiments to sandboxes                               | `npx dev-marketplace add offload-to-sandbox`                 |
| `routing-middleware`                 | Vercel Routing Middleware for request interception and rewrites                               | `npx dev-marketplace add routing-middleware`                 |
| `vercel-cli`                         | Vercel CLI workflows for deploying, linking, and environment management                       | `npx dev-marketplace add vercel-cli`                         |
| `vercel-schedules`                   | Cron schedules for functions, routes, and queues on Vercel                                    | `npx dev-marketplace add vercel-schedules`                   |
| `vercel-tracing`                     | OpenTelemetry instrumentation and trace querying on Vercel                                    | `npx dev-marketplace add vercel-tracing`                     |

### Video y Movimiento (72 habilidades)

| Habilidad                      | Descripción                                                                | Instalación                                            |
| ------------------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------ |
| `animate`                      | Construir animaciones desde cero                                           | `npx dev-marketplace add animate`                      |
| `animate-expo`                 | Construir animaciones en React Native y Expo                               | `npx dev-marketplace add animate-expo`                 |
| `animation-performance`        | Mantener animaciones web dentro del presupuesto de frames                  | `npx dev-marketplace add animation-performance`        |
| `animation-vocabulary`         | Glosario inverso para efectos de movimiento                                | `npx dev-marketplace add animation-vocabulary`         |
| `audio-production`             | Ejecución determinista de producción de audio                              | `npx dev-marketplace add audio-production`             |
| `blender-skill`                | Inspeccionar, convertir, optimizar, renderizar assets 3D                   | `npx dev-marketplace add blender-skill`                |
| `diagram-animation`            | Animar diagramas, flowcharts, charts                                       | `npx dev-marketplace add diagram-animation`            |
| `dubbing`                      | Hablar texto con TTS local, poner en video                                 | `npx dev-marketplace add dubbing`                      |
| `explainer-video`              | Hacer videos explicativos                                                  | `npx dev-marketplace add explainer-video`              |
| `ffmpeg-skill`                 | Editar video/audio con FFmpeg local                                        | `npx dev-marketplace add ffmpeg-skill`                 |
| `find-animation-opportunities` | Buscar lugares que deberían animar                                         | `npx dev-marketplace add find-animation-opportunities` |
| `hyperframes`                  | Hacer, editar, animar o renderizar video con HyperFrames                   | `npx dev-marketplace add hyperframes`                  |
| `hyperframes-cli`              | HyperFrames CLI - scaffold, check, edit, render                            | `npx dev-marketplace add hyperframes-cli`              |
| `hyperframes-registry`         | 450+ bloques HyperFrames listos                                            | `npx dev-marketplace add hyperframes-registry`         |
| `hyperframes-skill`            | Renderizar video desde escenas HTML con HyperFrames                        | `npx dev-marketplace add hyperframes-skill`            |
| `improve-animations`           | Auditar código de movimiento, producir planes de mejora                    | `npx dev-marketplace add improve-animations`           |
| `isometric-animation`          | Hacer animaciones isométricas                                              | `npx dev-marketplace add isometric-animation`          |
| `media-analysis`               | Medir hechos deterministas sobre archivos multimedia                       | `npx dev-marketplace add media-analysis`               |
| `media-use`                    | Obtener o crear media para videos HyperFrames                              | `npx dev-marketplace add media-use`                    |
| `motion-graphics`              | Renderizado determinista de motion graphics                                | `npx dev-marketplace add motion-graphics`              |
| `nle-bridge-skill`             | Pasar ediciones a Premiere Pro o DaVinci Resolve                           | `npx dev-marketplace add nle-bridge-skill`             |
| `remotion-best-practices`      | Router para todas las habilidades Remotion                                 | `npx dev-marketplace add remotion-best-practices`      |
| `remotion-captions`            | Transcripción, visualización, animación de subtítulos                      | `npx dev-marketplace add remotion-captions`            |
| `remotion-create`              | Crear un nuevo video Remotion                                              | `npx dev-marketplace add remotion-create`              |
| `remotion-docs`                | Buscar documentación Remotion                                              | `npx dev-marketplace add remotion-docs`                |
| `remotion-ffmpeg-skill`        | Motion graphics en footage real con Remotion                               | `npx dev-marketplace add remotion-ffmpeg-skill`        |
| `remotion-interactivity`       | Estructurar markup Remotion para edición en Studio                         | `npx dev-marketplace add remotion-interactivity`       |
| `remotion-license`             | Encontrar información de licencia Remotion                                 | `npx dev-marketplace add remotion-license`             |
| `remotion-maps`                | Conocimiento de animación Remotion Map                                     | `npx dev-marketplace add remotion-maps`                |
| `remotion-markup`              | Mejores prácticas de contenido, animación y efectos                        | `npx dev-marketplace add remotion-markup`              |
| `remotion-multimedia`          | Interactuar con Mediabunny                                                 | `npx dev-marketplace add remotion-multimedia`          |
| `remotion-render`              | Exportar video Remotion, imagen fija, o timeline OTIO                      | `npx dev-marketplace add remotion-render`              |
| `remotion-saas`                | Construir una app con Remotion                                             | `npx dev-marketplace add remotion-saas`                |
| `remotion-studio`              | Previsualizar un video Remotion                                            | `npx dev-marketplace add remotion-studio`              |
| `remotion-to-hyperframes`      | Traer código de video existente a HyperFrames                              | `npx dev-marketplace add remotion-to-hyperframes`      |
| `remotion-upgrade`             | Actualizar Remotion y paquetes relacionados                                | `npx dev-marketplace add remotion-upgrade`             |
| `remove-animations`            | Encontrar y eliminar animaciones innecesarias                              | `npx dev-marketplace add remove-animations`            |
| `reverse-any-video`            | Reconstruir cualquier video como proyecto HyperFrames editable             | `npx dev-marketplace add reverse-any-video`            |
| `review-animations`            | Revisar código de animación y movimiento                                   | `npx dev-marketplace add review-animations`            |
| `slideshow`                    | Construir slideshow HyperFrames para presentar en vivo                     | `npx dev-marketplace add slideshow`                    |
| `sound-design-skill`           | Camas de música y efectos de sonido para video                             | `npx dev-marketplace add sound-design-skill`           |
| `subtitle-skill`               | Validación determinista de subtítulos, generación SRT/VTT                  | `npx dev-marketplace add subtitle-skill`               |
| `thumbnail-skill`              | Renderizado determinista de thumbnails                                     | `npx dev-marketplace add thumbnail-skill`              |
| `video-editing-skill`          | Edición de video determinista                                              | `npx dev-marketplace add video-editing-skill`          |
| `video-production-agent`       | Planificar y producir video desde archivos fuente                          | `npx dev-marketplace add video-production-agent`       |
| `voice-enhance-skill`          | Limpiar voz grabada con engines locales                                    | `npx dev-marketplace add voice-enhance-skill`          |
| `whiteboard-animation`         | Hacer animaciones de pizarra                                               | `npx dev-marketplace add whiteboard-animation`         |
| `wrapped-video`                | Hacer videos estilo Spotify Wrapped                                        | `npx dev-marketplace add wrapped-video`                |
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

## Estructura del Repositorio

```text
dev-marketplace/
├── bin/
│   └── cli.js            # Ejecutor standalone zero-dependency npx
├── skills/               # Paquetes de habilidades estandarizados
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
├── registry.json         # Índice machine-readable buscable
└── package.json          # Definición npm bin
```

---

## Código Abierto y Licencias

Todas las habilidades y conectores incluidos en este registro son de código abierto y libremente redistribuibles bajo sus respectivas licencias de código abierto (MIT, Apache-2.0, o compatibles).

¡Contribuciones, nuevas habilidades de agentes y conectores de la comunidad son bienvenidos via Pull Requests!

---

## Traducciones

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
