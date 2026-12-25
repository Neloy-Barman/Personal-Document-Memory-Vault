<!--
Sync Impact Report
==================
Version change: uninitialized template -> 1.0.0 (initial ratification)
Modified principles: none (all principles newly established)
Added sections:
  - Core Principles (I-VI)
  - Technology & Architecture Constraints
  - Development Workflow, Quality Gates & Branch Governance
  - Governance
Removed sections: none
Follow-up TODOs: none
-->

# Personal Document Memory Vault Constitution

## Core Principles

### I. Spec-Driven Incremental Delivery (NON-NEGOTIABLE)

Every feature MUST originate from the approved feature map and MUST be specified, planned,
tasked, implemented, validated, and reviewed as a small, independently testable increment.
Delivery MUST proceed incrementally: validate the frontend with mock data first, then add
persistence and database tables, then connect APIs, and optimize only after correct behavior
is verified. Scope changes MUST be reflected in the PRD and feature map rather than
implemented ad hoc, and a feature's status MUST be updated as its artifacts are created.

Rationale: small, traceable increments keep work reviewable, reduce integration risk, and
allow the developer to validate each step before building the next one.

### II. Module-Scoped Configuration as Single Source of Truth

All tunable behavior parameters and connection/runtime settings MUST live in a shared
configuration directory, with one dedicated file per module (for example `postgres`, `qdrant`,
`llm`, `embedding`, `ocr`, `ingestion`, and `storage`). Each module MUST read settings only
from its own file, with optional environment-variable overrides declared alongside that file;
modules MUST NOT read another module's configuration, hard-code connection details, or scatter
environment variables across the codebase. Changing a value in the owning module file MUST
propagate to every consumer without code edits, and a new integration (such as S3 or Google
Drive) MUST add its own configuration file in the same directory. The configuration loader
MUST validate required keys at startup and fail with an error naming the affected module file,
and all configurable parameters and their locations MUST be documented in the developer
guideline.

Rationale: one authoritative file per module lets the developer change a model parameter,
connection URL, API key, or storage path in exactly one place and have the whole system follow.

### III. Functional Correctness & Validation Testing

Every feature MUST include automated functional tests that verify its behavior against its
acceptance criteria, with test effort focused on functional correctness rather than stylistic
nitpicking. Every feature MUST also provide validation test cases in the developer guideline
so the developer can test, review, and finalize the implementation. A feature MUST NOT be
declared complete until automated tests pass, validation cases are documented and verified,
and the developer has reviewed the result. Regression tests MUST be added when fixing defects.

Rationale: functional tests and explicit validation steps make each increment objectively
verifiable before it is merged or used as the foundation for later features.

### IV. Minimal, Consistent & Responsive User Experience

The user interface MUST remain minimal and standard rather than over-engineered. All colors,
typography, spacing, and components MUST use the project's shared theme tokens (primary,
secondary, neutral, and semantic colors); arbitrary per-screen colors are prohibited. All
pages MUST be independently navigable at all times, including while document ingestion is
processing or a chat response is streaming, and switching pages MUST NOT cancel or lose
background work. Processing cards and chat views MUST surface clear status, progress
percentage, completion details, or error messages as applicable.

Rationale: a consistent, responsive interface keeps the application usable during long-running
work and prevents ad hoc UI decisions from fragmenting the experience.

### V. Reliable, Traceable Data Processing

Documents, ingestion jobs, chunk metadata, chat sessions, evaluation runs, and human review
decisions MUST be persisted durably in PostgreSQL; embeddings and vectors MUST be stored in
Qdrant; original files MUST be accessed through the storage abstraction. Document processing
MUST be isolated per document and queued sequentially when worker capacity is limited, so a
failure or slow job does not corrupt or block other documents beyond queue order. Every job
MUST persist its state, progress, chunk count, embedding details, document metadata, and
error message; successful processing history MUST be retained from day one with links to
original files. Chat sessions MUST preserve full conversation history so sessions can be
resumed after restarts or long gaps. OCR-derived content below the configured confidence
threshold MUST be flagged for human review, and review feedback and decisions MUST be stored.

Rationale: users must be able to trust that their documents, processing state, and
conversation history are never silently lost, and that uncertain OCR output receives human
oversight before it influences retrieval.

### VI. Branch-Governed Development Workflow (NON-NEGOTIABLE)

Every feature's specification, planning, task breakdown, and implementation MUST happen on a
fresh dedicated feature branch created for that feature. The `specification` branch MUST be
used only for project-level specification artifacts: `PRD.md`, this constitution, the feature
map, and similar shared documents; feature-specific spec, plan, and task artifacts MUST NOT
be placed there. Work MUST NOT begin on a new feature from a branch used for a previous
feature or from any other incorrect branch without explicit permission to create or switch to
a new branch. The workflow MUST enforce the branch, merge, and chat-session rules defined in
Section 3.

Rationale: strict branch separation prevents unrelated features from contaminating each
other and keeps specification changes auditable and conflict-free.

## Technology & Architecture Constraints

- The backend MUST use Python with FastAPI. The frontend MUST use an industry-standard web
  stack and remain minimal and consistent with Principle IV.
- PostgreSQL MUST be the durable relational store, and Qdrant MUST be the vector database.
  Dependencies that can be hosted in Docker MUST be run through Docker/Compose, including at
  minimum PostgreSQL and Qdrant.
- LLM and embedding models MUST be hosted through LM Studio and accessed through the `llm`
  and `embedding` module configurations; model names, temperatures, token limits, endpoints,
  API keys, and retrieval settings MUST NOT be hard-coded.
- File storage MUST use a pluggable storage abstraction. Local filesystem storage is the
  default; cloud backends such as S3 or Google Drive MAY be added later, each with its own
  configuration file in the shared config directory.
- The application MUST support PDF (native text and scanned/image-only PDFs requiring OCR),
  images (PNG, JPG, JPEG, and common image formats), Markdown, CSV, and Excel files.
  Validation and content-type detection MUST run before extraction, and extraction, chunking,
  and embedding strategies MUST be selected according to content type.
- The shared configuration directory MUST contain module-scoped files covering at least
  PostgreSQL, Qdrant, LLM, embedding/retrieval, OCR, ingestion, and storage settings, as
  required by Principle II. External services MUST be accessed through module boundaries so
  they can be tested with mocks.
- Document processing, retrieval, and evaluation MUST be observable: stage status, progress,
  errors, chunk counts, and embedding metadata MUST be recorded and retrievable through the
  API and relevant UI pages.

## Development Workflow, Quality Gates & Branch Governance

**Feature lifecycle**

1. Confirm the feature's entry and dependencies in `.specify/decompose/feature-map.md`, and
   update its status as specification, planning, and task artifacts are created.
2. Create a fresh dedicated feature branch before specifying, planning, or implementing the
   feature.
3. Produce the specification, implementation plan, and task list before writing code; keep
   all feature-specific artifacts and code on that feature branch.
4. Build in the required order: frontend behavior with dummy data first, then database
   persistence, then API integrations, then optimization after validation.
5. Deliver automated functional tests plus validation test cases; update the developer
   guideline, `CHANGELOG.md`, and `README.md` as part of the feature work.
6. After developer review and acceptance, finalize the feature and remind the developer to
   merge the feature branch into `main` before starting the next feature.

**Branch governance (mandatory)**

- Create a new feature branch before starting every feature's specification, planning, or
  implementation. Never reuse a previous feature branch for a new feature without explicit
  permission to create or switch to a new branch.
- Move to the `specification` branch only when modifying project-level artifacts: `PRD.md`,
  the constitution, the feature map, or similar shared specification documents. Ask for
  permission before moving to that branch.
- If the current branch is not the correct branch for the requested work, STOP and ask the
  developer for permission to create or switch branches before proceeding.
- When the developer asks to specify or implement a new feature, verify the branch state and
  ask permission to create or switch to the appropriate feature branch if needed.
- Remind the developer to merge a finalized feature into `main` before beginning the next
  feature, and remind the user to clear the chat session before moving on to feature
  implementation, planning, or task work.

**Quality gates**

- Automated functional tests and documented validation test cases MUST pass before a feature
  is finalized.
- Every feature MUST update the developer validation guideline, `CHANGELOG.md` (in
  non-technical language), and `README.md` before finalization.
- Complexity MUST be justified; prefer the simplest implementation that satisfies the
  specification and this constitution.
- No feature work may begin while branch governance requirements are unmet.

## Governance

This constitution supersedes conflicting local practices and informal instructions. The PRD
and feature map remain authoritative for product scope, but all implementation and workflow
decisions MUST comply with this constitution. Amendments require a written proposal, an
updated constitution file with a Sync Impact Report, a semantic version bump, and updated
`Last Amended` date; the temporary Sync Impact Report MUST be removed before committing the
amended constitution. Constitution changes MUST be performed on the `specification` branch
under the branch governance rules above.

Versioning follows semantic versioning for governance documents: MAJOR for backward
incompatible principle removals or redefinitions, MINOR for new principles or sections or
materially expanded guidance, and PATCH for clarifications or non-semantic wording fixes.
Every feature specification, plan, task list, implementation, and review MUST verify
compliance with this constitution; violations MUST be corrected or explicitly justified as
temporary complexity. All pull requests and reviews MUST check branch compliance, tests,
validation evidence, documentation updates, and configuration placement.

**Version**: 1.0.0 | **Ratified**: 2026-12-25 | **Last Amended**: 2026-12-25
