# Live Demonstration & Viva Presentation Guide

> **Context-Oriented Cognitive Memory Layer for Multi-Source Knowledge Integration, Adaptive Retrieval, and Trust-Aware Institutional Intelligence**  
> *Mega Project 2026–27 — Kolhapur Institute of Technology (KIT)*

This guide provides the complete 7-to-10 minute presentation walkthrough, pre-demo checklist, high-probability examiner Q&A defenses, and live demo failure fallbacks.

---

## 1. Pre-Demo Checklist (Mandatory 5 Minutes Before Viva)

- [ ] **Backend Running:** `python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload` responding with HTTP 200 at `http://127.0.0.1:8000/healthz`.
- [ ] **Frontend Running:** `npm run dev` responding at `http://localhost:5173`.
- [ ] **Demo Mode Flag:** Verify `frontend/.env.local` contains `VITE_DEMO_MODE=true` *(Enables 1-click persona switching cards on login)*.
- [ ] **Dual-Mode LLM Options:**
  - **Cloud:** `GROQ_API_KEY` set in `backend/.env`.
  - **Local Node:** Ollama running locally at `http://127.0.0.1:11434` with model `qwen2.5:1.5b` (or `llama3.2:3b`).
- [ ] **Seeded Institutional Documents:** If the database was recently wiped, run `POST http://127.0.0.1:8000/api/v1/admin/reseed-demo` or click **"Reseed Demo Knowledge Base"** in Admin Dashboard.
- [ ] **Browser Settings:** Standard 100% zoom. High-Contrast Light Mode or Dark Mode depending on projector brightness.

---

## 2. 7-to-10 Minute Live Demonstration Script

```mermaid
flowchart LR
    A[1. Landing & Architecture] --> B[2. ASVS 4.1 Login & Personas]
    B --> C[3. Knowledge Ingestion & Deduplication]
    C --> D[4. Hybrid RRF Contextual Search]
    D --> E[5. Grounded RAG & Intent Router]
    E --> F[6. Dual-Mode LLM & Admin Hot-Swap]
    F --> G[7. Live Benchmarking Suite]
    G --> H[8. SHA-256 Audit Ledger Verification]
```

### Step 1: Landing Page & Architectural Overview (Time: 0:00 – 1:15)
- **What to click:** Start at `http://localhost:5173/` (Landing View).
- **What to say:**
  > *"Good morning, respected examiners. Today we present **CONCORD**, an Institutional Knowledge Management System built for autonomous educational institutions like Kolhapur Institute of Technology. Educational institutions struggle with knowledge fragmentation—academic regulations, exam circulars, and course syllabi are scattered across PDFs, portals, and departmental drives. Standard chatbots often hallucinate rules or inadvertently expose confidential documents across departments. CONCORD addresses this through verifiable evidence-grounded RAG with exact page citations, dual-mode cloud and on-premises local LLM execution, cryptographic SHA-256 audit logging, and index-level RBAC multi-tenancy."*
- **What the examiner should notice:**
  - The high-voltage Yellow Brutalist design system with crisp typography and responsive layout.
  - The architectural metrics strip showcasing P95 latency (< 1200ms), 100% Hit Rate@5 across canonical benchmark queries, and 0.0% cross-tenant data leakage observed across authorized test scenarios.

### Step 2: Authentication & Institutional Personas (Time: 1:15 – 2:15)
- **What to click:** Click **"Access Knowledge Gateway"** or **"Sign In"**. In `LoginView`, observe the pre-configured persona cards. Click **"Instant Login"** on **Department Admin (HOD CSE)**.
- **What to say:**
  > *"CONCORD implements OWASP ASVS 4.1 Role-Based Access Control. We support four distinct institutional scopes: Super Admin, Department Admin (HOD), Faculty, and Enrolled Student. By logging in as HOD CSE, JWT token claims are issued with department-level isolation. Notice that in the top navigation bar, the role switcher allows us to inspect permissions across personas seamlessly."*
- **What the examiner should notice:**
  - 1-click persona authorization executing JWT bearer token issuance.
  - The interface updates dynamically, granting administrative and ingestion controls scoped strictly to the CSE department.

### Step 3: Multi-Source Document Ingestion & Deduplication (Time: 2:15 – 3:30)
- **What to click:** Navigate to **"Knowledge Ingestion"** (`DocumentsView`). Show the active documents table. Click **"Upload Document"** to display the drag-and-drop modal with real-time multi-stage brutalist progress tracking.
- **What to say:**
  > *"Documents ingested into CONCORD pass through our asynchronous layout-aware ingestion pipeline. We support native text PDFs, Word documents, Excel/CSV spreadsheets with tabular grid chunking, and scanned institutional circulars via OCR image pre-processing. Duplicate circulars are automatically detected and blocked using SHA-256 cryptographic digests."*

### Step 4: Hybrid RRF Contextual Search & Discovery (Time: 3:30 – 4:45)
- **What to click:** Navigate to **"Search & Discovery"** (`SearchView`). Enter query: `"passing criteria in autonomous exam"`.
- **What to say:**
  > *"In an academic setting, pure vector search suffers from vocabulary mismatch—it fails on exact course codes, regulation numbers, or acronyms like 'ATKT'. CONCORD implements Hybrid Retrieval combining BM25 lexical keyword matching and dense vector embeddings (384-dimensional MiniLM). The scores are fused using Reciprocal Rank Fusion (RRF with k=60) and then re-ranked using the FlashRank cross-encoder. Notice how the official 2024 Examination Regulations chunk immediately ranks #1 with verified relevance score."*
- **What the examiner should notice:**
  - The hybrid search results card showing lexical rank, vector rank, fused RRF score, and cross-encoder score.
  - Sub-second execution latency.

### Step 5: Grounded RAG Assistant, Real-Time SSE Streaming & Stop Button (Time: 4:45 – 6:30)
- **What to click:** Navigate to **"RAG Assistant"** (`RAGAssistantView`).
  1. First, send a generic greeting: `"Hello! Who are you?"`
  2. Notice: **Zero Citations attached**, instant warm conversational reply.
  3. Next, ask an institutional question: `"What is the passing criteria for autonomous exam under 2024 regulations?"`
  4. Notice the **Claude-Style Thinking Process Block** cycling through verification steps (*Verified User Scope* $\rightarrow$ *Scanned Institutional Repository* $\rightarrow$ *Synthesizing verified tokens*).
  5. As tokens stream, notice the thought tray cleanly auto-collapses into `[⚡ Thought Process (3 steps executed) ▾]`.
  6. Point out the Red Brutalist **`[STOP ⏹]`** button in the composer and show that pressing **`Escape`** immediately halts generation if desired.
  7. Click citation badge `[1]` in the assistant's response to open the **Citation Drawer**.
  8. Click **"PDF Highlight Inspector"** to launch the in-app dual-pane viewer jumping straight to Page 1 with the exact grounding sentence highlighted.
  9. Click the **"Yes" (👍)** feedback button on the response card.
- **What to say:**
  > *"Here is our core cognitive assistant. Notice that for greetings, CONCORD's intent router delivers a direct, natural response with zero citations without querying the vector database. When an institutional question is asked, it passes through PromptGuard, executes hybrid RRF retrieval, and displays our Claude-style progressive thinking steps within a single unified card. If a user ever wants to cancel generation, the Send button transforms into an active Stop button with an Escape keyboard shortcut. Clicking any citation opens the exact PDF page with side-by-side sentence grounding highlights."*

### Step 6: Dual-Mode LLM Engine & Admin Hot-Swap (Time: 6:30 – 7:30)
- **What to click:** Switch persona to **Super Admin** and navigate to **"Overview / Dashboard"** (`DashboardView`).
  1. Scroll to the **Dual-Mode LLM Engine Controller** card.
  2. Click **"Test Connection"** on the Local Inference Node beacon. Observe the dynamic green `BrutalToast` notification displaying live roundtrip latency (~300ms) and detected local models (`qwen2.5:1.5b`).
  3. Toggle routing between **`Cloud (Groq)`** and **`Local (Ollama / Lab PC)`**.
- **What to say:**
  > *"Autonomous institutions often require air-gapped or confidential on-premises data privacy where queries must never leave the campus network. Milestone 11 introduces our Dual-Mode LLM Engine. An administrator can dynamically toggle between high-speed cloud inference (Groq Cloud) and private local inference nodes (Ollama, vLLM, or college lab workstations) with zero server downtime. The system includes anti-repetition penalties and automated loop breakers to guarantee stable output even on quantized 1.5B edge models."*

### Step 7: Empirical Evaluation & Benchmarks (Time: 7:30 – 8:30)
- **What to click:** Navigate to **"Evaluation & Benchmarks"** (`BenchmarkView`). Click **"Run Live Benchmark"**.
- **What to say:**
  > *"CONCORD includes an automated empirical benchmark runner measuring Mean Reciprocal Rank (MRR@5), Hit Rate@5, P95 latency, and Cross-Tenant Security Leakage across a canonical test suite. On our benchmark set, our Hybrid RRF + FlashRank pipeline achieves 100% Hit Rate@5 and 0.0% cross-tenant security leakage observed."*

### Step 8: SHA-256 Tamper-Evident Audit Ledger (Time: 8:30 – 9:30)
- **What to click:** Navigate to **"Audit Ledger"** (`AuditLogsView`). Click **"Verify Ledger Integrity"**.
- **What to say:**
  > *"Every security event—logins, uploads, policy edits, and administrative queries—is hashed and appended to a cryptographic SHA-256 audit chain. Each entry contains the hash of the preceding event. Clicking 'Verify Ledger Integrity' re-computes the cryptographic hashes end-to-end to mathematically detect and flag any unauthorized database alterations."*

---

## 3. Top 13 High-Probability Examiner Defenses

1. **Why RAG instead of fine-tuning?** Fine-tuning bakes knowledge into model weights where it cannot be updated quickly, cannot cite exact source page numbers, and still suffers from hallucinations. RAG decouples knowledge storage from reasoning: new circulars ingested today are instantly answerable with verified page citations.
2. **What is the vocabulary mismatch problem?** Vector embeddings capture general semantic concepts, not exact alphanumeric strings. When students query exact course codes (*"CS-302"*), circular references (*"EXAM/2024/09"*), or acronyms (*"ATKT"*), pure vector search drifts. BM25 solves exact keyword matching; vector search captures conceptual meaning.
3. **Why Reciprocal Rank Fusion (RRF)?** BM25 produces unbounded scores, while cosine similarity is between 0.0 and 1.0. RRF is scale-invariant because it operates purely on ordinal ranks:
   $$\text{RRF}(d) = \sum_{m} \frac{1}{60 + \text{rank}_m(d)}$$
4. **Why FlashRank Cross-Encoder?** Bi-encoders encode queries and passages independently. A cross-encoder feeds query and passage together through full transformer self-attention, accurately re-ranking the top 10 candidates before LLM synthesis.
5. **Why an Adaptive Intent Router?** Prevents greetings (*"Hi"*, *"Who are you?"*) and expressions of confusion (*"whaaaaat"*, *"why"*) from triggering vector search and fabricating answers out of unrelated syllabus chunks.
6. **How does CONCORD handle on-premises / air-gapped campus deployment?** Milestone 11 introduces the Dual-Mode LLM Engine. Administrators can hot-swap between Groq Cloud and local OpenAI-compatible inference nodes (Ollama, vLLM, lab servers) running quantized models (`qwen2.5:1.5b` or `llama3.2:3b`) with zero server restarts.
7. **How do you prevent quantized local models from entering repetition degeneration or infinite loops?** We enforce `presence_penalty: 0.3` and `frequency_penalty: 0.4`, drop candidate chunks with relevance score $\le 0.0001$ so models aren't fed irrelevant documents, and run real-time substring repetition detection (`_has_repetition_loop`) to break stream loops automatically.
8. **Why implement a client-side Stop button with AbortController?** It gives users immediate interactive agency, halts SSE token consumption, and cleanly releases stream reader locks without leaving orphaned background threads.
9. **How does CONCORD minimize hallucinations?** Evidence-grounded prompt boundaries, mandatory bracket citations `[1]`, `[2]`, zero-relevance score filters, and deterministic refusal fallback if no relevant chunks are found.
10. **Embedding dimensionality:** We use `sentence-transformers/all-MiniLM-L6-v2` generating **384-dimensional** dense representations stored with cosine distance metric in ChromaDB.
11. **Chunking strategy:** Sliding window (500 tokens, 50-token overlap) for narrative text; Tabular chunker (row serialization with column headers) for grading criteria and spreadsheets.
12. **Cross-tenant leakage prevention:** Enforced in 3 decoupled tiers: FastAPI JWT dependencies, SQL `department_id` filters, and ChromaDB index-level metadata filters (`where={"department_id": user_dept}`).
13. **Cryptographic Ledger Integrity:** Each entry hashes $\text{SHA-256}(\text{Action} \parallel \text{User} \parallel \text{Timestamp} \parallel \text{PreviousHash})$. Direct SQL tampering breaks mathematical verification.

---

## 4. Live Demo Failure Fallbacks

| Potential Failure | Root Cause | Fallback Action During Viva |
|---|---|---|
| **Internet / Groq Cloud down** | WiFi disconnects or rate limit | In Admin Dashboard, toggle LLM Engine to **Local (Ollama)**, or allow automatic fallback to `OfflineFallbackLLMProvider`. |
| **Local Ollama node not running** | Background process stopped | Run `ollama run qwen2.5:1.5b` in terminal, or toggle back to Groq Cloud. |
| **Backend server down** | Process stopped | Run `python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload` in `backend/`. |
| **Empty search results** | Database wiped | Click **"Reseed Demo Knowledge Base"** in Admin Dashboard (`POST /api/v1/admin/reseed-demo`). |
| **Login fails** | Typing mistake | Use 1-click **Instant Login** persona cards (`VITE_DEMO_MODE=true`). |

---

[[Home]] | [[Architecture-&-API-Reference]]
