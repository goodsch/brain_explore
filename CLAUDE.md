<!-- MANUAL -->
# brain_explore — Intelligent Exploration System

*Domain-agnostic tool for structured thinking and knowledge exploration, designed for ADHD brains*

> **Ground Truth:** `docs/IES-SYSTEM-DESIGN.md`
>
> **Document Hierarchy:**
> 1. `docs/IES-SYSTEM-DESIGN.md` — WHY & HOW (cognitive architecture, operating model)
> 2. `docs/UNIFIED-PROJECT-SPEC-2025-12-09.md` — What's active vs archived
> 3. `docs/ARCHITECTURE-AND-INTERACTIONS.md` — Technical APIs and data flows
> 4. `docs/GAP-ANALYSIS-2025-12-09.md` — Implementation status
> 5. `docs/SIYUAN-FOLDER-STRUCTURE.md` — SiYuan notebook organization
>
> **TL;DR:** IES Reader is ACTIVE. Readest is ARCHIVED.

## Four-Layer System

| Layer | Component | Purpose |
|-------|-----------|---------|
| 1 | Knowledge Graph | 179 books → entities/relationships (Neo4j) |
| 2 | Backend APIs | FastAPI, 36 test files, ~28K LOC |
| 3 | SiYuan Plugin | Dashboard, 5 thinking modes, flow exploration |
| 4 | IES Reader | E-book reader with entity overlay and flow panel |

## Project Status

**Phase 2c: 100% Complete** — Cross-app session sync, enrichment pipeline, extraction engine, journey patterns

**Phase 1 Design System: Complete** — Design tokens (158), Storybook v8.5, 6 Phase 1 + 5 foundation components, WCAG AA

**Next:** Visual regression testing with Chromatic, Phase 2 component expansion

## Quick Start

```bash
# Infrastructure (Neo4j, Redis, Qdrant, Calibre, SiYuan)
docker compose up -d

# Backend (port 8081)
cd ies/backend && uv run uvicorn ies_backend.main:app --reload --port 8081

# IES Reader (port 5173)
cd ies/reader && pnpm dev

# SiYuan Plugin (in worktree)
cd .worktrees/siyuan/ies/plugin && pnpm dev

# Storybook (port 6006)
cd ies/reader && pnpm storybook

# Design Tokens
cd ies/design-tokens && npm run build
```

## Project Structure

```
brain_explore/
├── ies/
│   ├── backend/              # FastAPI backend (Layer 2)
│   │   ├── src/ies_backend/
│   │   │   ├── main.py       # App entry, 23 routers registered
│   │   │   ├── config.py     # Env-based settings (IES_ prefix)
│   │   │   ├── api/          # 28 endpoint modules
│   │   │   ├── schemas/      # 28 Pydantic model modules
│   │   │   ├── services/     # 50+ service classes (core logic)
│   │   │   └── extractors/   # PDF, web, YouTube content extraction
│   │   └── tests/            # 36 test files
│   ├── reader/               # IES Reader — React + TypeScript (Layer 4)
│   │   ├── src/
│   │   │   ├── components/   # 18 components (Phase 1 + foundation + flow)
│   │   │   ├── hooks/        # 8 custom hooks
│   │   │   ├── services/     # 10 API client modules
│   │   │   ├── store/        # Zustand state (flowStore.ts)
│   │   │   ├── styles/       # motion.css, design-system.css
│   │   │   └── types/        # API type definitions
│   │   └── .storybook/       # Storybook v8.5 config
│   └── design-tokens/        # @ies/design-tokens v2.0.0
│       ├── tokens/           # Source JSON (colors, spacing, typography, motion)
│       └── dist/             # Built CSS/SCSS/JS/TS outputs
├── library/                  # Python knowledge processing layer
│   ├── graph/                # Neo4j client, entity extraction, reframes
│   ├── ingest/               # chunk.py, embed.py, extract.py
│   └── search/               # hybrid.py (vector + keyword)
├── .worktrees/
│   ├── siyuan/               # SiYuan plugin (feature/siyuan-evolution)
│   └── ies-reader/           # IES Reader (feature/ies-reader-enhancement)
├── docs/                     # 270+ markdown files
│   ├── design/               # 8 design docs + interactive playground
│   └── plans/                # Implementation plans
├── .claude/                  # Claude Code config
│   ├── commands/             # 9 slash commands
│   └── agents/               # 8 agent personas
├── .agents/                  # Multi-agent collaboration (Claude/Codex/Gemini)
└── .github/workflows/        # Chromatic visual regression CI
```

## Key Commands

```bash
# Backend tests
cd ies/backend && uv run pytest
cd ies/backend && uv run pytest -v tests/test_session_state_service.py  # specific

# Lint
cd ies/backend && uv run ruff check src/
cd ies/reader && pnpm lint

# Docker
docker compose up -d      # Start all services
docker compose ps         # Status

# Health checks
curl http://localhost:8081/health

# Git
git log --oneline -10
```

## Worktrees

| Location | Branch | Purpose |
|----------|--------|---------|
| `.` (root) | `master` | Backend APIs only |
| `.worktrees/siyuan/` | `feature/siyuan-evolution` | SiYuan plugin |
| `.worktrees/ies-reader/` | `feature/ies-reader-enhancement` | IES Reader |

**Archived:** `.worktrees/readest/` — DO NOT USE

## Docker Services

| Service | Port(s) | Purpose |
|---------|---------|---------|
| Neo4j | 7474 (browser), 7687 (bolt) | Knowledge graph, auth: `neo4j/brainexplore` |
| Redis | 6379 | Session persistence, journey data |
| Qdrant | 6333, 6334 | Vector search / embeddings |
| Calibre | 8083 | E-book library management |
| SiYuan | 6806 | Note-taking app (auth bypass enabled) |

## Environment Variables

Required (see `.env.example` for full list):
- `ANTHROPIC_API_KEY` — Claude API for extraction and chat
- `OPENAI_API_KEY` — Embeddings for literature linking
- `IES_SIYUAN_TOKEN` — SiYuan authentication token

Key defaults: `IES_NEO4J_PASSWORD=brainexplore`, `IES_BACKEND_PORT=8081`, `IES_USER_ID=chris`, `IES_DOMAIN=therapy`

## Critical Constraints

**DO NOT:**
- Work on features in master branch (use worktrees)
- Skip tests before committing
- Reference Readest in new code (use IES Reader)

**ALWAYS:**
- Check git status before starting
- Run tests after changes
- Check ground truth docs for architecture questions

## On-Demand Resources

| Need | Resource |
|------|----------|
| API endpoints & session state schema | `docs/ARCHITECTURE-AND-INTERACTIONS.md` |
| Implementation status | `docs/GAP-ANALYSIS-2025-12-09.md` |
| SiYuan folder structure | `docs/SIYUAN-FOLDER-STRUCTURE.md` |
| UX/UI Design Package (323KB) | `docs/design/00-design-package-index.md` |
| Design Playground | `docs/design/interactive-design-playground.html` |
| Accessibility (Reduced Motion) | `docs/ACCESSIBILITY-REDUCED-MOTION.md` |
| WCAG Contrast Audit | `docs/WCAG-CONTRAST-AUDIT-2025-12-09.md` |
| User Journey Analysis (67 issues) | `docs/USER-JOURNEY-ANALYSIS-2025-12-09.md` |
| Cross-App Journey Analysis | `docs/CROSS-APP-JOURNEY-ANALYSIS-2025-12-09.md` |
| UX Critique (30 issues) | `docs/UX-CRITIQUE-2025-12-09.md` |
| Flow Mode Redesign | `docs/design/06-flow-mode-blueprint.md` |
| Design Language Guide | `docs/design/04-design-language-guide.md` |
| Implementation Roadmap (12 weeks) | `docs/design/07-implementation-roadmap.md` |
| Calibre integration | `docs/plans/2025-12-04-calibre-integration-design.md` |
| Pass 2/3 pipeline | `docs/plans/2025-12-09-pass-2-relationship-extraction.md` |
| Session sync design | `docs/plans/2025-12-09-context-sync-design.md` |
| Changelog | `docs/CHANGELOG.md` |

## Working Style

Claude acts as project manager. Identify optimal next action and proceed — don't ask what to work on. User will redirect if needed.
<!-- END MANUAL -->

<!-- AUTO-MANAGED: build-commands -->
## Build Commands

| Component | Command |
|-----------|---------|
| Backend | `cd ies/backend && uv run uvicorn ies_backend.main:app --reload --port 8081` |
| Backend Tests | `cd ies/backend && uv run pytest` |
| Backend Lint | `cd ies/backend && uv run ruff check src/` |
| Backend Type Check | `cd ies/backend && uv run mypy src/` |
| IES Reader | `cd ies/reader && pnpm dev` |
| Reader Lint | `cd ies/reader && pnpm lint` |
| Storybook | `cd ies/reader && pnpm storybook` (port 6006) |
| Build Storybook | `cd ies/reader && pnpm build-storybook` |
| Design Tokens | `cd ies/design-tokens && npm run build` |
| Docker | `docker compose up -d` |
| SiYuan Plugin | `cd .worktrees/siyuan/ies/plugin && pnpm dev` |
<!-- END AUTO-MANAGED -->

<!-- AUTO-MANAGED: architecture -->
## Architecture Quick Reference

> **Full details:** See `docs/ARCHITECTURE-AND-INTERACTIONS.md`

### Backend API Routes (23 routers in `main.py`)

| Prefix | Module | Purpose |
|--------|--------|---------|
| `/profile` | `profile` | User profile management |
| `/session` | `session` | Session lifecycle |
| `/question-engine` | `question_engine` | 9 question types |
| `/graph` | `graph`, `book_entities` | Entity search, facets, relationships |
| `/session-state` | `session_state` | Cross-app sync (Redis-backed) |
| `/questions` | `questions` | Question CRUD |
| `/reframes` | `reframe` | Concept metaphors/analogies |
| `/inbox`, `/capture` | `inbox` | Idea capture (dual paths for migration) |
| *(none)* | `context` | Context CRUD, parsing, search |
| *(none)* | `highlights` | Highlight CRUD |
| *(none)* | `highlight_sync` | Reader → SiYuan highlight sync |
| *(none)* | `extraction` | Context-aware entity extraction |
| *(none)* | `books` | Calibre catalog, covers, files |
| *(none)* | `journey` | Journey endpoints |
| *(none)* | `journey_timeline` | Exploration history |
| *(none)* | `journey_patterns` | Pattern analysis, entity clustering |
| *(none)* | `visit_tracking` | "What's new" tracking |
| *(none)* | `thinking` | Thinking modes |
| *(none)* | `flow_session` | Flow mode sessions |
| *(none)* | `conversations` | Conversation management |
| *(none)* | `personal` | Personal graph |
| *(none)* | `sources` | Source document management |
| *(none)* | `sync` | Sync operations |
| *(none)* | `template` | Thinking templates |
| *(none)* | `concept` | Concept management |
| *(none)* | `quick_add` | Quick capture |
| *(none)* | `block_attributes` | SiYuan block metadata |

### Session State API (`/session-state`) — Redis-backed cross-app continuity

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/{user_id}` | Get current session state (404 if none) |
| `PATCH` | `/{user_id}` | Update state (partial, creates if missing) |
| `POST` | `/{user_id}/heartbeat` | Keepalive (updates last_activity_at) |
| `GET` | `/{user_id}/history` | State change history (newest first) |
| `DELETE` | `/{user_id}` | Clear session |
| `GET` | `/{user_id}/continue` | Journey continuity with deep links |
| `GET` | `/{user_id}/is-active` | Check if active (30min timeout) |

### Key Backend Services

**Database Layer:**
- `Neo4jClient` — Async singleton, session context manager, full-text index management
- `RedisClient` — Async singleton with connection pooling

**Core Knowledge:**
- `GraphService` (1,160 LOC) — Entity search, facets, relationships, path finding
- `ExtractionEngine` (600 LOC) — Context-aware LLM entity extraction with Neo4j persistence
- `EnrichmentService` (843 LOC) — Multi-pass pipeline (entities → relationships → LLM)
- `PassageRankingService` — Question-driven passage ranking

**Session & State:**
- `SessionStateService` (477 LOC) — Cross-app sync, journey trail (max 50), reading position (CFI-based), heartbeat, change type detection
- `JourneyLogger` — Centralized event logging to Neo4j
- `JourneyTimelineService` (585 LOC) — Aggregates ContextJourneyEntry + BreadcrumbJourney
- `JourneyPatternService` (446 LOC) — Entity clustering, frequent patterns, recommendations

**Integration:**
- `SiYuanClient` (457 LOC) — SiYuan notebook API
- `CalibreService` — Book catalog integration
- `HighlightSyncService` — Reader → SiYuan sync with journey logging
- `ContextNoteParser` (463 LOC) — SiYuan note parsing

### Domain Model

**14 Entity Types:**
- Domain: Concept, Person, Theory, Framework, Assessment
- Personal: Spark, Insight, Thread, FavoriteProblem, Reframe
- Patterns: Pattern, DynamicPattern, StoryInsight, SchemaBreak

**9 Question Classes:**
Schema-Probe, Boundary, Dimensional, Causal, Counterfactual, Anchor, Perspective-Shift, Meta-Cognitive, Reflective-Synthesis

**Session State Schema:**
- Core: `active_context_id`, `active_question_id`, `current_book` (ReadingPosition)
- Journey: `current_entity_id`, `current_entity_name`, `journey_trail[]`, `last_app_source`
- Timestamps: `last_activity_at`, `created_at`, `updated_at`
- Change types: context_opened, question_selected, book_opened, reading_progress, entity_visited

### IES Reader Architecture

**Tech Stack:** React 19, TypeScript, Vite 7, Zustand 5, epub.js, framer-motion, Lucide icons

**Components (18 total):**
- Phase 1 (6): EntityBadge, QuestionClassBadge, ProgressRing, SearchInput, EntityCard, BreadcrumbTrail
- Foundation (5): Button, Badge, Card, Chip, Input
- Flow (10+): FlowPanel, FlowPanelTabs, JourneyTimeline, QuestionSelector, RelevantPassagesSection, WhatsNewSection, etc.
- Utilities: ErrorBoundary, Reader (epub.js wrapper), LibraryBrowser

**Hooks (8):** useSessionSync (5s/30s polling), useReadingPosition, useEntityLookup, useEntityOverlay, useEntityHighlighter, useFlowLayout, useQuestionSync, useReducedMotion

**State:** flowStore.ts (Zustand) — journeyTrail, lastAppSource, syncStatus, active context/question

**Storybook:** v8.5 + a11y addon, Chromatic visual regression, 4 viewports (375px–1920px), dark theme default

### Design Tokens (`@ies/design-tokens` v2.0.0)

158 tokens across 4 categories, built with Style Dictionary 4.0.1:
- **Colors:** 5-level backgrounds, 5-level text, 8 entity types + bg, 9 question classes + bg, semantic, energy levels, borders, glass
- **Spacing:** 4px base unit (0–128px), semantic radius, breakpoints (480–1536px)
- **Typography:** Inter/Source Serif/JetBrains Mono, Major Third 1.25 scale (12–48px)
- **Motion:** 75–500ms durations, 5 easings, shadows (xs–xl), z-index layers (0–300)
- **WCAG AA:** Primary text 17.60:1 (AAA), secondary 7.45:1, muted 4.74:1
- **Accessibility:** `prefers-reduced-motion` reduces all animations to 0.01ms
- **Build:** `npm run build` → `dist/tokens.{css,scss,js,ts}`

### SiYuan Plugin (`.worktrees/siyuan/ies/plugin/src/`)

- `FlowMode.svelte` (113KB) — Graph exploration
- `ForgeMode.svelte` (110KB) — Structured thinking
- `FlowModeWithErrorHandling.svelte` / `ForgeModeWithErrorHandling.svelte` — Error boundaries
- `ContextSyncService.ts` — Bidirectional session sync (5s visible / 30s hidden polling, last-write-wins)
- `styles/design-system/colors.css` — WCAG AA compliant color system
- `styles/design-system/animations.css` — Motion system with reduced-motion support

### CI/CD

**Chromatic Visual Testing** (`.github/workflows/chromatic.yml`):
- Triggers: push/PR to master (paths: `ies/reader/src/`, `.storybook/`, `ies/design-tokens/`)
- Pipeline: pnpm install → build design tokens → Chromatic with TurboSnap
- Auto-accepts on master merges, exits zero on visual changes

### Backend Dependencies

**Framework:** FastAPI, uvicorn, Pydantic 2, pydantic-settings
**Databases:** neo4j, redis, qdrant-client
**LLM:** anthropic, openai, tiktoken
**Content:** trafilatura, yt-dlp, pypdf, pymupdf, ebooklib, beautifulsoup4, lxml
**Dev:** pytest, pytest-asyncio, pytest-cov, ruff, mypy

### MCP Servers (`.mcp.json`)

| Server | Purpose |
|--------|---------|
| `annas` | Book discovery + download |
| `ebook-mcp` | E-book processing |
| `siyuan-mcp` | SiYuan note access |
| `mcp-sequentialthinking-tools` | Sequential reasoning |
| `clear-thought` | Thoughtbox integration |
| `arxiv` | Research paper access |

### Multi-Agent System (`.agents/`)

3 agents: Claude (project manager), Codex (deep reasoning), Gemini (web research). Message queue with JSON files, shared context in `.agents/context/`.
<!-- END AUTO-MANAGED -->

<!-- AUTO-MANAGED: conventions -->
## Conventions

**Python (Backend):**
- Async-first: all services and API handlers use `async/await`
- Pydantic v2 for all request/response schemas
- Service pattern: thin API routes delegate to service classes
- Neo4j/Redis clients are singletons with connection pooling
- Tests: `pytest` with `asyncio_mode = "auto"`
- Linting: `ruff` (line-length 100, Python 3.10+)
- Type checking: `mypy` (strict mode)

**TypeScript (Reader):**
- React 19 + TypeScript strict
- Zustand for state management
- Lucide for icons
- CSS modules per component (`.tsx` + `.css` pairs)
- Stories for every component (`*.stories.tsx`)
- Design tokens via CSS variables or TypeScript imports

**Accessibility:**
- WCAG AA minimum contrast (4.5:1 normal text, 3.0:1 large)
- `prefers-reduced-motion` support in all animations
- ARIA labels and keyboard navigation on interactive components

**Git:**
- Features developed in worktrees, not master
- Master branch: backend APIs only
<!-- END AUTO-MANAGED -->
