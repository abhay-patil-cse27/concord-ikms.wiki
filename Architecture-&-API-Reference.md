# Architecture & API Reference

> **Context-Oriented Cognitive Memory Layer for Multi-Source Knowledge Integration, Adaptive Retrieval, and Trust-Aware Institutional Intelligence**  
> *Mega Project 2026–27 — Kolhapur Institute of Technology (KIT)*

This reference documents CONCORD's modular monolith architecture, data contracts, and REST API endpoints.

---

## 🏛️ Modular Monolith Structure

The backend is architected in Python 3.11 using FastAPI, structured as decoupled domain modules with explicit interfaces:

```text
backend/app/
├── api/v1/                   # Unified router mounting module sub-routers
│   ├── auth.py              # Authentication & JWT issuance
│   ├── users.py             # User accounts & RBAC management
│   ├── organizations.py     # Departments & membership isolation
│   ├── documents.py         # File ingestion & lifecycle management
│   ├── governance.py        # Approval queues & human-in-the-loop review
│   ├── search.py            # Hybrid RRF search endpoint
│   ├── rag.py               # Grounded RAG & conversational ask endpoint
│   ├── conversations.py     # Dialogue turns & contextual rewriting
│   ├── system.py            # Dual-Mode LLM runtime management & diagnostics
│   ├── evaluation.py        # Benchmark runner & metrics API
│   └── audit.py             # Cryptographic audit ledger
├── core/
│   ├── config.py            # Pydantic Settings & environment variables
│   ├── database.py          # SQLAlchemy 2.0 Async engine & sessionmaker
│   ├── guardrails.py        # PromptGuard injection defense & sanitization
│   └── security.py          # Bcrypt hashing & JWT verification
└── modules/
    ├── identity/            # User, Role, Permission entities & services
    ├── organizations/       # Department entities & services
    ├── documents/           # Document ingestion, parsers & chunkers
    ├── retrieval/           # ChromaDB, BM25, RRF, FlashRank & Dual-Mode LLM
    ├── conversations/       # Multi-turn memory, SSE streaming & contextual rewriting
    ├── workflows/           # Governance approval & Comparative Research Agent
    └── audit/               # SHA-256 cryptographic chain models & ledger
```

---

## 🌐 API Endpoint Directory (`/api/v1`)

### 1. Authentication & Identity (`/auth`, `/users`)
- `POST /api/v1/auth/login` — Standard email & bcrypt password login; returns JWT bearer token.
- `POST /api/v1/auth/demo-login` — Fast-path persona authentication for authorized institutional roles.
- `GET /api/v1/auth/me` — Resolves authenticated user profile, department ID, and assigned role codes.
- `GET /api/v1/users/` — Lists all registered users (Guarded by `platform_admin`).
- `PATCH /api/v1/users/{id}/status` — Activates or deactivates an institutional account.

### 2. Document Governance & Ingestion (`/documents`, `/governance`)
- `POST /api/v1/documents/upload` — Multipart document upload (PDF, DOCX, XLSX, CSV, OCR) synchronous path. Calculates SHA-256 digest, chunks content (using `TabularChunker` and atomic Markdown table grids for structured fee/mark distributions), generates embeddings, and indexes in ChromaDB.
- `POST /api/v1/documents/upload-async` — Non-blocking asynchronous document ingestion. Dispatches background processing and returns a unique `job_id` with HTTP 202 Accepted.
- `GET /api/v1/documents/jobs/{job_id}` — Polls real-time stage progress (Upload → Extract → Chunk → Vectorize) and completion percentage (0-100%).
- `GET /api/v1/documents/` — Lists all active institutional documents filtered by user department scope.
- `GET /api/v1/documents/{id}` — Fetches document metadata and all constituent chunks with token coordinates.
- `DELETE /api/v1/documents/{id}` — Cascades document removal across relational metadata, MinIO storage, and ChromaDB vector index.
- `PATCH /api/v1/documents/{id}/lifecycle` — Updates document status (`draft` → `in_review` → `active` → `superseded`).
- `GET /api/v1/governance/pending-documents` — Fetches documents awaiting department admin review.
- `POST /api/v1/governance/documents/{id}/review` — Submits review decision (`approved` or `rejected`) with review notes.
- `GET /api/v1/documents/{id}/download` — Streams raw file bytes with Content-Disposition headers, powering the in-app dual-pane `PDFViewerModal` with direct page navigation (`#page={n}&zoom={z}`) and exact sentence grounding highlights.

### 3. Contextual Search & Grounded RAG (`/search`, `/rag`, `/conversations`)
- `POST /api/v1/search/query` — Executes Hybrid Retrieval: BM25 lexical search + ChromaDB cosine similarity fused via Reciprocal Rank Fusion (RRF k=60) and re-ranked with FlashRank Cross-Encoder.
- `POST /api/v1/rag/ask` — Evaluates query via the **Adaptive Intent Router**:
  - `direct_conversational`: Direct chit-chat / greeting responses without vector search (**0 citations**, low latency ~350ms).
  - `multi_step_comparative`: Multi-query decomposition generating Markdown comparison matrices.
  - `hybrid_rrf`: Evidence-grounded synthesis citing exact source chunks `[1]`, `[2]`.
- `GET /api/v1/conversations` — Lists conversation sessions strictly owned by the authenticated caller (`owner_id == current_user.id`).
- `POST /api/v1/conversations` — Creates a new persistent conversation session with server-side token-bound ownership.
- `GET /api/v1/conversations/{id}` — Retrieves conversation messages. Enforces `ConversationPolicy`: returns **`404 Not Found`** for non-owners to prevent ID probing. Admin cannot read private chat messages.
- `DELETE /api/v1/conversations/{id}` — Deletes conversation session and cascades messages. Returns **`404 Not Found`** for non-owners.
- `POST /api/v1/conversations/ask` — Appends user turn, executes contextual query rewriting, queries RAG, and logs turn metadata (without prompt text).
- `POST /api/v1/conversations/ask-stream` — Real-time Server-Sent Events (SSE) token streaming (TTFT <200ms) with typewriter effect, emitting structured SSE events:
  - `event: session` — Dispatches conversation ID and session title.
  - `event: status` — Emits pipeline state (`conversational`, `retrieving`, `generating`).
  - `event: citations` — Emits structured source provenance metadata (or empty `[]` for conversational turns).
  - `event: token` — Yields delta token chunks in real-time.
  - `event: done` — Final completion payload with latency, model used, and citation count.
- **Client-Side Stream Cancellation & Stop Button:** Integrated `AbortController` signal wired into `consumeSSE`. The UI provides a prominent `[STOP ⏹]` button and `Escape` keyboard shortcut that immediately cancels generation and frees browser resources.
- **Relevance Score Gating:** If all retrieved candidate chunks score $\le 0.0001$, irrelevant documents are dropped before prompt construction. The system returns an institutional absence statement with **0 citations**, eliminating hallucinations on out-of-domain queries.

### 4. Empirical Evaluation & Security Audit (`/evaluation`, `/audit`)
- `GET /api/v1/evaluation/metrics` — Returns architecture matrix (BM25 vs Vector vs CONCORD Hybrid).
- `POST /api/v1/evaluation/run` — Executes automated benchmark across 5 canonical scenarios. Restricted strictly to `system:admin` (`platform_admin`).
- `GET /api/v1/audit/events` — Retrieves security audit ledger. Restricted to `platform_admin`. Records metadata only (query length, latency, tokens)—never raw prompts or question text.
- `POST /api/v1/audit/feedback` — Ingests user answer verification ratings (`helpful` / `unhelpful`) and optional notes for continuous RAG quality monitoring.

### 5. System & Dual-Mode LLM Engine (`/system`)
- `GET /api/v1/system/llm-config` — Retrieves active routing (`cloud` vs `local`), node URL, model tag, and Groq status (`platform_admin` only).
- `PUT /api/v1/system/llm-config` — Hot-swaps inference routing strategy, target OpenAI-compatible node URL, or model tag in-memory without server downtime.
- `POST /api/v1/system/llm-test` — Probes inference node URL (Ollama, vLLM, LAN lab PC, or tunnel) for reachability, latency, and available models.
- **Anti-Repetition Penalties & Loop Breakers:** Generative payloads enforce `presence_penalty: 0.3` and `frequency_penalty: 0.4`. Streaming pipelines include automatic substring repetition detection to halt runaway degeneration on small local models.

---

## 🗄️ Database Schema & Storage Strategy

CONCORD utilizes the **Strategy Pattern** to support both zero-configuration local iteration and scalable production deployment:

### Relational Storage & Data Isolation
- **Per-User Isolation:** `owner_id` (indexed FK to `users.id`) and `visibility` (`private`, `department`, `public`) enforced via Alembic migration `0002_user_data_isolation.py`.
- **Reusable Pagination:** Reusable `PaginationParams` (`limit: 1-200`, `offset`) across all collection endpoints.
- **Multi-Format Parsers & OCR:** Layout-aware `ImagePreprocessor` with adaptive luminance binarization, 1.5x upscaling, and `ScannedImageParser` for circular image ingestion (PNG, JPG, TIFF, BMP, WEBP).
- **Development & Unit Tests:** SQLite via `aiosqlite` (`concord_dev.db`). In-memory testing execution with **85 backend + 9 frontend tests passing (94/94 total, 100% green)**.
- **Production:** PostgreSQL 16 with `pgvector` containerized on port 5432.

### Vector Storage
- **Embedded ChromaDB:** Target directory `backend/data/chroma`. Uses `PersistentClient` with cosine distance metric (`hnsw:space: cosine`). Index-level filtering applied on every query:
  ```python
  where = {"department_id": user.primary_department_id}
  ```

---

[[Home]] | [[Live-Demonstration-&-Viva-Guide]]
