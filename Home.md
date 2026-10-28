# CONCORD — Institutional Knowledge Management System (IKMS)

> **Context-Oriented Cognitive Memory Layer for Multi-Source Knowledge Integration, Adaptive Retrieval, and Trust-Aware Institutional Intelligence**  
> *Mega Project 2026–27 — Kolhapur Institute of Technology (KIT)*

Welcome to the official **CONCORD IKMS Technical Wiki**. This knowledge portal provides architectural diagrams, viva demonstration scripts, empirical benchmark findings, and comprehensive API documentation.

---

## 🏛️ Core System Architecture

CONCORD is engineered as a high-integrity, multi-tenant institutional intelligence platform designed to eliminate institutional knowledge fragmentation across college departments while enforcing **verifiable evidence grounding**, **cryptographic audit logging**, and **strict index-level RBAC multi-tenancy**.

```mermaid
graph TD
    UI["React 18 (Vite 5) Presentation Layer<br/>- Yellow Brutalist Design System<br/>- Fixed Card-Window Conversation Stream<br/>- Click-to-Inspect Citation Drawer<br/>- Export Conversation as Markdown"]
    
    API["FastAPI Modular Monolith Backend<br/>- OWASP ASVS 4.1 RBAC Enforcement<br/>- SHA-256 Tamper-Evident Audit Ledger<br/>- Typed Pydantic v2 Contracts"]
    
    subgraph Core_Pipelines ["Core Intelligence Pipelines"]
        Ingest["Document Ingestion Pipeline<br/>PDF • DOCX • XLSX • CSV • Scanned OCR<br/>Tabular & Semantic Chunkers"]
        Retrieval["Hybrid Retrieval Engine<br/>Dense MiniLM (384-d) + BM25 Lexical<br/>Reciprocal Rank Fusion (RRF k=60)"]
        Rerank["FlashRank Cross-Encoder<br/>(ms-marco-TinyBERT-L-2-v2)"]
        Router["Adaptive Intent Router (ADR-0006)<br/>Chit-Chat vs Grounded RAG"]
        Groq["Groq Cloud LLM (Llama 3.3 70B)<br/>+ Offline Deterministic Synthesizer"]
    end
    
    subgraph Data_Storage ["Data & Storage Layer"]
        DB[("Relational Database<br/>SQLite Dev / PostgreSQL 16 Prod<br/>(Users, Policies, Versions, Audit)")]
        Chroma[("Embedded Vector Store<br/>ChromaDB PersistentClient<br/>Index-Level RBAC Filtering")]
        MinIO[("Storage Layer<br/>Local Disk / MinIO S3 Blobs")]
    end

    UI -->|REST API / JWT Session| API
    API --> Ingest
    API --> Router
    Router -->|Generic Greetings| Groq
    Router -->|Institutional Queries| Retrieval
    Ingest --> DB
    Ingest --> MinIO
    Ingest -->|Approved Chunks| Chroma
    Retrieval --> Chroma
    Retrieval --> DB
    Retrieval --> Rerank --> Groq
    Groq -->|"Citations [1], [2]"| UI
```

---

## 🌟 The 5 Engineering Pillars

### 1. Hybrid Reciprocal Rank Fusion (RRF) Retrieval
Solves the **vocabulary mismatch problem** in educational institutions. Alphanumeric course codes (*"CS-302"*), circular IDs (*"EXAM/2024/09"*), and acronyms (*"ATKT"*) are captured via BM25 lexical search, while natural language queries are matched via dense 384-dimensional sentence embeddings. Results are merged using scale-invariant Reciprocal Rank Fusion:
$$\text{RRF}(d) = \sum_{m \in \{\text{BM25}, \text{Vector}\}} \frac{1}{60 + \text{rank}_m(d)}$$
and refined by the **FlashRank Cross-Encoder** (`ms-marco-TinyBERT-L-2-v2`).

### 2. Adaptive Intent Router (ADR-0006)
In conventional RAG setups, simple greetings (*"Hi"*, *"Who are you?"*) force vector database scans, pulling unrelated course chunks into the context. CONCORD's intent router dynamically classifies queries:
- **Conversational Queries:** Answered directly and warmly by CONCORD with 0 citations and low latency (~350ms).
- **Institutional Inquiries:** Seamlessly forwarded to the Hybrid RRF pipeline with strict inline citations (`[1]`, `[2]`).
- **Comparative Research:** Multi-step decomposition yielding structured Markdown comparison tables.

### 3. Cryptographic SHA-256 Audit Ledger
Every administrative action, document upload, policy change, and authenticated login is cryptographically hashed and linked in a blockchain-style chain:
$$\text{Hash}_n = \text{SHA-256}(\text{Action} \parallel \text{User} \parallel \text{Timestamp} \parallel \text{Hash}_{n-1})$$
Any out-of-band database tampering is mathematically detected and flagged.

### 4. Index-Level RBAC Multi-Tenancy (OWASP ASVS 4.1)
Prevents cross-department confidential document leakage through three defense-in-depth boundaries:
- **Application Layer:** FastAPI endpoint dependency guards enforcing role scopes.
- **Relational Layer:** SQL queries automatically scoped by department.
- **Vector Store Layer:** ChromaDB HNSW queries enforce metadata filters at the index level (`where={"department_id": user_dept}`). Observed security leakage is 0.0% across test suites.

### 5. Yellow Brutalist User Interface & Export System
Built with high-contrast architectural geometry, WCAG AA compliant contrast ratios (e.g., 15.6:1 on hero yellow, 5.44:1 on alert crimson), and tactile micro-interactions. Features a fixed card-window viewport with independent message scrolling and a 1-click **"Copy as Markdown"** utility that exports verified transcripts with full source attribution.

---

## 🛠️ Technology Stack Matrix

| Subsystem | Technology | Architectural Role |
|---|---|---|
| **Client Framework** | React 18, Vite 5, Tailwind CSS 3 | Modular UI, lazy-loaded routes (<160 kB chunk budget) |
| **Animation & UI** | Framer Motion, Lucide Icons | Motion presets with `prefers-reduced-motion` compliance |
| **Backend Framework** | Python 3.11, FastAPI, Pydantic v2 | High-throughput asynchronous modular monolith |
| **Primary Relational DB** | SQLite (`aiosqlite`) / PostgreSQL 16 (`asyncpg`) | ACID transactional multi-tenancy & governance tables |
| **Vector Store** | Embedded ChromaDB (`PersistentClient`) | Local HNSW vector search with department-scoped pre-filtering |
| **Re-Ranking** | FlashRank (`ms-marco-TinyBERT-L-2-v2`) | Cross-encoder contextual reranker |
| **LLM Inference** | Groq Cloud (Llama 3.3 70B) + Detachable Local Node (Ollama / vLLM) | Dual-Mode generative grounding with on-premises air-gapped fallback & live admin toggle |
| **Security & Guardrails** | PromptGuard + ASVS 4.1 + SSRF Guard | Prompt injection defense, SSRF private IP blocking, SQLi/NoSQLi neutralization |
| **Automated Testing** | Pytest + Node Test (93 tests, 100% pass rate) | 84 backend + 9 frontend tests (RBAC, BOLA, SSRF, RAG, speech normalization, LLM provider hot-swap, and cache isolation) |

---

## 📖 Wiki Table of Contents

- [[Home]] — High-level architecture, 5 engineering pillars, and technology stack.
- [[Live-Demonstration-&-Viva-Guide]] — 7-to-10 minute presentation script, examiner Q&A defenses, and failure fallbacks.
- [[Architecture-&-API-Reference]] — Modular monolith boundaries, database strategy, and complete API endpoint reference.
