# 03 · System Architecture (HLD)

| | |
|---|---|
| Status | Draft v0.1 |
| Related | [ADRs](adr/), LLDs [04](04-lld-ingestion.md)–[09](09-lld-install-and-setup.md) |

## 1. Overview

TalkToFiles is a local **retrieval-augmented generation (RAG)** application. It has two pipelines that share one store:

- **Ingestion** turns files into searchable chunks: parse, OCR, caption, transcribe, chunk, embed, store.
- **Answering** turns a question into a cited answer: rewrite, search, rerank, prompt, generate, validate.

No model is trained on the user's data ([ADR-0001](adr/0001-rag-not-fine-tuning.md)).

```mermaid
flowchart LR
    subgraph User
        F[(Watched folder)]
        B[Browser UI]
    end

    subgraph App["TalkToFiles (Python, one machine)"]
        W[Watcher + re-scan]
        Q[(Job queue<br/>SQLite)]
        WK[Ingestion worker]
        API[FastAPI server]
        RET[Retrieval + answering]
    end

    subgraph Stores["Data folder"]
        S[(SQLite<br/>files, pages, jobs,<br/>chats, settings)]
        L[(LanceDB<br/>chunks + vectors<br/>+ full-text index)]
        A[(Artifacts<br/>page images, transcripts)]
    end

    subgraph Models["Model providers (swappable)"]
        CH[Chat LLM]
        VI[Vision model]
        EM[Embedding model]
        RR[Reranker<br/>in-process]
        OCR[OCR engines<br/>in-process]
        ASR[Speech-to-text<br/>in-process]
    end

    F --> W --> Q --> WK
    WK --> OCR & VI & ASR & EM
    WK --> S & L & A
    B <-->|HTTP + SSE| API
    API --> RET
    RET --> EM & RR & CH
    RET --> L & S
    API --> S & A
```

## 2. Components

| Component | Responsibility | Technology |
|---|---|---|
| **Watcher** | Detects created, changed, moved and deleted files; also re-scans every 60 s to catch missed events; debounces files that are still being written | `watchdog` |
| **Job queue** | Durable queue of ingestion jobs with priority, retries and state; survives restarts | SQLite table (`jobs`) |
| **Ingestion worker** | Runs jobs: classify pages, parse, OCR, caption, transcribe, chunk, embed, write | Python process; Docling, PyMuPDF, RapidOCR / ocrmac, faster-whisper |
| **API server** | REST and streaming endpoints for the UI; serves the built web UI and registered source files | FastAPI + Uvicorn on `127.0.0.1` |
| **Retrieval and answering** | Query rewrite, hybrid search, rerank, prompt building, streaming generation, citation validation | Python module inside the API process |
| **Model providers** | One interface per role (chat, vision, embeddings); adapters for Ollama, OpenAI-compatible and Anthropic endpoints | `httpx`; see [08](08-lld-model-providers.md) |
| **Reranker** | Scores question–passage pairs | `bge-reranker-v2-m3` via sentence-transformers, in-process |
| **Stores** | Bookkeeping (SQLite), search index (LanceDB), derived artifacts (files on disk) | [06](06-lld-data-model.md) |
| **Web UI** | Chat, source viewer, library, settings | React + TypeScript + Vite; pdf.js for PDF rendering |
| **CLI** | `talktofiles serve | worker | ask | reindex | doctor | eval` | Typer |

### Process model (developer version)

`start` runs `talktofiles serve`, which launches two OS processes:

1. **API process:** FastAPI, retrieval and answering, and the watcher thread. The watcher only enqueues jobs, so it is cheap.
2. **Worker process:** consumes the job queue. It is a separate process so that heavy parsing, OCR or a native-library crash can't take down the API, and so it can be restarted on its own.

Both open the same SQLite database in WAL mode. Only the worker writes to LanceDB; the API only reads it.

## 3. Key flows

### 3.1 A file is added

```mermaid
sequenceDiagram
    participant FS as Folder
    participant W as Watcher
    participant Q as Jobs (SQLite)
    participant K as Worker
    participant M as Models
    participant L as LanceDB

    FS->>W: created / modified event (or re-scan finds it)
    W->>W: debounce until size and mtime are stable (2 s)
    W->>Q: upsert file row (status=queued), enqueue ingest job
    K->>Q: claim next job (priority, oldest first)
    K->>K: hash file → unchanged? mark done and stop
    K->>K: classify pages (text / scanned / mixed / broken)
    K->>M: OCR, vision captions, transcription as needed
    K->>K: build document → chunk
    K->>M: embed chunks (batched)
    K->>L: delete old chunks of file, insert new chunks
    K->>Q: file status=ready, page records, job done
```

### 3.2 A question is asked

```mermaid
sequenceDiagram
    participant U as UI
    participant A as API
    participant C as Chat LLM
    participant E as Embeddings
    participant L as LanceDB
    participant R as Reranker

    U->>A: POST /chat {conversation_id, message}
    A->>C: rewrite follow-up into standalone question (if history)
    A->>E: embed question
    A->>L: vector search (top 40) + full-text search (top 40)
    A->>A: fuse with reciprocal rank fusion
    A->>R: rerank top 30 → keep best 8 above threshold
    alt nothing above threshold
        A-->>U: "not found" + closest matches
    else sources found
        A->>C: prompt with numbered sources + history
        C-->>A: streamed tokens
        A-->>U: SSE tokens
        A->>A: validate citations, map to sources
        A-->>U: SSE sources + final message
    end
    A->>A: store message, citations
```

## 4. Repository layout (planned)

```
TalkToFiles/
├── Engineering Docs/          # this documentation
├── backend/
│   ├── pyproject.toml         # managed by uv
│   ├── talktofiles/
│   │   ├── cli.py             # Typer entry point
│   │   ├── config.py          # settings: env + talktofiles.toml
│   │   ├── db/                # SQLite access + migrations
│   │   ├── index/             # LanceDB access
│   │   ├── watch/             # watcher + re-scan
│   │   ├── jobs/              # queue, worker loop
│   │   ├── ingest/
│   │   │   ├── classify.py    # per-page text/scanned/mixed detection
│   │   │   ├── parsers/       # pdf, office, image, text, media
│   │   │   ├── ocr/           # engine adapters + escalation ladder
│   │   │   ├── vision.py      # captions + page transcription
│   │   │   ├── media.py       # ffmpeg + whisper
│   │   │   └── chunking.py
│   │   ├── retrieval/         # rewrite, hybrid search, rerank, prompt, citations
│   │   ├── providers/         # chat / vision / embedding adapters
│   │   └── api/               # FastAPI routers, SSE
│   └── tests/
├── frontend/                  # React + Vite app
├── eval/                      # golden question sets + fixtures generator
├── scripts/                   # install.sh, install.ps1, install.bat, start.*, doctor.*
├── talktofiles.example.toml
└── README.md
```

Runtime data lives outside the repository by default (see [06](06-lld-data-model.md)), so a `git clean` never deletes a user's index.

## 5. Cross-cutting concerns

| Concern | Approach |
|---|---|
| **Configuration** | `talktofiles.toml` in the data folder, with environment variables (`TTF_*`) overriding it. Secrets only from env or the OS keychain |
| **Logging** | Structured JSON lines to `<data>/logs/`, rotated daily and kept 7 days. File paths are logged at INFO; file content and questions only at DEBUG |
| **Errors** | Ingestion errors map to the stable codes in [02 §4](02-ux-design.md#4-plain-language-error-catalog). Retries for transient errors (model timeouts) with backoff, at most 3 |
| **Concurrency** | One worker process. Inside it, a pool for CPU-bound page work (OCR); model calls are batched. Configurable `worker.concurrency` |
| **Resource limits** | Max file size, max pages per file, and a vision-model page budget per file to prevent one huge scan from blocking the queue |
| **Versioning** | Each file records `parser_version` and `embed_model`. Bumping either marks affected files for re-index |
| **Security** | Loopback only, no CORS beyond the UI origin, file serving by file ID only, no shell-outs with user-controlled strings, API keys never stored in SQLite |
| **Privacy** | `privacy.local_only = true` by default: providers must resolve to a loopback or private-network host. No telemetry |
| **Portability** | Pure-Python plus wheels for all three OSes. Optional platform extras (`ocrmac` on macOS) are detected at runtime |

## 6. Technology choices (summary)

| Concern | Choice | Decision record |
|---|---|---|
| Approach | RAG, no fine-tuning | [ADR-0001](adr/0001-rag-not-fine-tuning.md) |
| Models | Local by default, any OpenAI-compatible or Anthropic endpoint | [ADR-0002](adr/0002-swappable-model-providers.md) |
| Installation | Native install scripts, no Docker | [ADR-0003](adr/0003-native-install-scripts.md) |
| Storage | SQLite + LanceDB, embedded | [ADR-0004](adr/0004-embedded-storage.md) |
| Document reading | Docling + per-page OCR escalation | [ADR-0005](adr/0005-document-parsing-and-ocr.md) |
| App shape | Python backend + React web UI now; desktop bundle later | [ADR-0006](adr/0006-web-ui-now-desktop-later.md) |

| Library | Used for |
|---|---|
| Python 3.12, `uv` | Runtime and dependency management |
| FastAPI, Uvicorn, sse-starlette | API and streaming |
| Typer | CLI |
| Docling | Layout-aware parsing of PDF, DOCX, PPTX, XLSX, HTML, images; tables; chunking |
| PyMuPDF | Page classification, rendering page images, text-layer checks |
| RapidOCR (ONNX) | Default cross-platform OCR |
| ocrmac | Apple Vision OCR on macOS (optional, preferred there) |
| Tesseract | Optional fallback OCR |
| faster-whisper, ffmpeg | Audio and video transcription |
| LanceDB | Vector + full-text index |
| SQLite (stdlib `sqlite3`) | Bookkeeping |
| sentence-transformers | Reranker |
| watchdog | File-system events |
| httpx | Model provider calls |
| React, Vite, TypeScript, pdf.js | Web UI |
| pytest, ruff, mypy | Quality tooling |
