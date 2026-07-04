# FinSherlock

> AI-powered forensic analysis of financial statements. Detect accounting irregularities, revenue manipulation signals, and hidden risks in SEC filings with conversational AI.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/downloads/)
[![Node.js 18+](https://img.shields.io/badge/Node.js-18%2B-green)](https://nodejs.org/)
[![Code style: black](https://img.shields.io/badge/Code%20style-black-000000.svg)](https://github.com/psf/black)

**[Live Demo](https://fin-sherlock.vercel.app)** | **[API Docs](https://acyy49-finsherlock.hf.space/docs)** | **[Backend Repository](https://huggingface.co/spaces/acyy49/finsherlock)**

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
  - [System Design](#system-design)
  - [RAG Pipeline](#rag-pipeline)
  - [Frontend Architecture](#frontend-architecture)
  - [Backend Architecture](#backend-architecture)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
  - [Environment Configuration](#environment-configuration)
- [Usage](#usage)
  - [API Documentation](#api-documentation)
  - [Quick Start](#quick-start)
  - [Analysis Workflow](#analysis-workflow)
- [Project Structure](#project-structure)
- [Development](#development)
  - [Running Locally](#running-locally)
  - [Deployment](#deployment)
  - [Debugging](#debugging)
- [Known Limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

FinSherlock is an intelligent financial analysis platform that combines vector-based semantic search (RAG) with large language models to perform forensic analysis of financial documents. The system ingests PDF reports (10-K, 10-Q, 8-K filings, annual reports), chunks them intelligently, generates semantic embeddings, and enables conversational analysis through an AI detective character named Sherry.

**Key Innovation:** Rather than simple keyword search, FinSherlock uses Retrieval-Augmented Generation (RAG) to understand financial concepts semantically—enabling detection of:
- Accounting pattern shifts and anomalies
- Revenue recognition inconsistencies
- Cash flow mismatches with earnings claims
- Unusual related-party transactions
- Aggressive financial forecasting
- Off-balance-sheet arrangements

**Use Cases:**
- Due diligence for investors and fund managers
- Fraud detection and forensic accounting
- Compliance and regulatory analysis
- Internal financial audit support
- Credit risk assessment for lenders

---

## Key Features

| Feature | Description |
|---------|-------------|
| **🔍 Semantic Search** | RAG-powered analysis that understands financial context beyond keyword matching |
| **🤖 Conversational AI** | Chat with Sherry, an AI partner that explains findings in plain language |
| **📄 Multi-Format Support** | Ingests 10-K, 10-Q, 8-K, annual reports, proxy statements (PDF) |
| **⚠️ Risk Scoring** | Dynamic risk assessment with evidence-based severity ratings |
| **📊 Evidence Tracking** | Organized evidence board with document references and cross-references |
| **🕰️ Investigation Timeline** | Chronological log of all findings and analysis steps |
| **⚡ Real-Time Analysis** | Stream-based responses with typing indicators and reasoning transparency |
| **📁 Case Management** | Persistent storage of investigations with version tracking |

---

## Architecture

### System Design

```
┌─────────────────────────────────────────────────────────────────────┐
│                        FinSherlock Platform                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────────┐              ┌──────────────────────┐   │
│  │   Frontend (Next.js) │              │  Backend (FastAPI)   │   │
│  │  ├─ Landing Page     │◄────HTTP────►├─ PDF Ingestion      │   │
│  │  ├─ Dashboard        │   WebSocket   ├─ RAG Pipeline       │   │
│  │  ├─ Chat Interface   │              ├─ Analysis Engine     │   │
│  │  └─ Evidence Board   │              └─ Persistence Layer   │   │
│  └──────────────────────┘              └──────────────────────┘   │
│                                                   │                 │
│                                                   ▼                 │
│                                     ┌──────────────────────────┐   │
│                                     │   Vector + Data Layer    │   │
│                                     ├──────────────────────────┤   │
│                                     │ ├─ ChromaDB Vector Store│   │
│                                     │ ├─ SQLite Report DB      │   │
│                                     │ └─ File Storage          │   │
│                                     └──────────────────────────┘   │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │              External Services                                │ │
│  │  ├─ Google Gemini API (LLM Inference)                        │ │
│  │  └─ Hugging Face (Embedding Model)                           │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### RAG Pipeline

The heart of FinSherlock is a sophisticated Retrieval-Augmented Generation pipeline:

#### 1. **Document Ingestion & Processing**
```
PDF Upload → PyMuPDF Extraction → Text Normalization → Chunking
```

**Text Chunking Strategy:**
- Algorithm: `RecursiveCharacterTextSplitter` (LangChain)
- Chunk Size: 1,000 tokens
- Overlap: 200 tokens (preserves context across boundaries)
- Separators: `["\n\n", "\n", ".", " ", ""]` (hierarchical fallback)
- Purpose: Balance semantic completeness with retrieval granularity

#### 2. **Embedding & Vector Storage**
```
Chunks → Sentence-Transformers (all-MiniLM-L6-v2) → Vector Embeddings
                                                            ↓
                                               ChromaDB Persistent Store
                                              (Semantic + Metadata Index)
```

**Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2`
- Lightweight (22M parameters) → fast inference on CPU
- Strong semantic understanding for financial domain
- 384-dimensional vectors
- Optimized for semantic similarity search

**Vector Store (ChromaDB):**
- Persistent local storage with JSON persistence
- Collection per financial analysis session
- Metadata indexing by report_id and chunk position
- Enables fast k-nearest-neighbor (k=5-10) retrieval

#### 3. **Query Processing & Retrieval**
```
User Question → Embedding → Semantic Search → Top-K Retrieval
                              (ChromaDB)
                                 ↓
                        Retrieved Contexts (Documents)
```

**Search Flow:**
1. User asks question via chat
2. Question encoded to 384-dim vector
3. Cosine similarity search against document embeddings
4. Top 5-10 most relevant chunks returned
5. Metadata preserved (report_id, chunk index) for provenance

#### 4. **Context Augmentation & LLM Inference**
```
Retrieved Context + User Question + System Prompt → Gemini LLM → Response
```

**Prompt Architecture:**
- System role: "Financial forensic analyst with expertise in SEC filing analysis"
- Context: Injected retrieved chunks with source references
- User query: Natural language question
- Reasoning: Chain-of-thought prompting for complex analyses
- Output: Structured finding with risk severity, evidence, and page reference

#### 5. **Response Post-Processing & Storage**
```
LLM Output → Parse (Finding + Evidence) → Store in SQLAlchemy DB
                                              ↓
                                         Persist Investigation
                                         (Case ID + Timeline)
```

**Key RAG Advantages:**
- **Accuracy:** Ground truth from actual document text (reduces hallucination)
- **Provenance:** Every finding linked to source document + page
- **Efficiency:** Only relevant context passed to LLM (lower latency + cost)
- **Scalability:** Add new documents without retraining embeddings
- **Transparency:** Users see which document chunks informed each finding

---

### Frontend Architecture

**Framework:** Next.js 14 (App Router)  
**Styling:** TailwindCSS + Custom Design Tokens  
**Animation:** Framer Motion + Custom Hooks  
**State:** React Hooks (no external state manager needed for MVP)

#### Page Structure

```
app/
├── layout.tsx                 # Root layout with providers
├── page.tsx                   # Landing page
├── dashboard/
│   ├── layout.tsx             # Dashboard grid layout
│   ├── page.tsx               # Investigation workspace
│   └── case/[id]/page.tsx     # Individual case view
└── api/
    └── route.ts               # Backend proxy routes (optional)
```

#### Component Architecture

```
components/
├── ui/                        # Atomic design primitives
│   ├── Button.tsx
│   ├── Card.tsx
│   ├── GlassPanel.tsx        # Custom glassmorphism component
│   ├── GlowingText.tsx
│   └── ...
├── Landing/                   # Landing page sections
│   ├── Hero.tsx              # Hero with parallax + particles
│   ├── Features.tsx          # Feature cards with animations
│   ├── HowItWorks.tsx        # Step-by-step visual flow
│   ├── CaseFiles.tsx         # Carousel of past cases
│   └── FAQ.tsx               # Accordion component
├── Dashboard/                 # Investigation workspace
│   ├── Sidebar.tsx           # Evidence board + case files
│   ├── Workspace.tsx         # PDF preview + risk gauge
│   ├── ChatPanel.tsx         # Conversation with Sherry
│   ├── Terminal.tsx          # System log console
│   └── RiskMeter.tsx         # Animated SVG gauge
├── Sherry/                    # AI Character
│   ├── SherryAvatar.tsx      # Pixel-art character states
│   ├── SpeechBubble.tsx
│   └── ThinkingIndicator.tsx
└── ...
```

#### Key Animation Hooks

- `useScrollReveal()` — Trigger animations on scroll
- `useParallax()` — Mouse-driven 3D parallax
- `useMagneticButton()` — Cursor-tracking button interactions
- `useTypewriter()` — Typewriter effect for AI responses
- `useSpringTransition()` — Spring-physics element transitions

#### Design System

**Typography:**
- Headings: Cinzel (serif, elegant)
- Body: Inter (sans-serif, readable)
- Data/Code: JetBrains Mono (monospace)

**Color Palette:**
- Background: `#0a0e27` (midnight blue)
- Accent: `#d4af37` (warm gold)
- Secondary: `#1b5e4d` (dark emerald)
- Danger: `#c41e3a` (red flag)

**Effects:**
- CRT scanlines overlay (retro aesthetic)
- Noise overlay (analog film grain)
- Glassmorphism (frosted glass panels)
- Glow shadows (cyberpunk neon)
- Particle systems (background atmosphere)

---

### Backend Architecture

**Framework:** FastAPI (async, fast)  
**Server:** Uvicorn (ASGI)  
**Database:** SQLite + SQLAlchemy ORM  
**Vector Store:** ChromaDB (persistent)

#### API Reference

**`POST /api/v1/reports/upload`**
Ingests a PDF, extracts text, chunks it, and generates embeddings.

Request: `multipart/form-data`, field `file` (PDF, max size set by `MAX_FILE_SIZE`)

```json
// 200 OK
{
  "id": "3f1e2b90-6b2a-4b3e-9e2a-1a2b3c4d5e6f",
  "filename": "10-K_2023.pdf",
  "chunks_count": 45,
  "embedding_count": 45,
  "status": "ready"
}
```

```json
// 422 Unprocessable Entity — non-PDF or corrupted file
{ "detail": "Unsupported file type or unreadable PDF" }
```

```json
// 500 Internal Server Error — extraction failure
{ "detail": { "error": "...", "traceback": "..." } }
```

**`GET /api/v1/reports/{id}`**
Returns report metadata (filename, chunk/embedding counts, upload timestamp). 404 if `id` doesn't exist in `reports`.

**`POST /api/v1/analysis/query`**
Runs the full RAG pipeline: embed question → retrieve top-k chunks → build prompt → call Gemini → parse + persist finding.

```json
// Request
{
  "report_id": "3f1e2b90-6b2a-4b3e-9e2a-1a2b3c4d5e6f",
  "question": "What are the key revenue recognition policies and any changes from prior year?"
}
```

Response is currently returned as a single JSON payload (not token-streamed over the wire — see Streaming Note below):

```json
{
  "answer": "Analyzing revenue policies from MD&A and Note 2...\n\n**Finding:** Revenue Recognition Policy Changed in 2023\nSeverity: MEDIUM\n...",
  "metrics": { "revenue": "394.3B", "net_income": "96.9B", "cash": "62B", "debt": "108B" },
  "risks": ["litigation risk mentioned"]
}
```

```json
// 400 — report_id not found or not yet embedded
{ "detail": "report_id not found or embeddings not ready" }
```

```json
// 504 — Gemini request exceeded configured timeout (default 60s)
{ "detail": "LLM request timed out" }
```

**`GET /api/v1/analysis/{case_id}`** — Full investigation record (question, answer, findings, risk_score, timestamps).

**`GET /api/v1/evidence/{case_id}`** — All `Finding` rows tied to the case, with `evidence_chunks` and `page_reference` for provenance.

**`GET /api/v1/timeline/{case_id}`** — Findings ordered by `created_at`, for the frontend's chronological investigation log.

**`DELETE /api/v1/reports/{id}`** — Cascades: deletes the SQL `Report` row, its `Investigation`/`Finding` children, and its ChromaDB collection.

> **Streaming note:** The architecture diagram and frontend (`ChatPanel.tsx` typing indicators) are built around streamed responses, but `/analysis/query` currently calls `model.generate_content()` synchronously and returns one JSON blob — there's no `stream=True` + `StreamingResponse`/SSE wiring yet on the FastAPI side. The frontend's typewriter effect (`useTypewriter`) currently simulates streaming client-side over the full string. True token streaming is on the roadmap (see Known Limitations).

#### Service Layer

**PDFService** — Extract text from uploaded PDFs
```python
class PDFService:
    - extract_text(pdf_bytes) → str
    - extract_metadata(pdf_path) → dict
    - validate_format() → bool
```

**ChunkerService** — Split text into semantic chunks
```python
class TextChunker:
    - split(text: str) → List[str]
    - chunk_size: 1000
    - overlap: 200
```

**VectorStore** — Manage embeddings and semantic search
```python
class VectorStore:
    - add_document(report_id, chunks) → None
    - search(report_id, question, k=5) → List[str]
```

**AnalysisService** — Orchestrate RAG + LLM inference
```python
class AnalysisService:
    - analyze(report_id, question) → AsyncGenerator[str]
    - extract_findings(response) → Finding[]
    - compute_risk_score(findings) → float
```

**ReportRepository** — Persist investigations
```python
class ReportRepository:
    - create_report(pdf_bytes) → Report
    - create_investigation(report_id, question) → Investigation
    - fetch_evidence(case_id) → Evidence[]
```

#### Database Schema

```python
# SQLAlchemy Models

class Report(Base):
    __tablename__ = "reports"
    id: UUID
    filename: str
    file_type: str
    uploaded_at: datetime
    chunks_count: int
    embedding_count: int
    metadata: JSON

class Investigation(Base):
    __tablename__ = "investigations"
    id: UUID
    report_id: UUID (FK)
    question: str
    response: str
    findings: List[Finding]
    risk_score: float
    created_at: datetime

class Finding(Base):
    __tablename__ = "findings"
    id: UUID
    investigation_id: UUID (FK)
    severity: Enum["HIGH", "MEDIUM", "LOW"]
    category: str  # e.g., "revenue_recognition", "cash_flow_anomaly"
    description: str
    evidence_chunks: List[str]
    page_reference: str
    confidence: float
```

#### Gemini Integration

`FinancialAgent` (`src/agent/financial_agent.py`) wraps `google-generativeai`:

```python
genai.configure(api_key=api_key)
self.model = genai.GenerativeModel(
    'models/gemini-2.5-flash',
    generation_config=genai.types.GenerationConfig(
        temperature=0.2,
        max_output_tokens=2048,
    )
)
```

- **Model:** `models/gemini-2.5-flash`
- **API Mode:** Synchronous `generate_content()`, called with `request_options={'timeout': 60}`
- **Generation Config:** `temperature=0.2` (low, favors deterministic/consistent forensic output over creativity), `max_output_tokens=2048`
- **Prompting strategy:** No `system_instruction` param is used — instead `SYSTEM_PROMPT` + a task-specific prompt (`SUMMARY_PROMPT` / `RISK_PROMPT` / `METRICS_PROMPT` / `INVESTMENT_PROMPT`, selected by keyword match in `_select_prompt()`) are concatenated into one combined prompt string along with the question, extracted metrics, detected risks, and up to the first 12,000 characters of the report text
- **Rate Limits:** Google AI Studio free-tier quotas apply; see [ai.google.dev](https://ai.google.dev) for current limits

**Retry / error handling gap:** there is currently no retry, backoff, or fallback-model logic around the `generate_content()` call — a transient Gemini error, rate-limit response, or a model being deprecated (as happened with `gemini-1.5-flash`) will propagate straight up as a 500. See Known Limitations below.

> **Model churn note:** Google has retired the entire Gemini 1.0 and 1.5 families, and shut down Gemini 2.0 Flash / Flash-Lite as of June 1, 2026 — all now return `404 models/... is not found`. `GEMINI_MODEL` is exposed as an env var specifically so the model string can be swapped without a code change. Before redeploying after a 404, hit `GET https://generativelanguage.googleapis.com/v1beta/models?key=YOUR_KEY` to confirm which models your key currently has `generateContent` access to.

#### Request Sequence (`/api/v1/analysis/query`)

```
Client                FastAPI              AnalysisService         ChromaDB        FinancialAgent          Gemini API
  │  POST question        │                       │                   │                   │                    │
  │──────────────────────>│                       │                   │                   │                    │
  │                        │──analyze()───────────>│                   │                   │                    │
  │                        │                       │──embed(question)─>│                   │                    │
  │                        │                       │<──top-k chunks────│                   │                    │
  │                        │                       │──extract_key_metrics(report_text)     │                    │
  │                        │                       │──detect_red_flags(report_text)        │                    │
  │                        │                       │──analyze(report_text, question)──────>│                    │
  │                        │                       │                   │                   │──generate_content─>│
  │                        │                       │                   │                   │<──response─────────│
  │                        │                       │<──{answer, metrics, risks}─────────────│                    │
  │                        │<──JSON response───────│                   │                   │                    │
  │<───────────────────────│                       │                   │                   │                    │
```

Note this is question-scoped retrieval against the report's chunks in ChromaDB, combined with two independent rule-based passes (`extract_key_metrics`, `detect_red_flags` in `src/agent/tools.py`) that run over the raw report text rather than the retrieved chunks — the LLM call receives both the semantically retrieved context and these deterministic extractions in the same prompt.

#### Configuration Reference

| Variable | Required | Default | Description |
|---|---|---|---|
| `GEMINI_API_KEY` | Yes | — | Google AI Studio API key; raises `ValueError` on startup if unset |
| `GEMINI_MODEL` | No | `gemini-2.5-flash` (hardcoded, not yet read from env in current code) | Gemini model identifier — see Model Churn Note above |
| `DATABASE_URL` | No | `sqlite:///./app.db` | SQLAlchemy connection string |
| `VECTOR_DB_PATH` | No | `./vector_db` | ChromaDB persistent storage path |
| `EMBEDDING_MODEL` | No | `sentence-transformers/all-MiniLM-L6-v2` | HuggingFace model id for embeddings |
| `HOST` / `PORT` | No | `0.0.0.0` / `8000` | Uvicorn bind address |
| `LOG_LEVEL` | No | `INFO` | Python logging level |
| `WORKERS` | No | `4` | Uvicorn worker count (not applicable when running with `--reload`) |
| `ALLOWED_ORIGINS` | No | — | Comma-separated CORS allowlist |
| `MAX_FILE_SIZE` | No | `50000000` (50MB) | Upload size limit in bytes |
| `TEMP_UPLOAD_DIR` | No | `./temp_uploads` | Scratch directory for uploaded PDFs before chunking |

> Currently `GEMINI_MODEL` is documented as an env var but the model string is hardcoded in `financial_agent.py` (`'models/gemini-2.5-flash'`). To make this actually configurable, change the constructor to `genai.GenerativeModel(os.getenv("GEMINI_MODEL", "models/gemini-2.5-flash"), ...)`.

<a name="known-limitations"></a>
#### Known Limitations

- **No true token streaming** on `/analysis/query` despite the frontend's typewriter UI implying it — see the Streaming note above.
- **No retry/backoff around Gemini calls.** A rate limit (429) or transient timeout currently surfaces as a raw 500 to the client instead of being retried or gracefully degraded.
- **Model name is hardcoded**, not read from `GEMINI_MODEL` env var yet, despite that variable being documented — a config/code mismatch worth fixing before this goes further.
- **`extract_key_metrics` / `detect_red_flags`** run against the full report text (or a slice of it), not the semantically retrieved chunks — so at large document sizes, this deterministic layer isn't scoped by the RAG retrieval step and could miss or duplicate signal relative to what the LLM actually sees.
- **No automated test suite** currently checked into the repo (unit tests for chunking, retrieval ranking, or prompt assembly would be a natural next addition).

---

## Technology Stack

### Frontend

| Layer | Technologies |
|-------|--------------|
| **Framework** | Next.js 14, React 18, TypeScript |
| **Styling** | TailwindCSS, PostCSS |
| **Animation** | Framer Motion, React Spring |
| **UI Components** | Lucide React, custom primitives |
| **State** | React Hooks, Context API |
| **HTTP Client** | Fetch API, optional Axios |
| **Build Tool** | Webpack (Next.js default) |

### Backend

| Layer | Technologies |
|-------|--------------|
| **Framework** | FastAPI, Uvicorn |
| **Language** | Python 3.10+ |
| **Database** | SQLite, SQLAlchemy ORM |
| **Vector DB** | ChromaDB (persistent JSON) |
| **Embeddings** | Sentence Transformers (all-MiniLM-L6-v2) |
| **LLM** | Google Gemini API (inference) |
| **Text Processing** | PyMuPDF (PDF), LangChain (chunking) |
| **Validation** | Pydantic |
| **Task Queue** | Optional (Celery if async processing needed) |

### DevOps & Deployment

| Service | Purpose |
|---------|---------|
| **Vercel** | Frontend hosting (serverless) |
| **Hugging Face Spaces** | Backend hosting (Docker, CPU-optimized) |
| **GitHub** | Version control & CI/CD |

---

## Installation

### Prerequisites

- **Python 3.10+** — Backend runtime
- **Node.js 18+** — Frontend build tooling
- **npm** or **yarn** — Package management
- **Git** — Version control
- **Google Gemini API Key** — [Get free key](https://aistudio.google.com/app/apikey)

### Backend Setup

#### 1. Clone and navigate
```bash
git clone https://github.com/yourusername/finsherlock.git
cd finsherlock/backend
```

#### 2. Create Python virtual environment
```bash
python -m venv venv
source venv/bin/activate          # macOS/Linux
# or
venv\Scripts\activate              # Windows
```

#### 3. Install dependencies
```bash
pip install -r requirements.txt
```

**requirements.txt contents:**
```
fastapi
uvicorn
chromadb
python-dotenv
langchain
langchain-community
pymupdf
sqlalchemy
pydantic
python-multipart
requests
beautifulsoup4
httpx
pandas
numpy
sentence-transformers
yfinance
google-generativeai>=0.8.5
```

#### 4. Set environment variables
```bash
cp .env.example .env.local
# Edit .env.local with your credentials
```

**Required environment variables:**
```env
GEMINI_API_KEY=your-gemini-api-key-here
DATABASE_URL=sqlite:///./app.db
VECTOR_DB_PATH=./vector_db
LOG_LEVEL=INFO
ALLOWED_ORIGINS=http://localhost:3000,https://yourdomain.com
```

#### 5. Run backend server
```bash
uvicorn src.api.main:app --reload --port 8000
```

Backend will be available at `http://localhost:8000`  
Swagger UI: `http://localhost:8000/docs`

### Frontend Setup

#### 1. Navigate to frontend directory
```bash
cd finsherlock/frontend
```

#### 2. Install dependencies
```bash
npm install
```

#### 3. Set environment variables
```bash
cp .env.example .env.local
```

**Required environment variables:**
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_APP_NAME=FinSherlock
NODE_ENV=development
```

#### 4. Run development server
```bash
npm run dev
```

Frontend will be available at `http://localhost:3000`

#### 5. Build for production
```bash
npm run build
npm run start
```

### Environment Configuration

Complete `.env.example` template:

**Backend (`backend/.env.example`):**
```env
# LLM Configuration
GEMINI_API_KEY=your_gemini_key_here
GEMINI_MODEL=gemini-2.5-flash

# Database
DATABASE_URL=sqlite:///./app.db
VECTOR_DB_PATH=./vector_db

# Embedding Model
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2

# Server
HOST=0.0.0.0
PORT=8000
LOG_LEVEL=INFO
WORKERS=4

# CORS
ALLOWED_ORIGINS=http://localhost:3000,https://yourdomain.com

# File Upload
MAX_FILE_SIZE=50000000
TEMP_UPLOAD_DIR=./temp_uploads
```

**Frontend (`frontend/.env.example`):**
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_APP_NAME=FinSherlock
NEXT_PUBLIC_GA_ID=your-google-analytics-id
NODE_ENV=development
```

---

## Usage

### API Documentation

Interactive API docs available at: `http://localhost:8000/docs` (Swagger UI)

### Quick Start

#### 1. Upload a Financial Report
```bash
curl -X POST http://localhost:8000/api/v1/reports/upload \
  -F "file=@10-K_2023.pdf" \
  -H "Accept: application/json"
```

Response:
```json
{
  "id": "report_uuid",
  "filename": "10-K_2023.pdf",
  "chunks_count": 45,
  "embedding_count": 45,
  "status": "ready"
}
```

#### 2. Ask a Question About the Report
```bash
curl -X POST http://localhost:8000/api/v1/analysis/query \
  -H "Content-Type: application/json" \
  -d '{
    "report_id": "report_uuid",
    "question": "What are the key revenue recognition policies and any changes from prior year?"
  }'
```

Response (streaming):
```
Analyzing revenue policies from MD&A and Note 2...

**Finding:** Revenue Recognition Policy Changed in 2023
Severity: MEDIUM
Evidence: Page 15 (Item 1.A Risk Factors), Page 34 (Note 2 – Accounting Policies)

The company modified its performance obligation recognition timeline for subscription services from up-front to over the contract term, consistent with ASC 606 but representing a material shift...
```

#### 3. Access Investigation Results
```bash
curl http://localhost:8000/api/v1/analysis/case_uuid
```

### Analysis Workflow

**Step 1: Document Upload**
```
User uploads PDF → Backend extracts text → Text split into chunks
                                           ↓
                          Embeddings generated (Sentence-Transformers)
                          Stored in ChromaDB with metadata
```

**Step 2: Question Submission**
```
User types question in chat → Frontend sends to /analysis/query
                              ↓
                        Backend encodes question to embedding
```

**Step 3: Semantic Retrieval**
```
Question embedding → ChromaDB similarity search (top-5 chunks)
                     ↓
            Chunks rank by cosine similarity score
```

**Step 4: LLM Analysis**
```
Retrieved chunks + question + system prompt → Gemini LLM
                                               ↓
                         LLM generates forensic analysis
```

**Step 5: Finding Extraction & Storage**
```
LLM response parsed for:
  - Severity (HIGH/MEDIUM/LOW)
  - Category (revenue, cash flow, etc.)
  - Evidence (direct quotes from chunks)
  - Page reference

Stored in SQLAlchemy DB for audit trail
```

---

## Project Structure

```
finsherlock/
│
├── frontend/                       # Next.js 14 application
│   ├── app/
│   │   ├── layout.tsx             # Root layout
│   │   ├── page.tsx               # Landing page
│   │   ├── dashboard/
│   │   │   ├── page.tsx           # Investigation workspace
│   │   │   ├── case/[id]/page.tsx
│   │   │   └── layout.tsx
│   │   └── api/                   # Optional API proxy routes
│   │
│   ├── components/
│   │   ├── ui/                    # Primitive components
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── GlassPanel.tsx     # Custom design components
│   │   │   └── ...
│   │   ├── Landing/               # Landing page sections
│   │   │   ├── Hero.tsx
│   │   │   ├── Features.tsx
│   │   │   ├── HowItWorks.tsx
│   │   │   └── ...
│   │   ├── Dashboard/             # Investigation UI
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Workspace.tsx
│   │   │   ├── ChatPanel.tsx
│   │   │   ├── RiskMeter.tsx
│   │   │   └── Terminal.tsx
│   │   ├── Sherry/                # AI mascot character
│   │   │   ├── SherryAvatar.tsx
│   │   │   └── SpeechBubble.tsx
│   │   └── ...
│   │
│   ├── hooks/                     # Custom React hooks
│   │   ├── useScrollReveal.ts
│   │   ├── useParallax.ts
│   │   ├── useMagneticButton.ts
│   │   ├── useTypewriter.ts
│   │   └── ...
│   │
│   ├── lib/
│   │   ├── api.ts                 # Backend HTTP client
│   │   ├── utils.ts
│   │   └── cn.ts                  # TailwindCSS classname merge
│   │
│   ├── types/
│   │   ├── index.ts               # TypeScript interfaces
│   │   ├── report.ts
│   │   ├── finding.ts
│   │   └── ...
│   │
│   ├── public/
│   │   ├── sherry/                # Pixel-art character PNGs
│   │   │   ├── idle.png
│   │   │   ├── thinking.png
│   │   │   ├── speaking.png
│   │   │   └── ...
│   │   └── ...
│   │
│   ├── styles/
│   │   ├── globals.css            # Global styles + design tokens
│   │   └── animations.css         # Custom animation definitions
│   │
│   ├── next.config.js
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   ├── package.json
│   └── .env.example
│
├── backend/                       # FastAPI application
│   ├── src/
│   │   ├── api/
│   │   │   ├── main.py            # FastAPI app + routes
│   │   │   ├── routes.py
│   │   │   └── dependencies.py
│   │   │
│   │   ├── services/
│   │   │   ├── pdf_service.py     # PDF text extraction
│   │   │   ├── chunker.py         # Text splitting logic
│   │   │   ├── vector_store.py    # ChromaDB wrapper
│   │   │   ├── analysis.py        # RAG + LLM orchestration
│   │   │   └── llm.py             # Gemini API client
│   │   │
│   │   ├── rag/
│   │   │   ├── vector_store.py    # VectorStore class
│   │   │   ├── retriever.py       # Semantic search logic
│   │   │   └── prompt_templates.py
│   │   │
│   │   ├── models/
│   │   │   ├── database.py        # SQLAlchemy Base
│   │   │   ├── report.py
│   │   │   ├── investigation.py
│   │   │   └── finding.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── report.py          # Pydantic models
│   │   │   ├── analysis.py
│   │   │   └── findings.py
│   │   │
│   │   ├── extractors/
│   │   │   ├── pdf_extractor.py   # PyMuPDF wrapper
│   │   │   └── text_parser.py
│   │   │
│   │   ├── config.py              # Configuration
│   │   └── logging.py             # Logging setup
│   │
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── .env.example
│   └── main.py                    # Entry point for Uvicorn
│
├── .gitignore
├── README.md
└── CONTRIBUTING.md
```

---

## Development

### Running Locally

**Terminal 1 — Backend:**
```bash
cd backend
source venv/bin/activate
uvicorn src.api.main:app --reload --port 8000
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm run dev
```

Open `http://localhost:3000` in your browser.

### Deployment

**Backend (Hugging Face Spaces, Docker SDK):**
- The Space builds from the `Dockerfile` in `backend/`, exposing Uvicorn on the port HF Spaces assigns via `$PORT`
- Secrets (`GEMINI_API_KEY`, etc.) are set via the Space's **Settings → Repository secrets**, not committed to the repo
- ChromaDB's persistent store and SQLite's `app.db` live on the Space's ephemeral filesystem by default — **data does not survive a Space restart/rebuild** unless persistent storage is explicitly enabled on a paid Space tier. For anything beyond a demo, point `DATABASE_URL` and `VECTOR_DB_PATH` at external storage instead.
- CORS: `ALLOWED_ORIGINS` must include the deployed Vercel frontend URL, or browser requests from production will fail preflight

**Frontend (Vercel):**
- `NEXT_PUBLIC_API_URL` must point at the HF Space's public URL (e.g. `https://acyy49-finsherlock.hf.space`), not `localhost`, for production builds
- Since HF Spaces can cold-start after inactivity, expect a first-request latency spike in production — consider a lightweight `/health` polling ping if this matters for your use case

**Keeping HF Spaces and GitHub in sync:** if the Space is a separate git remote from the GitHub repo (rather than mirrored via CI), changes pushed directly to the Space will not appear in GitHub and vice versa. Treat GitHub as the source of truth and push the same commit to both remotes, or wire up a GitHub Action that deploys to the Space on push to `main`.

---

## Contributing

Contributions are welcome! Please follow these guidelines:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** changes (`git commit -m 'Add amazing feature'`)
4. **Push** to branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Code Standards

- **Python:** PEP 8 + Black formatter
- **TypeScript:** ESLint + Prettier
- **Git Commits:** Conventional Commits ([commitlint](https://www.conventionalcommits.org/))
- **Documentation:** Clear docstrings + inline comments for complex logic

### Reporting Issues

Use GitHub Issues with:
- Clear title describing the problem
- Steps to reproduce
- Expected vs. actual behavior
- System information (OS, Python/Node version)
- Screenshots if applicable

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- **Google Gemini** — LLM inference API
- **ChromaDB** — Vector database
- **Sentence Transformers** — Embedding models
- **FastAPI** — Modern Python web framework
- **Next.js** — React framework for production
