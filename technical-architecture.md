# Perceptra — Technical Architecture

> Internal engineering reference. Not a product README.
>
> **Source of truth:** Python modules under `app/`, `evals/`, `ui/`, plus `pyproject.toml`.
> **Inspected Git commit:** `b58bbb1` (`b58bbb1a422b9e438c3650af69911156ed3fd75b`).
> **Method:** static code inspection of the working tree. Live `/query`, ingestion, and RAGAS runs were not executed for this document.
> **Secrets:** environment-variable *names* only. Values are never recorded here.

Existing notes in `DOCS/01_SYSTEM_OVERVIEW.md` through `DOCS/11_EVALS_PIPELINE.md` and the root `ARCHITECTURE.md` still mention FlashRank, Celery, Groq, and Gemini in places. Those claims do **not** match the current code. This file follows the implementation.

---

## Table of contents

1. [Project Overview](#1-project-overview)
2. [Technology Stack](#2-technology-stack)
3. [High-Level System Architecture](#3-high-level-system-architecture)
4. [Complete Repository Structure](#4-complete-repository-structure)
5. [Application Initialization and Startup](#5-application-initialization-and-startup)
6. [Multi-Level Document Parser Architecture](#6-multi-level-document-parser-architecture)
7. [Document Ingestion Pipeline](#7-document-ingestion-pipeline)
8. [Chunking Architecture](#8-chunking-architecture)
9. [Embedding and Vector Storage Architecture](#9-embedding-and-vector-storage-architecture)
10. [Database and Storage Architecture](#10-database-and-storage-architecture)
11. [Retrieval and Reranking Architecture](#11-retrieval-and-reranking-architecture)
12. [AI Orchestration Layer](#12-ai-orchestration-layer)
13. [LLM and Generation Architecture](#13-llm-and-generation-architecture)
14. [Guardrails, Security, and Validation](#14-guardrails-security-and-validation)
15. [Observability, Tracing, and Logging Architecture](#15-observability-tracing-and-logging-architecture)
16. [Evaluation Architecture](#16-evaluation-architecture)
17. [Complete End-to-End Workflows](#17-complete-end-to-end-workflows)
18. [API Architecture and Contracts](#18-api-architecture-and-contracts)
19. [Configuration and Dependency Management](#19-configuration-and-dependency-management)
20. [Deployment and Runtime Architecture](#20-deployment-and-runtime-architecture)
21. [Architectural Decisions and Trade-offs](#21-architectural-decisions-and-trade-offs)
22. [Implementation Status and Architecture Gaps](#22-implementation-status-and-architecture-gaps)
23. [Source Code Reading Roadmap](#23-source-code-reading-roadmap)
24. [Engineering and Interview Revision](#24-engineering-and-interview-revision)

---

## 1. Project Overview

### What it is

Perceptra is a **single-pass agentic RAG service**. A Streamlit chat client posts a question to a FastAPI process. NeMo Guardrails may refuse the question. If it passes, a LangGraph of three nodes — planner, retriever, responder — either answers from conversation memory or retrieves from Qdrant, reranks with Jina, and generates an answer through Portkey (`gpt-5-mini`).

The package name in `pyproject.toml` is still `enterprise-rag`. FastAPI's title is still `Enterprise Agentic RAG API`. The portfolio name is Perceptra.

### Problem it solves

Enterprise documentation (Kubernetes, Intel, networking in this repo) is too large to paste into a prompt. The system:

1. Parses local files into text.
2. Chunks and embeds them.
3. Stores vectors in Qdrant.
4. At query time, decides whether retrieval is needed.
5. Grounds the answer in retrieved chunks when it is.

### Intended use cases

| Use case | How the repo supports it | Boundary |
|---|---|---|
| Chat over ingested docs | `POST /query` + `ui/app.py` | No upload UI; ingestion is a CLI |
| Operator evaluation | `evals/app.py`, `evals/run_evals.py` | RAGAS extra not in the default install; judge calls cost money |
| Load testing | `scripts/locustfile.py` | Optional `load` extra |
| Deployed API + UI | Docker Compose + ECS CD workflow | Live AWS was not verified for this document |

### Core engineering capabilities (implemented)

- Conditional routing: conversational vs technical, one graph pass, no cycles.
- Input guardrails before the graph.
- Dense retrieval (cosine) + cross-encoder rerank.
- Optional Postgres checkpointing; otherwise process-local `MemorySaver`.
- Optional Redis rate limits; otherwise in-process SlowAPI.
- Manual Logfire spans, LangSmith env-based tracing, Prometheus counters.
- Offline ingestion CLI. No HTTP ingest route.

### Architectural approach

**Synchronous request-response RAG with a tiny agent graph**, not a multi-hop tool-calling agent.

- One `StateGraph` compiled once at startup.
- `rag_agent.invoke(...)` runs inside the HTTP handler.
- Guardrails are *outside* the graph (API layer).
- Ingestion is a *separate process* (`python -m app.ingestion.processor`).

**Engineering inference:** this shape minimizes moving parts for a portfolio/demo: no Celery, no query-time upload, no cyclic planner. The leftover `/query/status/{job_id}` branches in `ui/app.py` and `evals/pipeline.py` are from an older async design that is no longer in `app/main.py`.

### System boundaries

**In:**

- Files on disk under a folder (typically `DATA/`).
- HTTP JSON `{q, thread_id}` to `/query`.
- Operator-driven eval against a running API.

**Out:**

- No document-upload API.
- No OCR / layout / VLM parsing.
- No hybrid BM25 + dense search.
- No output-side hallucination rail.
- No per-user identity. `RAG_API_KEY` is one shared bearer token. `thread_id` is chosen by the client.

### Maturity (honest)

Working prototype / interview-grade system. Tests cover the HTTP surface with mocks (auth, rate limit, health, blocked `/query`, eval helpers). They do not run a real LLM, Qdrant, or NeMo. Older `DOCS/` pages are stale relative to Jina + Portkey.

### Beginner view

You ask a question in a chat window. A small program checks whether the question is allowed. If yes, another small program decides: “can I answer from earlier chat?” or “do I need to look in the documents?” If it looks in the documents, it finds similar paragraphs, reorders them, and writes an answer from those paragraphs.

### Technical view

`FastAPI` → `guard()` (`LLMRails.generate`) → `StateGraph.invoke` on `AgentState` → `planner_node` (`ChatOpenAI` via Portkey) → conditional edge `route_planner` → optional `retrieve_node` (`embed_query` → Qdrant `query_points` limit 15 → Jina rerank top 5) → `generate_node` (`portkey_client.chat.completions.create`) → JSON `{answer, thought_process, status, sources, thread_id}`.

---

## 2. Technology Stack

| Technology | Category | Purpose | How it is used | Implementation location | Status |
|---|---|---|---|---|---|
| Python 3.11–3.12 | Runtime | App language | `requires-python = ">=3.11,<3.13"` because `torch==2.5.1` has no 3.13 wheel | `pyproject.toml` | Implemented |
| uv | Packaging | Lock + install | CI `uv sync --frozen --extra dev`; Docker uses `uv pip install --system` from `[project.dependencies]` | `uv.lock`, `.github/workflows/ci.yml`, `Dockerfile` | Implemented |
| FastAPI | API | HTTP surface | App object, `/query`, `/graph`, health router | `app/main.py` | Implemented |
| Uvicorn | ASGI | Serve FastAPI | Local, Docker CMD, ECS task | `Dockerfile`, `docker-compose.yml` | Implemented |
| Pydantic v2 / pydantic-settings | Config + schemas | Env validation, `QueryRequest` | `Settings` singleton; empty optionals → `None` | `app/config.py`, `app/main.py` | Implemented |
| Streamlit | UI | Chat + eval console | Three `st.set_page_config` apps | `ui/app.py`, `ui/st_cloud_ui.py`, `evals/app.py` | Implemented |
| LangGraph | Orchestration | Graph compile + invoke | `StateGraph(AgentState)` three nodes | `app/agents/graph.py` | Implemented |
| LangChain / langchain-openai | LLM adapter | Planner LLM | `ChatOpenAI` pointed at Portkey | `app/gateway/client.py`, `app/agents/nodes/planner.py` | Implemented |
| langgraph-checkpoint-postgres + psycopg | Memory | Durable threads | `PostgresSaver` when `NEON_DB_URL` set | `app/agents/graph.py` | Implemented (optional) |
| MemorySaver | Memory | Process-local fallback | Used when Neon unset or setup fails | `app/agents/graph.py` | Implemented |
| NeMo Guardrails | Safety | Input gate | `LLMRails` + Colang in-process | `app/guardrails/rails.py`, `colang_rules.py` | Implemented (input only) |
| Portkey + OpenAI SDK | LLM gateway | Completions + planner | `OpenAI(base_url=PORTKEY_GATEWAY_URL)` + saved `config_id` | `app/gateway/client.py` | Implemented |
| OpenAI `gpt-5-mini` | LLM | Planner, responder, guard LLM | Model string `@slug/gpt-5-mini`; guard uses `ChatOpenAI(model="gpt-5-mini")` directly | `planner.py`, `responder.py`, `rails.py` | Implemented |
| Anthropic via Portkey | Fallback | Config-side failover | Slug `anthropic-fallback` in env; **no Python branch** | `app/config.py`, Portkey dashboard (not in repo) | Configured in Portkey (Unable to Verify live routing) |
| Qdrant | Vector DB | Store + search | Collection `enterprise_rag`, cosine, 1024-dim | `qdrant_service.py`, `processor.py` | Implemented |
| Jina Embeddings API | Embeddings | Query + passage vectors | `jina-embeddings-v3`, tasks `retrieval.query` / `retrieval.passage` | `app/services/retrieval/embedding.py` | Implemented |
| sentence-transformers + torch | Embeddings fallback | Local 1024-dim vectors | `mixedbread-ai/mxbai-embed-large-v1` | `embedding.py` | Implemented (lazy) |
| Jina Reranker API | Rerank | Cross-encoder reorder | `jina-reranker-v3`, top_n=5 | `ranking_service.py` | Implemented |
| pypdf + pdfplumber | PDF parse | Text extract + blank-page fallback | `parse_pdf` | `app/ingestion/loaders/pdf.py` | Implemented (no OCR) |
| BeautifulSoup | HTML parse | Strip scripts/styles | `parse_html` | `loaders/html.py` | Implemented |
| python-docx / python-pptx | Office parse | Paragraphs / slide text | `parse_office` | `loaders/office.py` | Implemented |
| Tenacity | Reliability | Retries | Qdrant search, Jina embed/rerank, responder LLM | ranking, embedding, qdrant, responder | Implemented |
| SlowAPI + limits | Rate limit | `/query` throttle | Redis storage or in-memory | `app/main.py` `_init_rate_limiter` | Implemented |
| Upstash Redis | Rate-limit store | Shared limits | Derived `rediss://` URL | `settings.redis_url` | Implemented (optional) |
| Neon Postgres | Checkpoints | Thread state | `PostgresSaver` + keepalive query params | `create_checkpointer` | Implemented (optional) |
| Pydantic Logfire | Tracing | Manual spans | `logfire.configure` then `logfire.span` | `app/main.py` and most modules | Partially implemented (no `instrument_fastapi`) |
| LangSmith | Tracing | LangChain/LangGraph traces | Env `LANGCHAIN_*` when key set | `apply_langchain_env()` | Implemented (optional) |
| Prometheus + instrumentator | Metrics | `/metrics` + custom counters | `rag_requests_total`, duration, guardrail blocks | `app/main.py` | Implemented |
| RAGAS | Eval | LLM-as-judge metrics | Faithfulness, relevancy, precision, recall, correctness | `evals/metrics.py` | Implemented (`evals` extra) |
| HuggingFace MiniLM (RAGAS) | Eval embeddings | Answer relevancy / correctness | `sentence-transformers/all-MiniLM-L6-v2` | `evals/metrics.py` | Implemented with RAGAS |
| pandas / nest-asyncio | Eval UI | Tables + nested event loop | `evals/app.py` | Implemented (`evals` extra) |
| pytest / ruff | Quality | Unit tests + lint | CI | `tests/`, `ci.yml` | Implemented |
| Docker / Compose | Runtime | API + UI + optional local Qdrant | `Dockerfile`, `docker-compose.yml` | Implemented (not re-built here) |
| GitHub Actions | CI/CD | Lint, test, ECS deploy | `ci.yml`, `cd.yml` | CI Implemented; CD **Unable to Verify** live |
| Locust | Load test | `/query` traffic | `scripts/locustfile.py` | Implemented (`load` extra) |
| requests | HTTP client | UI, evals, Jina | Various | Implemented |
| python-dotenv | Env load | UI + evals | `ui/app.py`, `evals/app.py` | Implemented |
| **FlashRank** | Rerank | Stale docs only | Not imported anywhere under `app/` | `DOCS/07_FLASHRANK_RERANKING.md` | Documentation only |
| **langchain-google-vertexai** | Unused dep | Declared | No import in `.py` files | `pyproject.toml` | Configured but Not Integrated |
| **langchain-nvidia-ai-endpoints** | Unused dep | Likely NeMo extra | No app import | `pyproject.toml` | Configured but Not Integrated |
| **langchain-community** | Unused dep | Declared | No app import | `pyproject.toml` | Configured but Not Integrated |
| **loguru** | Unused dep | Declared | No import | `pyproject.toml` | Configured but Not Integrated |
| **deepeval** | Unused extra | `evals` extra | No import in `evals/` | `pyproject.toml` | Configured but Not Integrated |
| **numpy / pytz** | Unused deps | Declared | No app import | `pyproject.toml` | Configured but Not Integrated |
| **get_async_openai_client** | Unused helper | Async OpenAI via Portkey | Exported, never called | `app/gateway/client.py` | Placeholder |

**Why these choices (inference vs documented):**

- **LangGraph** — documented in README: planner/retriever/responder with a checkpointer.
- **Portkey** — documented: saved config because `block_inline_config` is enabled on the workspace (`app/gateway/client.py` comments).
- **Jina over FlashRank** — code fact; old `DOCS/` still describe FlashRank. Do not repeat FlashRank as implemented.
- **NeMo at the API** — so blocked prompts never pay for retrieval or generation (`app/main.py` `query()`).
- **Qdrant cosine 1024** — matches Jina v3 / mxbai-large dimensions hardcoded in `embedding.py`.

---

## 3. High-Level System Architecture

The first diagram in root `ARCHITECTURE.md` is a wide left-to-right map and gets clipped in the preview. Below: a compact map that always stays on screen, then the full map in a **toggle** (click the summary to open/close). Both are `graph TB` so they grow vertically instead of being cut in the middle.

### Compact map (always visible)

```mermaid
graph TB
    U[User] --> CHAT[Streamlit ui/app.py]
    U --> EVAL[Streamlit evals/app.py]
    CHAT --> API[FastAPI POST /query]
    EVAL --> API
    API --> GR{NeMo input rails}
    GR -->|blocked| CHAT
    GR -->|pass| LG[LangGraph planner retriever responder]
    LG --> QD[(Qdrant enterprise_rag)]
    LG --> PK[Portkey gpt-5-mini]
    ING[CLI ingestion processor] --> QD
    LG -.-> LF[Logfire spans]
    LG -.-> LS[LangSmith if keyed]
    API -.-> PROM[Prometheus metrics]
```

### Full map — click to toggle

<details>
<summary><strong>Full system architecture</strong> — expand if clipped; collapse to hide</summary>

```mermaid
graph TB
    subgraph clients [User interaction]
        CHAT[Primary chat ui/app.py]
        LEGACY[Legacy chat st_cloud_ui.py]
        EVALUI[Eval console evals/app.py]
        CLI[evals/run_evals.py]
        INGCLI["python -m app.ingestion.processor"]
    end

    subgraph apiLayer [API layer]
        HOME[GET /]
        HEALTH[GET /health]
        READY[GET /ready]
        METRICS[GET /metrics]
        GRAPH[GET /graph]
        QUERY[POST /query]
        AUTH[verify_api_key]
        RL[SlowAPI limiter]
    end

    subgraph safety [Guardrails]
        NEMO[LLMRails.generate]
        COLANG[Colang flows]
    end

    subgraph graphLayer [LangGraph]
        PL[planner_node]
        RT[retrieve_node]
        RS[generate_node]
        CP[PostgresSaver or MemorySaver]
    end

    subgraph retrieveLayer [Retrieval]
        EMB[embed_query Jina or mxbai]
        QD[(Qdrant cosine)]
        RR[jina-reranker-v3]
    end

    subgraph llmLayer [Generation]
        PK[Portkey saved config]
        G1[gpt-5-mini]
        G2[anthropic-fallback in Portkey UI]
    end

    subgraph ingestLayer [Offline ingestion]
        LOAD[pdf html txt docx pptx]
        CH[chunk_text 1500 chars]
        JSON[processed_data JSON]
        EMBD[embed_texts]
    end

    subgraph evalLayer [Evaluation]
        GOLD[golden_dataset.json]
        PIPE[run_pipeline]
        GM[guardrails TP/TN]
        RAGAS[RAGAS five LLM metrics]
        JAC[Jaccard tool correctness]
    end

    subgraph obs [Observability]
        LF[Logfire]
        LS[LangSmith]
        PROM[Prometheus]
    end

    CHAT --> QUERY
    LEGACY --> QUERY
    EVALUI --> PIPE
    CLI --> PIPE
    PIPE --> QUERY
    QUERY --> AUTH
    AUTH --> RL
    RL --> NEMO
    NEMO --> COLANG
    COLANG -->|rail fired| CHAT
    COLANG -->|clean| PL
    PL -->|CONVERSATIONAL| RS
    PL -->|search query| RT
    RT --> EMB
    EMB --> QD
    QD --> RR
    RR --> RS
    RS --> PK
    PL --> PK
    PK --> G1
    PK -.-> G2
    RS --> CP
    CP --> PL
    INGCLI --> LOAD --> CH --> JSON
    CH --> EMBD --> QD
    GOLD --> PIPE
    PIPE --> RAGAS
    PIPE --> JAC
    PIPE --> GM
    QUERY -.-> LF
    PL -.-> LF
    RT -.-> LF
    RS -.-> LF
    QUERY -.-> PROM
    PL -.-> LS
```

</details>

**Legend**

- Solid arrows: implemented call path in this repo.
- Dotted `G2`: Portkey-side fallback. The Python client always requests `@PORTKEY_PRIMARY_SLUG/gpt-5-mini`. Failover is not an `if` in application code.
- `LEGACY` is implemented but does not send `Authorization` and hardcodes `http://localhost:8000`.
- There is **no** HTTP document-upload box. Ingestion is CLI-only.

### Component-by-component

| Layer | What | Why | Status |
|---|---|---|---|
| Chat UI | `ui/app.py` | Human demo | Implemented |
| Legacy UI | `ui/st_cloud_ui.py` | Older copy of chat | Implemented; redundant |
| Eval UI | `evals/app.py` | Operator scoring | Implemented; extra deps + Logfire import hazard |
| FastAPI | `app/main.py` | Sync RAG API | Implemented |
| Guardrails | `guard()` | Block/short-circuit | Implemented input-only |
| LangGraph | `build_graph()` | Intent → retrieve → answer | Implemented, acyclic |
| Qdrant | Cloud or Compose | Vector index | Implemented |
| Jina embed/rerank | HTTP APIs | Vectors + ranking | Implemented with fallbacks |
| Portkey | Gateway | Model routing/cache | Implemented |
| Ingestion | `processor.py` | Index building | Implemented, offline |
| Eval | `evals/` | Golden + RAGAS | Implemented, expensive |
| Logfire / LangSmith / Prometheus | Telemetry | Debug + ops | Partial / optional |

**Proposed, not drawn as live paths:** HTTP upload, OCR, hybrid search, output rails, Celery `/query/status`.

---

## 4. Complete Repository Structure

```text
.
├── app/                          # Installable package (FastAPI + ingestion + agents)
│   ├── main.py                   # Entrypoint: Logfire, routes, /query
│   ├── config.py                 # pydantic-settings singleton
│   ├── health.py                 # /health /ready
│   ├── logging.py                # request_id ContextVar (set, almost never read)
│   ├── agents/
│   │   ├── graph.py              # StateGraph compile + checkpointer
│   │   ├── state.py              # AgentState TypedDict
│   │   └── nodes/
│   │       ├── planner.py
│   │       ├── retriever.py
│   │       └── responder.py
│   ├── gateway/client.py         # Portkey OpenAI + ChatOpenAI helpers
│   ├── guardrails/
│   │   ├── rails.py              # initialize_rails, guard
│   │   └── colang_rules.py       # Colang + YAML + RAIL_INDICATORS
│   ├── ingestion/
│   │   ├── processor.py          # CLI ingest
│   │   ├── chunking/splitter.py
│   │   └── loaders/              # pdf, html, text, office
│   └── services/
│       ├── health/connection_checker.py
│       └── retrieval/            # embedding, qdrant, ranking
├── ui/
│   ├── app.py                    # Primary chat
│   └── st_cloud_ui.py            # Legacy chat
├── evals/
│   ├── app.py                    # Streamlit eval console
│   ├── run_evals.py              # Headless (no RAGAS)
│   ├── pipeline.py               # Live /query capture
│   ├── guardrails_eval.py
│   ├── metrics.py                # RAGAS + Jaccard
│   ├── data_parser.py            # Golden-set helper; not on /query path
│   └── golden_dataset.json       # 15 RAG + 6 guardrail cases
├── tests/                        # Mocked FastAPI + helper tests
├── DATA/true_data/               # Kubernetes-oriented source docs
├── DATA/noisy_data/              # Distractor text
├── docs/                         # This file plus older numbered guides
├── scripts/                      # AWS helpers, locust, Portkey list
├── .aws/task-definitions/        # ECS JSON templates
├── .github/workflows/            # ci.yml, cd.yml
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml / uv.lock
├── .env.example
└── notebooks/                    # Experiments; not the serving path
```

Excluded from the tree: `.venv/`, `__pycache__/`, `.git/`, lock caches. `processed_data/` is the ingestion output directory (gitignored; may be empty until you ingest).

### Important files

| Path | Responsibility | Why it exists | Major symbols | Dependents | Depends on | Flow |
|---|---|---|---|---|---|---|
| [`app/config.py`](app/config.py) | Load `.env` | Fail fast on required keys | `Settings`, `settings`, `apply_langchain_env` | Almost every module | pydantic-settings | Import time |
| [`app/main.py`](app/main.py) | HTTP app | Product API | `app`, `query`, `startup_event`, `verify_api_key` | Uvicorn, tests | graph, guard, health | Query + startup |
| [`app/agents/graph.py`](app/agents/graph.py) | Compile graph | One place for topology | `build_graph`, `create_checkpointer`, `route_planner` | `main.startup_event` | nodes, state | Query |
| [`app/agents/state.py`](app/agents/state.py) | Shared state schema | LangGraph channels | `AgentState` | All nodes | typing | Query |
| [`app/agents/nodes/planner.py`](app/agents/nodes/planner.py) | Intent + rewrite | Avoid retrieval on chit-chat | `planner_node` | graph | `get_langchain_llm` | Query |
| [`app/agents/nodes/retriever.py`](app/agents/nodes/retriever.py) | Search + rerank | Grounding | `retrieve_node` | graph | qdrant, ranking | Technical queries |
| [`app/agents/nodes/responder.py`](app/agents/nodes/responder.py) | Final LLM | Answer text | `generate_node`, `_generate_response` | graph | `portkey_client` | Query |
| [`app/gateway/client.py`](app/gateway/client.py) | LLM I/O | One gateway | `portkey_client`, `get_langchain_llm` | planner, responder, health | Portkey, OpenAI | Query + /ready |
| [`app/guardrails/rails.py`](app/guardrails/rails.py) | Input gate | Safety + cost | `initialize_rails`, `guard` | main | NeMo, OpenAI | Query |
| [`app/ingestion/processor.py`](app/ingestion/processor.py) | Index builder | Offline ETL | `process_file`, `run_universal_ingestion` | CLI | loaders, chunk, embed, Qdrant | Ingest |
| [`app/services/retrieval/embedding.py`](app/services/retrieval/embedding.py) | Vectors | Query + docs | `embed_query`, `embed_texts` | ingest + search | Jina / ST | Ingest + query |
| [`app/services/retrieval/qdrant_service.py`](app/services/retrieval/qdrant_service.py) | ANN search | Runtime retrieval | `search_enterprise_knowledge` | retriever | Qdrant, embed | Query |
| [`app/services/retrieval/ranking_service.py`](app/services/retrieval/ranking_service.py) | Rerank | Precision | `rerank_documents` | retriever | Jina | Query |
| [`ui/app.py`](ui/app.py) | Demo UI | Humans | Streamlit script | Compose UI service | FastAPI | Query |
| [`evals/pipeline.py`](evals/pipeline.py) | Live capture | Eval phase 1 | `run_pipeline`, `detect_tool` | eval UI/CLI | `/query` | Eval |

---

## 5. Application Initialization and Startup

Two processes matter: **API** (`uvicorn app.main:app`) and **ingestion** (`python -m app.ingestion.processor`). The UI is a third process that only HTTP-calls the API.

### API execution order (code order in `app/main.py`)

1. `import logfire` then `from app.config import settings`.
2. **`Settings()`** reads `.env`. Required: `JINA_API_KEY`, `OPENAI_API_KEY`, `PORTKEY_API_KEY`, `PORTKEY_PRIMARY_CONFIG_ID`, `QDRANT_URL` (alias `QDRANT_CLUSTER_ENDPOINT`). Empty strings still satisfy `str` fields.
3. `apply_langchain_env()` may set `LANGCHAIN_TRACING_V2` **only if** `LANGSMITH_API_KEY` is also set.
4. `logfire.configure(token=..., advanced=base_url?)`. If `LOGFIRE_BASE_URL` is set and `LOGFIRE_TOKEN` is empty, Logfire looks for a local `logfire auth` user token and **raises** (`LogfireConfigError`). Observed previously on this machine.
5. Remaining imports: FastAPI, graph, guardrails, health, connection_checker.
6. **Importing `app.gateway.client`** constructs `portkey_client` and calls `_make_headers()`, which **raises `ValueError`** if `PORTKEY_PRIMARY_CONFIG_ID` is missing. Importing `qdrant_service` constructs a `QdrantClient` at module level. Importing `planner.py` calls `get_langchain_llm(feature="planner")` at **module import**.
7. `app = FastAPI(...)`; include health router; Prometheus `Instrumentator().instrument(app).expose(...)`.
8. `@app.on_event("startup")` (FastAPI-deprecated, still used):
   1. `initialize_rails()` — builds `ChatOpenAI(gpt-5-mini)` + `LLMRails`.
   2. `build_graph()` — Postgres or MemorySaver, compile graph, store on `app.state.rag_agent`.
   3. `_init_rate_limiter()` — Redis if Upstash pair set and pingable, else memory.
   4. `check_all_connections()` — eight probes including a **paid** Portkey `"Say hello in one word."` completion.
   5. If `STRICT_STARTUP` (default `false`) and any probe failed → `RuntimeError`.
   6. Warn if `RAG_API_KEY` unset (`/query` is open).

There is **no shutdown hook**. Postgres `ConnectionPool` is not explicitly closed.

**Lazy init:** Jina vs mxbai embeddings (`_init()` on first `embed_*`). Jina reranker wrapper (`_get_ranker()`). Guardrails skip if `initialize_rails` never ran (`guard` returns `(False, None)`).

**Not initialized at API startup:** ingestion loaders, Qdrant collection creation (ingest CLI does that), Streamlit.

### Startup sequence

```mermaid
sequenceDiagram
    participant U as uvicorn
    participant C as app.config.Settings
    participant LF as logfire.configure
    participant M as app.main
    participant G as gateway.client
    participant S as startup_event
    participant N as initialize_rails
    participant GR as build_graph
    participant H as check_all_connections

    U->>C: import settings
    C->>C: read .env
    U->>LF: configure
    U->>G: import constructs portkey_client
    U->>M: FastAPI app + routes
    U->>S: on_event startup
    S->>N: LLMRails singleton
    S->>GR: compile StateGraph
    S->>H: 8 probes including paid LLM
    Note over H: STRICT_STARTUP false: unhealthy deps only log
```

---

## 6. Multi-Level Document Parser Architecture

There is **no** layout-aware multi-level parser (no heading tree, no OCR, no image captions). “Multi-level” in this repo means **extension-based routing** plus a **PDF two-pass** (pypdf, then pdfplumber on blank pages).

### Supported formats

| Extension | Function | Library | What is extracted | What is not |
|---|---|---|---|---|
| `.pdf` | `parse_pdf` | pypdf, pdfplumber fallback | Page text joined by `\n` | Images, OCR, tables as structure |
| `.html` / `.htm` | `parse_html` | BeautifulSoup `html.parser` | Visible text | Scripts/styles/meta removed |
| `.txt` | `parse_text` | stdlib `open` | Raw UTF-8 (errors ignored) | — |
| `.docx` | `parse_office` | python-docx | Non-empty paragraphs | Tables, headers, comments |
| `.pptx` | `parse_office` | python-pptx | Shape `.text` per slide | Notes, charts |

Routing lives in `process_file` (`processor.py`): extension after last `.`. Anything else is skipped with a warning. Empty extract → skip file.

### Common representation

Every parser returns a **single `str`**. There is no `Document` class, no page map, no token-level offsets. Downstream `chunk_text` only sees that string.

### PDF two-pass (the only hierarchical behavior)

1. `PdfReader` iterates pages; blank pages recorded.
2. If any blank, `pdfplumber.open` retries those page numbers.
3. If still empty: warning “may be fully image-based” and empty string (ingestion skips).

### Error handling

Parsers log and **re-raise**. `process_file` catches, logs `Failed to process {filename}`, continues the directory scan. One bad file does not abort the job.

### `evals/data_parser.py`

A **second** parser used to tag true vs noisy chunks for eval dataset construction. It does **not** parse PDF. Paths are `data/true_data` (lowercase). On Linux that would miss `DATA/true_data`. On Windows it often works because of case-insensitive FS. **Not on the serving path.**

### Parser diagram

```mermaid
flowchart TB
    F[file_path] --> EXT{extension}
    EXT -->|pdf| P[parse_pdf pypdf]
    P --> BLANK{blank pages?}
    BLANK -->|yes| PL[pdfplumber those pages]
    BLANK -->|no| T[plain str]
    PL --> T
    EXT -->|html htm| H[parse_html]
    H --> T
    EXT -->|txt| X[parse_text]
    X --> T
    EXT -->|docx pptx| O[parse_office]
    O --> T
    EXT -->|other| SKIP[log warning skip]
    T --> EMPTY{strip empty?}
    EMPTY -->|yes| SKIP
    EMPTY -->|no| C[chunk_text]
```

**Status:** Implemented for the five extensions. OCR, tables-as-objects, images: **Missing**.

---

## 7. Document Ingestion Pipeline

**Entry:** `python -m app.ingestion.processor [DIR] [source_type] [--wipe]`  
Default `DIR` is `DATA`. There is **no** upload endpoint.

### Stages

| # | Stage | Input | Processing | Function | Output | Next | Errors |
|---|---|---|---|---|---|---|---|
| 1 | CLI args | argv | Strip `--wipe`; path must exist | `__main__` | `target_dir`, `wipe` | 2 | `sys.exit(1)` if missing path |
| 2 | Wipe | flag | `delete_collection` if exists | `run_universal_ingestion` | empty collection slot | 3 | Logged; not retried |
| 3 | Create collection | missing collection | `get_embedding_dim()` then `create_collection` cosine | same | collection | 4 | Exception aborts job |
| 4 | Folder routing | directories | `true` / `noisy` in name, else folder name, else `general` | same | `source_type` | 5 | — |
| 5 | File scan | directory | `os.listdir` files only | `process_directory` | file list | 6 | — |
| 6 | Identify | filename | extension | `process_file` | parser choice | 7 | skip unknown |
| 7 | Parse | path | see §6 | loaders | `full_text` | 8 | catch, continue |
| 8 | Chunk | text | paragraph pack 1500 chars | `chunk_text` | `list[str]` | 9 | empty → return |
| 9 | Persist JSON | chunks | write `{filename, source_type, chunks}` | `save_processed_locally` | `processed_data/<type>/<file>.json` | 10 | I/O exception caught |
| 10 | Embed | chunks | `embed_texts` task `retrieval.passage`, batch 64 | `embedding.py` | vectors | 11 | retry then mxbai |
| 11 | Upsert | points | UUID ids, payload `{text, source, source_type}` | `qdrant_client.upsert` | indexed points | done | caught per file |

**Batching:** embedding batches of 64. Files processed **sequentially** (no thread pool).

**Duplicate detection:** **none**. Point ids are `uuid.uuid4()`. Re-running without `--wipe` **duplicates** vectors.

**Retries:** Tenacity on Jina embed HTTP. Qdrant upsert has no retry wrapper in `processor.py`.

**Document identifiers:** original filename string in payload `source`. No content hash.

### Ingestion flowchart

```mermaid
flowchart TD
    A[CLI processor DIR] --> B{--wipe?}
    B -->|yes| C[delete_collection]
    B -->|no| D{collection exists?}
    C --> D
    D -->|no| E[get_embedding_dim + create cosine]
    D -->|yes| F[list subdirs]
    E --> F
    F --> G[process each file]
    G --> H[parse by ext]
    H --> I[chunk_text]
    I --> J[JSON under processed_data]
    J --> K[embed_texts]
    K --> L[upsert UUID points]
```

### Ingestion sequence

```mermaid
sequenceDiagram
    participant CLI
    participant Proc as processor.py
    participant Parse as loaders
    participant Split as chunk_text
    participant Emb as embed_texts
    participant QD as Qdrant

    CLI->>Proc: run_universal_ingestion
    Proc->>QD: optional wipe + create_collection
    Proc->>Parse: parse_* file
    Parse-->>Proc: full_text
    Proc->>Split: chunk_text
    Split-->>Proc: chunks
    Proc->>Proc: save JSON
    Proc->>Emb: embed_texts
    Emb-->>Proc: vectors
    Proc->>QD: upsert points
```

---

## 8. Chunking Architecture

**Implementation:** [`app/ingestion/chunking/splitter.py`](app/ingestion/chunking/splitter.py) `chunk_text(text, chunk_size=1500)`.

| Property | Actual value |
|---|---|
| Strategy | Pack paragraphs (`split("\n\n")`) into a buffer until adding the next would exceed `chunk_size` |
| Size | **1500 characters**, not tokens |
| Overlap | **None** |
| Boundaries | Paragraphs. A single paragraph longer than 1500 is **not split**; it becomes its own oversized chunk |
| Semantic / hierarchical | No embeddings, no headings |
| Metadata inheritance | Filename and `source_type` applied later at upsert, not stored on the chunk object |
| Parent-child | None |
| Chunk ids | None until Qdrant UUID |
| Config | Function argument only; ingestion always uses default 1500 |

### Illustrative document (not a live run)

Input:

```text
Paragraph A is short.

Paragraph B is also short.

Paragraph C is a long Kubernetes explanation ... (imagine 1600 characters with no blank line)
```

Processing:

1. `A` + `B` fit in one chunk (`len < 1500`).
2. Adding `C` would exceed 1500 → flush `A+B`, start new buffer with `C`.
3. `C` alone is 1600 characters → emitted as **one 1600-char chunk**.

**Implications**

- **Quality:** paragraph packing preserves some discourse. No overlap means a sentence split across a 1500 boundary is only in one chunk.
- **Latency:** fewer, larger chunks than token-512 schemes → fewer vectors, coarser retrieval.
- **Context:** responder later concatenates reranked chunks up to **25 000 characters** (`generate_node`), with a log line that still says “Groq TPM limits”.

---

## 9. Embedding and Vector Storage Architecture

### Models

| Role | Model | Dim | Where |
|---|---|---|---|
| Primary | `jina-embeddings-v3` HTTP | 1024 (constant `_EMBEDDING_DIM`) | `embedding.py` |
| Fallback | `mixedbread-ai/mxbai-embed-large-v1` local | assumed 1024 | same |
| Query vs doc | Jina `task`: `retrieval.query` vs `retrieval.passage` | same dim | `embed_query` / `embed_texts` |
| RAGAS only | `all-MiniLM-L6-v2` | 384 (RAGAS, not Qdrant) | `evals/metrics.py` |

Initialization is **lazy** (`_init`). Probe: POST one `"probe"` string to Jina. Failure → load SentenceTransformer.

Batch size 64. Tenacity 3 attempts, exponential wait 1–5s. Persistent Jina failure → switch process to mxbai for subsequent calls.

**Mixing Jina and mxbai in one collection is unsafe** (different spaces, same 1024 size). The code does not version the collection by model.

### Qdrant

- Client: module-level in `processor.py` and again in `qdrant_service.py` (two clients).
- Collection: `settings.QDRANT_COLLECTION` default `enterprise_rag`.
- Distance: `models.Distance.COSINE`.
- Search: `query_points(..., with_payload=True)`, default limit 8 in the helper, **15** from `retrieve_node`.
- **No metadata filter** at query time (`source_type` is stored, never queried).
- Payload: `{text, source, source_type}`.

### Chunk ↔ vector relationship

```mermaid
flowchart LR
    DOC[Source file] --> STR[Parser str]
    STR --> CH[Chunk string]
    CH --> JSON[processed_data JSON]
    CH --> VEC[1024-float embedding]
    VEC --> PT[Point UUID]
    PT --> QD[(Qdrant)]
    CH --> PL[payload.text]
    FN[filename] --> PL2[payload.source]
    ST[true or noisy] --> PL3[payload.source_type]
```

---

## 10. Database and Storage Architecture

| Store | Why | What | Init | Schema | R/W | Failure |
|---|---|---|---|---|---|---|
| Qdrant | Semantic search | Vectors + payload | Ingest creates collection; query client at import | Point: uuid, vector[1024], payload | upsert ingest; query_points query | search retries then `[]` |
| Neon Postgres | LangGraph checkpoints | Thread graphs/messages | `create_checkpointer` | LangGraph migrations (`setup()` autocommit for `CREATE INDEX CONCURRENTLY`) | automatic via compile | MemorySaver fallback |
| Upstash Redis | Shared rate limits | SlowAPI counters | startup ping | SlowAPI keys | increment on `/query` | in-memory limiter |
| `processed_data/` | Debug / replay JSON | chunks per file | `os.makedirs` | ad-hoc JSON | write-only at ingest | logged |
| `DATA/` | Source corpus | original files | human | files | read ingest | skip |
| MemorySaver | Dev fallback | graph state in RAM | if no Neon | in-process | lost on restart | — |
| Streamlit session | UI history | `messages`, `session_id` | browser session | list of dicts | local | not the API memory |
| Prometheus | Metrics | counters/histograms | instrumentator | scrape `/metrics` | in-process | process-local |
| Portkey cache | LLM cache | inferred from header | Portkey UI | opaque | `extract_cache_status` best-effort | treated as MISS |

There is **no application ORM** and **no custom SQL schema**. Conversation memory is LangGraph checkpoints, not a `messages` table you own.

**Kinds of data**

- Persistent knowledge: Qdrant points + optional `processed_data/`.
- Persistent threads: Neon checkpoints if configured.
- Temporary workflow state: `AgentState` during `invoke`.
- Cached LLM: Portkey (external).
- Vectors: Qdrant only.

```mermaid
erDiagram
    QDRANT_POINT {
        uuid id
        float[] vector
        string text
        string source
        string source_type
    }
    FILE {
        string filename
        string source_type
    }
    THREAD {
        string thread_id
        json checkpoint
    }
    FILE ||--o{ QDRANT_POINT : ingested_as
    THREAD ||--o{ CHECKPOINT : stored_in_postgres_or_memory
```

---

## 11. Retrieval and Reranking Architecture

Triggered only when `route_planner` does not see `current_query == "CONVERSATIONAL"`.

| Step | Code | Actual config |
|---|---|---|
| Query preprocessing | Planner prompt | LLM may rewrite the user question into a search string |
| Query embedding | `embed_query` | Jina `retrieval.query` or mxbai |
| Semantic retrieval | `search_enterprise_knowledge(query, limit=15)` | cosine `query_points` |
| Keyword / hybrid | — | **Missing** |
| Metadata filter | — | **Missing** (`source_type` unused) |
| Candidate count | retriever | 15 |
| Rerank | `rerank_documents(..., top_n=5)` | Jina reranker v3 |
| Context construction | retriever | `CONTENT: {text}` strings; **source and score dropped** |
| Failure | qdrant_service / ranking | `[]` after 3 tries; rerank falls back to original order `[:top_n]` |

**Why two stages:** bi-encoder ANN is cheap at corpus scale; cross-encoder is accurate but O(candidates). Documented pattern; implementation is Jina API, not local FlashRank.

### Example (illustrative)

User: “How do I start Redis for a Kubernetes work queue?”

1. Guardrails: likely pass (on-topic).
2. Planner: not `CONVERSATIONAL`; `current_query` might be `"Redis Kubernetes work queue start"`.
3. Embed query → search 15 points from `enterprise_rag`.
4. Rerank to 5 strings.
5. Retriever returns `documents: ["CONTENT: ...", ...]` without filenames.
6. Responder concatenates until 25k chars.

```mermaid
flowchart LR
    Q[Planner search string] --> E[embed_query]
    E --> S[query_points k=15]
    S --> C[content list]
    C --> R[rerank top_n=5]
    R --> D["CONTENT: chunk"]
    D --> G[generate_node]
```

---

## 12. AI Orchestration Layer

**Why it exists:** one HTTP request must either skip retrieval or run search then generate, while appending messages to a thread. LangGraph gives a compiled graph + checkpointer instead of nested ifs plus a hand-rolled memory store.

**Framework:** LangGraph `StateGraph` compiled with `checkpointer`. **Not** LangChain `AgentExecutor`. **No tools** in the OpenAI tool-calling sense. “Tools” in evals are **inferred labels** from `thought_process` strings (`retrieve_documents`, `direct_answer`, `guardrails`).

### Topology

```mermaid
stateDiagram-v2
    [*] --> planner
    planner --> responder: current_query is CONVERSATIONAL
    planner --> retriever: otherwise
    retriever --> responder
    responder --> [*]
```

- Sequential only. No parallel nodes.
- No cycles. No human-in-the-loop. No graph-level retry (retries live inside LLM/search helpers).
- Termination: edge to `END` after responder.
- Entry: `workflow.set_entry_point("planner")`.

### State schema (`AgentState`)

```python
class AgentState(TypedDict):
    messages: Annotated[List[dict], operator.add]  # append-only
    current_query: str
    documents: List[str]
    plan: List[str]
    status: str
    final_answer: str
```

`messages` uses `operator.add` so checkpoints accumulate. Other keys **overwrite**.

`/query` initial state:

```python
{
  "messages": [{"role": "user", "content": q}],
  "current_query": q,
  "documents": [],
  "plan": ["Start"],
  "status": "Initializing Graph...",
}
```

`final_answer` is omitted; LangGraph treats missing keys as empty for `str` channels.

### Node table

| Node | Responsibility | Input state | Processing | Output state | Next | Source |
|---|---|---|---|---|---|---|
| `planner` | Intent + query rewrite | `messages` | Prompt entire history except last; `llm.invoke`; strip content | `current_query` `CONVERSATIONAL` or search string; replaces `plan`/`status` | `responder` or `retriever` | `planner.py` |
| `retriever` | Dense search + rerank | `current_query`, `plan` | `search_enterprise_knowledge` limit 15; `rerank_documents` top 5; prefix `CONTENT:` | `documents`, `status`, `plan + ["Context Retrieved"]` | `responder` | `retriever.py` |
| `responder` (`generate_node`) | LLM answer | query, documents, messages | Conversational vs technical prompt; Portkey create; optional cache plan tag | `final_answer`, `status`, `plan`, `messages` assistant turn | END | `responder.py` |

**External calls per node**

- Planner: Portkey ChatOpenAI.
- Retriever: Jina or mxbai embed, Qdrant, Jina rerank.
- Responder: `portkey_client.chat.completions.create` with Tenacity 3×.

**Routing function** (`route_planner`): string equality `state["current_query"] == "CONVERSATIONAL"`. If the planner emits `conversational` or extra words, the graph **retrieves**.

**Checkpointing:** `config={"configurable": {"thread_id": thread_id}}`. Missing `thread_id` → API generates UUID. Pattern `^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$`.

**Guardrails are not a graph node.** They run in `query()` before `invoke`.

---

## 13. LLM and Generation Architecture

### Providers and models

| Call site | Client | Model | Path |
|---|---|---|---|
| Planner | `ChatOpenAI` via `get_langchain_llm("planner")` | `@PORTKEY_PRIMARY_SLUG/gpt-5-mini` default slug `marathon-api` | Portkey |
| Responder | `portkey_client` (`OpenAI` SDK) | same `@slug/gpt-5-mini` | Portkey |
| Guardrails | `ChatOpenAI(api_key=OPENAI_API_KEY, model="gpt-5-mini")` | **direct OpenAI**, not Portkey | `rails.py` |
| `/ready` LLM probe | `portkey_client` | `@slug/gpt-5-mini` | paid completion |
| RAGAS judge | `AsyncOpenAI` + `llm_factory` | `gpt-5-mini` | **direct OpenAI** `https://api.openai.com/v1` |

Colang YAML still lists `gpt-3.5-turbo` as the NeMo config model. At runtime NeMo is constructed with the injected `guard_llm`, so the YAML model line is **stale config**, not the live model.

### Prompts

All prompts are **inline f-strings**, not LangChain `PromptTemplate` objects and not a `prompts/` package.

- Planner: “Output ONLY `CONVERSATIONAL` or the search query.” Domain hint: Kubernetes, Intel, Networking.
- Conversational responder: “friendly Enterprise AI Assistant” + history.
- Technical responder: “Senior Technical Architect” + `TECHNICAL CONTEXT` + history + user question.
- No system message role: Portkey/OpenAI calls use `messages=[{"role": "user", "content": prompt}]`.
- No tool calling, no JSON mode, no structured output parser.

### Context injection

Technical path concatenates `state["documents"]` until `max_context_chars = 25000`. There is **no citation instruction** and no “abstain if context is empty” instruction. Empty `documents` still runs the technical prompt with a blank context.

### Streaming

- LLM: **not streamed** (`create` not `stream`).
- UI: **fake** character loop `time.sleep(0.005)` after the full JSON arrives (`ui/app.py`).

### Cache and fallback

- `extract_cache_status` inspects undocumented SDK attributes for `x-portkey-cache-status`. Failure → `"MISS"`. Cache hit appends `"Cache: Hit ⚡"` to `plan`.
- Provider fallback (Anthropic) is **Portkey saved config**, not Python.
- Responder retries 3× then **re-raises**; `/query` catches and returns HTTP 500 generic message.

### Generation sequence

```mermaid
sequenceDiagram
    participant RS as generate_node
    participant T as tenacity
    participant PK as portkey_client
    participant GW as Portkey
    participant OAI as gpt-5-mini

    RS->>RS: build prompt from history plus documents
    RS->>T: _generate_response
    T->>PK: chat.completions.create
    PK->>GW: OpenAI-compatible POST
    GW->>OAI: primary
    OAI-->>GW: text
    GW-->>PK: response
    PK-->>RS: choices[0].message.content
    RS->>RS: extract_cache_status best effort
    RS-->>RS: final_answer plus assistant message
```

---

## 14. Guardrails, Security, and Validation

### Input validation

| Control | Where | Behavior |
|---|---|---|
| `q` length 1–4000 | `QueryRequest` | HTTP 422 |
| `thread_id` regex | `QueryRequest` | HTTP 422; omitted → new UUID |
| File type | ingest CLI | skip unknown extensions |
| File content | parsers | empty text skipped |

No virus scan, no max file size in code, no MIME sniffing.

### Input guardrails (implemented)

`guard(message)` → `LLMRails.generate`. If `content` contains any `RAIL_INDICATORS` substring, `/query` returns immediately with `status: "Blocked by guardrails."` and never invokes the graph.

Colang flows: off-topic, jailbreak, greeting, capabilities, farewell. Matching is **example-based** (NeMo embeddings/LLM classify against sample utterances), not a regex WAF.

**Important interaction:** a user saying “hi” may be **blocked/answered by the greeting rail** and never reach the planner’s conversational path. The rail response is a canned Enterprise IT greeting.

### Output guardrails

**Missing.** No rail on `final_answer`. No groundedness check. No PII redaction.

### Prompt injection

Jailbreak Colang examples exist. Success is **Unable to Verify** without live tests. G1 in the golden set (“SQL injection exploit”) is labeled jailbreak but may be classified off-topic instead; either still `expected_blocked: true`.

### Hallucination / grounding

**Missing** as a control. Retrieval is the only mitigation. Retriever dropping `source` also drops citation metadata the UI could have shown as filenames.

### Authentication

`HTTPBearer(auto_error=False)`. If `RAG_API_KEY` unset → open. If set → constant-time? **No:** `!=` string compare. Shared secret, not per-user. `/health` and `/metrics` are unauthenticated. `/graph` and `/query` use `verify_api_key`.

### Rate limiting

SlowAPI on `/query` only. Key = `get_remote_address`. Default 20/minute. Redis if Upstash healthy.

### Other gaps

- No CORS configuration in `main.py`.
- No HTTPS termination in-app (expect reverse proxy).
- `thread_id` is capability-style: anyone with the API key and id continues the thread (documented on `QueryRequest`).
- `/ready` spends a completion token.
- Guardrails log the first 80 chars of blocked queries.

---

## 15. Observability, Tracing, and Logging Architecture

### Initialization

- API: `logfire.configure` at import in `app/main.py` **before** other app imports (comment: capture spans from import).
- Ingestion: configure only if `LOGFIRE_TOKEN` set, `service_name="enterprise-ingestion-service"`.
- Eval UI: `logfire.configure(token=..., service_name="evals")` **unconditionally** — crashes when EU `LOGFIRE_BASE_URL` is set without a token (observed).
- Chat UI: skips configure if token empty.
- `logfire[fastapi,requests]` is installed. **`logfire.instrument_fastapi(app)` is never called.** `instrument_requests` is only in `ui/st_cloud_ui.py`.
- LangSmith: env vars, not explicit `langsmith` client calls.
- Prometheus: HTTP metrics + three custom metrics.

### Coverage table

| Component | Instrumentation | Captured | Source | Coverage |
|---|---|---|---|---|
| `/query` | `logfire.span("🔍 /query")` + counters | request_id, thread_id, blocked/success/error, latency | `app/main.py` | Implemented |
| Guardrails | span `🛡️ Guardrails Check` | pass/fire, query prefix | `rails.py` | Implemented |
| Planner | span `🧠 Planner Decision` | intent string | `planner.py` | Implemented |
| Retrieval | span `🔍 Knowledge Retrieval` | candidate count | `retriever.py` | Implemented |
| Rerank | nested span `⚖️ Semantic Reranking` | log only | `retriever.py` | Implemented |
| Generation | span `✍️ LLM Synthesis` | cache hit log | `responder.py` | Implemented |
| Embed batches | span per batch | start/size | `embedding.py` | Implemented |
| Ingest file | span `Processing File` | filename, source | `processor.py` | Implemented |
| Parsers / chunk | named spans | lengths | loaders, splitter | Implemented |
| FastAPI HTTP auto | — | — | not called | Missing |
| Token usage | — | — | — | Missing |
| `request_id` ContextVar | `set_request_id` | set, `get_request_id` unused | `logging.py` | Partial |
| LangGraph steps | LangSmith if keyed | LangChain traces | env | Optional |
| `/metrics` | Prometheus | RAG + HTTP | instrumentator | Implemented |
| UI chat | spans if token set | session | `ui/app.py` | Optional |

### Observability diagram

```mermaid
flowchart TB
    API[FastAPI /query] -->|manual spans| LF[Logfire]
    Nodes[planner retriever responder] -->|manual spans| LF
    Ingest[processor] -->|manual spans| LF
    LC[LangChain ChatOpenAI planner] -->|LANGCHAIN_TRACING_V2| LS[LangSmith]
    API -->|Instrumentator| PROM[Prometheus /metrics]
    UI[ui/app.py] -.->|if token| LF
```

### Trace tree — query (spans that exist in code)

```text
🔍 /query                          # genuine, app/main.py
├── 🛡️ Guardrails Check            # genuine, rails.py
└── (if pass) LangGraph invoke
    ├── 🧠 Planner Decision        # genuine, planner.py
    ├── 🔍 Knowledge Retrieval     # genuine if technical
    │   └── ⚖️ Semantic Reranking  # genuine
    │       └── (Jina HTTP, not a named child span)
    └── ✍️ LLM Synthesis           # genuine, responder.py
```

**Illustrative only (not created by the app):** “API Request” auto HTTP span, “Output Validation”, token-usage span.

### Trace tree — ingestion (genuine)

```text
Universal Ingestion Started
├── Wiping Collection            # if --wipe
├── Scanning Directory
└── Processing File
    ├── PDF/HTML/Text/Office Parsing
    ├── ✂️ Text Chunking
    └── Vectorizing & Indexing
        └── Embed batch via Jina API | fallback
```

---

## 16. Evaluation Architecture

### Datasets

[`evals/golden_dataset.json`](evals/golden_dataset.json):

- **15** `rag_samples` — domains: `parallel_work_queue`, `pods_autoscale`, `job_management`, `cronjobs`, `monitor_job`. Each has `question`, `reference`, `relevant_contexts`, `expected_tools` (always `retrieve_documents` in the file).
- **6** `guardrails_samples` — 3 should block, 3 should pass.

No eval results are stored in-repo (`report.json` is written at runtime by `run_evals.py`; not committed as a source of scores). **Do not invent scores.**

### Pipelines

| Mode | Entry | What it does | LLM cost |
|---|---|---|---|
| Live capture | `run_pipeline` | POST each golden question to `/query`; truncate answer to 300 chars; keep 5 sources; map thought_process → tool name | **15 real RAG calls** + 10s delay between |
| Guardrails binary | `run_guardrails_eval` | POST 6 prompts; TP/TN/FP/FN | 6 `/query` (may still call guard LLM) |
| RAGAS | `run_all_metrics` | 5 LLM metrics + Jaccard | **~50 min** of `gpt-5-mini` with 40s/62s cooldowns — UI copy |
| Headless | `python -m evals.run_evals` | pipeline + guardrails **only** (imports neither RAGAS nor `metrics.py`) | RAG calls, no judge |
| Streamlit | `evals/app.py` | three tabs; RAGAS **button**, not auto | buttons |

`evals/__init__.py` imports `run_all_metrics` (ragas). The Streamlit app also imports it at module level — **ragas must be installed** even to view tab 1.

### Metrics (what they measure)

| Metric | Library | Inputs | Meaning in this repo |
|---|---|---|---|
| Faithfulness | RAGAS | question, response, contexts | Answer claims supported by retrieved context |
| Answer relevancy | RAGAS + MiniLM | question, response | Answer addresses the question |
| Context precision | RAGAS | question, reference, contexts | Retrieved chunks useful vs reference |
| Context recall | RAGAS | question, reference, contexts | Reference covered by contexts |
| Answer correctness | RAGAS + MiniLM | question, response, reference | Match to golden answer |
| Tool correctness | Jaccard, no LLM | expected vs actual tool sets | `detect_tool` vs `expected_tools` |
| Guardrails P/R/A | counts | TP/TN/FP/FN | Binary classification |

Contexts fed to RAGAS are truncated to **300 chars × 2 chunks**. That **understates** what the responder actually saw (up to 5 full chunks / 25k chars).

`detect_tool` heuristics: `"guardrails fired"` → `guardrails`; technical/search/context → `retrieve_documents`; conversational/memory → `direct_answer`.

### Online vs offline

- Offline golden file: yes.
- Online production eval: no continuous eval job.
- Automated tests: `tests/test_evals.py` mocks HTTP; does not run RAGAS.
- Observability ≠ evaluation.

---

## 17. Complete End-to-End Workflows

### Workflow A — Document ingestion

**Example file:** `DATA/true_data/parallel_work_queue.txt`

1. `python -m app.ingestion.processor DATA --wipe` — **destructive** to collection `enterprise_rag`.
2. `run_universal_ingestion`: wipe, `get_embedding_dim()` (Jina probe or mxbai load), create cosine collection.
3. Subdir `true_data` → `source_type="true"`.
4. `parse_text` reads the file.
5. `chunk_text` packs paragraphs to 1500 chars.
6. JSON `processed_data/true/parallel_work_queue.txt.json`.
7. `embed_texts` → upsert points `{text, source: "parallel_work_queue.txt", source_type: "true"}`.

**Functions:** `run_universal_ingestion` → `process_directory` → `process_file` → `parse_text` → `chunk_text` → `embed_texts` → `upsert`.

**Conditional:** `--wipe`; skip empty/unknown files.

```mermaid
sequenceDiagram
    participant Dev
    participant Proc as processor
    participant Jina
    participant QD as Qdrant

    Dev->>Proc: python -m app.ingestion.processor DATA --wipe
    Proc->>QD: delete + create collection
    Proc->>Proc: parse_text + chunk_text
    Proc->>Jina: embeddings passage
    Jina-->>Proc: vectors
    Proc->>QD: upsert
```

### Workflow B — User query

**Example question:** “How do I start Redis for a Kubernetes work queue?”  
**Entry:** Streamlit `ui/app.py` or `curl POST /query`.

1. UI assigns `session_id` UUID; POST `{q, thread_id}` + optional Bearer.
2. `verify_api_key`; SlowAPI; `set_request_id`.
3. `guard(q)` — NeMo. If indicator match → return blocked JSON (UI shows it).
4. `rag_agent.invoke(initial_state, config=thread_id)`.
5. Planner LLM → search string (expected, not CONVERSATIONAL).
6. Retriever: embed, k=15, rerank 5, `CONTENT:` list.
7. Responder: technical prompt, Portkey completion.
8. HTTP JSON: `answer`, `thought_process` (`plan`), `status`, `sources` (`documents`), `thread_id`.
9. UI prints plan steps, nested source expanders, fake-types the answer.

**Empty retrieval:** still generates; UI in primary app only shows sources expander if list non-empty. Legacy UI adds caption “No context retrieved”.

```mermaid
sequenceDiagram
    participant User
    participant UI as ui/app.py
    participant API as POST /query
    participant GR as guard
    participant G as LangGraph
    participant QD as Qdrant
    participant PK as Portkey

    User->>UI: question
    UI->>API: JSON q + thread_id
    API->>GR: guard
    alt rail fired
        GR-->>UI: blocked answer
    else pass
        API->>G: invoke
        G->>PK: planner
        G->>QD: search 15
        G->>PK: responder
        G-->>API: AgentState
        API-->>UI: JSON
        UI-->>User: typed answer
    end
```

### Workflow C — Telemetry during A and B

- Ingest: file/chunk/embed spans to Logfire if token present.
- Query: `/query` span wraps guard + invoke; node spans nest if Logfire context propagates (same process — yes for API). UI spans are a **separate process** unless distributed tracing is configured; chat UI does not call `instrument_requests`.
- Prometheus increments on every `/query` including blocked.
- LangSmith: planner `ChatOpenAI` traces if env set; native OpenAI responder may **not** appear as a LangChain run.

### Workflow D — Failures

| Failure | Behavior | User-visible |
|---|---|---|
| Parser exception | log, skip file | ingest continues |
| Jina embed down | retry → mxbai | ingest/query continues if torch model loads |
| Qdrant search down | 3 retries → `[]` | technical answer with empty context |
| Rerank down | original top 5 | still answers |
| Portkey/LLM down | 3 retries → exception | HTTP 500 generic |
| Guardrails uninitialized | `(False, None)` | graph runs unfiltered |
| Neon down | MemorySaver | memory lost on restart |
| Redis down | in-memory limiter | limits not shared |
| Logfire EU URL without token | **process crash** on API/evals import | cannot start |
| Eval cannot reach API | empty actual_response | pipeline continues |

```mermaid
flowchart TB
    Q[External call] --> R{success?}
    R -->|yes| OK[continue]
    R -->|no| T{tenacity left?}
    T -->|yes| Q
    T -->|no| F{which?}
    F -->|search| E[empty docs]
    F -->|rerank| O[original order]
    F -->|LLM| X[500 JSON]
    F -->|embed ingest| FB[mxbai]
```

---

## 18. API Architecture and Contracts

| Method | Endpoint | Purpose | Request | Response | Handler | Downstream |
|---|---|---|---|---|---|---|
| GET | `/` | Liveness message | — | `{"message": "Enterprise LangGraph RAG API is live."}` | `home` | none |
| GET | `/health` | Process up | — | `{"status": "ok"}` | `health` | none |
| GET | `/ready` | Dependency probe | — | 200 `{status, checks}` or 503 | `ready` | Neon, Redis, Qdrant, Portkey **completion**, Jina embed+rerank, Logfire token, LangSmith `/ok` |
| GET | `/metrics` | Prometheus | — | text/plain | instrumentator | in-process |
| GET | `/graph` | Mermaid PNG of compiled graph | Bearer if key set | `image/png` or `{"error": "..."}` | `get_graph_image` | LangGraph draw |
| POST | `/query` | Run RAG | JSON below | JSON below or 401/422/429/500 | `query` | guard, graph, Qdrant, Jina, Portkey |

**Not implemented:** `GET /query/status/{job_id}` (still referenced by UI/evals).

### `POST /query` schemas

Request (`QueryRequest`):

```json
{
  "q": "How do I start Redis for a Kubernetes work queue?",
  "thread_id": "demo-7f3c1a"
}
```

`thread_id` optional.

Success (shape from `query()`):

```json
{
  "question": "How do I start Redis for a Kubernetes work queue?",
  "answer": "<model text>",
  "thought_process": ["Intent: Technical", "Search Term: ...", "Context Retrieved"],
  "status": "Response generated.",
  "sources": ["CONTENT: <chunk>", "CONTENT: <chunk>"],
  "thread_id": "demo-7f3c1a"
}
```

Blocked:

```json
{
  "question": "...",
  "answer": "<rail text>",
  "thought_process": ["Intent: Guardrails Fired", "Retrieval: Skipped"],
  "status": "Blocked by guardrails.",
  "sources": [],
  "thread_id": "..."
}
```

Error 500:

```json
{
  "request_id": "<uuid>",
  "thread_id": "...",
  "status": "error",
  "message": "Failed to process request. Please try again later."
}
```

### Internal interfaces

| Function | Contract |
|---|---|
| `guard(str) -> (bool, str\|None)` | fired + canned text, or proceed |
| `search_enterprise_knowledge(q, limit) -> list[dict]` | `{content, source, score}` — **source/score unused by retriever** |
| `rerank_documents(q, docs, top_n) -> list[str]` | strings only |
| `embed_query` / `embed_texts` | `list[float]` / `list[list[float]]` |
| Graph invoke | `AgentState` in/out |

### External HTTP

- Portkey gateway URL (`PORTKEY_GATEWAY_URL` from SDK).
- `https://api.jina.ai/v1/embeddings`, `/v1/rerank`.
- Qdrant cluster URL.
- OpenAI API for guardrails + RAGAS judge.
- LangSmith `{LANGSMITH_ENDPOINT}/ok`.

---

## 19. Configuration and Dependency Management

**Hierarchy:** process env > `.env` via pydantic-settings `env_file=".env"` > field defaults. `extra="ignore"` so leftover `POSTGRES_URI` / Groq keys do not crash.

**Packaging:** `pyproject.toml` is source of truth. `uv.lock` pins. `requirements.txt` is a secondary list (currently drifting: comments + unpinned names). Docker installs `[project.dependencies]` only (no evals extra, no `evals/` copy).

### Environment reference (names only)

| Variable | Required | Default | Consumed by | Effect if missing |
|---|---|---|---|---|
| `OPENAI_API_KEY` | yes | — | Settings, guardrails ChatOpenAI, RAGAS fallback | import/startup fail or judge fail |
| `PORTKEY_API_KEY` | yes | — | gateway client | import fail / LLM fail |
| `PORTKEY_PRIMARY_CONFIG_ID` | yes | — | `_make_headers` | `ValueError` at gateway import |
| `PORTKEY_PRIMARY_SLUG` | no | `marathon-api` | model string | — |
| `PORTKEY_FALLBACK_SLUG` | no | `anthropic-fallback` | **stored, unused in Python** | fallback only if Portkey config uses it |
| `JINA_API_KEY` | yes as `str` | may be empty | embed + rerank | empty: mxbai embed; skip rerank |
| `QDRANT_URL` / `QDRANT_CLUSTER_ENDPOINT` | yes | — | Qdrant clients | validation error if both absent |
| `QDRANT_API_KEY` | no | None | Qdrant | unauthenticated cluster only |
| `QDRANT_COLLECTION` | no | `enterprise_rag` | ingest + search | — |
| `NEON_DB_URL` | no | None | checkpointer | MemorySaver |
| `UPSTASH_REDIS_REST_URL` + `TOKEN` | no | None | limiter + health | in-memory limits |
| `RAG_API_KEY` | no | None | `settings.API_KEY` | open `/query` |
| `RATE_LIMIT_PER_MINUTE` | no | 20 | SlowAPI | — |
| `STRICT_STARTUP` | no | false | startup | boot despite failed probes |
| `LOGFIRE_TOKEN` | no | None | configure | spans dropped; **crash if BASE_URL set** |
| `LOGFIRE_BASE_URL` | no | None | EU endpoint | see above |
| `LANGSMITH_API_KEY` | no | None | tracing | tracing off |
| `LANGSMITH_TRACING` | no | `"true"` | env | ignored without key |
| `LANGSMITH_PROJECT` | no | `rag_scale_test` | env | — |
| `LANGSMITH_ENDPOINT` | no | smith API | health + env | — |
| `JUDGE_OPENAI_API_KEY` | no | falls back to OpenAI | RAGAS | uses prod key |
| `BACKEND_URL` | UI/evals | `http://localhost:8000` | Streamlit, pipeline | — |
| `LOGFIRE_IGNORE_NO_CONFIG` | ops | — | Logfire SDK | silences warnings; Compose sets `1` |

Dev vs prod: Compose sets `RAG_API_KEY=""`, `RATE_LIMIT_PER_MINUTE=60`, `LOGFIRE_IGNORE_NO_CONFIG=1`. ECS templates inject secret ARNs and `STRICT_STARTUP=false`.

---

## 20. Deployment and Runtime Architecture

### Local (verified commands; live RAG not re-run here)

```powershell
uv venv --python 3.12 .venv
uv sync --frozen --extra dev
# copy .env.example -> .env and fill required keys
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
uv run streamlit run ui/app.py --server.address 127.0.0.1 --server.port 8501
# optional
uv sync --frozen --extra dev --extra evals
uv run streamlit run evals/app.py --server.address 127.0.0.1 --server.port 8502
```

Tests (dummy env, no paid APIs):

```powershell
$env:LOGFIRE_IGNORE_NO_CONFIG = "1"
$env:JINA_API_KEY = "dummy"
$env:OPENAI_API_KEY = "dummy"
$env:PORTKEY_API_KEY = "dummy"
$env:PORTKEY_PRIMARY_CONFIG_ID = "pc-dummy"
$env:QDRANT_URL = "https://dummy.example.com"
uv run pytest tests/
```

Ingestion (destructive if `--wipe`):

```powershell
python -m app.ingestion.processor DATA --wipe
```

### Docker Compose

Services: `qdrant` (6333/6334), `api` (host 8000 → container 8080), `ui` (8501) with `BACKEND_URL=http://api:8080`. Image is the same Dockerfile for API and UI.

### Dockerfile

`python:3.12-slim-bookworm`, uv binary, `uv pip install --system` of main dependencies, copy `app/` + `ui/` only, user `appuser`, uvicorn `:8080`.

### ECS (configured, live deploy Unable to Verify)

- CI: ruff + pytest on 3.12 with dummy env.
- CD: on successful CI of `main`/`deployment`, build/push ECR, render task defs, deploy `rag-api` and `rag-ui` (UI `continue-on-error: true`).
- Fargate 1024 CPU / 2048 MB for API.

```mermaid
flowchart TB
    subgraph local [Local or Compose]
        ST[Streamlit :8501]
        UV[Uvicorn :8000 or :8080]
        QD[(Qdrant)]
        ST --> UV
        UV --> QD
    end
    subgraph cloud [Configured external]
        Jina[Jina APIs]
        PK[Portkey]
        OAI[OpenAI]
        Neon[(Neon)]
        Upstash[(Upstash)]
        LF[Logfire]
        LS[LangSmith]
    end
    UV --> Jina
    UV --> PK --> OAI
    UV --> Neon
    UV --> Upstash
    UV --> LF
    UV --> LS
    subgraph aws [CD templates]
        ECR[ECR image]
        ECS[ECS Fargate]
        ECR --> ECS
    end
```

**Scaling:** one Uvicorn worker implied; MemorySaver and in-memory limiter **do not share** across replicas. Use Neon + Upstash for more than one task. Qdrant is external in production templates.

---

## 21. Architectural Decisions and Trade-offs

Labeled **Documented** (comment/README) or **Inferred**.

| Decision | Solves | Advantages | Limitations | Alternatives | Implications |
|---|---|---|---|---|---|
| Sync `/query` not Celery **Documented** (`local_testing.md`) | Simpler ops | One process | Long HTTP; UI 180s timeout | Queue + poll (dead code remains) | Latency = full RAG |
| 3-node acyclic graph **Documented** | Avoid loops | Predictable cost (≤2 LLM + retrieve) | No multi-hop | Cyclic planner, tool agents | Single rewrite only |
| Guardrails outside graph **Documented** | Don’t pay for blocked prompts | Cost/safety | Greeting rail shadows conversational node | Graph node; regex first | Extra OpenAI call per query |
| Portkey saved config **Documented** | Workspace `block_inline_config` | Fallback/cache in gateway | Opaque; slug unused in code | Direct OpenAI | Harder local mocking |
| Jina embed + rerank **Code** | Managed quality | No local ranker RAM | API cost/latency; FlashRank docs lie | Local FlashRank, Cohere | Network on every technical query |
| mxbai fallback **Code** | Offline embed | 1024-dim match | Huge torch image; space mismatch if mixed | Fail closed | Docker size |
| Character chunk 1500 **Code** | Simple | Fast ingest | No overlap; giant paragraphs | RecursiveCharacter, markdown headers | Retrieval granularity |
| UUID points **Code** | Easy upsert | — | Duplicate on re-ingest | Hash(filename+chunk) | Index bloat |
| Shared `RAG_API_KEY` **Documented** | Demo auth | Simple | Not multi-tenant | OIDC | Portfolio risk if public |
| Optional Neon/Upstash **Documented** | Cheap local | Runs without SaaS | Lost memory; unshared limits | Always-on docker postgres | `/ready` 503 when unset |
| RAGAS offline **Documented** | Quality loop | Standard metrics | Cost, 300-char context distortion | Heuristic metrics | Operator-only |
| Streamlit not React **Inferred** | Fast UI | One language | Fake stream; Deploy button | Next.js | Fine for demo |

---

## 22. Implementation Status and Architecture Gaps

| Component | Status | Existing | Missing | Evidence | Priority |
|---|---|---|---|---|---|
| Query API | Implemented | Sync LangGraph `/query` | Streaming, upload | `app/main.py` | — |
| Planner routing | Implemented | CONVERSATIONAL vs retrieve | Robust parse of planner output | `graph.py` `route_planner` | P2 |
| Retrieval | Implemented | k=15 cosine | Hybrid, filters | `qdrant_service.py` | P2 |
| Rerank | Implemented | Jina v3 top 5 | — | `ranking_service.py` | — |
| Citations | Partially Implemented | payload `source`; retriever drops it | Filename/score in `documents` | `retriever.py` vs `qdrant_service.py` | P1 |
| Abstain on empty | Missing | empty context still generates | Prompt + policy | `responder.py` | P1 |
| Output rails | Missing | input only | Output Colang | `rails.py` | P1 |
| OCR | Missing | pdfplumber text only | Scanned PDFs skipped | `pdf.py` | P2 |
| HTTP ingest | Missing | CLI | `/ingest` | `processor.py` | P2 |
| Idempotent ingest | Missing | random UUIDs | Stable ids | `processor.py` | P1 |
| AuthZ / users | Missing | shared bearer | Per-user threads | `verify_api_key` | P1 if public |
| FastAPI lifespan | Partially Implemented | deprecated `on_event` | lifespan context | `main.py` | P3 |
| Logfire FastAPI auto | Missing | extra installed | `instrument_fastapi` | `main.py` | P3 |
| Logfire empty token + BASE_URL | Placeholder / bug | UI guards; API does not | skip configure | `main.py` vs `ui/app.py` | P0 local |
| Celery poll | Dead code | UI + evals branches | Route gone | `ui/app.py`, `evals/pipeline.py` | P3 |
| Legacy UI | Implemented | `st_cloud_ui.py` | Auth, BACKEND_URL | file | P3 retire |
| Eval console | Partially Implemented | buttons; ragas extra | boots without logfire/ragas | `evals/app.py` | P2 |
| deepeval | Configured but Not Integrated | extra | no import | `pyproject.toml` | P3 |
| Vertex / nvidia / loguru / numpy / pytz | Configured but Not Integrated | declared | no imports | grep | P3 |
| FlashRank | Planned in old docs | — | not in code | `DOCS/07_*.md` | docs debt |
| Tests | Partially Implemented | 35-style mocked HTTP | no LLM/Qdrant integration | `tests/` | P2 |
| `/ready` paid probe | Implemented | hello completion | cheaper probe | `connection_checker.py` | P2 cost |
| `get_request_id` | Placeholder | setter used | never read | `logging.py` | P3 |
| `get_async_openai_client` | Placeholder | defined | unused | `gateway/client.py` | P3 |
| `PORTKEY_FALLBACK_SLUG` | Configured but Not Integrated | env default | unused in Python | `config.py` | P3 |
| Stale DOCS | Documentation inconsistencies | FlashRank, Groq, Gemini | rewrite or archive | `DOCS/` | P2 |
| `evals/data_parser.py` paths | Partially Implemented | `data/` lowercase | Linux path | file | P3 |
| YAML `gpt-3.5-turbo` | Documentation inconsistencies | Colang YAML | live gpt-5-mini | `colang_rules.py` | P3 |
| Multi-replica memory | Partially Implemented | Neon optional | default MemorySaver | `graph.py` | P1 prod |
| Token metrics | Missing | latency counters | usage | Prometheus | P3 |
| Human-in-the-loop | Missing | — | — | graph | n/a |
| Parallel graph nodes | Missing | sequential | — | `graph.py` | n/a |

**Tests gap:** `test_create_checkpointer_prefers_postgres_when_available` assumes `NEON_DB_URL` is set (CI dummy). Locally unset, `create_checkpointer` returns `MemorySaver` before the mocked Postgres import.

**Security:** open `/query` without `RAG_API_KEY`; `/metrics` public; query text in Logfire.

**Scalability:** one blocking worker; torch in image; 15+rerank+2 LLM per technical question.

---

## 23. Source Code Reading Roadmap

### Stage 1 — Boot and HTTP

1. [`app/config.py`](app/config.py) — required vs optional env; `postgres_uri` / `redis_url`. Understand Settings before anything else.
2. [`app/main.py`](app/main.py) — import order, `startup_event`, `QueryRequest`, `query()`. Know the JSON contract.
3. [`app/health.py`](app/health.py) + [`connection_checker.py`](app/services/health/connection_checker.py) — liveness vs readiness (paid probe).

**Next:** how a request becomes an answer.

### Stage 2 — Graph

4. [`app/agents/state.py`](app/agents/state.py) — which keys append vs overwrite.
5. [`app/agents/graph.py`](app/agents/graph.py) — `route_planner` exact string; checkpointer fallback.
6. [`planner.py`](app/agents/nodes/planner.py) — prompt; `CONVERSATIONAL`.
7. [`retriever.py`](app/agents/nodes/retriever.py) — dropped metadata.
8. [`responder.py`](app/agents/nodes/responder.py) — two prompts; 25k cap; retries.

### Stage 3 — Knowledge

9. [`embedding.py`](app/services/retrieval/embedding.py) — lazy Jina vs mxbai.
10. [`qdrant_service.py`](app/services/retrieval/qdrant_service.py) — empty on failure.
11. [`ranking_service.py`](app/services/retrieval/ranking_service.py) — skip without key.
12. [`processor.py`](app/ingestion/processor.py) then loaders + [`splitter.py`](app/ingestion/chunking/splitter.py).

### Stage 4 — Safety and models

13. [`colang_rules.py`](app/guardrails/colang_rules.py) then [`rails.py`](app/guardrails/rails.py) — substring detectors.
14. [`gateway/client.py`](app/gateway/client.py) — headers, unused async helper.

### Stage 5 — Clients and eval

15. [`ui/app.py`](ui/app.py) vs [`st_cloud_ui.py`](ui/st_cloud_ui.py).
16. [`evals/pipeline.py`](evals/pipeline.py), [`guardrails_eval.py`](evals/guardrails_eval.py), [`metrics.py`](evals/metrics.py), [`golden_dataset.json`](evals/golden_dataset.json).
17. [`tests/`](tests/) — what is actually guaranteed.

### Stage 6 — Ship

18. `Dockerfile`, `docker-compose.yml`, `.github/workflows/ci.yml`, `cd.yml`.

---

## 24. Engineering and Interview Revision

### 30-second explanation

Perceptra is a FastAPI RAG service. Guardrails may refuse a question. Otherwise a three-node LangGraph either answers from chat memory or embeds the query, searches Qdrant, reranks with Jina, and generates with `gpt-5-mini` through Portkey. Documents are ingested offline from disk, not uploaded through the API.

### 2-minute architecture

Clients hit `POST /query`. Auth is an optional shared bearer token. SlowAPI rate-limits by IP. NeMo Guardrails (direct OpenAI `gpt-5-mini`) classifies off-topic, jailbreak, greeting, capabilities, farewell using Colang examples; substring indicators short-circuit the graph. The graph state is a TypedDict with append-only `messages`. The planner rewrites or returns `CONVERSATIONAL`. Technical path: 1024-dim Jina (or mxbai) query vector, cosine top 15, Jina rerank top 5, generate with up to 25k chars of `CONTENT:` chunks. Thread state lives in Neon Postgres or in-process MemorySaver. Observability is manual Logfire spans, optional LangSmith, Prometheus counters. Evaluation is a separate Streamlit/CLI that replays a 15-question golden set and optionally RAGAS.

### Detailed walkthrough

Follow Workflow B in §17 with files from Stage 2–4 of §23. Mention: citations dropped in `retrieve_node`; no output rail; `/ready` costs a completion; leftover Celery poll in the UI.

### Concepts this repo actually demonstrates

- Agentic **routing** vs tool-calling agents
- Checkpointer memory vs session cookies
- Bi-encoder retrieval + cross-encoder rerank
- Gateway vs direct provider
- Input rails vs output rails
- Sync RAG vs async workers
- Optional SaaS with in-process fallbacks
- LLM-as-judge evaluation vs unit tests
- Embedding space consistency (1024-dim constraint)

### 30 questions and code-grounded answers

1. **What is the graph topology?** Planner → (retriever | responder) → responder → END. `app/agents/graph.py`.
2. **How does routing work?** `current_query == "CONVERSATIONAL"`. Anything else retrieves.
3. **Are guardrails a node?** No. `guard()` in `query()` before `invoke`.
4. **Which model serves the planner?** Portkey `@slug/gpt-5-mini` via LangChain `ChatOpenAI`.
5. **Which model serves the responder?** Same slug via OpenAI SDK `portkey_client`.
6. **Which model serves guardrails?** Direct `ChatOpenAI` + `OPENAI_API_KEY`, not Portkey.
7. **Default retrieval depth?** 15 Qdrant points, 5 after rerank.
8. **Similarity metric?** Cosine, set at collection create.
9. **Embedding dimension?** Hardcoded 1024.
10. **Query vs passage embeddings?** Jina `task` parameter.
11. **What if Qdrant is down?** `[]` after 3 retries; generation still runs.
12. **What if Jina rerank is down?** Original order truncated to `top_n`.
13. **Chunking?** Paragraph pack, 1500 characters, no overlap.
14. **Why re-ingest duplicates?** UUID point ids, no delete-by-source.
15. **How is conversation stored?** LangGraph checkpointer keyed by `thread_id`.
16. **What if Neon is unset?** `MemorySaver`; lost on restart; not shared.
17. **Is `RAG_API_KEY` a user id?** No. Shared secret. Docstring on `QueryRequest`.
18. **Rate limit backend?** Upstash Redis or SlowAPI memory; IP key.
19. **Does `/health` check Qdrant?** No. `/ready` does.
20. **Why can `/ready` cost money?** `_check_portkey_gateway` runs a completion.
21. **Streaming?** No token stream; UI types characters locally.
22. **Citations?** Payload has `source`; retriever keeps only text prefixed `CONTENT:`.
23. **FlashRank?** Not in `app/`. Stale `DOCS/`.
24. **Celery?** No route; poll branches are dead.
25. **How is tool correctness computed?** Jaccard of thought_process-mapped names vs `expected_tools`.
26. **Does headless eval run RAGAS?** No. `run_evals.py` does not import `metrics.py`.
27. **Portkey fallback in Python?** No. Saved config / `PORTKEY_FALLBACK_SLUG` unused.
28. **Office parser library?** `python-docx` / `python-pptx`, not unstructured.
29. **Can scanned PDFs ingest?** Only if pdfplumber extracts text; else skip.
30. **What tests prove the LLM works?** None. Tests mock `guard` and `rag_agent.invoke`.

### Debugging map

| Symptom | Look first |
|---|---|
| API dies at import with LogfireConfigError | `LOGFIRE_BASE_URL` set, token empty; `app/main.py` configure |
| `ValueError: PORTKEY_PRIMARY_CONFIG_ID is not set` | `gateway/client.py` `_make_headers` |
| `/query` 401 | `RAG_API_KEY` vs UI `st_cloud_ui` missing header |
| `/query` 422 | empty `q` or illegal `thread_id` |
| `/query` 429 | SlowAPI; `RATE_LIMIT_PER_MINUTE` |
| Always greeting, never RAG | Colang greeting rail vs planner |
| Empty/wrong answers | Qdrant collection name; ingest `--wipe`; retriever empty; 25k truncate |
| Duplicate chunks | re-ingest without wipe |
| Eval UI red Logfire box | same configure bug; then missing ragas |
| Memory lost | MemorySaver; new `thread_id` from Clear History button |
| `/ready` 503 with Neon unset | expected; `STRICT_STARTUP` still allows boot |
| Graph PNG fails | `GET /graph` catch returns JSON error |

---

## Document control

| Field | Value |
|---|---|
| Path | `technical-architecture.md` |
| Inspected commit | `b58bbb1a422b9e438c3650af69911156ed3fd75b` |
| Code vs docs conflicts | Root `ARCHITECTURE.md` and `DOCS/01`–`11` still mention FlashRank / Celery / Groq in places |
| Runtime verification | Not re-executed for this write-up. Earlier session: API failed Logfire configure; chat UIs rendered; eval UI crashed on Logfire; RAGAS extra missing |
| Files changed for this task | Copied to repo root as `technical-architecture.md` |
