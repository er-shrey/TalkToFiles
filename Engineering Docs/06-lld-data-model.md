# 06 · LLD: Data Model and Storage

| | |
|---|---|
| Status | Draft v0.1 |
| Code | `backend/talktofiles/db/`, `index/` |
| Related | [ADR-0004](adr/0004-embedded-storage.md) |

## 1. Data folder

Everything the app creates lives in one folder, separate from the repository:

| OS | Default `TTF_DATA_DIR` |
|---|---|
| macOS | `~/Library/Application Support/TalkToFiles` |
| Linux | `$XDG_DATA_HOME/talktofiles` (`~/.local/share/talktofiles`) |
| Windows | `%LOCALAPPDATA%\TalkToFiles` |

```
<data>/
├── talktofiles.toml        # settings (no secrets)
├── inbox/                  # default watched folder (user files; never modified by the app)
├── db/talktofiles.sqlite3  # SQLite (WAL mode: -wal and -shm files alongside)
├── index/                  # LanceDB dataset(s)
├── artifacts/<file_id>/    # page images, transcripts, vision outputs (derived, can be rebuilt)
├── cache/models/           # reranker, OCR and whisper weights downloaded by libraries
└── logs/
```

- **Backup:** copy the folder while the app is stopped.
- **Reset index:** delete `index/`, `artifacts/`, and the index tables in SQLite; files are re-read automatically.
- The user's own files are read-only to the app, including files in `inbox/`.

## 2. SQLite schema

SQLite 3.35+ (for `RETURNING`), WAL mode, `foreign_keys = ON`, `busy_timeout = 5000`. Migrations are numbered SQL files in `db/migrations/`, applied at startup and recorded in `schema_migrations`.

```mermaid
erDiagram
    sources ||--o{ files : contains
    files ||--o{ pages : has
    files ||--o{ jobs : "processed by"
    conversations ||--o{ messages : has
    messages ||--o{ citations : cites
    files ||--o{ citations : "cited in"

    sources {
        text id PK
        text path
        int enabled
    }
    files {
        text id PK
        text source_id FK
        text rel_path
        text sha256
        text status
    }
    pages {
        text file_id FK
        int page_no
        text page_class
        text read_with
    }
    jobs {
        int id PK
        text file_id FK
        text kind
        text state
    }
    conversations {
        text id PK
        text title
    }
    messages {
        text id PK
        text conversation_id FK
        text role
        text content
    }
    citations {
        int id PK
        text message_id FK
        text file_id FK
        int label
    }
```

### 2.1 Tables

```sql
CREATE TABLE schema_migrations (
  version     INTEGER PRIMARY KEY,
  applied_at  TEXT NOT NULL
);

CREATE TABLE sources (                 -- watched folders
  id          TEXT PRIMARY KEY,        -- 's_' + ulid
  path        TEXT NOT NULL UNIQUE,    -- absolute, normalized
  enabled     INTEGER NOT NULL DEFAULT 1,
  created_at  TEXT NOT NULL
);

CREATE TABLE files (
  id              TEXT PRIMARY KEY,    -- 'f_' + ulid; stable across renames
  source_id       TEXT NOT NULL REFERENCES sources(id) ON DELETE CASCADE,
  rel_path        TEXT NOT NULL,       -- relative to source path, '/' separators
  name            TEXT NOT NULL,
  ext             TEXT NOT NULL,
  kind            TEXT,                -- pdf|docx|pptx|xlsx|html|image|audio|video|text
  mime            TEXT,
  size_bytes      INTEGER NOT NULL,
  mtime           REAL NOT NULL,
  sha256          TEXT,                -- set after hashing
  status          TEXT NOT NULL,       -- queued|processing|ready|failed|deleted
  stage           TEXT,                -- classifying|reading|ocr|vision|transcribing|embedding
  progress        REAL NOT NULL DEFAULT 0,
  error_code      TEXT,                -- see UX error catalog
  error_detail    TEXT,                -- technical detail for logs and the details view
  warnings_json   TEXT,                -- e.g. ["model_unavailable"]
  page_count      INTEGER,             -- pages, slides, sheets, or NULL
  duration_s      REAL,                -- media only
  chunk_count     INTEGER NOT NULL DEFAULT 0,
  parser_version  TEXT,
  embed_model     TEXT,
  first_seen_at   TEXT NOT NULL,
  indexed_at      TEXT,
  UNIQUE (source_id, rel_path)
);
CREATE INDEX files_status ON files(status);
CREATE INDEX files_sha ON files(sha256);

CREATE TABLE pages (
  file_id        TEXT NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  page_no        INTEGER NOT NULL,     -- 1-based page/slide/sheet index
  page_class     TEXT NOT NULL,        -- text|mixed|scanned|broken_text_layer|ocr_layer|blank|slide|image
  read_with      TEXT NOT NULL,        -- text_layer|ocr:<engine>|vision:<model>|native|skipped
  ocr_confidence REAL,
  low_confidence INTEGER NOT NULL DEFAULT 0,
  picture_count  INTEGER NOT NULL DEFAULT 0,
  captions       INTEGER NOT NULL DEFAULT 0,
  image_path     TEXT,                 -- relative to <data>/artifacts
  PRIMARY KEY (file_id, page_no)
);

CREATE TABLE jobs (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  file_id     TEXT NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  kind        TEXT NOT NULL,           -- ingest|delete|reindex
  priority    INTEGER NOT NULL,        -- lower runs first
  state       TEXT NOT NULL,           -- pending|running|done|failed
  attempts    INTEGER NOT NULL DEFAULT 0,
  run_after   TEXT NOT NULL,           -- for backoff
  worker_pid  INTEGER,
  last_error  TEXT,
  created_at  TEXT NOT NULL,
  updated_at  TEXT NOT NULL
);
CREATE INDEX jobs_next ON jobs(state, priority, run_after, id);
CREATE UNIQUE INDEX jobs_one_pending ON jobs(file_id) WHERE state = 'pending';

CREATE TABLE conversations (
  id          TEXT PRIMARY KEY,        -- 'c_' + ulid
  title       TEXT NOT NULL,
  scope_json  TEXT,                    -- optional file/folder filter
  created_at  TEXT NOT NULL,
  updated_at  TEXT NOT NULL
);

CREATE TABLE messages (
  id               TEXT PRIMARY KEY,   -- 'm_' + ulid
  conversation_id  TEXT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  role             TEXT NOT NULL,      -- user|assistant
  content          TEXT NOT NULL,      -- final text, markers renumbered
  rewritten_query  TEXT,
  outcome          TEXT,               -- answered|not_found|error
  validation_json  TEXT,               -- unknown_citations, weak_support sentences
  provider         TEXT,               -- e.g. ollama
  model            TEXT,
  is_local         INTEGER,
  latency_ms       INTEGER,
  prompt_tokens    INTEGER,
  output_tokens    INTEGER,
  created_at       TEXT NOT NULL
);
CREATE INDEX messages_conv ON messages(conversation_id, created_at);

CREATE TABLE citations (                -- snapshot, so history survives re-indexing
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  message_id  TEXT NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
  label       INTEGER NOT NULL,         -- number shown in the answer
  file_id     TEXT REFERENCES files(id) ON DELETE SET NULL,
  file_name   TEXT NOT NULL,            -- snapshot in case the file is deleted
  chunk_id    TEXT,
  location_json TEXT NOT NULL,          -- page, bboxes, t_start/t_end, sheet, lines
  snippet     TEXT NOT NULL,
  origin      TEXT NOT NULL,            -- text_layer|ocr|vision|asr|native
  score       REAL,
  closest_match INTEGER NOT NULL DEFAULT 0  -- 1 when shown under a not-found answer
);

CREATE TABLE index_meta (
  key    TEXT PRIMARY KEY,              -- embed_model, embed_dim, parser_version, fts_built_at
  value  TEXT NOT NULL
);
```

Settings live in `talktofiles.toml`, not in SQLite, so they can be edited and versioned by hand. **Secrets are never stored in either**: API keys come from environment variables (`TTF_CHAT_API_KEY`, …) or the OS keychain via `keyring`.

### 2.2 Identifiers

ULIDs with a type prefix (`f_`, `c_`, `m_`, `s_`): sortable by time, safe in URLs, and they don't reveal file paths. Chunk IDs are `<file_id>:<ordinal>`.

## 3. LanceDB schema

One table, `chunks`, in `<data>/index/`.

| Column | Type | Notes |
|---|---|---|
| `chunk_id` | string | `<file_id>:<ordinal>` |
| `file_id` | string | Filter and delete key |
| `source_id` | string | Scope filter |
| `rel_path` | string | Folder-prefix scope filter; updated on rename |
| `file_name` | string | Display |
| `file_kind` | string | pdf, pptx, image, audio, … |
| `ordinal` | int32 | Chunk order inside the file |
| `heading_path` | string | `3 Termination > 3.2 Notice` |
| `text` | string | Chunk text (Markdown), shown and full-text indexed |
| `context_prefix` | string | Embedded with the text, not shown |
| `page_start`, `page_end` | int32, nullable | Page or slide range |
| `sheet` | string, nullable | XLSX |
| `line_start`, `line_end` | int32, nullable | Text files |
| `t_start`, `t_end` | float32, nullable | Media seconds |
| `bboxes` | string (JSON) | `[{"page":3,"x0":…,"y0":…,"x1":…,"y1":…}]` |
| `origin` | string | `text_layer`, `ocr`, `vision`, `asr`, `native` (worst of its blocks) |
| `min_confidence` | float32, nullable | Lowest OCR confidence among its blocks |
| `token_count` | int32 | |
| `vector` | fixed_size_list<float32>[D] | D from the embedding model (1,024 for bge-m3) |
| `indexed_at` | timestamp | |

**Indexes**

- Full-text (BM25) on `text`, rebuilt incrementally (see [04 §12](04-lld-ingestion.md#12-embedding-and-write)).
- Vector index: none below 50k rows (exact search); IVF-PQ above, cosine metric, rebuilt after 20% growth.
- Scalar index on `file_id` (fast deletes and filters).

**Embedding model change:** `index_meta.embed_model` records the model that built the table. A different configured model makes search refuse to run, and the UI offers a re-index that builds a new table `chunks_<model-slug>` and swaps it in when complete, so search keeps working on the old index in the meantime.

## 4. Consistency rules

| Situation | Rule |
|---|---|
| Re-indexing a file | LanceDB delete + insert first, SQLite status last ([04 §12](04-lld-ingestion.md#12-embedding-and-write)) |
| Crash after LanceDB write, before SQLite | Job is `running` with a dead PID → reset to `pending` → re-run replaces chunks again |
| File deleted | LanceDB delete by `file_id`; SQLite `files.status = deleted`, pages removed; citations keep their snapshot |
| Startup check | Count chunks per `file_id` in LanceDB vs `files.chunk_count`; mismatches are re-queued |
| Writers | SQLite: API (chats, settings) and worker (files, jobs) via WAL. LanceDB: worker only |

## 5. Retention and size

- Chat history is kept until deleted by the user.
- `jobs` rows in state `done` older than 7 days are purged at startup.
- Rough size: ~6 KB per chunk (1,024 float32 vector = 4 KB, plus text and metadata). 1M chunks ≈ 6 GB of index. Page images ≈ 50–150 KB each (WebP).
