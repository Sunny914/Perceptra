<div align="center">

# Perceptra

### Agentic RAG & Document Intelligence

A FastAPI service that turns local documents into a guarded, retrievable knowledge base, then answers questions through a three-node LangGraph: **planner → retriever → responder**.

[Python 3.12](https://www.python.org/) · [LangGraph](https://github.com/langchain-ai/langgraph) · [Qdrant](https://qdrant.tech/) · [Jina](https://jina.ai/) · [FastAPI](https://fastapi.tiangolo.com/) · [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) · [Portkey](https://portkey.ai/) · [RAGAS](https://docs.ragas.io/)

[Overview](#overview) · [Architecture](#system-architecture) · [How it works](#how-perceptra-works) · [Getting started](#getting-started) · [API](#api-reference) · [Status](#current-implementation-status)

**[Explore the complete technical architecture → `technical-architecture.md`](technical-architecture.md)**

</div>

---

## Overview

Enterprise documentation is larger than a prompt window. Pasting a Kubernetes guide, an Intel note, and a networking runbook into a chat model is slow, ungrounded, and unsafe for off-topic or jailbreak input.

**Perceptra** indexes those files offline, then answers questions against the index. It is not a chatbot that “always retrieves.” A planner first decides whether the turn is conversational (history is enough) or technical (search is required). Technical turns run dense retrieval in Qdrant, Jina reranking, and a Portkey-backed `gpt-5-mini` completion. Off-topic and jailbreak-style prompts are intercepted by NeMo Guardrails **before** the graph runs.

That is the difference from a basic RAG loop of `embed → search → generate`:

| Basic RAG | Perceptra |
|---|---|
| Every question hits the vector store | Planner skips retrieval for greetings and follow-ups that only need memory |
| Single-stage similarity search | Top-15 cosine search, then Jina cross-encoder rerank to 5 chunks |
| Prompt-only safety | Input rails run in the API layer so blocked text never pays for search or generation |
| No quality loop | Golden-set replay, guardrail TP/TN scoring, optional RAGAS |
| Opaque failures | Logfire spans, optional LangSmith traces, Prometheus counters |

The serving path is a **single-pass** graph (no cycles, no tool-calling swarm). Ingestion is a **CLI**, not an upload API. Treat it as a working engineering system you can run locally, not as a claimed production SaaS.

---

## Key capabilities

| Capability | What you get | Why it matters |
|---|---|---|
| Multi-format parsers | PDF, HTML, TXT, DOCX, PPTX via pypdf, pdfplumber, BeautifulSoup, python-docx, python-pptx | One ingest path over mixed enterprise files; scanned PDFs with no extractable text are skipped (no OCR) |
| CLI ingestion | `python -m app.ingestion.processor` | Repeatable indexing without exposing an upload surface |
| Chunking | Paragraph packing, 1500-character budget, no overlap | Fast local splitting; metadata (`source`, `source_type`) is stored on Qdrant points |
| Embeddings | `jina-embeddings-v3` (1024-dim); local `mxbai-embed-large-v1` fallback | Query vs passage tasks stay in the same dimension as the collection |
| Vector store | Qdrant collection `enterprise_rag`, cosine distance | Managed or Compose-hosted ANN search |
| Neural rerank | `jina-reranker-v3`, `top_n=5` | Cross-encoder precision on a short candidate list instead of ranking the whole corpus |
| LangGraph | Planner, retriever, responder; Postgres checkpointer or in-process `MemorySaver` | Controlled routing and per-`thread_id` history |
| Input guardrails | NeMo Colang flows (off-topic, jailbreak, greeting, capabilities, farewell) | Cost and safety gate; **output** rails are not implemented |
| LLM path | OpenAI-compatible client through Portkey; model `@slug/gpt-5-mini` | One gateway for planner and responder; guardrails call OpenAI directly |
| FastAPI | Sync `POST /query` | The full graph runs inside the request (no Celery worker) |
| Chat UI | Streamlit `ui/app.py` | Shows planner steps and returned chunk text |
| Eval UI / CLI | `evals/app.py`, `evals/run_evals.py` | Operator replay of 15 golden questions and 6 guardrail cases |
| RAGAS | Optional `evals` extra; five LLM metrics + Jaccard tool correctness | Offline quality loop; not part of the default install |
| Observability | Logfire spans, LangSmith when keyed, Prometheus `/metrics` | Three different jobs: app traces, LangChain traces, scrapeable counters |

---

## System architecture

Ingestion and query are separate processes that share Qdrant. Observability sits beside both paths. Evaluation calls the live API; it is not a fourth runtime inside FastAPI.

```mermaid
flowchart TB
    subgraph ingest["CLI ingestion"]
        DOCS["DATA files"] --> PARSE["Parsers"]
        PARSE --> CHUNK["chunk_text"]
        CHUNK --> EMB["Jina embeddings"]
        EMB --> QD[("Qdrant")]
    end

    subgraph queryPath["Query path"]
        UI["Streamlit or curl"] --> API["FastAPI POST /query"]
        API --> GR{"NeMo input rails"}
        GR -->|"blocked"| UI
        GR -->|"pass"| PL["Planner"]
        PL -->|"conversational"| RS["Responder"]
        PL -->|"technical"| RT["Retriever"]
        RT --> QD
        RT --> RR["Jina rerank"]
        RR --> RS
        RS --> PK["Portkey gpt-5-mini"]
        RS --> UI
    end

    subgraph evalPath["Operator evaluation"]
        GOLD["golden_dataset.json"] --> PIPE["Live /query replay"]
        PIPE --> API
        PIPE --> RAGAS["RAGAS optional"]
    end

    OBS["Logfire / LangSmith / Prometheus"]
    API -.-> OBS
    PL -.-> OBS
    RT -.-> OBS
    RS -.-> OBS
    PARSE -.-> OBS
```

LangGraph topology (three nodes, one pass):

```mermaid
flowchart TB
    STARTNODE["POST /query after rails pass"] --> PLAN["planner"]
    PLAN -->|"current_query is CONVERSATIONAL"| RESP["responder"]
    PLAN -->|"otherwise"| RETR["retriever"]
    RETR --> RESP
    RESP --> FINISH["JSON answer + plan + sources"]
```

**[Explore the complete technical architecture → `technical-architecture.md`](technical-architecture.md)**

File-level walkthrough, state schema, ingestion sequence, observability coverage, and trade-offs live there — not in this README.

---

## How Perceptra works

### A. Document ingestion

Ingestion is **offline and CLI-only**. There is no HTTP upload route.

```text
file on disk → parser by extension → UTF-8 text → paragraph chunks
            → JSON under processed_data/ → embed_texts → Qdrant upsert
```

```mermaid
flowchart LR
    A["DATA/"] --> B["parse pdf/html/txt/docx/pptx"]
    B --> C["chunk 1500 chars"]
    C --> D["processed_data JSON"]
    C --> E["embed passages"]
    E --> F[("Qdrant cosine 1024")]
```

| Stage | What happens |
|---|---|
| Input | A folder (default `DATA/`). Subfolders named `true` / `noisy` become `source_type`. |
| Parse | Extension routing in `app/ingestion/processor.py`. PDFs try pypdf, then pdfplumber on blank pages. |
| Chunk | `chunk_text` packs `\n\n` paragraphs until 1500 characters. Oversized paragraphs are not split further. |
| Persist | `{filename, source_type, chunks}` JSON for inspection. |
| Index | 1024-dim vectors; payload `{text, source, source_type}`. Point IDs are random UUIDs — re-running **without** `--wipe` duplicates points. |

`--wipe` deletes the collection named by `QDRANT_COLLECTION` (default `enterprise_rag`) before recreating it. Use it only when you intend to rebuild the index.

### B. Agentic query pipeline

A question is **not** an autonomous multi-agent debate. It is one HTTP request through a compiled `StateGraph`.

1. **Validate** — `q` is 1–4000 characters; optional `thread_id` must match `^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$`. Missing `thread_id` becomes a new UUID.
2. **Auth / rate limit** — optional shared `RAG_API_KEY` bearer token; SlowAPI by client IP (Redis if Upstash is set, otherwise process memory).
3. **Input rails** — NeMo `LLMRails.generate`. If the reply contains a known rail phrase, the handler returns immediately (`status: "Blocked by guardrails."`). Greeting / farewell / capabilities rails can answer without retrieval. This is **earlier** than the planner’s conversational path.
4. **Invoke graph** with `{messages, current_query, documents, plan, status}` and `configurable.thread_id`.
5. **Planner** — one Portkey completion. Output is exactly `CONVERSATIONAL` or a rewritten search string.
6. **Retriever** (technical only) — query embedding → Qdrant `query_points` (k=15) → Jina rerank (5) → `documents` as `CONTENT: …` strings. Filename and score from Qdrant are **not** forwarded.
7. **Responder** — conversational prompt uses history only; technical prompt concatenates chunks up to 25 000 characters, then `portkey_client.chat.completions.create`.
8. **Response** — `{question, answer, thought_process, status, sources, thread_id}`. The Streamlit UI types the completed string locally; the LLM call itself is not streamed.

Thread memory is a LangGraph checkpointer: Neon Postgres when `NEON_DB_URL` is set, otherwise `MemorySaver` (lost on process restart, not shared across replicas).

### C. Evaluation and observability

These are complementary, not interchangeable.

| Tool | When it runs | Job |
|---|---|---|
| **Logfire** | API, ingest, and UI if a token is configured | Manual spans around `/query`, rails, planner, retrieval, rerank, generation, parse, chunk |
| **LangSmith** | When `LANGSMITH_API_KEY` is set | LangChain/LangGraph traces (planner `ChatOpenAI`) |
| **Prometheus** | Every `/query` | `rag_requests_total`, `rag_request_duration_seconds`, `guardrails_blocks_total`, plus default HTTP metrics at `GET /metrics` |
| **RAGAS** | Operator button in `evals/app.py` after a live pipeline | Faithfulness, answer relevancy, context precision/recall, answer correctness (judge `gpt-5-mini`) |
| **Jaccard tool correctness** | Same eval UI | Compares expected vs inferred tool names (`retrieve_documents` / `direct_answer` / `guardrails`) |
| **Guardrail P/R/A** | Eval UI and `python -m evals.run_evals` | Six labeled cases → TP/TN/FP/FN |

`evals/run_evals.py` replays the golden set and guardrail cases against a running API. It does **not** import RAGAS. The Streamlit console does, so install `--extra evals` first. Judge calls are slow and billable; the UI does not start them until you click **Run Eval Metrics**.

No published benchmark numbers are included here. Run the suite against your own index if you need scores.

---

## Engineering highlights

### Modular document intelligence

Parsers, chunking, embedding, and Qdrant upsert are separate modules under `app/ingestion` and `app/services/retrieval`. Adding a format means a loader plus one `elif` in `process_file`, not a change to `/query`.

### Two-stage retrieval

Bi-encoder search is cheap at corpus scale and weak at fine ranking. Cross-encoders are the reverse. Perceptra retrieves **15** neighbors, then asks `jina-reranker-v3` for the **5** that should enter the prompt. If the rerank API fails, the original Qdrant order is truncated to five so the user still gets an answer.

### Graph-based orchestration

LangGraph holds workflow state (`AgentState`) and a checkpointer instead of ad-hoc globals. The graph is acyclic: at most one retrieval hop per request. That keeps cost predictable (guard LLM + planner + optional retrieve + responder).

### LLM gateway

Planner and responder send OpenAI-compatible requests to Portkey with a **saved config ID** (`PORTKEY_PRIMARY_CONFIG_ID`). Retry/cache behavior is whatever that config defines in the Portkey dashboard. The Python client always requests `@PORTKEY_PRIMARY_SLUG/gpt-5-mini`. An `anthropic-fallback` slug exists in env; it is **not** branched on in application code. Guardrails use `OPENAI_API_KEY` directly.

### Input safety

Rails run **outside** the graph so a blocked prompt never hits Qdrant or Portkey. Matching is example-based Colang, not a WAF. There is no output groundedness rail and no abstain-if-empty-context policy.

### Evaluation-driven loop

A checked-in `evals/golden_dataset.json` (15 RAG items, 6 rail cases) drives live `/query` capture. That is how you debug “wrong tool” vs “wrong chunk” vs “unguarded jailbreak” without reading production logs first.

### Observability

Logfire tells you *which span failed*. LangSmith tells you *what the planner prompt looked like*. Prometheus tells you *how often rails fire and how long `/query` takes*. Token usage is not exported.

### Backend contracts

Pydantic settings fail fast on missing required keys. `QueryRequest` enforces length and `thread_id` shape. `/health` is process liveness; `/ready` probes dependencies (including a small paid Portkey completion). `/docs` is FastAPI’s OpenAPI UI.

---

## Technology stack

| Layer | Technology | Responsibility |
|---|---|---|
| Runtime | Python 3.11–3.12 (`<3.13`; torch 2.5.1) | Application language |
| Packaging | uv, `pyproject.toml`, `uv.lock` | Locked installs |
| API | FastAPI, Uvicorn | Sync RAG HTTP |
| Config | pydantic-settings | `.env` validation |
| Orchestration | LangGraph, LangChain ChatOpenAI | Graph + planner LLM adapter |
| Memory | Neon Postgres **or** `MemorySaver` | Thread checkpoints |
| Rate limits | SlowAPI, optional Upstash Redis | `/query` throttle |
| Guardrails | NeMo Guardrails | Input classification |
| LLM | Portkey + OpenAI `gpt-5-mini` | Planner and responder |
| Embeddings | Jina v3, mxbai fallback | Query and passage vectors |
| Vectors | Qdrant | Cosine ANN |
| Rerank | Jina reranker v3 | Candidate refinement |
| Parsing | pypdf, pdfplumber, BeautifulSoup, python-docx, python-pptx | Local extract |
| UI | Streamlit | Chat and eval consoles |
| Eval | RAGAS, pandas (optional extra) | Offline metrics |
| Observability | Logfire, LangSmith, Prometheus | Spans, traces, counters |
| Delivery | Docker, Compose, GitHub Actions, ECS task templates | Image, CI, deploy workflow |

Unused declarations in `pyproject.toml` (for example Vertex AI, loguru, deepeval) are **not** listed as product features.

---

## Interfaces

This repository does not currently ship screenshots or a logo. The UIs you can run:

| Interface | Command | Port (suggested) | Notes |
|---|---|---|---|
| Chat | `uv run streamlit run ui/app.py` | 8501 | Sends `BACKEND_URL` + bearer `RAG_API_KEY`; shows plan steps and chunk text |
| Eval console | `uv run streamlit run evals/app.py` | 8502 | Needs `--extra evals`; RAGAS is a button, not automatic |
| OpenAPI | browse `http://127.0.0.1:8000/docs` | 8000 | FastAPI Swagger UI |
| Prometheus | `GET /metrics` | 8000 | Scrape endpoint |
| Graph PNG | `GET /graph` | 8000 | Compiled LangGraph drawing (auth if key set) |

`ui/st_cloud_ui.py` is a legacy chat that hardcodes `http://localhost:8000` and omits the Authorization header. Prefer `ui/app.py`.

---

## Repository structure

```text
app/                  FastAPI app, graph, parsers, retrieval, guardrails
  main.py             POST /query, startup, metrics
  agents/             LangGraph compile + planner / retriever / responder
  ingestion/          CLI processor, chunking, loaders
  services/retrieval/ Jina embeddings, Qdrant, rerank
ui/app.py             Primary Streamlit chat
evals/                Golden set, live pipeline, optional RAGAS UI
tests/                Mocked API and helper tests
DATA/                 Sample true / noisy documents for ingest
technical-architecture.md  Full implementation reference
Dockerfile            API and UI image (Python 3.12)
docker-compose.yml    qdrant + api + ui
.github/workflows     CI (ruff, pytest) and ECS CD templates
```

Full file-level map and reading order: [`technical-architecture.md`](technical-architecture.md).

---

## Getting started

### Prerequisites

- Python **3.12** (3.11 works; **3.13 does not** — `torch==2.5.1` has no wheel)
- [uv](https://docs.astral.sh/uv/)
- A Qdrant URL (Qdrant Cloud or the Compose `qdrant` service)
- API keys for OpenAI, Portkey (including a saved **config ID**), and Jina

### Install

```powershell
git clone https://github.com/Sunny914/Perceptra.git
cd Perceptra

uv venv --python 3.12 .venv
.\.venv\Scripts\Activate.ps1
uv sync --frozen --extra dev
```

Linux / macOS:

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv sync --frozen --extra dev
```

RAGAS console:

```powershell
uv sync --frozen --extra dev --extra evals
```

`pyproject.toml` / `uv.lock` are the source of truth. Do not install packages globally.

### Environment

Copy [`.env.example`](.env.example) to `.env`. Do not commit `.env`.

**Required for a real `/query`:** `OPENAI_API_KEY`, `PORTKEY_API_KEY`, `PORTKEY_PRIMARY_CONFIG_ID`, `JINA_API_KEY`, `QDRANT_URL` or `QDRANT_CLUSTER_ENDPOINT`.

**Optional:** `NEON_DB_URL` (durable threads), `UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN` (shared rate limits), `RAG_API_KEY` (bearer auth), `LOGFIRE_TOKEN`, `LANGSMITH_API_KEY`, `JUDGE_OPENAI_API_KEY`.

`RAG_API_KEY` is one shared demo secret. It does not identify a user. Anyone with the key and a `thread_id` can continue that thread.

If `LOGFIRE_BASE_URL` is set and `LOGFIRE_TOKEN` is empty, API import can fail. Either set a token or clear the base URL. Compose sets `LOGFIRE_IGNORE_NO_CONFIG=1`.

### Ingest documents

```powershell
python -m app.ingestion.processor DATA --wipe
```

Omit `--wipe` to append (and accept duplicate points). Point the CLI at another folder if you do not want the sample `DATA/` tree.

### Run API and chat

```powershell
# Terminal 1
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000

# Terminal 2
uv run streamlit run ui/app.py --server.address 127.0.0.1 --server.port 8501
```

Optional connectivity report (this **does** call Qdrant, Jina, and a Portkey completion):

```powershell
python -m app.services.health.connection_checker
```

### Docker Compose

Compose starts local Qdrant, the API on host **8000** (container 8080), and the UI on **8501**. Set `QDRANT_URL` in `.env` to the cluster you actually want (`http://qdrant:6333` inside Compose, or your cloud URL).

```powershell
docker compose up --build
```

### Evaluation

Backend must already be running. Headless replay (no RAGAS):

```powershell
python -m evals.run_evals
```

Streamlit console (install `--extra evals` first):

```powershell
uv run streamlit run evals/app.py --server.address 127.0.0.1 --server.port 8502
```

Do not click **Run Eval Metrics** unless you intend to spend judge tokens (~tens of minutes).

### Tests (no live providers)

```powershell
$env:LOGFIRE_IGNORE_NO_CONFIG = "1"
$env:JINA_API_KEY = "dummy"
$env:OPENAI_API_KEY = "dummy"
$env:PORTKEY_API_KEY = "dummy"
$env:PORTKEY_PRIMARY_CONFIG_ID = "pc-dummy"
$env:QDRANT_URL = "https://dummy.example.com"
uv run ruff check app tests evals
uv run ruff format --check app tests evals
uv run pytest tests/
```

Tests mock the graph and rails. They do not prove Qdrant, Jina, or the LLM.

---

## API reference

FastAPI serves OpenAPI at [`/docs`](http://127.0.0.1:8000/docs) and ReDoc at [`/redoc`](http://127.0.0.1:8000/redoc) when the server is local.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Process banner JSON |
| `GET` | `/health` | Liveness (`{"status":"ok"}`) — no dependency checks |
| `GET` | `/ready` | Readiness; 503 if any probe fails (includes a paid LLM ping) |
| `GET` | `/metrics` | Prometheus text |
| `GET` | `/graph` | LangGraph PNG (bearer if `RAG_API_KEY` is set) |
| `POST` | `/query` | Run rails + graph; return answer |

There is no `/query/status/{job_id}` and no ingest route.

**Request**

```json
{
  "q": "How do I start Redis for a Kubernetes work queue?",
  "thread_id": "demo-7f3c1a"
}
```

**Response (shape)**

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

```powershell
curl.exe -s -X POST "http://127.0.0.1:8000/query" `
  -H "Content-Type: application/json" `
  -d "{\"q\": \"How do I start Redis for a Kubernetes work queue?\", \"thread_id\": \"demo-7f3c1a\"}"
```

Add `-H "Authorization: Bearer <RAG_API_KEY>"` when that variable is set.

---

## Evaluation and observability

- **Dataset:** `evals/golden_dataset.json` — 15 grounded questions across Kubernetes-style domains, plus 6 guardrail cases.
- **Live capture:** each question hits `/query`; answers truncated to 300 characters for the judge; five source strings kept.
- **Metrics (RAGAS extra):** faithfulness, answer relevancy, context precision, context recall, answer correctness, plus Jaccard tool correctness (no LLM).
- **Tracing:** Logfire spans listed in `technical-architecture.md` §15. FastAPI auto-instrumentation is not wired (`instrument_fastapi` is not called).
- **Metrics scrape:** `GET /metrics`.
- **Errors:** failed LLM after retries → HTTP 500 with a generic message; Qdrant failure → empty context, generation still runs.

No faithfulness or latency numbers are published in this README.

---

## Current implementation status

| Capability | Status |
|---|---|
| Multi-format text parsing (PDF/HTML/TXT/DOCX/PPTX) | Implemented |
| CLI document ingestion | Implemented |
| Semantic retrieval (Qdrant cosine, k=15) | Implemented |
| Neural reranking (Jina, top 5) | Implemented |
| LangGraph planner / retriever / responder | Implemented |
| Input guardrails (NeMo) | Implemented |
| Streamlit chat + eval consoles | Implemented |
| RAGAS + golden-set replay | Implemented (optional extra) |
| Logfire / LangSmith / Prometheus | Implemented (partial auto-instrumentation) |
| Docker Compose + CI workflow | Implemented |
| ECS CD workflow | Configured; live deploy not verified here |
| Output guardrails | Not implemented |
| OCR / scanned PDFs | Not implemented |
| Hybrid (BM25 + dense) retrieval | Not implemented |
| HTTP document upload | Not implemented |
| Source citations (filenames in the answer) | Partial — payload stores `source`; retriever drops it |
| Idempotent ingest | Not implemented (UUID points) |
| Per-user authentication | Not implemented (optional shared bearer key) |

Setup and safety notes that affect running the project: set `RAG_API_KEY` before exposing `/query`; `/ready` spends a completion; empty Logfire token with a base URL can block startup; `--wipe` destroys the vector collection.

---

## Future improvements

Prospective work, not a committed roadmap:

- HTTP ingest with stable point IDs (hash of file + chunk)
- Forward filename/score into `sources` and the prompt
- Abstain when retrieval returns nothing
- Output rails / grounding checks
- Hybrid retrieval and OCR
- Stronger identity than a shared API key
- `logfire.instrument_fastapi` and token-usage metrics
- Published eval scores on a frozen index

---

## Technical documentation

| Document | Use it for |
|---|---|
| **[`technical-architecture.md`](technical-architecture.md)** | System map, parsers, ingest, graph state, LLM path, rails, eval, observability, deployment, gaps, interview reading order |
| [`.env.example`](.env.example) | Variable names and comments |

Older files under `DOCS/01_…`–`11_…` and root `ARCHITECTURE.md` still mention stacks the code does not use (for example FlashRank). **`technical-architecture.md` is the current reference.**

---

<div align="center">

**Perceptra** — agentic RAG for documents you can actually index.

[github.com/Sunny914/Perceptra](https://github.com/Sunny914/Perceptra)

No license file is included in this repository.

</div>
