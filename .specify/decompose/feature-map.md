# Feature Map

**Source**: PRD.md
**Generated**: 2026-12-25
**Total Features Identified**: 24 (F000 Foundation + 23 product features)
**Decomposition Strategy**: hybrid — incremental-delivery (frontend mock-data slices first, then persistence, then APIs) layered on domain boundaries for ingestion, retrieval, chat, human review, and evaluation

**Priority basis**: PRD.md contains no explicit MoSCoW tiers or numbered priorities. Priorities below were inferred from requirement language ("surely need", "we need", "we should") and the roadmap ordering in PRD.md §Requirements (L27-L29). Review and adjust as needed.

**Global definition of done (PRD.md §Requirements L32-L43)**: each feature includes functional tests, developer validation test cases and guideline updates, plus `CHANGELOG.md` and `README.md` updates, and follows the branch/session workflow in PRD.md L37-L43 (fresh dedicated feature branch per feature for all specification, planning, and implementation work; `specification` branch only for edits to PRD.md, the constitution, the feature map, or other project-level specification artifacts; permission checks before branch switches; merge-to-main and chat-session-clear reminders). All tunable parameters and connection/runtime settings live in module-scoped configuration files inside the shared config directory introduced by F000 (for example: PostgreSQL connection, Qdrant connection, LLM, embedding/retrieval, OCR, ingestion, storage). Each module reads settings only from its own file, changing a value there propagates to every consumer, and new modules or integrations (such as S3 or Google Drive) add a new file in the same directory.

---

## Feature Inventory

| #   | Feature                                         | Priority    | Complexity | Dependencies                 | Status  |
| --- | ----------------------------------------------- | ----------- | ---------- | ---------------------------- | ------- |
| 000 | Project Foundation & Shared Infrastructure      | must-have   | large      | None                         | pending |
| 001 | App Shell & Free Navigation                     | must-have   | small      | F000                         | pending |
| 002 | Upload & Processing Dashboard UI                | must-have   | medium     | F000, F001                   | pending |
| 003 | Document History UI                             | must-have   | small      | F000, F001                   | pending |
| 004 | Chat Interface UI                               | must-have   | medium     | F000, F001                   | pending |
| 005 | Human Review Queue UI                           | must-have   | small      | F000, F001                   | pending |
| 006 | Database Schema & Persistence Layer             | must-have   | medium     | F000                         | pending |
| 007 | Document Upload, Validation & Storage API       | must-have   | medium     | F000, F002, F006             | pending |
| 008 | Extraction Framework & Native PDF Extraction    | must-have   | medium     | F007                         | pending |
| 009 | OCR Extraction for Images & Scanned PDFs        | must-have   | large      | F008                         | pending |
| 010 | Markdown & Tabular Extractors                   | must-have   | medium     | F008                         | pending |
| 011 | Content-Aware Chunking Engine                   | must-have   | medium     | F008, F009, F010             | pending |
| 012 | Embedding Generation via LM Studio              | must-have   | medium     | F011                         | pending |
| 013 | Qdrant Vector Indexing                          | must-have   | medium     | F012                         | pending |
| 014 | Ingestion Pipeline Orchestration & Progress API | must-have   | large      | F002, F007, F011, F012, F013 | pending |
| 015 | Sequential Background Worker Queue              | must-have   | medium     | F014                         | pending |
| 016 | Large PDF Processing Optimization               | should-have | medium     | F008, F011, F012, F014       | pending |
| 017 | Document History API & UI Wiring                | must-have   | small      | F003, F006, F007, F014       | pending |
| 018 | Human Review Workflow                           | should-have | medium     | F005, F006, F009, F014       | pending |
| 019 | Hybrid Retrieval (Semantic + Keyword)           | must-have   | large      | F006, F013                   | pending |
| 020 | Chat Session Persistence API                    | must-have   | small      | F004, F006                   | pending |
| 021 | RAG Chat Backend & Streaming                    | must-have   | large      | F004, F012, F019, F020       | pending |
| 022 | RAG Evaluation Module & Dashboard               | must-have   | large      | F001, F019, F021             | pending |
| 023 | Cloud Storage Backend                           | could-have  | medium     | F000, F007                   | pending |

## Dependency Graph

```text
F000 Project Foundation & Shared Infrastructure
├── F001 App Shell & Free Navigation
│   ├── F002 Upload & Processing Dashboard UI
│   ├── F003 Document History UI
│   ├── F004 Chat Interface UI
│   └── F005 Human Review Queue UI
└── F006 Database Schema & Persistence Layer

Ingestion chain
---------------
F002 + F006 (+F000) ──► F007 Document Upload, Validation & Storage API
F007 ──► F008 Extraction Framework & Native PDF Extraction
F008 ──► F009 OCR Extraction for Images & Scanned PDFs
F008 ──► F010 Markdown & Tabular Extractors
F008 + F009 + F010 ──► F011 Content-Aware Chunking Engine
F011 ──► F012 Embedding Generation via LM Studio
F012 ──► F013 Qdrant Vector Indexing
F002 + F007 + F011 + F012 + F013 ──► F014 Ingestion Pipeline Orchestration & Progress API
F014 ──► F015 Sequential Background Worker Queue
F008 + F011 + F012 + F014 ──► F016 Large PDF Processing Optimization [should-have]
F003 + F006 + F007 + F014 ──► F017 Document History API & UI Wiring
F005 + F006 + F009 + F014 ──► F018 Human Review Workflow [should-have]

Retrieval and chat chain
------------------------
F006 + F013 ──► F019 Hybrid Retrieval (Semantic + Keyword)
F004 + F006 ──► F020 Chat Session Persistence API
F004 + F012 + F019 + F020 ──► F021 RAG Chat Backend & Streaming
F001 + F019 + F021 ──► F022 RAG Evaluation Module & Dashboard

Deferred
--------
F000 + F007 ──► F023 Cloud Storage Backend [could-have]
```

**Graph validation**: No circular dependencies. F000 is the single root; every other feature depends on it directly or transitively. Leaf features with no dependents (F015, F016, F017, F018, F022, F023) can be specified in any order once their dependencies are satisfied.

## Foundational Feature

Cross-cutting infrastructure was detected that multiple features depend on.
A "Feature 000 — Foundation" spec is recommended before any business features.

**Recommended foundation scope**:

- Python/FastAPI backend scaffold and industry-standard web frontend scaffold, plus a one-command PowerShell run/dev script (PRD.md L7, L21).
- Docker Compose for PostgreSQL and Qdrant, with LM Studio LLM/embedding services reached through configurable endpoints (L21).
- A shared `config/` directory as the single source of truth for all module settings — both behavior tuning parameters and connection/runtime settings — with one module-scoped file per component:
  - `postgres` config: host, port, database name, user, password/API key, SSL mode, pool settings, migration/test database URLs (all PostgreSQL environment variables are owned here; used by every persistence-backed module including history, chat sessions, and evaluation runs).
  - `qdrant` config: URL/host, port, API key, collection name, connection/timeout settings.
  - `llm` config: LM Studio base URL, optional API key, chat model, temperature, max tokens, timeouts, prompt limits.
  - `embedding` config: LM Studio embedding endpoint/model, optional API key, batch size, chunk size/overlap, retrieval top-k, hybrid weights.
  - `ocr` config: OCR engine selection, language, confidence threshold, and any OCR service connection settings.
  - `ingestion` config: allowed file types, upload size limits, queue/PDF batch and concurrency settings.
  - `storage` config: local file storage path and active backend selection; future backends such as S3 or Google Drive get their own dedicated config files (for example `s3` or `google_drive`) in the same directory when added.
- A config loader that reads each module file once, validates required keys at startup, and injects settings into the owning module. Changing a value in one module file (tuning parameter, connection URL, API key, or path) must redirect every consumer with no code edits; no module may read connection details or paths from another module's file or scattered hard-coded environment variables. Optional per-module environment-variable overrides may be declared alongside the module file, but that file remains the authoritative list of settings.
- PostgreSQL connection management and migration tooling; Qdrant client wrapper; both configured exclusively through their module config files (L21).
- Local file storage abstraction using the path from the `storage` config file, designed so S3/Google Drive backends can be added later with their own config files (L21, F023).
- Minimal shared UI theme and design tokens: primary, secondary, neutral, and semantic colors, typography, spacing, and layout primitives (L31).
- Shared logging/error-handling conventions, backend/frontend test harnesses, developer validation guideline template, and baseline `CHANGELOG.md` / `README.md` conventions (L32-L36).
- Developer workflow and git-governance guardrails, documented in the guideline template: create a fresh dedicated feature branch before starting a feature's specification, planning, or implementation and keep all work for that feature on it; use the `specification` branch only for changes to project-level artifacts such as PRD.md, the constitution, or the feature map; ask permission before creating or switching branches when the current branch is not correct; remind the developer to merge a finalized feature into `main` before beginning the next feature; and remind the user to clear the chat session when moving to feature implementation, planning, or task work (L37-L43).

---

## Development Workflow Requirements (Applies to Every Feature)

PRD.md §Requirements L37-L43 adds process constraints rather than new product features. They are captured in F000's guideline/guardrail scope and in the global definition of done, and apply during every feature's specification, planning, implementation, and review:

- Create a fresh dedicated feature branch before starting a feature's specification, planning, or implementation, and keep that feature's spec, plan, tasks, and code on it; never begin a new feature on a branch used for a previous feature without explicit permission to create or switch to a new branch.
- Use the `specification` branch only when modifying project-level specification artifacts — PRD.md, the constitution, the feature map, or similar shared documents — and ask permission before moving to it. Do not place feature-specific spec, plan, or task artifacts on the `specification` branch.
- Remind the developer to merge a finalized feature into `main` before starting the next feature.
- Remind the user to clear the chat session before moving on to feature implementation, planning, or tasks.
- Treat these rules as mandatory to prevent branch and workflow conflicts.

---

## Feature Details

### F000: Project Foundation & Shared Infrastructure

**Source sections**: PRD.md §How I have thought (L7, L21, L31), §Requirements (L27-L43)
**Priority**: must-have
**Complexity**: large
**Dependencies**: None
**Status**: pending

**Summary**: Establish a runnable full-stack project skeleton and all shared infrastructure: FastAPI backend, web frontend, Docker services for PostgreSQL and Qdrant, a shared config directory with separate module-scoped files for both tuning and connection/runtime settings (PostgreSQL, Qdrant, LLM, embedding/retrieval, OCR, ingestion, storage), local storage abstraction, base theme, migration tooling, logging, test harnesses, and developer validation/CHANGELOG/README plus developer workflow and git-governance conventions.

**Boundary rationale**: These are cross-cutting concerns that every other feature consumes; front-loading them once avoids duplicated setup and inconsistent patterns across the ingestion, chat, and evaluation features.

**Estimated specify input**:

> Build the shared project foundation for a RAG-based personal document memory vault: a Python/FastAPI backend, an industry-standard web frontend, and a documented run-from-PowerShell developer workflow. Provide Docker-based PostgreSQL and Qdrant and a shared config directory with separate module-scoped config files covering both tuning and connection/runtime settings: PostgreSQL (host, port, database, credentials, SSL, pooling, migration/test database URLs), Qdrant (URL/host, API key, collection, timeouts), LLM (LM Studio base URL, optional API key, model name, temperature, max tokens, timeouts, prompt limits), embedding/retrieval (embedding endpoint/model, optional API key, batch size, chunk size/overlap, retrieval top-k, hybrid weights), OCR (engine, language, confidence threshold, service connection), ingestion (allowed file types, upload limits, batch/concurrency), and storage (local path, active backend; future S3 or Google Drive settings get their own files in the same directory). Include a config loader that validates each module's file at startup and injects settings only into the owning module, a local storage abstraction, database migration tooling, a minimal consistent base theme with primary/secondary/semantic colors, and test plus validation-guideline baselines. The developer guideline must also document mandatory workflow rules: create a fresh dedicated feature branch before starting each feature's specification, planning, or implementation and keep all feature-specific artifacts and code on it; restrict the `specification` branch to changes in project-level documents such as the PRD, constitution, or feature map; ask permission before creating or switching branches; remind the developer to merge a finalized feature into `main` before starting the next one; and remind the user to clear the chat session before moving to implementation, planning, or tasks. Acceptance: a developer can start dependencies and both apps with one documented command; changing any setting in its owning module config file — tuning parameter, connection URL, API key, or storage path — updates every consumer without code edits; no module reads settings from unrelated files or hard-coded scattered environment variables; the workflow guideline contains the branch/session checkpoints; and a smoke test verifies connectivity to PostgreSQL and Qdrant.

---

### F001: App Shell & Free Navigation

**Source sections**: PRD.md §How I have thought (L11, L16, L20, L31), §Requirements (L29)
**Priority**: must-have
**Complexity**: small
**Dependencies**: F000
**Status**: pending

**Summary**: Build the top-level web application shell with independent routes and navigation for Upload, History, Chat, and Human Review. The shell applies the shared theme and guarantees that page switching is always available, including while ingestion is running or a chat response is streaming.

**Boundary rationale**: Layout, routing, and navigation persistence are cross-page shell concerns; page-specific content and data behavior belong to F002-F005.

**Estimated specify input**:

> Build the web app shell for a personal document memory vault with independently navigable pages for Upload, History, Chat, and Human Review. The user must be able to switch pages at any time, including while a document is processing or a chat response is streaming, without losing in-progress state, using a consistent minimal theme with primary, secondary, neutral, and semantic color tokens. Acceptance: every page has a direct route and accessible nav entry, navigation is never disabled by background work, and the layout is usable at standard desktop widths.

---

### F002: Upload & Processing Dashboard UI

**Source sections**: PRD.md §How I have thought (L11, L12, L13), §Requirements (L29)
**Priority**: must-have
**Complexity**: medium
**Dependencies**: F000, F001
**Status**: pending

**Summary**: Build the Upload page UI using mock data: multi-file upload control and document cards that show the full lifecycle — uploaded, queued, processing with 0-100% progress, completed with chunk count, embedding details, and metadata, or error with message — plus a Process action and the current upload history.

**Boundary rationale**: This feature is the presentation and client-state layer only, intentionally built against mock data first per PRD.md L29; real upload behavior is wired in F007 and real processing in F014.

**Estimated specify input**:

> Build the Upload and Processing page UI using a mock data layer, showing the current session's document list and a multi-file upload control. Each document card must represent the full lifecycle: uploaded, queued, processing with 0-100% progress, completed with chunk count, embedding details, and document metadata, or error with the error message, plus a Process action. Acceptance: multiple cards coexist with independent states from mock fixtures, all status variants are demonstrable, and the page is ready for backend wiring in later features.

---

### F003: Document History UI

**Source sections**: PRD.md §How I have thought (L11, L14), §Requirements (L29)
**Priority**: must-have
**Complexity**: small
**Dependencies**: F000, F001
**Status**: pending

**Summary**: Build the read-only History page UI with mock data, listing all successfully processed documents from day one with chunk count, metadata, processing timestamp, and a link to the original file, including loading, empty, and error states.

**Boundary rationale**: History is a separate user-facing read view with its own page and detail set (PRD.md L14); it is built mock-first here and connected to real data in F017.

**Estimated specify input**:

> Build the read-only Document History page using mock data, listing every successfully processed document from day one with its chunk count, metadata, processing timestamp, and a working link or button to open the original file. Include empty, loading, and error states and keep the visual language consistent with the app shell theme. Acceptance: successful documents appear with all PRD-required details (PRD.md L14) and failed or unprocessed documents are excluded.

---

### F004: Chat Interface UI

**Source sections**: PRD.md §How I have thought (L11, L15, L16), §Requirements (L29)
**Priority**: must-have
**Complexity**: medium
**Dependencies**: F000, F001
**Status**: pending

**Summary**: Build the Chat page UI with a mock streaming adapter: conversation transcript, message composer, token streaming display, stop-generation control, source/citation display, and a session list for creating and switching conversations, with visible conversation state surviving navigation.

**Boundary rationale**: Chat interaction design and session navigation are distinct from RAG backend logic and persistence; building the interface against mock streaming validates the UX before F020/F021.

**Estimated specify input**:

> Build the Chat page UI with a conversation view, message composer, streaming response rendering, stop-generation control, source/citation display, and a session list for creating and switching conversations. It should use a mock streaming adapter for now while retaining the active session in route or client state so returning to Chat restores the visible conversation, and navigating away during streaming must not freeze the app. Acceptance: the PRD.md L15-L16 chat behaviors are demonstrable without a live LLM.

---

### F005: Human Review Queue UI

**Source sections**: PRD.md §How I have thought (L20), §Requirements (L29)
**Priority**: must-have
**Complexity**: small
**Dependencies**: F000, F001
**Status**: pending

**Summary**: Build the Human Review page UI with mock data: a dedicated navigation destination listing documents flagged for human feedback (especially OCR-extracted PDFs), with document identity, flag reason, OCR confidence summary, timestamp, and a placeholder view/action area for future feedback submission.

**Boundary rationale**: PRD.md L20 explicitly requires a Human Review navigation and document list, while detailed feedback mechanics are deferred ("later on"); this feature delivers the navigation and list UI, and F018 adds the backend workflow.

**Estimated specify input**:

> Build the Human Review page UI using mock data as its own navigation destination. Show a list of documents flagged as needing human feedback (especially OCR-extracted PDFs) with document identity, flag reason, OCR confidence summary, timestamp, and a placeholder view/action area for future feedback submission. Acceptance: the page shows populated and empty states, distinguishes flagged documents clearly, and is reachable from the main navigation.

---

### F006: Database Schema & Persistence Layer

**Source sections**: PRD.md §How I have thought (L21), §Requirements (L29)
**Priority**: must-have
**Complexity**: medium
**Dependencies**: F000
**Status**: pending

**Summary**: Define and implement the PostgreSQL schema, migrations, and repository layer for documents, ingestion jobs and statuses, chunk metadata with source locators, chat sessions and messages (JSON/JSONB history), and human review items. Create this after the mock-data UIs per the PRD roadmap, using connection, pooling, and migration settings exclusively from the `postgres` config file.

**Boundary rationale**: The persistence schema is a coherent shared layer used by ingestion, history, chat, and review APIs; making it its own feature avoids each API independently inventing tables and lets it be validated against the mock UI contracts.

**Estimated specify input**:

> Design and implement the PostgreSQL persistence layer and migrations for the personal document vault: documents, ingestion jobs with status/progress/error details, chunk metadata with source locators, chat sessions and messages, and human review items. Store conversation history in a JSON/JSONB structure so complete sessions survive arbitrary gaps between visits, and include repository helpers, connection management driven entirely by the `postgres` config file (host, port, database, credentials, SSL, pooling, migration/test database URLs), and an isolated test-database strategy. Acceptance: migrations run cleanly from an empty database using config-file values, all fields required by the mock UI contracts exist, repository tests cover create/read/update flows, and changing database connection settings in the `postgres` config file redirects the entire persistence layer without code edits.

---

### F007: Document Upload, Validation & Storage API

**Source sections**: PRD.md §How I have thought (L9, L10, L12, L17, L21), §Requirements (L29)
**Priority**: must-have
**Complexity**: medium
**Dependencies**: F000, F002, F006
**Status**: pending

**Summary**: Implement the real upload API and connect it to the Upload page: accept single/multiple files, validate type and content for PDF, images (PNG/JPG/JPEG and common formats), Markdown, CSV, and Excel, enforce limits from the `ingestion` config file, store originals through the local storage abstraction configured by the `storage` config file, create an uploaded document record with metadata, and display validation errors on the card.

**Boundary rationale**: File intake, validation, and durable storage are a distinct boundary from extracting content; this feature ends at a safely stored document in `uploaded` status so extraction can be developed and tested independently.

**Estimated specify input**:

> Implement the document upload API and wire it to the Upload page: accept single and multiple files, validate extension and MIME/content signatures for PDF, images (PNG/JPG/JPEG and other common formats), Markdown, CSV, and Excel, and enforce size and type limits from the `ingestion` config file. Store original files via the local storage abstraction, which reads the active backend and local file path from the `storage` config file, create a document record with uploaded status and metadata in PostgreSQL, and return clear validation errors that appear on the document card. Acceptance: valid files appear as uploaded in the UI, invalid or unsupported files are rejected with actionable messages, changing the storage path in the `storage` config file redirects where new uploads are written, and no extraction or embedding is triggered yet.

---

### F008: Extraction Framework & Native PDF Extraction

**Source sections**: PRD.md §How I have thought (L9, L17, L18, L19)
**Priority**: must-have
**Complexity**: medium
**Dependencies**: F007
**Status**: pending

**Summary**: Implement a pluggable extraction framework that selects a strategy based on validated content type and returns a normalized document representation with page/section source locators. Deliver native text extraction for standard PDFs with handling for multi-page documents, empty/corrupt files, encrypted PDFs, and clear identification of image-only PDFs that require OCR.

**Boundary rationale**: The extractor contract and routing logic are shared by every format; native PDF extraction is the baseline strategy, while OCR and non-PDF extractors are separate features (F009, F010) and large-file optimization is F016.

**Estimated specify input**:

> Implement a pluggable content-extraction layer that selects a strategy from the validated file type and produces a normalized document representation with page/section source locators. Deliver native text extraction for standard PDFs, including multi-page documents, with clear handling of empty, corrupted, password-protected, or image-only files. Acceptance: text PDFs yield ordered page text with metadata, image-only PDFs are identified for OCR, and all failure modes return typed errors that can be surfaced on the document card.

---

### F009: OCR Extraction for Images & Scanned PDFs

**Source sections**: PRD.md §How I have thought (L10, L17, L19, L20)
**Priority**: must-have
**Complexity**: large
**Dependencies**: F008
**Status**: pending

**Summary**: Add OCR strategies for image files and scanned/image-only PDFs: detect which PDF pages need OCR, choose the OCR engine/library and language per the `ocr` config file, produce page-level text with confidence scores and source locators, and flag low-confidence pages/documents for human review using the threshold from the `ocr` config file.

**Boundary rationale**: OCR has different failure modes, dependencies, and quality metadata than native PDF extraction, so it is isolated as its own strategy; actual reviewer decisions are handled by F018.

**Estimated specify input**:

> Add OCR extraction for image files (PNG/JPG/JPEG and other common formats) and scanned or image-only PDFs, including detection of which pages need OCR and selection of the OCR engine/language (plus any OCR service connection) from the `ocr` config file. Produce page-level extracted text with confidence scores and source locators, and flag pages or documents below the confidence threshold defined in the `ocr` config file as needing human review. Acceptance: fixture images and scanned PDFs produce reviewable text with confidence metadata, flagged items are available to the Human Review feature, and changing OCR engine, threshold, or connection values in the `ocr` config file takes effect without code changes.

---

### F010: Markdown & Tabular Extractors

**Source sections**: PRD.md §How I have thought (L10, L17)
**Priority**: must-have
**Complexity**: medium
**Dependencies**: F008
**Status**: pending

**Summary**: Implement extractors for Markdown and tabular files (CSV, XLSX/XLS) that plug into the extraction framework: preserve Markdown heading hierarchy and section structure, and preserve spreadsheet sheet names, header rows, and row boundaries with source locators.

**Boundary rationale**: These structured formats share a non-PDF extraction path and require structure-preserving output for chunking, but differ enough from native PDF/OCR text that grouping them as a dedicated extractor feature keeps the extraction framework independently testable.

**Estimated specify input**:

> Implement extractors for Markdown and tabular files (CSV and Excel .xlsx/.xls) that plug into the extraction framework. Markdown extraction must preserve heading hierarchy and section structure; tabular extraction must preserve sheet names, header rows, and row boundaries with source locators so chunks can carry table context. Acceptance: sample Markdown and multi-sheet Excel/CSV files produce structured, traceable output, and malformed or empty files fail with clear typed errors.

---

### F011: Content-Aware Chunking Engine

**Source sections**: PRD.md §How I have thought (L9, L12, L17), §Requirements (L29, L30)
**Priority**: must-have
**Complexity**: medium
**Dependencies**: F008, F009, F010
**Status**: pending

**Summary**: Build the chunking engine that turns normalized extracted documents into embedding-ready chunks using content-appropriate strategies: structure-aware for text/Markdown, row/sheet-aware with header context for tabular data, and page-aware for OCR output. Chunk size, overlap, and strategy thresholds come from the `embedding` config file; every chunk carries document id, source locator, content type, and sequence metadata.

**Boundary rationale**: Chunking is a distinct transformation between extraction and embedding; separating it lets each strategy be tested for determinism, locator preservation, and content coverage before any model calls.

**Estimated specify input**:

> Build a content-aware chunking engine that turns normalized extracted documents into embedding-ready chunks using a strategy appropriate to the source: structure-aware chunks for text/Markdown, row/sheet-aware chunks with header context for tabular data, and page-aware chunks for OCR output. Chunk size, overlap, and strategy thresholds come from the `embedding` config file, and every chunk carries document id, source locator, content type, and sequence metadata. Acceptance: fixtures from PDF, OCR, Markdown, and CSV/Excel produce deterministic chunks with preserved locators and no lost content.

---

### F012: Embedding Generation via LM Studio

**Source sections**: PRD.md §How I have thought (L9, L21, L30)
**Priority**: must-have
**Complexity**: medium
**Dependencies**: F011
**Status**: pending

**Summary**: Implement the embedding service using the LM Studio endpoint, optional API key, model, and batch settings from the `embedding` config file: send chunk text in configurable batches with timeout and retry handling, validate returned vector dimensions, and record the embedding model identifier and vector dimension per chunk.

**Boundary rationale**: The embedding provider integration is separate from vector storage (F013) and pipeline orchestration (F014), so it can be tested with mocked and live LM Studio endpoints independently.

**Estimated specify input**:

> Implement an embedding service that sends chunk text to the LM Studio-hosted embedding model in batches sized by the `embedding` config file, with timeout, retry, and error handling. Read the embedding endpoint, optional API key, model name, and batch size from the `embedding` config file, validate returned vector dimensions, and record the embedding model identifier and dimension with each chunk's embedding result. Acceptance: mocked and live smoke tests confirm batched embeddings map back to the correct chunk ids, partial failures are reported without corrupting completed results, no embedding parameters are hard-coded, and changing embedding endpoint, model, or batch settings in the `embedding` config file takes effect without code edits.

---

### F013: Qdrant Vector Indexing

**Source sections**: PRD.md §How I have thought (L9, L21)
**Priority**: must-have
**Complexity**: medium
**Dependencies**: F012
**Status**: pending

**Summary**: Implement the Qdrant indexing layer using connection, API key, timeout, and collection settings from the `qdrant` config file and the embedding dimension from the `embedding` config file: manage the collection, define payload fields (document id, chunk id, text, source locators, content type, metadata), support batched upserts plus idempotent replacement/deletion per document, and verify point counts against chunks.

**Boundary rationale**: Vector-store persistence and payload design are a separate responsibility from generating embeddings and from orchestrating the pipeline, allowing indexing to be verified without re-running extraction or embedding.

**Estimated specify input**:

> Implement the Qdrant vector indexing layer using the URL/host, API key, timeouts, and collection name from the `qdrant` config file and the embedding dimension from the `embedding` config file. Create and manage the collection, define payload fields for document id, chunk id, text, source locators, content type, and document metadata, and support batched upserts plus idempotent replacement or deletion per document. Include verification that indexed point counts match chunk counts and surface clear errors on dimension or connectivity failures. Acceptance: a processed document's chunks are searchable by vector similarity with full citation metadata, re-ingesting a document does not create duplicate points, and changing Qdrant connection details or collection name in the `qdrant` config file redirects indexing without code edits.

---

### F014: Ingestion Pipeline Orchestration & Progress API

**Source sections**: PRD.md §How I have thought (L9, L12, L13, L17), §Requirements (L29)
**Priority**: must-have
**Complexity**: large
**Dependencies**: F002, F007, F011, F012, F013
**Status**: pending

**Summary**: Implement the end-to-end processing pipeline and API behind the Process action: run extraction, chunking, embedding, and indexing while persisting job/document state and stage-level progress (0-100%) through `uploaded`, `processing`, `completed`, and `error`; expose progress via polling/SSE; record chunk count, embedding details, and metadata on success and the error message on failure; wire the Upload page cards to real data.

**Boundary rationale**: Orchestration owns the transitions and failure semantics across stages that are each implemented and tested separately; queue scheduling and concurrency policy are deliberately left to F015.

**Estimated specify input**:

> Implement the ingestion pipeline orchestration and API that connects upload to extraction, chunking, embedding, and Qdrant indexing, updating persisted document and job status through uploaded, processing (with stage and 0-100% progress), completed, or error. Expose progress to the Upload page cards via polling or SSE and record chunk count, embedding details, and document metadata on completion, including the error message on failure. Acceptance: clicking Process on an uploaded document drives a real end-to-end run in the UI, statuses and progress update accurately, and every failure path leaves a clear persisted error rather than a stuck job.

---

### F015: Sequential Background Worker Queue

**Source sections**: PRD.md §How I have thought (L13, L16)
**Priority**: must-have
**Complexity**: medium
**Dependencies**: F014
**Status**: pending

**Summary**: Add a background processing queue that runs one document at a time in FIFO order while uploads and navigation remain unrestricted. Queued documents show a `queued` state; failures and slow jobs are isolated; processing continues across page navigation/reload; interrupted jobs are recovered on restart according to a documented policy.

**Boundary rationale**: Scheduling and concurrency policy are distinct from pipeline execution; isolating the queue lets job isolation, ordering, and restart recovery be tested without touching the stage implementations.

**Estimated specify input**:

> Add a background processing queue for document ingestion that processes one document at a time in FIFO order while still allowing new uploads and free navigation at any time. Documents must be isolated so a failure or slow job never corrupts or blocks others beyond queue order; queued jobs show the queued state, and interrupted jobs are recovered on restart according to a documented policy. Acceptance: uploading three documents processes them sequentially with independent progress and error states, and leaving or reloading the Upload page does not stop processing.

---

### F016: Large PDF Processing Optimization

**Source sections**: PRD.md §How I have thought (L18)
**Priority**: should-have
**Complexity**: medium
**Dependencies**: F008, F011, F012, F014
**Status**: pending

**Summary**: Optimize large PDF (up to and beyond 1000 pages) processing so pages are not processed one-by-one across the full pipeline: batch/parallelize page extraction and pipeline chunking/embedding with concurrency and batch sizes from the `ingestion` config file, preserving identical outputs and accurate progress. Provide a repeatable benchmark on a synthetic large PDF.

**Boundary rationale**: Optimization is applied to an already-correct pipeline, so it is a separate performance feature after F008/F011/F012/F014; it should not change extraction or chunk semantics and is therefore should-have rather than blocking the core flow.

**Estimated specify input**:

> Optimize processing of large PDFs (up to and beyond 1000 pages) so pages are not processed one-by-one end to end: batch and parallelize page extraction and pipeline chunking and embedding with configurable concurrency while preserving the same outputs and progress reporting. Provide a repeatable benchmark using a synthetic large PDF and document before/after throughput and memory usage. Acceptance: a 1000-page native-text PDF completes substantially faster than the baseline with accurate progress and no lost pages, and the `ingestion` config file controls concurrency and batch sizes.

---

### F017: Document History API & UI Wiring

**Source sections**: PRD.md §How I have thought (L11, L14, L21)
**Priority**: must-have
**Complexity**: small
**Dependencies**: F003, F006, F007, F014
**Status**: pending

**Summary**: Implement the read API for successfully processed documents and wire the History page to it: return chunk count, metadata, processing timestamp, embedding details, and a safe original-file download/open link; list from day one in most-recent-first order with pagination; exclude failed/in-progress documents; handle loading/empty/error states in the UI.

**Boundary rationale**: History is a read model over processed documents plus original-file access, separate from the ingestion logic that produces them and from the mock UI built in F003.

**Estimated specify input**:

> Implement the read API for successfully processed documents and wire the History page to it, returning each document's chunk count, metadata, processing timestamp, embedding details, and a safe link to download or open the original stored file. Only successfully processed documents belong in history, ordered most recent first with pagination if needed, and the UI must handle loading, empty, and error states. Acceptance: completed documents from the pipeline appear automatically in History with working original-file links, while failed or in-progress documents do not.

---

### F018: Human Review Workflow

**Source sections**: PRD.md §How I have thought (L20)
**Priority**: should-have
**Complexity**: medium
**Dependencies**: F005, F006, F009, F014
**Status**: pending

**Summary**: Implement the backend and UI wiring for Human Review: list OCR/low-confidence flagged documents, show extracted text with confidence and the original file, and let a reviewer approve, correct, or reject extraction with feedback persisted to PostgreSQL. Corrected content can be re-chunked/re-indexed per the final review policy.

**Boundary rationale**: Human-in-the-loop feedback is separate from OCR extraction and from automated ingestion; PRD.md L20 explicitly defers the feedback implementation details, so this feature is should-have and requires clarification before planning.

**Estimated specify input**:

> Implement the backend and UI wiring for Human Review: expose documents flagged by OCR or low confidence, show the extracted text with confidence and the original file, and let the reviewer approve, correct, or reject the extraction with feedback persisted to PostgreSQL. Corrected content should be eligible for re-chunking and re-indexing under a documented policy, and unresolved details from PRD.md L20 must be clarified before planning. Acceptance: flagged OCR documents appear in the review queue, review decisions are stored, and the resulting document/review status is visible.

---

### F019: Hybrid Retrieval (Semantic + Keyword)

**Source sections**: PRD.md §How I have thought (L9, L15, L22)
**Priority**: must-have
**Complexity**: large
**Dependencies**: F006, F013
**Status**: pending

**Summary**: Build the hybrid retrieval service that combines semantic similarity search over Qdrant with keyword search over indexed document chunks, fuses results into one ranked list with configurable weights, top-k, and fusion settings, normalizes queries, and returns ranked chunks with citation metadata. It feeds both chat and evaluation.

**Boundary rationale**: Retrieval quality is a distinct subsystem from LLM answer generation (F021) and from the evaluation dashboard (F022); isolating it allows deterministic testing of semantic, keyword, and fused ranking.

**Estimated specify input**:

> Build the hybrid retrieval service that combines semantic similarity search over Qdrant with keyword search over indexed document chunks, fusing results into a single ranked list with weights, top-k, and score-fusion parameters from the `embedding` config file. Normalize the user query, preserve chunk source metadata for citations, and return deterministic, testable results for each retrieval mode and their combination. Acceptance: queries matching exact terms and queries requiring semantic matching both surface relevant chunks, fusion is testable with fixtures, and retrieval quality can be measured with Precision@k and Recall@k.

---

### F020: Chat Session Persistence API

**Source sections**: PRD.md §How I have thought (L15, L21)
**Priority**: must-have
**Complexity**: small
**Dependencies**: F004, F006
**Status**: pending

**Summary**: Implement chat session persistence and its API: create, list, rename, and load conversations, storing the full ordered message history in a JSON/JSONB structure in PostgreSQL so sessions survive restarts and long gaps between visits. Wire the Chat page session sidebar to these endpoints.

**Boundary rationale**: Session lifecycle and history recovery are independent of RAG response generation; separating them allows persistence to be tested before any LLM is involved and lets F021 focus on retrieval-augmented streaming.

**Estimated specify input**:

> Implement chat session persistence and API: create, list, rename, and load conversations, storing the full ordered message history in a JSON/JSONB structure in PostgreSQL so sessions survive restarts and long gaps between visits. Wire the Chat page session sidebar to these endpoints, including selecting a session and restoring its messages. Acceptance: a conversation created in one visit can be reopened later with identical ordering and content, and session operations are covered by tests.

---

### F021: RAG Chat Backend & Streaming

**Source sections**: PRD.md §How I have thought (L9, L15, L16, L21, L30)
**Priority**: must-have
**Complexity**: large
**Dependencies**: F004, F012, F019, F020
**Status**: pending

**Summary**: Implement the RAG chat API and wire it to the Chat UI: normalize the user query, embed it via LM Studio, retrieve context with hybrid search, assemble a token-bounded prompt with citations, stream the LM Studio chat completion response token by token, honor stop requests, persist both messages to the active session, and handle no-context/model-error paths. LLM parameters come from the `llm` config file, and retrieval parameters come from the `embedding` config file.

**Boundary rationale**: RAG answer generation is the composition layer over retrieval (F019), embeddings (F012), session storage (F020), and chat UI (F004); keeping it separate from retrieval enables independent evaluation and deterministic retrieval tests.

**Estimated specify input**:

> Implement the RAG chat API and wire it to the Chat UI: take the user's message, normalize it, generate a query embedding via LM Studio, retrieve context with hybrid search, assemble a bounded prompt with source citations, and stream the LM Studio chat completion response token by token while saving both messages to the session. Handle missing context, model errors, and user stop requests gracefully, with model name, temperature, max tokens, and prompt limits coming from the `llm` config file and top-k/retrieval limits coming from the `embedding` config file. Acceptance: chat answers cite retrieved vault documents, stream smoothly without blocking navigation, restore correctly with saved sessions, and tests cover the no-results and error paths.

---

### F022: RAG Evaluation Module & Dashboard

**Source sections**: PRD.md §How I have thought (L23), §Requirements (L29)
**Priority**: must-have
**Complexity**: large
**Dependencies**: F001, F019, F021
**Status**: pending

**Summary**: Build a RAG evaluation module and dashboard: a versioned evaluation query set (queries with expected documents/answers), retrieval metrics including Precision@k, Recall@k, and MRR, answer/citation quality checks, persisted evaluation runs, and a dashboard page to trigger runs and compare hybrid vs. single-mode retrieval and answer-quality results.

**Boundary rationale**: Measurement and reporting are separate from runtime retrieval and chat; a dedicated module keeps evaluation datasets and metrics reproducible without modifying production query behavior, and the dashboard is a separate consumer page in the app shell.

**Estimated specify input**:

> Build a RAG evaluation module and dashboard that runs a versioned evaluation query set against the vault, computes retrieval and answer-quality metrics including Precision@k, Recall@k, MRR, and citation/faithfulness checks, and stores each run's results for comparison. Provide a dashboard page in the app shell to trigger evaluations and view metric summaries, per-query breakdowns, and comparisons between hybrid and single-mode retrieval. Acceptance: at least one seeded evaluation run produces visible metrics, and the dashboard clearly separates retrieval quality from answer quality.

---

### F023: Cloud Storage Backend

**Source sections**: PRD.md §How I have thought (L21)
**Priority**: could-have
**Complexity**: medium
**Dependencies**: F000, F007
**Status**: pending

**Summary**: Add an optional cloud file-storage backend behind the existing storage abstraction, selected through the `storage` config file and configured by its own dedicated module config file in the shared config directory (for example `s3` or `google_drive`), with the same upload, retrieval, deletion, and original-file link behavior as local storage, plus a migration path for existing local files.

**Boundary rationale**: PRD.md L21 explicitly defers cloud storage until the foundation and initial features work; implementing it as a pluggable backend keeps local storage as the default and avoids affecting document APIs.

**Estimated specify input**:

> Add an optional cloud file-storage backend behind the existing storage abstraction: the active backend is selected in the `storage` config file, while that backend's credentials, API key, bucket or folder, and endpoint settings live in its own dedicated config file in the shared config directory (for example `s3` or `google_drive`, added as a new file when the integration is introduced). Keep the same upload, retrieval, deletion, and original-file link behavior as local storage, and include a documented migration path for existing local files plus clear failure handling when the cloud provider is unavailable. Acceptance: switching the active backend in the `storage` config file or changing credentials/bucket/path in the relevant backend's config file changes the whole storage layer without code edits or touching other module configs, and local storage remains the default.
