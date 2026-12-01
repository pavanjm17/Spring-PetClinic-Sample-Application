# ATMA StratInt v2.0

**Autonomous Strategic Intelligence Platform**

ATMA StratInt is an enterprise OSINT platform that combines multi-source data collection, AI-powered analysis, real-time geospatial visualization, and structured research workflows in a single operator console. The stack includes a Go backend, React/TypeScript frontend (World Monitor + Intelligence Notebook), 60+ map intelligence layers, WebSocket streaming, Memgraph knowledge graph, and flexible deployment (on-premises, hybrid, or cloud) with zero-GPU inference.

---

## Table of Contents

- [Features](#features)
- [Intelligence Notebook](#intelligence-notebook)
- [Notebook Manual Test Guide](#notebook-manual-test-guide)
- [Quick Start](#quick-start)
- [Demo Mode](#demo-mode)
- [Project Structure](#project-structure)
- [Architecture](#architecture)
- [Make Commands](#make-commands)
- [Development Scripts](#development-scripts)
- [Testing](#testing)
- [Environment](#environment)
- [Competitive Positioning](#competitive-positioning)
- [Documentation](#documentation)
- [Demo Presentation](#demo-presentation)

---

## Features

### World Monitor (Interactive Map)

- **60+ intelligence layers** across conflict, nuclear, infrastructure, transportation, cyber, environmental, social/political, economic, sanctions, and communications domains (see [docs/LAYER_SOURCE_MATRIX.md](docs/LAYER_SOURCE_MATRIX.md) for per-layer data contracts)
- **Layer presets** — Analyst, Executive, and Minimal views for different audiences
- **Live tracking** — ADS-B flight tracking, maritime AIS, military activity
- **Historical playback** — Time-scrub through events (1h → 30d ranges)
- **Regional focus** — Global, Americas, MENA, Europe, Asia, LatAm, Africa, Oceania
- **Country drill-down** — Threat summary, instability indices, and country-specific intel

### Intel Rail (Real-Time Panels)

| Tab | Capability |
|-----|------------|
| **Intel** | Live intelligence feed with entity linking, credibility scoring, and one-click OSINT import |
| **Alerts** | Severity-ranked alerts with acknowledge/resolve workflow |
| **News** | Aggregated news digest with source filtering |
| **AI** | NLP insights — sentiment, entities, threat assessment |
| **Watch** | Country monitor scheduler and watchlists |
| **Engine** | Intel engine queries, correlation, and structural gap analysis with web research |
| **Markets** | Macro radar, prediction markets, financial indicators |
| **Layers** | Specialized intel panels tied to active map layers |

### Power Tools

| Tool | Description |
|------|-------------|
| **God Mode** | Rapid country scan and deep-dive intelligence overlay |
| **Truth Hub** | Collaborative fact-checking, source verification, and narrative forensics |
| **Briefing** | Auto-generated daily/weekly intelligence briefings (HTML, Markdown, PDF) |
| **Route Explorer** | Geospatial route analysis for logistics and risk |
| **Scenario Engine** | What-if scenario modeling for geopolitical events |
| **Aviation Intel** | Dedicated aviation operations panel |
| **BYOAPI** | Bring-your-own external API connectors |
| **BYOB (LLM Chat)** | Integrated LLM assistant for analyst queries |
| **OSINT Sources** | Manage and filter intelligence source feeds |
| **RBAC Manager** | Role-based access control, field-level permissions, and SCI-style compartments |

See **[Intelligence Notebook](#intelligence-notebook)** for the structured research workspace (`/notebook`).

### Operator Experience

- **Command palette** (`⌘K`) — Fuzzy search for countries, workspaces, layers, tools, and time ranges
- **Custom workspaces** — Save layer presets, region focus, and keyboard bindings
- **Stealth mode** (`H`) — Hide UI chrome for wall-display / NOC presentations
- **Live mode** — Real-time WebSocket streaming with breaking alert banners
- **DEFCON indicator** — Global threat posture at a glance
- **Data freshness** — Per-source health and layer staleness indicators
- **Themes** — Light, dark, NOC (ultra-dark), and high-contrast modes

### Backend & Enterprise

- **Authentication** — JWT + MFA, SSO/SAML/OIDC (Okta, Azure AD, Google, Auth0)
- **NLP pipeline** — NER, sentiment, classification, summarization (9 languages)
- **Predictive analytics** — Forecasting, anomaly detection, risk scoring
- **Connectors** — ADS-B, AIS/maritime, sanctions (OFAC/UN/EU/UK), news, cyber CTI
- **Knowledge graph** — Memgraph community detection, entity neighborhoods, path queries
- **Collaboration** — Shared investigations (notebook + map), comments, map annotations
- **Workflow automation** — IFTTT-style rules with triggers, conditions, and actions
- **Scheduled reporting** — Cron-based PDF/HTML/CSV report delivery
- **Audit logging** — Immutable HMAC-SHA256 tamper-evident audit trail
- **Rate limiting** — Redis sliding-window per user/IP/endpoint

---

## Intelligence Notebook

Structured research workspace for building defensible assessments — theories, statements, and sources on an interactive canvas, with optional analytic rigor tools for teams that need them. Open **http://localhost:5173/notebook** after starting the dev stack.

### Phase A/B — Defensible research

| Capability | Description |
|------------|-------------|
| **Research canvas** | Visual workspace for theories, statements, and sources with drag-and-drop layout and contextual detail panels |
| **Rich sources** | Attach text, links, images, PDFs, and documents; files stored in MinIO with type detection and inline previews |
| **Source trust** | Simple high/medium/low trust ratings (Admiralty codes available under advanced options) |
| **Executive brief** | Auto-generated summary report from verified statements |
| **Stress-test tools** | Optional ACH matrix, indicators, premortem, devil's advocate, and change-over-time diff |
| **Claim lifecycle** | Draft → verified workflow with confidence breakdown and position threads |
| **Templates** | Start investigations from pre-built analytic templates |
| **Pattern-of-life** | Vessel anomaly detection with recent-alerts panel (Phase B) |

### Phase C — Institutional scale

| Capability | Description |
|------------|-------------|
| **11 report formats** | Schema-locked ISR reports (Executive Brief, SITREP, Strategic Intelligence Report, Warning, Estimate, Collection Requirements, Spot, INTSUM, Threat Assessment, Decision Memo, Analytic Line) — see [ISR Report Format Catalog](docs/docs/ISR_Report_Format_Catalog.md) |
| **Decision-action coupling** | Record actions taken and outcomes against decisions; reliability feedback loop |
| **Persistent intelligence memory** | Re-validation triggers when new intel matches watched entities |
| **Pattern library** | Cross-investigation entity recurrence and anomaly convergence browser |
| **Evidence freshness** | Time-decay scores on sources; stale investigation and claim warnings |
| **Compartments** | SCI-style compartment tags on users and investigations with read-down enforcement |
| **Canvas discipline** | Sticky notes with spatial decay, LOD clustering at low zoom, server-backed layout sync |
| **Federation (dev)** | Optional read-only Memgraph peer via `MEMGRAPH_FEDERATION_PEERS` |

Plain-language UI defaults; advanced rigor tools are collapsed under **Stress-test (optional)**.

**Workflow:** Add a **theory** → add **statements** to test → attach **sources** (text, URL, or file upload) → optionally run stress-test tools → record a **decision** and track **action/outcome** → generate reports from verified statements.

**Backend:** Investigation metadata in PostgreSQL; analytic subgraph (theories, statements, evidence, ACH, indicators, decisions, triggers) in Memgraph; uploaded files in MinIO.

**Frontend:** `atma-frontend/src/notebook/` — canvas, synthesis sidebar, evidence attach form, Phase B widgets, pattern browser, report generation panel, decision outcome panel, revalidation panel.

Full specification: [docs/docs/ATMA-Intelligence-Notebook-Review-and-Spec.md](docs/docs/ATMA-Intelligence-Notebook-Review-and-Spec.md) · Build plan: [version 1.2 plan.md](version%201.2%20plan.md)

---

## Notebook Manual Test Guide

Use this checklist after starting the dev stack to verify Phase C end-to-end. Log in as **analyst@local.test** / **devpass123** (or admin).

### 0. Start the stack

```bash
colima start   # macOS, if Docker is not already running
cp .env.example .env
make migrate   # includes migration 012 (compartments)
docker compose -f docker-compose.dev.yml up --build -d
```

If port **8080** is already in use, run the API on another host port and keep frontend in sync:

```bash
APP_PORT=8081 docker compose -f docker-compose.dev.yml up --build -d api atma-frontend
```

Open **http://localhost:5173/notebook**.

### 1. Baseline investigation (Phase A/B)

1. Create an investigation from the notebook index.
2. Add a **theory**, a **statement**, and attach **source** evidence (text or file).
3. Advance the statement lifecycle toward **verified** (attach enough evidence; use lifecycle controls).
4. Open the **canvas** — drag nodes, zoom out to confirm LOD clustering, add a sticky note.
5. Expand **Stress-test (optional)** — save an ACH row, an indicator, or run devil's advocate.
6. Generate an **Executive Brief** from the synthesis/report panel.

### 2. Freshness & staleness (C8)

1. Open the investigation — check the evidence ledger for **freshness badges** (green/amber/red).
2. Call or use UI for staleness: investigation header / list should show **stale** warnings when inactive or claims need re-validation.
3. API: `GET /api/v1/investigations/:id/staleness`

### 3. Decisions & outcomes (C1)

1. In **Phase B** panel, create a **decision** linked to verified statements.
2. Open **Decision outcome** — record **action taken**, then **outcome** (success/partial/failure).
3. Confirm reliability score appears on the decision timeline.
4. API: `PATCH /api/v1/decisions/:id/action`, `PATCH /api/v1/decisions/:id/outcome`, `GET /api/v1/investigations/:id/decision-feedback`

### 4. Persistent memory (C4)

1. Entities are linked automatically: creating a statement (or promoting a sticky note) syncs the
   investigation watchlist from entity mentions in statement text (`SyncWatchlist`). There is no
   dedicated entity-browser UI yet; to link an entity explicitly, mention it in a statement or use
   `POST /api/v1/intelligence/ontology/entities` + claim text referencing it.
2. Update or merge an entity (`PATCH /api/v1/intelligence/ontology/entities/:id`) to simulate new intel.
3. Return to the investigation header — **revalidation** banner should list pending triggers.
4. Acknowledge a trigger, then run **revalidate all** from the revalidation panel.

### 5. Pattern library (C2)

1. From the notebook index sidebar, open **Cross-investigation patterns**.
2. With multiple investigations sharing entities, confirm **entity recurrence** rows appear.
3. Dismiss a false-positive pattern and confirm it stays dismissed.

### 6. Reports (C5)

1. Open **Reports** in the synthesis panel — pick a format (e.g. **SITREP**, **Warning report**).
2. Generate from verified statements; confirm JSON renders in the report view.
3. API: `POST /api/v1/investigations/:id/reports/:format` (requires `investigation:publish`)

All format slugs: `executive-brief`, `sitrep`, `strategic_intelligence_report`, `warning_report`, `intelligence_estimate`, `collection_requirements`, `spot_report`, `intsum`, `threat_assessment`, `decision_memo`, `analytic_line`.

### 7. Compartments (C3)

1. Log in as **admin@local.test**.
2. Open **RBAC Manager** — assign compartment codes to a user and set clearance.
3. Tag an investigation with a compartment on create.
4. Log in as a user **without** that compartment — confirm the investigation is inaccessible.

### 8. Federation (C6, optional)

1. Uncomment / enable `memgraph-peer` in `docker-compose.dev.yml`.
2. Set `MEMGRAPH_FEDERATION_PEERS=peer=bolt://memgraph-peer:7687` on the API service.
3. Restart API — entity resolution should fan out read-only queries to the peer.

---

## Quick Start

### Prerequisites

- **Go** 1.25+
- **Node.js** 20+ and **pnpm** 9+ (for frontend, or use the Docker dev frontend service)
- **Docker** & Docker Compose
- **migrate** CLI (database migrations, host-only backend workflow)
- **air** (optional — hot reload)
- **Colima** (recommended on macOS if Docker Desktop is not installed — run `colima start` before compose)

### Backend only

```bash
# 1. Copy environment configuration
cp .env.example .env

# 2. Start infrastructure (PostgreSQL, Redis, RabbitMQ, MinIO, Memgraph)
make docker-up

# 3. Run database migrations
make migrate

# 4. Start the API server
make run
```

> For local development, ensure `.env` uses `POSTGRES_HOST=localhost`, `REDIS_HOST=localhost`, etc. when connecting from the host. The default `.env.example` uses Docker-internal service names.

### Full stack (API + frontend)

```bash
cp .env.example .env
make migrate   # run before or after first compose up; includes Phase C compartments (012)
docker compose -f docker-compose.dev.yml up --build -d
```

On macOS without Docker Desktop, start Colima first: `colima start`.

This starts the API, frontend (Vite on port **5173**), PostgreSQL, Redis, RabbitMQ, MinIO, Memgraph, Memgraph Lab, pgAdmin, Prometheus, and Grafana. The first run builds the API image and installs frontend dependencies inside the container (may take several minutes).

| Service | URL |
|---------|-----|
| **Frontend (World Monitor + Notebook)** | http://localhost:5173 |
| **Notebook workspace** | http://localhost:5173/notebook |
| **API** | http://localhost:8080 |
| **API health** | http://localhost:8080/health |
| **MinIO console** | http://localhost:9101 |
| **Memgraph Lab** | http://localhost:3001 |
| **Grafana** | http://localhost:13000 |
| **Prometheus** | http://localhost:19090 |
| **RabbitMQ management** | http://localhost:15672 |

**Port conflict:** If **8080** is taken by another service, bind the API elsewhere and restart the frontend so `VITE_API_URL` matches:

```bash
APP_PORT=8081 docker compose -f docker-compose.dev.yml up --build -d api atma-frontend
# API → http://localhost:8081/health
```

Stop the stack:

```bash
docker compose -f docker-compose.dev.yml down
```

Rebuild only the API after backend changes:

```bash
docker compose -f docker-compose.dev.yml up --build -d api
```

Alternatively, run the frontend locally against a running API:

```bash
cd atma-frontend
pnpm install
VITE_API_URL=http://localhost:8080/api/v1 VITE_WS_URL=ws://localhost:8080/ws pnpm dev
```

Open **http://localhost:5173** in your browser.

### Default credentials

Seeded automatically on API startup when `SEED_DEFAULT_USERS=1` (default in development):

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@local.test` | `adminpass123` |
| Analyst | `analyst@local.test` | `devpass123` |
| Super admin | `superadmin@local.test` | `superpass123` |

Set `SEED_DEFAULT_USERS=0` in production. Never enable seed users in production unless you explicitly intend to (`SEED_DEFAULT_USERS=1`).

---

## Demo Mode

The frontend supports a demo mode that bypasses authentication and may use synthetic data fallbacks for presentations:

```bash
# In atma-frontend/.env or environment
VITE_DEMO_MODE=1
```

When active, a banner indicates demo data is in use. Set `DEV_DEMO_FEEDS=0` on the backend for live-only feeds during testing.

See **[docs/demo/ATMA_StratInt_Demo.pptx](docs/demo/ATMA_StratInt_Demo.pptx)** for a full demo walkthrough deck.

---

## Project Structure

```
atma/
├── cmd/
│   ├── server/              # API server entry point
│   ├── worker/              # Ingestion worker
│   ├── memgraph-backfill/   # Postgres → Memgraph graph backfill
│   └── warm-reference-cache/ # Reference layer cache warmer
├── internal/
│   ├── handlers/            # HTTP handlers (investigations, notebook Phase B/C)
│   ├── middleware/          # Auth, audit, rate limiting, compartment access
│   ├── models/              # Database models (incl. compartments)
│   ├── ontology/            # Notebook ontology types (claims, evidence, classification)
│   ├── graph/               # Memgraph client + federation cluster router
│   ├── storage/             # MinIO object store (evidence uploads)
│   ├── services/            # Business logic (freshness, memory, pattern library, reports, …)
│   └── data/                # Reference datasets (sanctions, trade routes, sites)
├── migrations/              # PostgreSQL migrations (012 = Phase C compartments)
├── atma-frontend/           # React + TypeScript UI (World Monitor + Notebook)
│   └── src/
│       ├── components/      # Panels, map, Truth Hub, God Mode, etc.
│       ├── notebook/        # Intelligence Notebook (canvas, reports, pattern browser, Phase C)
│       ├── layouts/         # AppShell, LayerSidebar, IntelRail
│       ├── data/            # Layer registry, workspaces
│       └── hooks/           # API, WebSocket, useNotebook*, useFreshness, useRevalidation, …
├── k8s/                     # Production Kubernetes manifests
├── deploy/kubernetes/       # Base Kustomize overlay
├── scripts/                 # Smoke tests, layer verification, demo deck generator
├── shared/                  # API route manifest (frontend/backend contract)
├── ops/                     # CI/CD (Jenkins)
├── docs/                    # Technical & business documentation
│   ├── business/            # Competitive analysis, market positioning
│   ├── demo/                # Demo presentation
│   ├── phases/              # 5-phase implementation plan (123 seeds)
│   └── technical/           # Architecture, deployment, API reference
├── docker-compose.yml
├── docker-compose.dev.yml
├── config.yaml
└── Makefile
```

---

## Architecture

| Layer | Technology |
|-------|------------|
| **Backend** | Go 1.25+, Gin framework |
| **Frontend** | React 18, TypeScript, Vite, Tailwind, Leaflet |
| **Database** | PostgreSQL 16 + PostGIS + pgvector |
| **Graph DB** | Memgraph + MAGE (community detection, entity graph) |
| **Cache** | Redis 7 |
| **Message Queue** | RabbitMQ |
| **Object Storage** | MinIO (S3-compatible) |
| **API** | REST (OpenAPI 3.0) + WebSocket + gRPC |
| **Observability** | Prometheus + Grafana |

Deployment supports on-premises, hybrid, and cloud with **zero-GPU inference** — AI runs on commodity CPU or optional cloud AI services (OpenRouter, OpenAI, Hugging Face) without vendor lock-in.

---

## Make Commands

| Command | Description |
|---------|-------------|
| `make help` | Show available commands |
| `make build` | Build server and worker to `bin/` |
| `make run` | Run the API server |
| `make run-worker` | Run the ingestion worker |
| `make dev` | Run with hot reload (requires [air](https://github.com/air-verse/air)) |
| `make test` | Run unit tests |
| `make test-integration` | Run Postgres-backed integration tests |
| `make migrate` | Run database migrations (up) |
| `make migrate-down` | Roll back database migrations |
| `make docker-up` | Start Docker services |
| `make docker-down` | Stop Docker services |
| `make docker-build` | Build Docker images |
| `make docker-logs` | Stream Docker logs |
| `make generate` | Run `go generate` |
| `make fmt` | Format code and run `go vet` |
| `make lint` | Run golangci-lint |
| `make check` | Run fmt, lint, and test |
| `make sync-data` | Sync country baselines + metadata into frontend |
| `make validate-country-coverage` | Validate baseline ↔ GeoJSON alignment |

---

## Development Scripts

| Script | Description |
|--------|-------------|
| `scripts/smoke-test.sh` | End-to-end API smoke test against a running server |
| `scripts/verify-layers.sh` | Health-check map layer endpoints and credentials |
| `scripts/test_rbac_api.sh` | RBAC enforcement checks across role tiers |
| `scripts/seed_data.sh` | Manual SQL seed for users and sample intel |
| `scripts/generate_demo_ppt.py` | Regenerate the demo PowerPoint deck |
| `scripts/structural_gaps_validate.py` | Validate structural gap research output |
| `scripts/sync-country-baselines.sh` | Copy embedded CII baselines into the frontend bundle |
| `scripts/validate-country-coverage.py` | Ensure GeoJSON countries align with baseline data |
| `scripts/generate-country-metadata.py` | Build bundled country profile metadata for instant UI |

### Startup data (instant country coverage)

Country instability scores and profile metadata are **bundled in the frontend** so the map paints with full country coverage before live API responses arrive.

| Asset | Source of truth | Frontend copy |
|-------|-----------------|---------------|
| CII baselines | `internal/data/country_baselines.json` | `atma-frontend/src/data/country_baselines.json` |
| Profile metadata | Generated from baselines + GeoJSON / REST Countries | `atma-frontend/src/data/country_metadata.json` |

Sync before build or dev:

```bash
make sync-data
make validate-country-coverage
```

The UI seeds Zustand with bundled baselines, then merges live `/country-indices` in the background (stale-while-revalidate). The fast API path `GET /api/v1/country-indices/baseline` returns embedded baselines without layer refresh blocking.

Layer credentials and refresh intervals are documented in [docs/LAYER_SOURCE_MATRIX.md](docs/LAYER_SOURCE_MATRIX.md). After configuring `.env`, run:

```bash
source .env && ./scripts/verify-layers.sh
```

---

## Testing

**Backend:**

```bash
make test                  # unit tests
make test-integration      # Postgres-backed (requires local DB)
make check                 # fmt + lint + test
```

**Frontend** (`atma-frontend/`):

```bash
pnpm test:run              # Vitest unit tests
pnpm test:coverage         # with coverage report
pnpm lint                  # ESLint
```

---

## Environment

Copy `.env.example` to `.env` and adjust:

| Variable group | Purpose |
|----------------|---------|
| `POSTGRES_*` | PostgreSQL connection |
| `REDIS_*` | Cache and sessions |
| `RABBITMQ_*` | Message queue |
| `MINIO_*` | Object storage (map assets + notebook evidence uploads) |
| `JWT_SECRET`, `ENCRYPTION_KEY` | Security |
| `MEMGRAPH_ENABLED`, `MEMGRAPH_URI`, `MEMGRAPH_SYNC_ENABLED` | Knowledge graph (enabled by default in Docker) |
| `MEMGRAPH_FEDERATION_PEERS` | Optional read-only Memgraph peers (`name=bolt://host:7687`, comma-separated) |
| `APP_PORT` | Host port mapped to API container (default **8080**); also drives `VITE_API_URL` in dev frontend |
| `OPENROUTER_API_KEY` | Primary LLM for AI insights ([openrouter.ai](https://openrouter.ai/keys)) |
| `OPENAI_API_KEY`, `HUGGINGFACE_API_KEY` | Optional alternate AI services |
| `LIVE_TRACKING`, `OPENSKY_*` | ADS-B flight tracking |
| `NASA_FIRMS_API_KEY`, `ACLED_*` | Live map layer credentials |
| `GOOGLE_MAPS_API_KEY` | Map tiles (optional) |
| `DEV_DEMO_FEEDS` | Synthetic feed fallback when live APIs fail (dev only) |
| `SEED_DEFAULT_USERS`, `AUTO_MIGRATE` | Dev bootstrap |
| `FRONTEND_PORT` | Frontend dev port (default 5173) |

Frontend-specific variables (prefix `VITE_`):

| Variable | Purpose |
|----------|---------|
| `VITE_API_URL` | Backend REST API base URL |
| `VITE_WS_URL` | WebSocket endpoint |
| `VITE_DEMO_MODE` | Enable demo/presentation mode |
| `VITE_DEV_DEMO_FEEDS` | Show demo-data banner in UI |

### Memgraph knowledge graph

Memgraph is enabled by default in `docker-compose.yml` for community detection, entity neighborhoods, path queries, and structural gap validation. Postgres remains the source of truth; the backend syncs entity writes asynchronously.

**Structural gap research** — After the intel engine detects gaps between entity clusters, analysts can run **Research gap** from the Engine panel. The backend searches ATMA intel, RSS digest, Google News, and GDELT, then returns a sourced verdict (`confirmed`, `partial`, `unconfirmed`, or `contradicted`).

```http
POST /api/v1/intel-engine/structural-gaps/research
Content-Type: application/json

{ "gap": { /* StructuralGapView from latest analysis */ } }
```

**Intelligence feed import** — The Intel tab auto-imports OSINT feeds when empty and exposes an **Import OSINT feeds** button (GDELT, NVD, CISA KEV, etc.). Imports also run once per browser session on app load.

After enabling Memgraph on an existing deployment, backfill the graph from Postgres:

```bash
go run ./cmd/memgraph-backfill --tenant-id=<optional-uuid>
```

Use `--dry-run` to count records without writing.

### Intelligence Notebook API

Investigation routes live under `/api/v1/investigations` (RBAC: `investigation:read|write|publish`). Phase C adds `pattern:read`, `compartment:admin`, `report:publish`, and `decision:outcome`.

| Endpoint | Purpose |
|----------|---------|
| `POST /investigations` | Create investigation |
| `GET /investigations/:id/graph` | Analytic subgraph for canvas |
| `GET /investigations/:id/staleness` | Evidence freshness + stale claim/investigation report (C8) |
| `GET /investigations/:id/revalidation-triggers` | Pending re-validation triggers (C4) |
| `POST /investigations/:id/revalidate` | Flag affected claims for re-review (C4) |
| `GET /investigations/:id/decision-feedback` | Decision → action → outcome rollup (C1) |
| `POST /claims/:id/evidence` | Attach text or link evidence |
| `POST /claims/:id/evidence/upload` | Upload image, PDF, or document (MinIO) |
| `GET /evidence/:id/media-url` | Presigned URL for file preview/download |
| `POST /investigations/:id/reports/executive-brief` | Generate Executive Brief |
| `POST /investigations/:id/reports/:format` | Generate any ISR format (C5) — see [catalog](docs/docs/ISR_Report_Format_Catalog.md) |
| `PATCH /decisions/:id/action` | Record action taken on a decision (C1) |
| `PATCH /decisions/:id/outcome` | Record decision outcome + reliability (C1) |
| `POST /revalidation-triggers/:id/acknowledge` | Acknowledge a re-validation trigger (C4) |
| `GET /patterns/library` | Cross-investigation pattern matches (C2) |
| `POST /patterns/library/:id/dismiss` | Dismiss a false-positive pattern (C2) |
| `POST /users/:id/compartments` | Grant compartment access (C3) |
| `DELETE /users/:id/compartments/:code` | Revoke compartment (C3) |
| `PUT /investigations/:id/ach-matrix` | Save Analysis of Competing Hypotheses matrix |
| `POST /investigations/:id/challenge` | Devil's advocate challenge |
| `GET /investigations/:id/diff` | Structured diff vs. last snapshot |

Set `OPENROUTER_API_KEY` (or `OPENAI_API_KEY`) for AI-assisted features (ACH suggestions, premortem generation, devil's advocate, report enrichment).

See **[Notebook Manual Test Guide](#notebook-manual-test-guide)** for a step-by-step walkthrough.

---

## Competitive Positioning

ATMA StratInt targets organizations that need enterprise-grade OSINT without the deployment constraints of incumbent platforms.

| Capability | ATMA StratInt | Palantir | Recorded Future | Mandiant | Splunk |
|------------|:-------------:|:--------:|:---------------:|:--------:|:------:|
| On-Premise | ✓ | Limited | ✗ | ✗ | ✓ |
| Hybrid | ✓ | Limited | ✗ | ✗ | ✓ |
| Zero-GPU AI | ✓ | ✗ | N/A | N/A | N/A |
| Geopolitical OSINT | ✓ | ✓ | Limited | Limited | Limited |
| Threat Intel | ✓ | ✓ | ✓ | ✓ | ✓ |
| Live Map (60+ layers) | ✓ | ✓ | ✗ | ✗ | ✗ |
| Auto-Briefings | ✓ | Limited | ✗ | ✗ | ✗ |

**Key differentiators:**

1. **Zero-GPU inference** — Advanced NLP and analytics on commodity hardware
2. **Deployment flexibility** — On-prem, hybrid, or cloud without capability trade-offs
3. **Unified platform** — Map, feeds, AI, briefings, and collaboration in one console
4. **Operational efficiency** — Autonomous workflows from data collection to briefing

Full analysis: [docs/business/competitive-analysis.md](docs/business/competitive-analysis.md)

---

## Documentation

| Document | Description |
|----------|-------------|
| [docs/ATMA_FEATURES.md](docs/ATMA_FEATURES.md) | **Complete feature list** — map layers, tools, notebook, AI, enterprise |
| [docs/technical/getting-started.md](docs/technical/getting-started.md) | Detailed developer setup guide |
| [docs/technical/architecture.md](docs/technical/architecture.md) | System architecture |
| [docs/technical/deployment.md](docs/technical/deployment.md) | Production deployment (Docker, K8s) |
| [docs/technical/api-reference.md](docs/technical/api-reference.md) | REST API reference |
| [docs/API_REFERENCE.md](docs/API_REFERENCE.md) | API reference (alternate index) |
| [docs/LAYER_SOURCE_MATRIX.md](docs/LAYER_SOURCE_MATRIX.md) | Per-layer data sources and credentials |
| [docs/phases/README.md](docs/phases/README.md) | 5-phase implementation plan |
| [docs/PRODUCTION_READINESS_PLAN.md](docs/PRODUCTION_READINESS_PLAN.md) | Production readiness roadmap |
| [docs/docs/ATMA-Intelligence-Notebook-Review-and-Spec.md](docs/docs/ATMA-Intelligence-Notebook-Review-and-Spec.md) | Intelligence Notebook specification |
| [docs/docs/ISR_Report_Format_Catalog.md](docs/docs/ISR_Report_Format_Catalog.md) | Locked schemas for all 11 notebook report formats (Phase C) |
| [version 1.2 plan.md](version%201.2%20plan.md) | Notebook implementation plan (Phases A–C) |
| [docs/business/overview.md](docs/business/overview.md) | Business overview |
| [docs/business/competitive-analysis.md](docs/business/competitive-analysis.md) | Competitive landscape |
| [docs/business/market-positioning.md](docs/business/market-positioning.md) | Market positioning |
| [COMPLETED_FEATURES_SUMMARY.md](COMPLETED_FEATURES_SUMMARY.md) | Implemented features list |
| [BUILD_SUMMARY.md](BUILD_SUMMARY.md) | Build summary |

---

## Demo Presentation

A PowerPoint deck for product demos is included at:

**[docs/demo/ATMA_StratInt_Demo.pptx](docs/demo/ATMA_StratInt_Demo.pptx)**

It covers platform features, a suggested live demo flow, and competitive comparison against Palantir, Recorded Future, Mandiant, and Splunk.

To regenerate the deck:

```bash
pip install python-pptx
python scripts/generate_demo_ppt.py
```

---

*ATMA StratInt v2.0 — Autonomous Strategic Intelligence Platform*
#   S p r i n g - P e t C l i n i c - S a m p l e - A p p l i c a t i o n  
 