# Live Demonstration & Viva Presentation Guide

> **Context-Oriented Cognitive Memory Layer for Multi-Source Knowledge Integration, Adaptive Retrieval, and Trust-Aware Institutional Intelligence**  
> *Mega Project 2026–27 — Kolhapur Institute of Technology (KIT)*

This guide provides the complete 7-to-10 minute presentation walkthrough, pre-demo checklist, high-probability examiner Q&A defenses, and live demo failure fallbacks.

---

## 1. Pre-Demo Checklist (Mandatory 5 Minutes Before Viva)

- [ ] **Backend Running:** `python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload` responding with HTTP 200 at `http://127.0.0.1:8000/healthz`.
- [ ] **Frontend Running:** `npm run dev` responding at `http://localhost:5173`.
- [ ] **Demo Mode Flag:** Verify `frontend/.env.local` contains `VITE_DEMO_MODE=true` *(Enables 1-click persona switching cards on login)*.
- [ ] **Groq API Key:** Verify `backend/.env` has `GROQ_API_KEY` set. *(If network drops during viva, OfflineFallbackSynthesizer automatically engages)*.
- [ ] **Seeded Institutional Documents:** If the database was recently wiped, run `POST http://127.0.0.1:8000/api/v1/admin/reseed-demo` (or let initial migration seed default KIT circulars and syllabi).
- [ ] **Browser Settings:** Standard 100% zoom (do not over-zoom). Test in Dark Mode or High-Contrast Light Mode depending on projector brightness.

---

## 2. 7-to-10 Minute Live Demonstration Script

```mermaid
flowchart LR
    A[1. Landing & Architecture] --> B[2. ASVS 4.1 Login & Personas]
    B --> C[3. Knowledge Ingestion & Deduplication]
    C --> D[4. Hybrid RRF Contextual Search]
    D --> E[5. Grounded RAG & Intent Router]
    E --> F[6. Live Benchmarking Suite]
    F --> G[7. SHA-256 Audit Ledger Verification]
```

### Step 1: Landing Page & Architectural Overview (Time: 0:00 – 1:15)
- **What to click:** Start at `http://localhost:5173/` (Landing View).
- **What to say:**
  > *"Good morning, respected examiners. Today we present **CONCORD**, an Institutional Knowledge Management System built for autonomous educational institutions like Kolhapur Institute of Technology. Educational institutions struggle with knowledge fragmentation—academic regulations, exam circulars, and course syllabi are scattered across PDFs, portals, and departmental drives. Standard chatbots often hallucinate rules or inadvertently expose confidential documents across departments. CONCORD addresses this through three pillars: evidence-grounded RAG with verifiable bracket citations to minimize hallucination risk, cryptographic SHA-256 tamper-evident audit logging, and index-level RBAC multi-tenancy."*
- **What the examiner should notice:**
  - The high-voltage Yellow Brutalist design system with crisp typography and responsive layout.
  - The architectural metrics strip showcasing P95 latency (< 1200ms), 100% Hit Rate@5 on our 5 canonical benchmark queries, and 0.0% cross-tenant data leakage observed across authorized test scenarios.

### Step 2: Authentication & Institutional Personas (Time: 1:15 – 2:30)
- **What to click:** Click **"Access Knowledge Gateway"** or **"Sign In"**. In `LoginView`, observe the pre-configured persona cards. Click **"Instant Login"** on **Department Admin (HOD CSE)**.
- **What to say:**
  > *"CONCORD implements OWASP ASVS 4.1 Role-Based Access Control. We support four distinct institutional scopes: Super Admin, Department Admin (HOD), Faculty, and Enrolled Student. By logging in as HOD CSE, JWT token claims are issued with department-level isolation. Notice that in the top navigation bar, the role switcher allows us to inspect permissions across personas seamlessly."*
- **What the examiner should notice:**
  - 1-click persona authorization executing JWT bearer token issuance.
  - The interface updates dynamically, granting administrative and ingestion controls scoped strictly to the CSE department.

### Step 3: Multi-Source Document Ingestion & Deduplication (Time: 2:30 – 3:45)
- **What to click:** Navigate to **"Knowledge Ingestion"** (`DocumentsView`). Show the active documents table. Click **"Upload Document"** to display the drag-and-drop modal with real-time multi-stage brutalist progress tracking.
- **What to say:**
  > *"Institutional knowledge comes in varied formats. Our ingestion pipeline supports PDF, DOCX, XLSX, CSV, and scanned documents via OCR. Every uploaded file is digested via SHA-256 to guarantee content integrity and prevent duplicate storage. Furthermore, documents pass through specialized chunkers: sliding-window chunkers for narrative regulations, and tabular chunkers that preserve row-column relationships for grading tables. Notice our non-blocking asynchronous ingestion pipeline: uploads stream in the background with real-time stage progress across extracting (25%), semantic chunking (50%), and ChromaDB vector synchronization (75%)."*
- **What the examiner should notice:**
  - Cryptographic SHA-256 hashes displayed for each document.
  - Active vs. Superseded status tags.
  - Asynchronous upload progress bar and multi-stage status indicators.
  - Document chunk inspection showing page numbers, table flags, and direct **"View In PDF"** actions.

### Step 4: Hybrid RRF Search vs Pure Semantic Search (Time: 3:45 – 5:00)
- **What to click:** Navigate to **"Search & Discovery"** (`SearchView`). Enter query: `"passing criteria in autonomous exam"`.
- **What to say:**
  > *"Most modern systems simply pass embeddings to a vector database. But in an academic setting, pure vector search suffers from vocabulary mismatch—it fails on exact course codes, regulation numbers, or acronyms like 'ATKT'. CONCORD implements Hybrid Retrieval combining BM25 lexical keyword matching and dense vector embeddings (384-dimensional MiniLM). The scores are fused using Reciprocal Rank Fusion (RRF with k=60) and then re-ranked using the FlashRank cross-encoder. Notice how the official 2024 Examination Regulations chunk immediately ranks #1 with verified relevance score."*
- **What the examiner should notice:**
  - The hybrid search results card showing lexical rank, vector rank, fused RRF score, and cross-encoder score.
  - Instant sub-second response time.

### Step 5: Grounded RAG Assistant, Real-Time SSE Streaming & PDF Highlighting (Time: 5:00 – 6:45)
- **What to click:** Navigate to **"RAG Assistant"** (`RAGAssistantView`).
  1. First, send a generic greeting: `"Hello! Who are you and how can you help me?"`
  2. Next, ask a specific institutional query: `"What is the passing criteria for autonomous exam under 2024 regulations?"`
  3. Watch the **typewriter token stream** generate in real-time (TTFT < 200ms).
  4. Click citation badge `[1]` in the assistant's response to open the **Citation Drawer**.
  5. Click **"PDF Highlight Inspector"** to launch the in-app dual-pane viewer jumping straight to Page 1 with the exact grounding sentence highlighted.
  6. Click the **"Yes" (👍)** feedback button on the response card to demonstrate the operational feedback loop.
  7. Click the **"Copy MD"** button in the header.
- **What to say:**
  > *"Here is our core cognitive layer. Notice what happened with our first message: CONCORD has an Adaptive Intent Router (ADR-0006). When I sent a greeting, the system recognized it as conversational chit-chat without querying the vector database.*  
  > *Now look at the second question: the system detected an institutional inquiry, passed through our multi-tiered security guardrails (PromptGuard), executed hybrid RRF retrieval, and strictly grounded the response on retrieved chunks.*  
  > *Notice the real-time typewriter effect: Server-Sent Events (SSE) stream tokens with under 200ms initial latency. When I click [1], the side drawer slides out showing the exact source document, page number, and RRF score. Clicking 'PDF Highlight Inspector' launches our dual-pane in-app viewer, navigating to the exact page of the official PDF with the grounding sentence highlighted side-by-side.*  
  > *Furthermore, notice the operational feedback loop at the bottom of the card: users can rate responses with thumbs-up/down or report inaccuracies, creating an append-only audit trail for continuous knowledge refinement. And with one click on 'Copy MD', faculty or students can export the complete verified transcript with formal academic citations."*
- **What the examiner should notice:**
  - Greeting has 0 citations and warm conversational introduction.
  - Policy query has real-time typewriter token streaming and inline `[1]` citations.
  - Dual-Pane In-App PDF Highlight Inspector showing the official PDF side-by-side with the highlighted excerpt.
  - Interactive feedback buttons (`[👍 Yes]` and `[👎 No]`) logging operational feedback.
  - Copy MD triggers green BrutalToast notification confirming clipboard export.

### Step 6: Empirical Evaluation & Live Benchmarks (Time: 6:45 – 8:00)
- **What to click:** Navigate to **"Evaluation & Benchmarks"** (`BenchmarkView`). Click **"Run Live Benchmark"**.
- **What to say:**
  > *"Rather than relying on subjective impressions, CONCORD includes an automated empirical benchmark runner. It evaluates retrieval across a canonical test suite of 5 diverse institutional queries measuring Mean Reciprocal Rank (MRR@5), Hit Rate@5, P95 latency, and Cross-Tenant Security Leakage. On this benchmark set, our Hybrid RRF + FlashRank pipeline achieves 100% Hit Rate@5 (5/5 queries) and 0.0% security leakage observed."*
- **What the examiner should notice:**
  - Live benchmark execution progress bar.
  - Performance KPI cards and comparative table showing BM25 vs Vector vs CONCORD Hybrid across the 5 benchmark queries.

### Step 7: SHA-256 Tamper-Evident Audit Ledger (Time: 8:00 – 9:00)
- **What to click:** Switch persona to **Super Admin** or navigate to **"Audit Ledger"** (`AuditLogsView`). Click **"Verify Ledger Integrity"**.
- **What to say:**
  > *"Every security event—logins, document uploads, policy revisions, and administrative queries—is hashed and appended to a cryptographic SHA-256 audit chain. Much like a blockchain ledger, each entry contains the SHA-256 hash of the previous event. When I click 'Verify Ledger Integrity', the system re-computes the cryptographic hashes end-to-end. This provides tamper evidence: if any record in the database is modified or deleted out-of-band, the cryptographic verification fails."*
- **What the examiner should notice:**
  - Cryptographic event chain showing actor email, action code, timestamp, and SHA-256 hash.
  - Ledger verification banner confirming tamper-evident chain validity.

---

## 3. Top 10 High-Probability Examiner Defenses

1. **Why RAG instead of fine-tuning?** Fine-tuning bakes knowledge into model weights where it cannot be updated quickly, cannot cite exact source page numbers, and still suffers from hallucinations. RAG decouples knowledge storage from reasoning: new exam circulars ingested today are instantly answerable with verified page citations.
2. **What is the vocabulary mismatch problem?** Vector embeddings capture general semantic concepts, not exact alphanumeric strings. When students query exact course codes (*"CS-302"*), circular references (*"EXAM/2024/09"*), or acronyms (*"ATKT"*), pure vector search drifts. BM25 solves exact keyword matching; vector search captures conceptual meaning.
3. **Why Reciprocal Rank Fusion (RRF)?** BM25 produces unbounded scores, while cosine similarity is between 0.0 and 1.0. RRF is scale-invariant because it operates purely on ordinal ranks:
   $$\text{RRF}(d) = \sum_{m} \frac{1}{60 + \text{rank}_m(d)}$$
4. **Why FlashRank Cross-Encoder?** Bi-encoders encode queries and passages independently. A cross-encoder feeds query and passage together through full transformer self-attention, accurately re-ranking the top 10 candidates before LLM synthesis.
5. **Why an Adaptive Intent Router (ADR-0006)?** Prevents greetings (*"Hi"*, *"Hello"*) from triggering vector search and fabricating answers out of unrelated syllabus chunks.
6. **How does CONCORD minimize hallucinations?** Low temperature (0.1), explicit evidence-grounded prompt boundary, mandatory inline bracket citations `[1]`, `[2]`, and automatic refusal fallback if 0 chunks are retrieved.
7. **Embedding dimensionality:** We use `sentence-transformers/all-MiniLM-L6-v2` generating **384-dimensional** dense representations stored with cosine distance metric in ChromaDB.
8. **Chunking strategy:** Sliding window (500 tokens, 50-token overlap) for narrative text; Tabular chunker (row serialization with column headers) for grading criteria and spreadsheets.
9. **Cross-tenant leakage prevention:** Enforced in 3 decoupled tiers: FastAPI JWT dependencies, SQL `department_id` filters, and ChromaDB index-level metadata filters (`where={"department_id": user_dept}`).
10. **Cryptographic Ledger Integrity:** Each entry hashes $\text{SHA-256}(\text{Action} \parallel \text{User} \parallel \text{Timestamp} \parallel \text{PreviousHash})$. Any direct SQL database tampering breaks mathematical verification.

---

## 4. Live Demo Failure Fallbacks

| Potential Failure | Root Cause | Fallback Action During Viva |
|---|---|---|
| **Groq Cloud API timeout / Internet drop** | WiFi disconnects or Groq rate limit | Backend automatically catches the error and engages `OfflineFallbackLLMProvider`. Verbatim verified sentences with `[1]` citations are returned. |
| **Backend server down** | Process stopped | Run `python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload` in `backend/`. |
| **Empty search results** | Database wiped | Open `http://127.0.0.1:8000/docs` and trigger `POST /api/v1/admin/reseed-demo`. |
| **Login fails** | Typing mistake | Use 1-click **Instant Login** persona cards (`VITE_DEMO_MODE=true`). |

---

[[Home]] | [[Architecture-&-API-Reference]]
