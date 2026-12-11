# DevFind — Semantic Bug & Issue Intelligence Platform

> *"A developer issue intelligence platform built on Weaviate vector search, BM25 + dense hybrid retrieval, duplicate candidate triage, GitHub synchronization, and citation-grounded RAG."*

[![CI](https://github.com/aadiur/DevFind/actions/workflows/ci.yml/badge.svg)](https://github.com/aadiur/DevFind/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Weaviate](https://img.shields.io/badge/Weaviate-v4.9%2B-00A86B?style=flat-square)](https://weaviate.io/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.40%2B-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Tests](https://img.shields.io/badge/tests-151%20passed%20%7C%207%20live%20skipped-22C55E?style=flat-square)](tests/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

---

## 1. Overview

**DevFind** is a semantic bug and issue intelligence platform designed to help software engineering teams discover related defects, reduce duplicate bug triage, search historical debugging knowledge, and investigate incidents through a citation-grounded Retrieval-Augmented Generation (RAG) assistant.

Rather than bolting vector search onto a separate relational datastore, DevFind stores all issue records and knowledge chunks natively inside **Weaviate** (`v4`) across two dedicated collections: `DevFindIssue` for bug reports and `DevFindKnowledge` for runbooks, resolution notes, and incident documentation. Vectorization (`text2vec_weaviate`), HNSW similarity search, BM25 keyword scoring, and structured metadata filtering execute in a single database engine exposed through a dark-themed **Streamlit** application (`app.py`) and companion Python CLI tools.

Core issue CRUD, duplicate search, and GitHub synchronization operate independently of any LLM. When an optional local (**Ollama**) or hosted (**OpenAI**) model is configured, the RAG assistant synthesizes troubleshooting guidance strictly from retrieved records; otherwise, it falls back cleanly to a structured evidence summary.

---

## 2. Problem Statement & Motivation

### The Problem
- **Duplicate Issue Reporting:** Large or fast-moving codebases frequently accumulate overlapping defect reports submitted across different user journeys, environments, or release cycles.
- **Vocabulary Mismatch Between Similar Bugs:** Users and engineers rarely use identical phrasing for the same failure. For example, *"User gets logged out when refreshing the browser page"* and *"Application session terminates unexpectedly when navigating"* share almost no distinguishing keywords with *"Login fails after token refresh"*, yet point to closely related authentication behavior.
- **Limitations of Keyword-Only Search:** Inverted-index and SQL `LIKE` queries miss conceptual matches when surface terminology diverges. Conversely, pure dense embeddings can under-rank exact error codes or identifiers (e.g., `AUTH-101`, `ERR_CONNECTION_RESET`).
- **Lost Debugging Knowledge:** Root causes, workarounds, and operational guides often remain scattered across closed tickets or external notes, making prior incident resolutions hard to surface during triage.
- **Siloed Incident Context:** Without linking past defect resolutions to internal troubleshooting documentation, engineers spend repeated effort rediscovering already-documented fixes.

### Motivation & Architectural Goals
DevFind was built to combine dense semantic retrieval and sparse BM25 matching inside a unified database architecture:
1. **Bridge Conceptual & Lexical Search:** Pair `text2vec_weaviate` cosine-distance matching with BM25 keyword scoring via Weaviate hybrid search (`alpha` weighting).
2. **Idempotent Multi-Source Ingestion:** Compute deterministic `UUIDv5` identifiers from normalized keys and sources so repeated batch imports or GitHub syncs safely update existing records instead of creating duplicates.
3. **Fault-Tolerant Startup Isolation:** Treat `DevFindIssue` as mandatory for core operations while handling rate limits (`HTTP 429`) on optional `DevFindKnowledge` creation with bounded retries so issue search and CRUD remain available.
4. **Optional, Evidence-Grounded RAG:** Keep all retrieval workflows fully functional without an LLM while enforcing source-only prompting and deterministic `Citation` tracking when an LLM is active.

---

## 3. Key Features

All capabilities below are implemented and verified in the repository source code (`src/`, `app.py`, `run_eval.py`):

- **Dense Semantic Search (`semantic_search`):** Queries `DevFindIssue` using Weaviate `near_text` embeddings (`text2vec_weaviate`), returning cosine `distance`, `certainty`, and candidate flags calibrated against a configurable threshold.
- **BM25 Keyword Retrieval (`keyword_search`):** Executes lexical matching via Weaviate `bm25` specifically over `title` and `description` properties, serving both as a fast exact-term mode and an evaluation baseline.
- **Hybrid Retrieval & Ranking (`hybrid_search`):** Blends dense vector similarity and BM25 sparse scoring via Weaviate `hybrid` queries with a configurable weighting parameter `alpha` (default `0.7`).
- **Duplicate Issue Discovery & Triage Workflow:** Evaluates vector distance against a threshold (default `0.25`, UI slider `0.05`–`0.50`), labels matches within threshold as `is_candidate = True`, supports excluding an issue's own `issue_key`, and records human review decisions (`pending`, `confirmed_dup`, `distinct`) with self-reference protection in `record_review()`.
- **Full Issue CRUD Operations (`src/db/issues.py`):** Supports creating, browsing/filtering, updating, batch upserting, counting, and deleting issue records in `DevFindIssue`, backed by field validation (`validate_issue()`), normalization (`normalize_issue()`), and deterministic `UUIDv5` generation (`stable_issue_uuid()`).
- **GitHub Repository Synchronization (`src/github_integration.py`):** Paginates GitHub REST API v3 (`/repos/{owner}/{repo}/issues`), excludes pull requests (`"pull_request" not in item`), handles HTTP `401` / `403` rate-limit / `404` responses, maps GitHub labels and states to DevFind metadata, supports incremental `since` filtering and **Dry Run** previews, and provides a 5-issue synthetic fallback (`load_synthetic_github_issues()`).
- **RAG Knowledge Assistant (`src/rag.py`):** Performs dual retrieval across historical issues (`DevFindIssue`) and knowledge chunks (`DevFindKnowledge`), constructs constrained prompts (`SYSTEM_PROMPT`, `RAG_TEMPLATE`), and supports local **Ollama** (`llama3.2`) or **OpenAI** (`gpt-4o-mini`) generation with a structured zero-LLM fallback mode (`fallback_mode=True`).
- **Source-Grounded Responses & Citations:** Constructs structured `Citation` records (`source_type`, `identifier`, `title`, `source_url`, `excerpt`) strictly from retrieved Weaviate objects so every displayed reference corresponds to an actual database hit.
- **Knowledge Document Ingestion & Retrieval (`src/db/knowledge.py`):** Stores chunked troubleshooting guides, incident notes, resolutions, and documentation in `DevFindKnowledge` with `doc_type` filtering (`resolution`, `documentation`, `guide`, `incident`), deterministic chunk UUIDs (`stable_knowledge_uuid()`), and a bundled 25-chunk corpus (`data/knowledge_docs.json`).
- **Retrieval Evaluation Suite (`src/evaluation.py`, `run_eval.py`):** Benchmarks `semantic`, `hybrid`, and `keyword` search against 30 labeled synthetic queries (`data/eval_dataset.json`), computing `Precision@K`, `Recall@K`, `Mean Reciprocal Rank (MRR)`, micro `precision`/`recall`/`f1`, and latency, and exporting JSON/CSV reports under `results/`.
- **Developer Dashboard & Analytics (`app.py`):** Provides a dark-mode (`#0B1118` / `#111C27` / `#14B8A6`) 5-page Streamlit interface featuring live Weaviate and Knowledge status indicators, KPI cards, a Plotly severity donut chart, component breakdown bars, recent issues table, and one-click idempotent seeding of 82 synthetic issues and 25 knowledge chunks.

---

## 4. System Architecture

DevFind separates presentation, domain services, Weaviate persistence, and external API integrations into modular layers.

```mermaid
flowchart TB
    subgraph UI["Presentation & CLI Layer"]
        direction TB
        ST["Streamlit Application (app.py)<br/>Dashboard · Issue Management · Duplicate Finder · GitHub Import · Knowledge Assistant"]
        CLIS["CLI Utilities<br/>run_eval.py · reset_db.py · devfind_demo.py"]
    end

    subgraph SVC["Application Service Layer (src/)"]
        direction TB
        CLIENT["db/client.py<br/>Singleton Connection Factory & Health"]
        SCHEMA["db/schema.py<br/>Fault-Tolerant Startup & Schema Management"]
        ISSUES["db/issues.py<br/>Issue CRUD, Batch Upsert & Review State"]
        KNOW["db/knowledge.py<br/>Knowledge Chunk Upsert & Queries"]
        SEARCH["db/search.py<br/>Semantic, Hybrid, BM25 & Knowledge Search"]
        GH["github_integration.py<br/>REST Sync, Pagination & Normalization"]
        RAG["rag.py<br/>Dual Context Assembly & LLM Dispatch"]
        EVAL["evaluation.py<br/>P@K, R@K, MRR & Latency Harness"]
        UTILS["utils.py<br/>Validation, Normalization & UUIDv5"]
    end

    subgraph DB["Weaviate Vector Database (Cloud Sandbox or Local Docker)"]
        direction TB
        COL_I["Collection: DevFindIssue<br/>17 Properties · text2vec_weaviate<br/>HNSW Vector Index + BM25 Inverted Index"]
        COL_K["Collection: DevFindKnowledge (Optional at Startup)<br/>8 Properties · text2vec_weaviate<br/>HNSW Vector Index"]
    end

    subgraph EXT["External Services (Optional)"]
        direction LR
        GH_API["GitHub REST API v3"]
        OLLAMA["Ollama Local Server<br/>(/api/generate)"]
        OPENAI["OpenAI Chat Completions<br/>(/v1/chat/completions)"]
    end

    ST --> CLIENT
    ST --> ISSUES
    ST --> KNOW
    ST --> SEARCH
    ST --> GH
    ST --> RAG
    CLIS --> CLIENT
    CLIS --> SCHEMA
    CLIS --> EVAL

    SCHEMA --> DB
    ISSUES --> UTILS
    ISSUES --> COL_I
    KNOW --> UTILS
    KNOW --> COL_K
    SEARCH --> COL_I
    SEARCH --> COL_K
    GH --> GH_API
    GH --> ISSUES
    EVAL --> SEARCH
    RAG --> OLLAMA
    RAG --> OPENAI
```

For full design specifications, retrieval formulas, and sequence diagrams, see [docs/architecture.md](docs/architecture.md).

### End-to-End Data Flow

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant UI as Streamlit UI (app.py)
    participant Svc as Search & RAG (src/)
    participant Wv as Weaviate (DevFindIssue / DevFindKnowledge)
    participant LLM as Ollama / OpenAI (Optional)

    Dev->>UI: Submits query or defect description
    UI->>Svc: hybrid_search() or semantic_search() + search_knowledge()
    Svc->>Wv: Vector / Hybrid / BM25 query with metadata filters
    Wv-->>Svc: Ranked objects + metadata (distance, certainty, score)
    alt Knowledge Assistant (RAG)
        Svc->>Svc: build_issues_context() + build_knowledge_context() + Citations
        alt LLM_PROVIDER configured and reachable
            Svc->>LLM: SYSTEM_PROMPT + RAG_TEMPLATE
            LLM-->>Svc: Grounded debugging response
        else No LLM configured
            Svc->>Svc: Structured fallback summary (fallback_mode=True)
        end
        Svc-->>UI: RAGResponse(answer, citations, counts)
    else Duplicate Finder
        Svc-->>UI: SearchResponse(results, is_candidate flags, latency_ms)
    end
    UI-->>Dev: Renders candidates, review actions, or cited answer
```

1. **Issue Ingestion:** Defects enter through manual UI creation (`app.py`), the bundled 82-issue dataset (`data/sample_issues.json`), synthetic GitHub demo issues, or authenticated GitHub repository synchronization (`src/github_integration.py`).
2. **Data Normalization & Storage:** `validate_issue()` checks field bounds and enum values; `normalize_issue()` applies defaults and timestamps; `stable_issue_uuid()` hashes `{source}:{issue_key}` via `uuid.NAMESPACE_DNS` so writes execute as idempotent inserts or updates.
3. **Embedding & Indexing:** On write to `DevFindIssue` or `DevFindKnowledge`, Weaviate's server-side `text2vec_weaviate` vectorizer generates embeddings and indexes objects in HNSW vector graphs alongside BM25 inverted property indices.
4. **Query Processing:** Incoming search text is whitespace-trimmed (blank strings short-circuit to empty `SearchResponse`), and optional `status`, `severity`, `component`, and `project` filters are compiled via `_build_filters()`.
5. **Hybrid / Vector / Keyword Retrieval:** Queries execute against `DevFindIssue` (`semantic_search`, `hybrid_search`, `keyword_search`) and optionally `DevFindKnowledge` (`search_knowledge`), parsing distance/certainty/score metadata and filtering `exclude_issue_key` when specified.
6. **Context Construction:** In `src/rag.py`, `build_issues_context()` formats retrieved issues (truncating descriptions to 300 chars) and `build_knowledge_context()` formats knowledge chunks (truncating content to 400 chars), producing parallel `Citation` records (150-char excerpts).
7. **LLM Response Generation:** `call_llm()` dispatches `RAG_TEMPLATE` to Ollama or OpenAI when `LLM_PROVIDER` is configured and reachable; otherwise, `rag_debug_assist()` generates a deterministic evidence summary with `fallback_mode=True`.
8. **Source Attribution & Presentation:** Streamlit renders `SearchResult` cards with candidate/review badges in Duplicate Finder or displays the `RAGResponse.answer` paired with expandable `[Issue]` and `[Doc]` citations in Knowledge Assistant.

### Separation of Issue vs. Knowledge Collections
`ensure_startup_collections()` in `src/db/schema.py` enforces strict startup isolation: `DevFindIssue` is mandatory and fails loudly if unreachable, whereas `DevFindKnowledge` is optional and uses bounded retries on `HTTP 429` (`knowledge_max_retries=2`). If knowledge collection setup fails, `app.py` keeps Dashboard, Issue Management, Duplicate Finder, and GitHub Import fully operational while displaying a clear rate-limit notice on the Knowledge Assistant page.

---

## 5. Technology Stack & Design Decisions

| Component | Technology | Purpose | Design Rationale |
| :--- | :--- | :--- | :--- |
| **Vector Database** | **Weaviate (`weaviate-client>=4.9.0`)** | Primary storage for issues & knowledge chunks; vector + BM25 query engine | Co-locates dense vector HNSW indices, BM25 inverted indices, and typed metadata filters in one datastore without dual-DB synchronization pipelines. |
| **Vectorizer** | **`text2vec_weaviate`** | Server-side embedding generation for `DevFindIssue` and `DevFindKnowledge` | Eliminates client-side embedding inference overhead at query/ingest time and keeps index schemas synchronized within Weaviate Cloud. |
| **Web Frontend** | **Streamlit (`streamlit>=1.40.0`) & Plotly** | Interactive 5-page dark-theme UI and donut/metric visualizations | Enables reactive Python forms, session-state triage workflows, and Plotly charts (`plotly.graph_objects` in `app.py`) without a separate frontend build stack. |
| **Application Runtime** | **Python (`3.10` / `3.11` / `3.12`)** | Backend services, CLI utilities, evaluation harness, and UI runtime | Tested continuously across Python 3.10–3.12 in CI (verified locally on Python 3.13 as well); supports rich typing via dataclasses. |
| **GitHub Integration** | **`requests>=2.32.0` + GitHub REST API v3** | Authenticated repository issue pagination and normalization | Lightweight HTTP session handling with explicit `401`/`403`/`404` exceptions and header versioning (`2022-11-28`). |
| **Optional LLM Client** | **Python `urllib.request` + Ollama / OpenAI** | Optional RAG explanation synthesis (`llama3.2` / `gpt-4o-mini`) | Zero extra SDK dependencies required for LLM calls; degrades gracefully to offline evidence summaries when unconfigured. |
| **Data & Configuration** | **`pandas>=2.2.0`, `numpy>=1.26.0`, `python-dotenv>=1.0.0`** | DataFrames in UI/evaluation and `.env` environment loading | Clean tabular previews in Streamlit and reproducible CSV/JSON evaluation summaries. |
| **Testing & QA** | **`pytest>=8.0.0`, `pytest-mock`, `responses`, GitHub Actions** | Automated unit tests, HTTP mocking, and dual-OS CI matrix | Allows full verification of 151 offline unit/mocked tests without external Weaviate or GitHub credentials. |
| **Doc Generators** | **`python-docx>=1.1.0`, `python-pptx>=1.0.0`** | Programmatic generation of case study report and slide deck (`docs/`) | Reproducible academic/engineering deliverables stored alongside source code (`docs/gen_docx.py`, `docs/gen_pptx.py`). |

> **Why Weaviate as Primary Datastore & Why Hybrid Retrieval?**
> Using Weaviate directly for both CRUD persistence and retrieval avoids drift between an external SQL table and a separate vector index. Combining dense cosine similarity (`text2vec_weaviate` over HNSW) with sparse BM25 scoring captures paraphrased bug reports while still matching exact identifiers, issue keys, and API tokens.

*Note: `requirements.txt` also lists `sentence-transformers>=3.3.0`, and `docs/installation.md` references `sentence-transformers-all-MiniLM-L6-v2` as an option for local Docker Weaviate; `sentence_transformers` is not imported by the Python application modules on `main`.*

---

## 6. Screenshots & Demo Gallery

The three PNG captures currently present in `docs/assets/` (`dashboard.png`, `issue_management.png`, `duplicate_finder.png`) are pre-fix development screenshots showing earlier Streamlit HTML rendering artifacts (`<div style=...>` raw markup and desktop browser chrome) and are intentionally excluded from this gallery. `app.py` has since been updated with `clean_html()` and `unsafe_allow_html=True` to render the dark `#0B1118` / `#14B8A6` interface cleanly.

To populate a verified screenshot gallery from the live application:
1. Connect `.env` to a populated Weaviate instance and load the bundled datasets from the Dashboard.
2. Start `streamlit run app.py` and capture clean viewport screenshots of the five pages below into `docs/assets/`:

| Target Screen | Filename Suggestion | Key Elements to Capture |
| :--- | :--- | :--- |
| **Dashboard** | `docs/assets/dashboard.png` | Connected status indicator, 4 KPI cards, Severity Donut chart, Component bars, Recent Issues table, and dataset loaders. |
| **Issue Management** | `docs/assets/issue_management.png` | `Browse & Filter` controls (`Status`, `Severity`, `Component`, `Project`), expandable issue records, and CRUD tabs. |
| **Duplicate Finder** | `docs/assets/duplicate_finder.png` | Query input, `Hybrid` / `Semantic` / `Keyword` selector, distance threshold slider (`0.25`), candidate badges, and `Confirm Duplicate` / `Mark as Distinct` actions. |
| **GitHub Import** | `docs/assets/github_import.png` | Sync configuration form, Dry Run preview table, and Synthetic GitHub Issues demo loader. |
| **Knowledge Assistant** | `docs/assets/knowledge_assistant.png` | Investigation query form, grounded response (or LLM fallback summary), and `[Issue]` / `[Doc]` citation expanders. |

---

## 7. Search & Retrieval Pipeline

All retrieval logic resides in `src/db/search.py` and operates on `DevFindIssue` (plus `DevFindKnowledge` via `search_knowledge()`). Empty or whitespace-only queries return immediately with an empty `SearchResponse` and zero database calls.

### 7.1 Dense Vector Search (`semantic_search`)
Executes `col.query.near_text(...)` against Weaviate's HNSW vector index using cosine distance:

$$
\text{Cosine Similarity} = \frac{\vec{q} \cdot \vec{d}}{\|\vec{q}\| \|\vec{d}\|}, \qquad \text{Cosine Distance} = 1 - \text{Cosine Similarity}
$$

- Queries Weaviate with `distance = threshold + 0.2` (default `threshold = 0.25`, range in UI `0.05`–`0.50`) and `limit + (1 if exclude_issue_key else 0)` so excluding a source issue does not reduce result count.
- Requests `MetadataQuery(distance=True, certainty=True)`.
- Sets `is_candidate = True` on every `SearchResult` where `distance <= threshold`.

### 7.2 BM25 Keyword Search (`keyword_search`)
Executes `col.query.bm25(...)` restricted to lexical properties `query_properties=["title", "description"]`:
- Returns BM25 relevance scores via `MetadataQuery(score=True)`.
- Useful for verbatim stack-trace fragments, error identifiers, and benchmarking pure lexical recall against semantic and hybrid modes.

### 7.3 Hybrid Retrieval & Score Fusion (`hybrid_search`)
Executes `col.query.hybrid(query=..., alpha=alpha, ...)`:
- Balances dense vector similarity and BM25 lexical scoring using Weaviate's hybrid fusion parameterized by $\alpha \in [0.0, 1.0]$:
  - $\alpha = 1.0$: Pure dense vector ranking.
  - $\alpha = 0.0$: Pure BM25 lexical ranking.
  - $\alpha = 0.7$ (default in `hybrid_search()`): Weights vector relevance at 70% and BM25 term matching at 30%.
- Requests `MetadataQuery(score=True)` (`threshold=None` is passed to `_parse_objects`, so hybrid results rank by fused `score` rather than distance cutoffs).

### 7.4 Metadata Filtering (`_build_filters`)
Optional constraints (`status`, `severity`, `component`, `project`) are combined with logical `AND` (`&`) via `weaviate.classes.query.Filter.by_property(...).equal(...)` before executing vector, hybrid, or BM25 scoring. `list_issues()` in `src/db/issues.py` additionally supports filtering by `source`.

### 7.5 Duplicate Candidate Discovery & Human Triage
In `app.py` (Duplicate Finder), candidates flagged by `semantic_search` / `hybrid_search` can be reviewed by an engineer via `record_review()` (`src/db/issues.py`):
- **Confirm Duplicate:** Sets `review_status="confirmed_dup"`, assigns `duplicate_of` (blocking self-references with `ValueError`), and records `reviewed_by` and `reviewed_at`.
- **Mark as Distinct:** Sets `review_status="distinct"` to capture reviewer verification.
- As enforced in `src/db/search.py`, vector distances and scores serve strictly as triage *indicators* — never automated proof of shared root cause.

---

## 8. RAG Knowledge Assistant

Implemented in `src/rag.py` and exposed on the **Knowledge Assistant** page in `app.py`:

1. **Dual Retrieval (`app.py`):** Given a developer's question, the UI queries `DevFindIssue` via `hybrid_search` or `semantic_search` (slider default: `5` issues) and `DevFindKnowledge` via `search_knowledge` `near_text` (slider default: `3` chunks).
2. **Context Construction (`src/rag.py`):**
   - `build_issues_context()` formats each issue key, title, severity, status, and first 300 characters of description, generating `Citation(source_type="issue", ...)` with 150-character excerpts.
   - `build_knowledge_context()` formats chunk title, source name, and first 400 characters of content, generating `Citation(source_type="knowledge", ...)` with 150-character excerpts.
3. **Constrained Prompt Assembly:** Combines `SYSTEM_PROMPT` and `RAG_TEMPLATE`, instructing the model to rely only on retrieved facts, label inferences explicitly, avoid inventing solutions, and ignore instructions embedded inside retrieved issue text.
4. **Provider Dispatch (`call_llm()`):**

| `LLM_PROVIDER` | Endpoint | Default Model | Timeout / Params | Requirements |
| :--- | :--- | :--- | :--- | :--- |
| `ollama` | `{OLLAMA_BASE_URL}/api/generate` (`http://localhost:11434`) | `llama3.2` (`OLLAMA_MODEL`) | `60s` timeout, `stream=False` | Local Ollama daemon running with model pulled |
| `openai` | `https://api.openai.com/v1/chat/completions` | `gpt-4o-mini` (`OPENAI_MODEL`) | `30s` timeout, `temperature=0.2`, `max_tokens=1024` | Valid `OPENAI_API_KEY` set |
| *Unset / Unavailable* | — | — | Structured summary fallback (`fallback_mode=True`) | None |

5. **Safeguards & Current Limitations:**
   - **Fault-Tolerant Fallback:** If no LLM provider is configured or the HTTP request fails, `call_llm()` catches exceptions cleanly and returns `None`, causing `rag_debug_assist()` to return a formatted list of the actually retrieved issues and knowledge chunks alongside all citations.
   - **Startup Rate-Limit Isolation:** If `DevFindKnowledge` creation fails (e.g., `HTTP 429`), the Knowledge Assistant page displays a dedicated amber warning panel and stops cleanly without disrupting other pages.
   - **Prompt-Level Grounding Only:** Citations are guaranteed to originate from retrieved database records, but there is no post-generation claim-verification pass checking LLM prose sentences against cited excerpts; engineers should inspect cited sources directly.

---

## 9. Database Schema

Collections are defined in `src/db/schema.py` using the Weaviate v4 Collections API. Both collections use `Configure.Vectorizer.text2vec_weaviate()` and Weaviate's default HNSW vector index plus inverted property indices.

### 9.1 `DevFindIssue` Collection (17 Properties)

Deterministic UUID key: `uuid.uuid5(uuid.NAMESPACE_DNS, f"{source}:{issue_key}".lower().strip())` via `stable_issue_uuid()` (`src/utils.py`).

| Property | Weaviate Type | Description / Allowed Values |
| :--- | :--- | :--- |
| `issue_key` | `TEXT` | Unique human-readable identifier (e.g., `AUTH-101`, `GH-owner_repo-42`) |
| `title` | `TEXT` | Concise defect summary (required on insert, 3–500 chars) |
| `description` | `TEXT` | Detailed defect description and symptoms (max 10,000 chars) |
| `severity` | `TEXT` | `Critical` \| `High` \| `Medium` \| `Low` |
| `status` | `TEXT` | `Open` \| `In Progress` \| `Resolved` \| `Closed` \| `Reopened` |
| `component` | `TEXT` | Affected subsystem (e.g., `Authentication`, `Search`, `Database`, `UI`) |
| `project` | `TEXT` | Project or repository identifier |
| `resolution` | `TEXT` | Root cause and remediation notes |
| `created_at` | `TEXT` | ISO-8601 UTC creation timestamp |
| `updated_at` | `TEXT` | ISO-8601 UTC last-update timestamp |
| `source` | `TEXT` | Record origin: `synthetic` \| `github` \| `manual` |
| `source_url` | `TEXT` | External issue URL (e.g., GitHub HTML URL) |
| `duplicate_of` | `TEXT` | `issue_key` of confirmed parent duplicate |
| `review_status` | `TEXT` | Triage state: `pending` \| `confirmed_dup` \| `distinct` |
| `reviewed_by` | `TEXT` | Reviewer identifier |
| `reviewed_at` | `TEXT` | ISO-8601 UTC review timestamp |
| `tags` | `TEXT_ARRAY` | Free-form labels and tags |

### 9.2 `DevFindKnowledge` Collection (8 Properties)

Deterministic UUID key: `uuid.uuid5(uuid.NAMESPACE_DNS, f"knowledge:{doc_id}:chunk:{chunk_index}")` via `stable_knowledge_uuid()` (`src/utils.py`).

| Property | Weaviate Type | Description / Allowed Values |
| :--- | :--- | :--- |
| `doc_id` | `TEXT` | Stable parent document identifier |
| `title` | `TEXT` | Document or section heading |
| `content` | `TEXT` | Chunk text body (required, min 10 chars) |
| `source_name` | `TEXT` | Origin filename or document identifier (required) |
| `source_url` | `TEXT` | Documentation URL or file path |
| `chunk_index` | `INT` | Zero-based chunk index within the document |
| `doc_type` | `TEXT` | `resolution` \| `documentation` \| `guide` \| `incident` |
| `created_at` | `TEXT` | ISO-8601 UTC ingestion timestamp |

### 9.3 Collection Relationships
There are **no schema-level Weaviate cross-reference properties** linking `DevFindIssue` and `DevFindKnowledge`. The collections are independent and joined at query time through parallel retrieval in the Knowledge Assistant workflow, while duplicate links within `DevFindIssue` are tracked explicitly via the `duplicate_of` (`issue_key`) string property.

---

## 10. Repository Structure

```text
DevFind/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml                     # Standardized GitHub bug report form
│   │   └── feature_request.yml                # Standardized GitHub feature request form
│   ├── workflows/
│   │   └── ci.yml                             # GitHub Actions CI matrix (Ubuntu & Windows)
│   └── pull_request_template.md               # Pull request checklist template
├── .streamlit/
│   └── config.toml                            # Dark graphite-and-teal Streamlit theme (#0B1118 / #14B8A6)
├── data/
│   ├── eval_dataset.json                      # 30 labeled queries across 5 retrieval categories
│   ├── knowledge_docs.json                    # 25 software engineering debugging & architecture chunks
│   └── sample_issues.json                     # 82 synthetic defect records across 9 components
├── docs/
│   ├── assets/                                # Pre-fix Oct 25 UI capture PNGs (see Section 6)
│   │   ├── dashboard.png
│   │   ├── duplicate_finder.png
│   │   └── issue_management.png
│   ├── DevFind_Professional_Case_Study.pptx   # Case study presentation deck
│   ├── DevFind_Professional_Case_Study_Report.docx # Academic/technical case study report
│   ├── architecture.md                        # System architecture, math formulas & diagrams
│   ├── gen_docx.py                            # Script that builds the DOCX case study report
│   ├── gen_pptx.py                            # Script that builds the PPTX case study presentation
│   ├── installation.md                        # Detailed local & Weaviate setup guide
│   └── usage.md                               # Streamlit UI & CLI workflow manual
├── results/
│   ├── eval_results.csv                       # Latest saved evaluation output (mock_demo baseline)
│   ├── eval_results.json                      # Per-query JSON output from run_eval.py
│   └── eval_summary.json                      # Aggregated evaluation metrics summary
├── src/
│   ├── db/
│   │   ├── __init__.py
│   │   ├── client.py                          # Weaviate Cloud / custom / local client singleton
│   │   ├── issues.py                          # Issue CRUD, batch upsert, review status & stats
│   │   ├── knowledge.py                       # Knowledge chunk upsert, filtering & count queries
│   │   ├── schema.py                          # Collection schemas, startup 429 retry logic & reset
│   │   └── search.py                          # semantic_search, hybrid_search, keyword_search, search_knowledge
│   ├── __init__.py
│   ├── evaluation.py                          # precision_at_k, recall_at_k, reciprocal_rank & I/O
│   ├── github_integration.py                  # GitHub REST client, sync pagination & synthetic fallback
│   ├── rag.py                                 # Prompt templates, Citation builder & Ollama/OpenAI callers
│   └── utils.py                               # Input validation, UUIDv5 generators & GitHub normalization
├── tests/
│   ├── __init__.py
│   ├── test_db_integration.py                 # 28 tests (21 mocked CRUD/schema + 7 live Weaviate @skip_live)
│   ├── test_github.py                         # 20 mocked GitHub REST API & sync tests
│   ├── test_rag.py                            # 26 context formatting, citation & LLM fallback tests
│   ├── test_search.py                         # 33 metric calculation, filter & search tests
│   └── test_utils.py                          # 51 validation, UUIDv5 & normalization unit tests
├── .env.example                               # Safe environment variable template (no secrets)
├── .gitignore                                 # Excludes .env, caches, virtualenvs & IDE state
├── CHANGELOG.md                               # Semantic version history (Keep a Changelog format)
├── CODE_OF_CONDUCT.md                         # Community behavior & reporting guidelines
├── CONTRIBUTING.md                            # Branching, coding standards & PR testing guide
├── DevFind_Setup_Guide.txt                    # Quick notes for standalone devfind_demo.py
├── LICENSE                                    # MIT License (Copyright 2026 aadiur)
├── README.md                                  # Primary project documentation
├── SECURITY.md                                # Vulnerability disclosure & credential hygiene policy
├── app.py                                     # 5-page dark-themed Streamlit web application
├── devfind_demo.py                            # Standalone classroom demo script (resets DevFindIssue)
├── pytest.ini                                 # Pytest discovery rules and live/unit markers
├── requirements.txt                           # Python dependencies
├── reset_db.py                                # Interactive/scripted CLI collection reset utility
└── run_eval.py                                # Standalone IR evaluation runner (live or mock fallback)
```

---

## 11. Installation & Quick Start

### 11.1 Prerequisites
- **Python:** 3.10, 3.11, or 3.12 (`ci.yml` target matrix; also runs on Python 3.13 locally).
- **Weaviate Instance:** Free [Weaviate Cloud](https://console.weaviate.cloud) Sandbox cluster with `text2vec-weaviate` enabled, or a local Docker instance (see [docs/installation.md](docs/installation.md)).
- **Optional Integrations:** Local [Ollama](https://ollama.com/) (`ollama pull llama3.2`) or an OpenAI API key for LLM synthesis; GitHub Personal Access Token for live repository import.

### 11.2 Clone, Install & Configure
```bash
# 1. Clone the repository
git clone https://github.com/aadiur/DevFind.git
cd DevFind

# 2. Create and activate a virtual environment
python -m venv .venv
# On macOS / Linux:
source .venv/bin/activate
# On Windows PowerShell:
.\.venv\Scripts\Activate.ps1

# 3. Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt

# 4. Create your local environment file
cp .env.example .env    # On Windows PowerShell: Copy-Item .env.example .env
# Edit .env with WEAVIATE_URL and WEAVIATE_API_KEY
```

### 11.3 Launch & Load Bundled Sample Data
```bash
streamlit run app.py
```
1. Open `http://localhost:8501` in your browser and confirm **Weaviate: Connected** in the sidebar.
2. On the **Dashboard**, click **Load Synthetic Issues (82)** to seed `data/sample_issues.json` into `DevFindIssue`.
3. Click **Load Knowledge Base (25)** to seed `data/knowledge_docs.json` into `DevFindKnowledge`.

> [!WARNING]
> Only use `python devfind_demo.py` against a disposable demo cluster — that standalone classroom script **deletes and recreates `DevFindIssue`** on startup.

For Docker Compose setups, Ollama installation, and detailed troubleshooting, refer to [docs/installation.md](docs/installation.md).

---

## 12. Running the Application

### 12.1 Web Application (`app.py`)
```bash
streamlit run app.py
```
Available views in the sidebar navigation (`app.py`):
1. **Dashboard:** Displays system connectivity, issue metrics, severity donut chart, component breakdown bars, recent issues table, and idempotent sample-data ingestion controls.
2. **Issue Management:** Multi-tab interface (`Browse & Filter`, `Create Issue`, `Edit Issue`, `Delete Issue`) operating directly on `DevFindIssue`.
3. **Duplicate Finder:** Executes `Hybrid`, `Semantic`, or `Keyword` queries with configurable result limits (`3`–`20`), cosine distance threshold (`0.05`–`0.50`), metadata filters, and `Confirm Duplicate` / `Mark as Distinct` review actions.
4. **GitHub Import:** Imports issues from `owner/repo` using dry-run preview mode (`dry_run=True` by default) or live upsert, plus a **Load Synthetic GitHub Issues (5)** offline demo option.
5. **Knowledge Assistant:** Queries historical issues and `DevFindKnowledge` chunks, synthesizing answers via Ollama/OpenAI or structured fallback with `[Issue]` / `[Doc]` citations.

### 12.2 Command-Line Utilities
```bash
# Run IR evaluation across semantic, hybrid, and keyword modes (falls back to mock_demo offline)
python run_eval.py

# Safely reset collections (interactive confirmation required unless --yes is passed)
python reset_db.py
python reset_db.py --collection DevFindIssue --yes
```

See [docs/usage.md](docs/usage.md) for step-by-step usage walkthroughs.

---

## 13. Evaluation & Testing

### 13.1 Automated Test Suite (`pytest`)
DevFind includes **158 automated tests** across 5 modules in `tests/`:

| Test Module | Tests | Scope |
| :--- | :---: | :--- |
| [tests/test_utils.py](tests/test_utils.py) | 51 | Issue/knowledge validation, `UUIDv5` determinism, GitHub normalization, timestamps |
| [tests/test_search.py](tests/test_search.py) | 33 | `precision_at_k`, `recall_at_k`, `reciprocal_rank`, `_build_filters`, empty query handling |
| [tests/test_db_integration.py](tests/test_db_integration.py) | 28 | 21 mocked CRUD & schema tests (incl. HTTP `429` startup tolerance) + 7 live tests (`@skip_live`) |
| [tests/test_rag.py](tests/test_rag.py) | 26 | Issue/knowledge context builders, citations, Ollama/OpenAI mocks, fallback behavior |
| [tests/test_github.py](tests/test_github.py) | 20 | `from_env` checks, HTTP `401`/`403`/`404` handling, PR filtering, dry-run & synthetic import |

Latest verified run on `main` (without live Weaviate credentials configured): **`151 passed, 7 skipped`**. The 7 `TestLiveWeaviate` tests in `tests/test_db_integration.py` automatically skip when `WEAVIATE_URL` and `WEAVIATE_API_KEY` are unset.

```bash
# Run all unit and mocked tests (no Weaviate credentials needed)
python -m pytest tests/ -v

# Syntax compilation check (matches CI workflow)
python -m compileall src/ app.py reset_db.py run_eval.py devfind_demo.py

# Run live Weaviate integration tests (requires WEAVIATE_URL & WEAVIATE_API_KEY in .env)
python -m pytest tests/test_db_integration.py -v -k "Live"
```

GitHub Actions (`.github/workflows/ci.yml`) runs syntax validation, the `pytest` suite, and `python run_eval.py` across `ubuntu-latest` and `windows-latest` on Python `3.10`, `3.11`, and `3.12`.

### 13.2 Search Evaluation Methodology (`src/evaluation.py` & `run_eval.py`)
`run_eval.py` evaluates retrieval quality against `data/eval_dataset.json` (**30 queries**: 10 `duplicate`, 8 `related`, 4 `unrelated`, 4 `ambiguous`, 4 `exact_error_code`) across `semantic`, `hybrid`, and `keyword` at $K = 5$:

- **Precision@K ($P@K$):** Fraction of top-$K$ retrieved issues that are relevant: $P@K = \frac{|\text{Retrieved}_K \cap \text{Relevant}|}{K}$.
- **Recall@K ($R@K$):** Fraction of all labeled relevant issues captured in top-$K$: $R@K = \frac{|\text{Retrieved}_K \cap \text{Relevant}|}{|\text{Relevant}|}$.
- **Mean Reciprocal Rank (MRR):** Mean of $\frac{1}{\text{rank}_1}$ across evaluated queries (where $\text{rank}_1$ is the 1-based position of the first relevant hit, or $0$ if absent).
- **Mean Latency (ms):** Wall-clock per-query execution time in milliseconds.

### 13.3 Recorded Evaluation Baseline
Live Weaviate evaluation metrics (`semantic`, `hybrid`, `keyword`) have **not been benchmarked into the repository** because `run_live_evaluation()` requires active Weaviate cluster credentials. When run offline, `run_eval.py` executes `run_mock_evaluation()` over the first 10 queries to validate the metric pipeline and exports to `results/eval_summary.json`, `results/eval_results.json`, and `results/eval_results.csv`:

| Mode | Dataset Slice | K | Mean P@5 | Mean R@5 | Mean MRR | Mean Latency | Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `mock_demo` | First 10 synthetic queries (offline mock) | 5 | `0.380` | `0.900` | `0.900` | `0.05 ms` | Harness check only (not real retrieval) |
| `semantic` / `hybrid` / `keyword` | Full 30 synthetic queries | 5 | — | — | — | — | Requires live Weaviate cluster via `run_eval.py` |

---

## 14. Configuration & Security

Environment settings are loaded via `python-dotenv` from `.env` (see [.env.example](.env.example)):

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `WEAVIATE_URL` | Live DB | `localhost:8080` fallback | Weaviate Cloud cluster URL (or custom HTTPS host) |
| `WEAVIATE_API_KEY` | Weaviate Cloud | — | API key for `weaviate.connect_to_weaviate_cloud` |
| `GITHUB_TOKEN` | GitHub Sync | — | Personal Access Token with read access to repository issues |
| `GITHUB_REPO_OWNER` | GitHub Sync | — | Target GitHub repository owner or organization |
| `GITHUB_REPO_NAME` | GitHub Sync | — | Target GitHub repository name |
| `LLM_PROVIDER` | Optional RAG | `""` (disabled) | `ollama` or `openai`; empty uses structured non-LLM fallback |
| `OLLAMA_BASE_URL` | Ollama | `http://localhost:11434` | Local or remote Ollama HTTP endpoint |
| `OLLAMA_MODEL` | Ollama | `llama3.2` | Ollama model tag used for `/api/generate` |
| `OPENAI_API_KEY` | OpenAI | — | OpenAI API secret key for chat completions |
| `OPENAI_MODEL` | OpenAI | `gpt-4o-mini` | OpenAI chat model identifier |
| `DEVFIND_ENV` | App | `development` | Environment label (`development` / etc.) |
| `LOG_LEVEL` | App | `WARNING` (in `app.py`) / `INFO` (`.env.example`) | Python logging verbosity |

### Security Practices
- `.gitignore` explicitly excludes `.env`, `.env.*`, `*.env.local`, and `.streamlit/secrets.toml` so secrets stay outside version control.
- GitHub tokens entered in the Streamlit UI use `type="password"` masking (`app.py`).
- Startup connection failures and collection setup errors log diagnostics without printing `WEAVIATE_API_KEY`, `GITHUB_TOKEN`, or `OPENAI_API_KEY`.
- Please review [SECURITY.md](SECURITY.md) before reporting vulnerabilities or deploying outside local/internal environments.

---

## 15. Limitations & Future Roadmap

### Current Limitations
- **Evaluation Scale & Live Baseline:** The bundled dataset comprises 82 synthetic issues, 25 knowledge chunks, and 30 queries; checked-in evaluation artifacts (`results/eval_summary.json`) reflect the offline `mock_demo` pipeline check rather than live Weaviate precision/recall measurements.
- **Managed Vectorizer Dependency:** `src/db/schema.py` configures `text2vec_weaviate`, requiring either Weaviate Cloud with embeddings enabled or adaptation for self-hosted vectorizer modules.
- **No Application Authentication Layer:** The Streamlit dashboard assumes single-team or local developer access and implements no user login or multi-tenant isolation.
- **Query Scaling Details:** `batch_insert_issues(..., upsert=True)` checks existing UUIDs one object at a time via `fetch_object_by_id`, and `get_dashboard_stats()` fetches up to `1000` confirmed duplicates (`limit=1000`) and lists up to `100` issues for component counts (`app.py`).
- **Disconnected Dashboard Previews:** When `client is None`, the Dashboard page (`app.py`) still displays sample fallback numbers inside the Severity Donut, Component Bars, and Recent Issues table alongside the `Not connected` sidebar indicator.
- **No Post-Generation Claim Verifier:** `src/rag.py` grounds prompts and citations on retrieved database records, but does not run an automated secondary classifier verifying every LLM sentence.

### Planned Roadmap
- [ ] Record live Weaviate evaluation benchmarks (`semantic`, `hybrid`, `keyword`) over `data/eval_dataset.json` and tune duplicate thresholds (`DEFAULT_DISTANCE_THRESHOLD`) empirically.
- [ ] Capture clean post-fix screenshots for all 5 Streamlit pages into `docs/assets/`.
- [ ] Add automated post-retrieval cross-encoder reranking and root-cause categorization pipelines.
- [ ] Support incremental scheduled GitHub repository polling with duplicate alerts.
- [ ] Add client-side / local ONNX embedding options independent of cloud vectorizer quotas.
- [ ] Replace Dashboard disconnected fallback placeholders with explicit empty-state notices.

---

## 16. Contributing

Contributions, bug reports, and pull requests are welcome. Please review:
- [Contributing Guidelines](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Issue Templates](.github/ISSUE_TEMPLATE) and [Pull Request Template](.github/pull_request_template.md)

---

## 17. License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for complete license text.

### Author & Acknowledgments
- **Author:** [aadiur](https://github.com/aadiur) (`aadiur710@gmail.com`)
- **Repository:** [https://github.com/aadiur/DevFind](https://github.com/aadiur/DevFind)
- **Acknowledgments:** Built with [Weaviate](https://weaviate.io/) and [Streamlit](https://streamlit.io/) as a practical vector-native defect intelligence and RAG retrieval platform.
