# 11 · Roadmap and Milestones

| | |
|---|---|
| Status | Draft v0.1 |
| Last updated | 2026-12-17 |

Milestones are ordered by what most affects answer quality first. Each one ends with the manual QA checklist in [10 §4](10-testing-and-evaluation.md#4-manual-qa-checklist-per-milestone) for the parts it touches.

| Milestone | Scope | Exit criteria |
|---|---|---|
| **M0 · Design** | This documentation | Docs reviewed and agreed |
| **M1 · Engine core** | Install, start and doctor scripts (macOS first, then Linux and Windows); data folder; SQLite + migrations; watcher + re-scan; job queue + worker; PDF pipeline with page classification and OCR (no vision yet); DOCX, PPTX, XLSX, HTML, text, images with OCR; chunking; embeddings; LanceDB; hybrid search + rerank; CLI `talktofiles ask` with citations; fixtures + unit and component tests | `ask` answers fixture questions with correct citations; scanned and mixed PDFs and image-only slides are searchable; install works on a clean Mac |
| **M2 · Chat UI** | FastAPI endpoints + SSE; React UI: chat, sources, PDF and image viewer with highlights, library, settings; conversation memory and query rewrite; not-found handling; citation validation; local/cloud badge; local-only enforcement; Linux and Windows scripts tested | End-to-end flow in the browser on all three OSes; eval gates for retrieval and citations met on text and scanned fixtures |
| **M3 · Vision and media** | Vision-model escalation for low-confidence pages, tables, handwriting; picture captions; audio and video transcription with timestamped citations; media player in the viewer; priority queue tuning | Scanned-coverage and chart-question cases pass; audio questions cite correct timestamps |
| **M4 · Quality** | Full eval harness and reports; threshold tuning; personal eval set support; performance work (batching, index build, memory); model profile tuning; error catalog complete | All v1 gates in [10 §3.2](10-testing-and-evaluation.md#32-metrics) met on the standard profile |
| **M5 · Beyond top-k** | Whole-corpus questions (map-reduce summaries over selected files); agentic multi-step retrieval; scope selection UI; conversation summaries; video keyframe captions; optional slide rendering via LibreOffice | Defined in an M5 PRD addendum |
| **M6 · Desktop bundle** | Tauri app with the Python backend as a sidecar, Ollama bundled or detected, first-run wizard, auto-update, code signing and notarization (macOS), signed Windows installer | A non-technical tester installs and gets a first answer without a terminal |

## Later ideas (not scheduled)

- More sources: email exports (MBOX), cloud drive sync folders, web bookmarks.
- Team edition: server deployment, PostgreSQL + pgvector, users and per-folder permissions.
- Fine-tuned style adapters (answer tone and format only), per [ADR-0001](adr/0001-rag-not-fine-tuning.md).

## Open decisions

| # | Decision | Needed by |
|---|---|---|
| D1 | Default "cloud" provider suggestion, if any | M2 |
| D2 | Whether multiple watched folders are searched together by default | M2 |
| D3 | License for the project | Before first public release |
| D4 | Mac-only first bundle, or macOS + Windows together | M6 |
