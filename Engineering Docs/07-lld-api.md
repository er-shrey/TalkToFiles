# 07 · LLD: HTTP API

| | |
|---|---|
| Status | Draft v0.1 |
| Code | `backend/talktofiles/api/` |
| Base URL | `http://127.0.0.1:8765/api/v1` |

## 1. Conventions

- JSON in and out, UTF-8, `snake_case` fields.
- Listens on **`127.0.0.1` only** by default. Binding to another interface requires `server.host` to be set explicitly and logs a warning, since v1 has no authentication.
- The built web UI is served from `/`; the OpenAPI schema from `/api/v1/openapi.json`; interactive docs from `/api/docs` in development mode.
- Errors use one shape:

```json
{ "error": { "code": "not_found", "message": "File not found.", "detail": null } }
```

| HTTP | Codes |
|---|---|
| 400 | `invalid_request`, `local_only_violation` |
| 404 | `not_found` |
| 409 | `reindex_required`, `conflict` |
| 422 | Validation errors (FastAPI default shape, wrapped) |
| 502 / 504 | `model_unavailable`, `model_timeout` |
| 500 | `internal` |

- Lists use cursor pagination: `?limit=50&cursor=<opaque>` → `{ "items": [...], "next_cursor": "..." | null }`.

## 2. Endpoints

### 2.1 System

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Liveness: `{ "ok": true, "version": "0.1.0" }` |
| GET | `/status` | Everything the status bar needs (below) |
| GET | `/doctor` | Same checks as the `doctor` CLI command, as JSON |

`GET /status`

```json
{
  "files": { "ready": 1204, "queued": 9, "processing": 3, "failed": 3 },
  "current": [{ "file_id": "f_…", "name": "standup_0412.m4a", "stage": "transcribing", "progress": 0.4 }],
  "worker": { "alive": true, "pid": 41231 },
  "models": {
    "chat":       { "provider": "ollama", "model": "qwen3:8b",     "local": true, "reachable": true },
    "vision":     { "provider": "ollama", "model": "qwen3-vl:8b",  "local": true, "reachable": true },
    "embeddings": { "provider": "ollama", "model": "bge-m3",       "local": true, "reachable": true }
  },
  "index": { "chunks": 58211, "embed_model": "bge-m3", "reindex_required": false },
  "privacy": { "local_only": true }
}
```

### 2.2 Chat

| Method | Path | Description |
|---|---|---|
| POST | `/chat` | Ask a question; **SSE stream** |
| POST | `/chat/{message_id}/stop` | Stop an in-progress answer |

`POST /chat` request:

```json
{
  "conversation_id": "c_…",          // omit to start a new conversation
  "message": "What is the notice period?",
  "scope": { "file_ids": [], "folders": [] }   // optional
}
```

Response: `Content-Type: text/event-stream`; events as defined in [05 §2.10](05-lld-retrieval-and-answering.md#210-streaming-protocol):

```
event: meta
data: {"conversation_id":"c_…","message_id":"m_…","rewritten_query":null}

event: token
data: {"text":"The notice period is "}

event: sources
data: {"sources":[{ "label":1, "file_id":"f_…", "file_name":"lease_2024.pdf", "location":{…}, "snippet":"…", "origin":"ocr", "score":0.87 }]}

event: final
data: {"text":"The notice period is two months [1].","outcome":"answered","validation":{"unknown_citations":0,"weak_support":[]}}

event: done
data: {}
```

If the client disconnects, generation is cancelled and the partial answer is stored with `outcome = error`.

### 2.3 Conversations

| Method | Path | Description |
|---|---|---|
| GET | `/conversations` | List, newest first |
| GET | `/conversations/{id}` | Conversation with messages and their citations |
| PATCH | `/conversations/{id}` | Rename: `{ "title": "…" }` |
| DELETE | `/conversations/{id}` | Delete with its messages |
| DELETE | `/conversations` | Delete all (requires `?confirm=true`) |

### 2.4 Files and library

| Method | Path | Description |
|---|---|---|
| GET | `/files` | List; filters `status`, `kind`, `q` (name contains), `source_id` |
| GET | `/files/{id}` | File details, including `pages` (class, read_with, confidence) |
| GET | `/files/{id}/content` | Stream the original file (for the viewer). Only for registered, non-deleted files; correct `Content-Type`; supports `Range` for media |
| GET | `/files/{id}/pages/{n}/image` | Rendered page image (WebP); generated on first request if missing |
| GET | `/files/{id}/transcript` | Media transcript with segments |
| POST | `/files/{id}/reindex` | Queue a re-read |
| POST | `/files/upload` | Multipart upload; **copies** files into the first watched folder (no other effect) |
| POST | `/reindex` | Re-read all files (`?confirm=true`) |

**Path safety:** `content` resolves the path from the database row, checks it still lies inside its source folder after resolving symlinks, and never accepts a path from the client. Upload filenames are sanitized; name collisions get a ` (2)` suffix.

### 2.5 Sources (watched folders)

| Method | Path | Description |
|---|---|---|
| GET | `/sources` | List |
| POST | `/sources` | Add `{ "path": "/abs/path" }`; must exist and be readable; can't be inside the data folder |
| PATCH | `/sources/{id}` | Enable or disable |
| DELETE | `/sources/{id}` | Stop watching and remove its files from the index (files on disk untouched) |

### 2.6 Settings and models

| Method | Path | Description |
|---|---|---|
| GET | `/settings` | Current settings (no secrets; `api_key_set: true/false` per role) |
| PATCH | `/settings` | Partial update; validated; written to `talktofiles.toml` |
| GET | `/models?role=chat` | Models available from the role's provider (e.g. Ollama `/api/tags`) |
| POST | `/models/test` | `{ "role": "chat" }` → a tiny round trip with latency, or the error |
| PUT | `/secrets/{role}` | Store an API key in the OS keychain: `{ "api_key": "…" }` (never echoed back) |
| DELETE | `/secrets/{role}` | Remove it |

Settings updates that change `embeddings.*` return `409 reindex_required` unless the request includes `"confirm_reindex": true`. Updates that point a role at a non-local host while `privacy.local_only` is on return `400 local_only_violation`.

## 3. Security notes

- No authentication in v1, which is why the server binds to loopback only.
- Requests with a `Host` or `Origin` other than `127.0.0.1:<port>` or `localhost:<port>` are rejected, to block DNS-rebinding attacks from web pages in the user's browser.
- CORS is disabled except for the Vite dev server origin in development mode.
- Upload size limit equals `limits.max_file_mb`.
