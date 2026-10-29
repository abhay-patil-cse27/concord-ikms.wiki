# CONCORD — Institutional Knowledge Management System (IKMS)

> **Context-Oriented Cognitive Memory Layer for Multi-Source Knowledge Integration, Adaptive Retrieval, and Trust-Aware Institutional Intelligence**  
> *Mega Project 2026–27 — Kolhapur Institute of Technology (KIT)*

Welcome to the official **CONCORD IKMS Technical Wiki**. This knowledge portal provides architectural diagrams, viva demonstration scripts, empirical benchmark findings, and comprehensive API documentation.

---

## 🏛️ Core System Architecture

CONCORD is engineered as a high-integrity, multi-tenant institutional intelligence platform designed to eliminate institutional knowledge fragmentation across college departments while enforcing **verifiable evidence grounding**, **cryptographic audit logging**, **dual-mode LLM inference**, and **strict index-level RBAC multi-tenancy**.

```mermaid
graph TD
    UI["React 18 (Vite 5) Presentation Layer<br/>- Yellow Brutalist Design System<br/>- Single-Card Claude-Style Thinking Steps<br/>- Real-Time Stop Button & Esc Shortcut<br/>- Click-to-Inspect Citation Provenance Drawer<br/>- Reusable Dynamic BrutalToast & BrutalModal"]
    
    API["FastAPI Modular Monolith Backend<br/>- OWASP ASVS 4.1 RBAC Enforcement<br/>- SHA-256 Tamper-Evident Audit Ledger<br/>- Typed Pydantic v2 Contracts<br/>- PromptGuard Injection & SSRF Defense"]
    
    subgraph Core_Pipelines ["Core Intelligence Pipelines"]
        Ingest["Document Ingestion Pipeline<br/>PDF • DOCX • XLSX • CSV • Scanned OCR<br/>Tabular & Semantic Chunkers"]
        Retrieval["Hybrid Retrieval Engine<br/>Dense MiniLM (384-d) + BM25 Lexical<br/>Reciprocal Rank Fusion (RRF k=60)"]
        Rerank["FlashRank Cross-Encoder<br/>(ms-marco-TinyBERT-L-2-v2)"]
        RelevanceGate["Relevance Score Gate<br/>Drops Chunks with Score <= 0.0001<br/>Zero-Hallucination Failsafe"]
        Router["Conversational Intent Router<br/>Zero-Citation Greetings & Small Talk<br/>Identity & Outburst Normalization"]
    end
    
    subgraph Dual_Mode_LLM ["Dual-Mode LLM Engine (Milestone 11)"]
        Groq["Groq Cloud Provider<br/>Llama 3.3 70B (Fast Cloud Inference)"]
        Local["Local / Remote Inference Node<br/>Ollama / vLLM (Qwen 2.5 1.5B / 7B)<br/>Anti-Repetition Penalties & Loop Breakers"]
        Offline["Offline Deterministic Fallback<br/>Zero-Network Verifiable Synthesizer"]
    end
    
    subgraph Data_Storage ["Data & Storage Layer"]
        DB[("Relational Database<br/>SQLite Dev / PostgreSQL 16 Prod<br/>(Users, Policies, Versions, Audit)")]
        Chroma[("Embedded Vector Store<br/>ChromaDB PersistentClient<br/>Index-Level RBAC Pre-Filtering")]
        MinIO[("Storage Layer<br/>Local Disk / MinIO S3 Blobs")]
    end

    UI -->|REST API / SSE Streaming| API
    API --> Ingest
    API --> Router
    Router -->|Greetings / Identity| Dual_Mode_LLM
    Router -->|Institutional Inquiries| Retrieval
    Ingest --> DB
    Ingest --> MinIO
    Ingest -->|Approved Chunks| Chroma
    Retrieval --> Chroma
    Retrieval --> DB
    Retrieval --> Rerank --> RelevanceGate --> Dual_Mode_LLM
    Dual_Mode_LLM -->|"SSE Tokens + Progressive Thinking Steps"| UI
```

---

## 🌟 The 6 Engineering Pillars

### 1. Hybrid Reciprocal Rank Fusion (RRF) Retrieval
Solves the **vocabulary mismatch problem** in educational institutions. Alphanumeric course codes (*"CS-302"*), circular IDs (*"EXAM/2024/09"*), and acronyms (*"ATKT"*) are captured via BM25 lexical search, while natural language queries are matched via dense 384-dimensional sentence embeddings. Results are merged using scale-invariant Reciprocal Rank Fusion:
$$\text{RRF}(d) = \sum_{m \in \{\text{BM25}, \text{Vector}\}} \frac{1}{60 + \text{rank}_m(d)}$$
and refined by the **FlashRank Cross-Encoder** (`ms-marco-TinyBERT-L-2-v2`).

### 2. Conversational Intent Router & Relevance Score Gate
In conventional RAG setups, simple greetings (*"Hi"*, *"Who are you?"*) or colloquial expressions force vector database scans, pulling unrelated course chunks into the context. CONCORD's intent router dynamically classifies queries:
- **Conversational Queries:** Greetings, identity questions, and casual chatter are answered directly with **0 document citations** and natural dialogue.
- **Relevance Score Gate:** If all retrieved chunks score $\le 0.0001$, unrelated documents are dropped. The system states that no institutional records match the query rather than hallucinating answers from unrelated syllabi.
- **Institutional Inquiries:** Seamlessly forwarded to the Hybrid RRF pipeline with strict inline citations (`[1]`, `[2]`).

### 3. Dual-Mode LLM Engine (Milestone 11)
Architected with a decoupled Strategy pattern allowing dynamic runtime switching between:
- **Cloud Mode:** Groq Cloud ultra-fast inference (Llama 3.3 70B / 8B).
- **Local / Campus Mode:** Private on-premises nodes (Ollama running `qwen2.5:1.5b` or `llama3.2:3b`, vLLM, or lab workstations) via standard `/v1/chat/completions`.
- **Live Admin Beacon:** Real-time roundtrip latency probes, model detection, and zero-server-downtime hot-swapping via the Admin Dashboard.
- **Anti-Repetition Penalties & Loop Breakers:** Frequency/presence penalties and automatic stream cutoff if a quantized small model enters a repetition loop.

### 4. Claude-Style Progressive Thinking & Interactive Stop Control
- **Unified Single Card:** Replaces disjoint loading cards with an integrated assistant card displaying real-time cognitive reasoning steps (*Role Scope Verification* $\rightarrow$ *Scanning Institutional Knowledge* $\rightarrow$ *Synthesizing Grounded Tokens*).
- **Collapsible Thought Tray:** Auto-collapses into an interactive `[⚡ Thought Process (X steps executed) ▾]` bar once generation begins.
- **Instant Stop Button & Esc Shortcut:** Real-time `AbortController` cancellation wired directly into the browser SSE reader.

### 5. Cryptographic SHA-256 Audit Ledger
Every administrative action, document upload, policy change, and authenticated login is cryptographically hashed and linked in a blockchain-style chain:
$$\text{Hash}_n = \text{SHA-256}(\text{Action} \parallel \text{User} \parallel \text{Timestamp} \parallel \text{Hash}_{n-1})$$
Any out-of-band database tampering is mathematically detected and flagged.

### 6. Index-Level RBAC Multi-Tenancy (OWASP ASVS 4.1)
Prevents cross-department confidential document leakage through three defense-in-depth boundaries:
- **Application Layer:** FastAPI endpoint dependency guards enforcing role scopes.
- **Relational Layer:** SQL queries automatically scoped by department.
- **Vector Store Layer:** ChromaDB HNSW queries enforce metadata filters at the index level (`where={"department_id": user_dept}`). Observed security leakage is 0.0% across test suites.

---

## 🛠️ Technology Stack Matrix

| Subsystem | Technology | Architectural Role |
|---|---|---|
| **Client Framework** | React 18, Vite 5, Tailwind CSS 3 | Modular UI, lazy-loaded routes (<160 kB chunk budget) |
| **Design System** | Yellow Brutalist Architectural UI | High-contrast WCAG AA compliance, zero generic popups, reusable BrutalToast & BrutalModal |
| **Animation & UI** | Framer Motion, Lucide Icons | Motion presets with `prefers-reduced-motion` compliance |
| **Backend Framework** | Python 3.11, FastAPI, Pydantic v2 | High-throughput asynchronous modular monolith |
| **Primary Relational DB** | SQLite (`aiosqlite`) / PostgreSQL 16 (`asyncpg`) | ACID transactional multi-tenancy & governance tables |
| **Vector Store** | Embedded ChromaDB (`PersistentClient`) | Local HNSW vector search with department-scoped pre-filtering |
| **Re-Ranking** | FlashRank (`ms-marco-TinyBERT-L-2-v2`) | Cross-encoder contextual reranker |
| **Dual-Mode LLM** | Groq Cloud + Local Inference Node (Ollama / vLLM) | Cloud speed + Air-gapped on-premises privacy with live admin toggle |
| **Security & Guardrails** | PromptGuard + ASVS 4.1 + SSRF Guard | Prompt injection defense, SSRF private IP blocking, SQLi/NoSQLi neutralization |
| **Automated Testing** | Pytest + Node Test (94 tests, 100% pass rate) | 85 backend + 9 frontend tests (RBAC, BOLA, SSRF, RAG, speech normalization, LLM provider hot-swap, and cache isolation) |

---

## 📖 Wiki Table of Contents

- [[Home]] — High-level architecture, 6 engineering pillars, and technology stack.
- [[Live-Demonstration-&-Viva-Guide]] — 7-to-10 minute presentation script, examiner Q&A defenses, dual-mode demonstration, and failure fallbacks.
- [[Architecture-&-API-Reference]] — Modular monolith boundaries, SSE stream protocol, database strategy, and complete API endpoint reference.
