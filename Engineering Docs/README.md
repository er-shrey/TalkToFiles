# TalkToFiles · Engineering Docs

Design documentation for **TalkToFiles**: drop files into a folder (PDFs, slide decks, Office documents, scanned paper, images, audio and video) and ask questions about them, with answers that cite the exact file and page, slide or timestamp. Local models by default, swappable for any other.

## Reading order

| # | Document | What it covers |
|---|---|---|
| 01 | [Product Requirements](01-product-requirements.md) | Problem, goals, users, requirements (P0/P1/P2), success metrics, risks |
| 02 | [Product and UX Design](02-ux-design.md) | Screens, answer states, error catalog, first run |
| 03 | [System Architecture (HLD)](03-architecture.md) | Components, processes, key flows, repo layout, tech stack |
| 04 | [LLD: Ingestion](04-lld-ingestion.md) | Watcher, job queue, per-page classification, OCR escalation ladder, media, chunking |
| 05 | [LLD: Retrieval and Answering](05-lld-retrieval-and-answering.md) | Query rewrite, hybrid search, rerank, prompt, citation validation, streaming |
| 06 | [LLD: Data Model and Storage](06-lld-data-model.md) | Data folder, SQLite schema, LanceDB schema, consistency rules |
| 07 | [LLD: HTTP API](07-lld-api.md) | Endpoints, SSE events, errors, security |
| 08 | [LLD: Model Providers](08-lld-model-providers.md) | Provider interfaces and adapters, config, local-only mode, hardware profiles |
| 09 | [LLD: Install, Start and Doctor](09-lld-install-and-setup.md) | Install scripts for macOS, Linux and Windows; start; health checks |
| 10 | [Testing and Evaluation](10-testing-and-evaluation.md) | Test layers, fixtures, golden set, quality gates |
| 11 | [Roadmap](11-roadmap.md) | Milestones M0–M6 and open decisions |
| — | [Architecture Decision Records](adr/README.md) | Why the main choices were made |

## At a glance

```
Folder ──► watcher ──► job queue ──► worker: classify pages → text layer / OCR / vision model / speech-to-text
                                             → chunk → embed → LanceDB (+ SQLite bookkeeping)

Question ──► rewrite with chat history ──► vector + keyword search ──► rerank ──► LLM ──► answer with [1][2] citations
```

| Concern | Choice |
|---|---|
| Approach | Retrieval-augmented generation (no fine-tuning) |
| Backend | Python 3.12 (uv), FastAPI, Typer CLI |
| Parsing | Docling + PyMuPDF |
| OCR | Apple Vision (macOS) / RapidOCR, Tesseract optional; vision model for hard pages |
| Media | ffmpeg + faster-whisper |
| Models | Ollama by default; any OpenAI-compatible endpoint or Anthropic; chat, vision and embeddings configured separately |
| Search | bge-m3 embeddings, LanceDB vector + full-text, bge-reranker-v2-m3 |
| Storage | SQLite + LanceDB, embedded in one data folder |
| UI | React + TypeScript + Vite, pdf.js |
| Install | Native scripts: `install.sh` (macOS/Linux), `install.bat` + `install.ps1` (Windows) |
| Later | Tauri desktop bundle for non-technical users |

## Conventions

- Diagrams are Mermaid, rendered by GitHub.
- Requirement IDs (`ING-4`, `ASK-2`, …) are referenced from LLDs and tests.
- Numeric thresholds are starting values, tuned with the evaluation set ([10](10-testing-and-evaluation.md)).
- A decision that changes the design gets a new ADR; the affected documents are updated in the same change.

## Glossary

| Term | Meaning |
|---|---|
| RAG | Retrieval-augmented generation: find relevant passages, then have a model answer from them |
| Chunk | A passage of ~512 tokens with its location (file, page, region or time range) |
| Embedding | A vector representing a chunk's meaning, used for semantic search |
| Hybrid search | Vector search and keyword (BM25) search combined |
| Reranker | A model that scores how well each passage answers the question, to reorder search results |
| OCR | Optical character recognition: reading text from images |
| Vision model (VLM) | A language model that can read images; used for hard pages and captions |
| Page class | How a PDF page is read: text, mixed, scanned, broken text layer, OCR layer, blank |
| Profile | Model set chosen by RAM: lite, standard, full |
