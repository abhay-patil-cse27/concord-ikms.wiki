> **Context-Oriented Cognitive Memory Layer for Multi-Source Knowledge Integration, Adaptive Retrieval, and Trust-Aware Institutional Intelligence**  
> *Mega Project 2026–27 — Kolhapur Institute of Technology (KIT)*

Welcome to the official **CONCORD IKMS** Technical Wiki. This knowledge base provides architecture overviews, demonstration guides, and technical specifications for evaluators, administrators, and developers.

---

## 🏛️ Core System Architecture

CONCORD is built as a high-integrity, multi-tenant institutional intelligence platform engineered to eliminate institutional knowledge silos across academic departments while guaranteeing:

1. **Zero-Hallucination Grounded RAG:** Hybrid dense vector search (ChromaDB MiniLM 384-d) + BM25 sparse lexical search fused via Reciprocal Rank Fusion (RRF k=60) and re-ranked with the FlashRank Cross-Encoder. Answers are strictly bound to institutional records with verifiable bracket citations `[1]`, `[2]`.
2. **Adaptive Conversational Router (ADR-0006):** Dynamically separates casual chit-chat and greetings (*"Hi"*, *"Who are you?"*) from academic queries (*"DevOps syllabus"*, *"Attendance requirements"*), ensuring greetings do not pollute vector retrieval.
3. **Cryptographic SHA-256 Audit Ledger:** Every login, document upload, policy change, and administrative action is appended to a tamper-evident cryptographic hash chain.
4. **OWASP ASVS 4.1 RBAC Multi-Tenancy:** Hard department boundaries enforced at application, relational, and vector-index layers (0.0% cross-tenant leakage observed across test sets).
5. **Yellow Brutalist Design System:** An intentional, tactile, high-contrast user interface with WCAG AA compliance and a ChatGPT-style fixed card-window conversation stream.

---

## 📚 Wiki Navigation

- [[Home]] — Project overview, architectural pillars, and repository directory structure.
- [[Live-Demonstration-&-Viva-Guide]] — The 7-to-10 minute presentation walkthrough, pre-demo checklist, and failure fallbacks.
- [[Architecture-&-API-Reference]] — Modular monolith boundaries, provider strategies, and API endpoint reference.

---

## 🛠️ Technology Stack Summary

| Layer | Primary Technology | Responsibility |
|---|---|---|
| **Frontend** | React 18, Vite 5, Tailwind CSS 3, Framer Motion | High-contrast Yellow Brutalist client, responsive views, code-split lazy routes (<160 kB per chunk) |
| **Backend** | Python 3.11, FastAPI (Modular Monolith) | Async REST endpoints, Pydantic v2 validation, RBAC dependencies |
| **Databases** | SQLite (Dev) / PostgreSQL 16 + pgvector (Prod) | Relational multi-tenancy, users, departments, document version metadata |
| **Vector Store** | Embedded ChromaDB (`PersistentClient`) | HNSW cosine similarity index with metadata pre-filtering (`where={"department_id": user_dept}`) |
| **Inference** | Groq Cloud (Llama 3.3 70B) + Offline Synthesizer | Fast conversational synthesis with strict bracket citation attribution |
| **Test Suite** | Pytest (49 unit tests, 100% pass rate) | End-to-end testing across RBAC, parsers, retrieval, and chat router |
