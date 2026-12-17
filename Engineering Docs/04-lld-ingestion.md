# 04 · LLD: Ingestion Pipeline

| | |
|---|---|
| Status | Draft v0.1 |
| Code | `backend/talktofiles/watch/`, `jobs/`, `ingest/` |
| Related | [ADR-0005](adr/0005-document-parsing-and-ocr.md), [06 data model](06-lld-data-model.md) |

## 1. Responsibilities

Turn every supported file in the watched folders into **chunks**: passages of text with metadata pointing back to an exact location (file, page or slide, region on the page, or time range). Keep the index in step with the folder as files are added, changed, moved and deleted.

## 2. File discovery

### 2.1 Watcher

- `watchdog` observers on each watched folder, recursive.
- Events: `created`, `modified`, `moved`, `deleted`.
- **Debounce:** a path becomes eligible only once its size and mtime are unchanged for 2 s. This avoids reading half-copied files.
- **Ignore rules** (configurable, gitignore syntax): hidden files, `.DS_Store`, `Thumbs.db`, `~$*` (Office lock files), `*.tmp`, `*.part`, `*.crdownload`, `*.download`, and the app's own data folder.

### 2.2 Periodic re-scan

Every `watch.rescan_seconds` (default 60), walk the folders and compare `(path, size, mtime)` with the `files` table:

| Finding | Action |
|---|---|
| New path | Insert file (`queued`), enqueue `ingest` |
| Size or mtime changed | Enqueue `ingest` (the worker then decides by hash whether content changed) |
| Path missing | Enqueue `delete` |

The re-scan also runs once at startup. It makes the watcher an optimisation rather than a source of truth, which matters on network drives and synced folders, where events are unreliable.

### 2.3 Moves and renames

On `moved`, or when a re-scan sees a missing path and a new path with the **same SHA-256**, the file row is updated in place (path changed) and the chunks' `file_path` is updated. Nothing is re-parsed.

## 3. Job queue

Durable table `jobs` (see [06](06-lld-data-model.md)).

| Field | Notes |
|---|---|
| `kind` | `ingest`, `delete`, `reindex` |
| `priority` | Lower number runs first. Documents = 10, images = 20, audio and video = 50, so that a large media library doesn't block documents |
| `state` | `pending → running → done | failed` |
| `attempts` | Max 3 for transient errors, backoff 10 s, 60 s, 300 s |

- **Claiming:** a single `UPDATE … RETURNING` inside a transaction, so a job is claimed only once.
- **Crash recovery:** on worker start, jobs left `running` from a dead worker go back to `pending`.
- **Coalescing:** at most one pending job per file; a new event for a file that already has a pending job updates that job instead of adding another.

## 4. Worker: per-file flow

```mermaid
flowchart TD
    A[Claim job] --> B{kind}
    B -->|delete| D1[Delete chunks in LanceDB<br/>Mark file deleted] --> Z[Done]
    B -->|ingest / reindex| C[Stat + SHA-256]
    C --> C1{Same hash and same<br/>parser + embed version?}
    C1 -->|yes, ingest| Z
    C1 -->|no or reindex| E[Detect type<br/>magic bytes + extension]
    E --> F{Type}
    F -->|PDF| P[PDF pipeline §5]
    F -->|DOCX / PPTX / XLSX / HTML| O[Office pipeline §6]
    F -->|Image| I[Image pipeline §7]
    F -->|Audio / Video| M[Media pipeline §8]
    F -->|TXT / MD / CSV / code| T[Plain-text pipeline §9]
    F -->|unknown| U[Fail: unsupported]
    P & O & I & M & T --> G[Normalized document §10]
    G --> H[Chunk §11]
    H --> J[Embed in batches §12]
    J --> K[Replace file's chunks in LanceDB]
    K --> L[Write pages, file status=ready in SQLite]
    L --> Z
```

**Type detection** uses magic bytes first (via `filetype`), with the extension as a tie-breaker. A `.pdf` that is really HTML is handled as HTML. Encrypted PDFs and Office files are detected up front and fail with `encrypted`.

**Limits** (configurable): `max_file_mb` = 500, `max_pages` = 2,000, `max_media_minutes` = 240. Exceeding a limit fails with `too_large`, except media, where only the first N minutes are processed and the file is marked with a warning.

## 5. PDF pipeline

### 5.1 Page classification (PyMuPDF, before Docling)

For each page compute:

| Signal | How |
|---|---|
| `text_chars` | Character count from `page.get_text()` |
| `text_quality` | Share of characters that are letters, digits, common punctuation or whitespace; also penalize U+FFFD, `(cid:NN)` patterns, private-use code points, and very long runs without spaces |
| `image_coverage` | Area of image blocks ÷ page area |
| `has_invisible_text` | Text rendered with render mode 3 (invisible): typical of an existing OCR layer |

Classification:

| Class | Rule (defaults, tuned on the eval set) | Meaning |
|---|---|---|
| `text` | `text_chars ≥ 200` and `text_quality ≥ 0.9` and `image_coverage < 0.3` | Normal digital page |
| `mixed` | Good text layer **and** `image_coverage ≥ 0.1` | Text plus images that may contain text, charts or photos |
| `scanned` | `text_chars < 50` and `image_coverage ≥ 0.5` | A picture of a page |
| `broken_text_layer` | `text_chars ≥ 50` and `text_quality < 0.7` | Garbled text layer, e.g. bad font encoding |
| `ocr_layer` | `has_invisible_text` and `image_coverage ≥ 0.5` | Scanned page with an existing OCR layer; trusted if quality ≥ 0.9, otherwise re-OCRed |
| `blank` | `text_chars < 5` and `image_coverage < 0.05` | Skipped |

### 5.2 Escalation ladder (per page)

```mermaid
flowchart TD
    S[Page] --> C{Class}
    C -->|text| T[Docling: text layer, layout, tables]
    C -->|mixed| MX[Docling: text layer<br/>+ OCR on image regions]
    C -->|scanned / broken / bad ocr_layer| OC[Docling: full-page OCR]
    C -->|blank| SKIP[Skip]
    MX --> PIC{Picture regions}
    PIC -->|chart, diagram, photo| CAP[Vision model caption]
    OC --> Q{OCR confidence ≥ 0.80<br/>and not table-heavy<br/>and not handwriting?}
    Q -->|yes| KEEP[Keep OCR text]
    Q -->|no, within page budget| VLM[Vision model transcribes page<br/>to Markdown]
    Q -->|no, budget used up| KEEP2[Keep OCR text<br/>flag low_confidence]
    VLM --> V{Vision output sane?<br/>non-empty, not refusal,<br/>overlaps OCR words ≥ 30%}
    V -->|yes| USEV[Use vision text]
    V -->|no| KEEP2
```

Implementation notes:

- **Docling configuration.** One conversion per document, with OCR enabled (`do_ocr=True`, which OCRs bitmap regions on all pages, covering `mixed`). Pages classified `scanned`, `broken_text_layer` or a bad `ocr_layer` are converted with full-page OCR forced, so a garbled text layer is ignored. Docling processes page ranges, so a document with both kinds runs as two passes over disjoint page sets, merged by page number.
- **OCR engine choice** (`ocr.engine = auto`): `ocrmac` (Apple Vision) on macOS if importable, else `rapidocr`. `tesseract` can be selected explicitly. Languages come from `ocr.languages` (default `["en"]`).
- **Confidence.** Use Docling's per-page confidence report where present; otherwise the mean of OCR cell confidences, weighted by text length.
- **Table-heavy:** the layout model found tables covering ≥ 40% of the page. **Handwriting:** a mean OCR confidence below 0.6 is used as a proxy.
- **Vision page transcription.** Render the page at 200 DPI with PyMuPDF and send it with a fixed prompt: *transcribe all text in reading order as Markdown; render tables as Markdown tables; describe figures in one sentence in square brackets; output nothing else*. The default per-file budget `vision.max_pages_per_file` is 30; pages are chosen lowest-confidence first.
- **Page images** at 150 DPI are saved to `<data>/artifacts/<file_id>/pages/<n>.webp` for the source viewer. They are generated lazily for `text` pages (on first view) and eagerly for OCR or vision pages, since they were rendered anyway.
- **Bounding boxes.** Every text item keeps its page number and bounding box (PDF points, origin top-left after normalisation) for highlighting. Vision-model text has no boxes; its citations highlight the whole page.

### 5.3 Picture captions

For each picture region Docling finds (charts, diagrams, photos, screenshots) larger than `vision.min_picture_px` (default 200×200):

1. OCR text inside it is already captured by step 2 of the ladder.
2. If the vision role is enabled, request a caption: *describe what this image shows in 1–3 sentences; if it is a chart, state the title, axes and key values.*
3. The caption is inserted into the document at the picture's position as `[Image: …]`, with the picture's bounding box as its location.

Captions are capped at `vision.max_captions_per_file` (default 50); the largest pictures go first.

## 6. Office pipeline (DOCX, PPTX, XLSX, HTML)

- Parsed by Docling, which reads embedded text, tables and pictures natively.
- **PPTX:**
  - Location unit = slide number. Speaker notes are included, marked `Notes:`.
  - Image-only slides (no text frames, pictures ≥ 50% of the slide area) have their pictures OCRed, and captioned when they're charts or diagrams, as in §5.3.
  - No slide rendering in v1: LibreOffice is not a dependency, so the viewer shows extracted text for slides. Slide images are a P2 item via an optional LibreOffice.
- **DOCX:** location unit = heading section plus approximate page if the file includes page-break hints. Embedded images go through §5.3.
- **XLSX/CSV:** each sheet becomes a Markdown table chunked by row groups; the header row is repeated in every chunk. Location = sheet name plus row range.
- **HTML:** main content only (boilerplate removed by Docling).
- **Legacy** `.doc`, `.ppt`, `.xls`: unsupported in v1 (`unsupported`, with text "Save as the newer format (.docx/.pptx/.xlsx)").

## 7. Image pipeline (PNG, JPG, WEBP, TIFF, HEIC)

1. Normalize: apply EXIF orientation, convert HEIC via `pillow-heif`, downscale so the longest side ≤ 3,000 px. Multi-page TIFFs are handled page by page.
2. OCR the whole image (same engine choice and confidence rules as §5.2).
3. Decide whether the image is **mostly text** (OCR word count ≥ 30 and text boxes cover ≥ 20% of the area) or **mostly visual**.
4. Mostly text: keep the OCR text; escalate to the vision model on low confidence.
5. Mostly visual: vision-model caption plus any OCR text.
6. One location unit per image. Bounding boxes are in image pixels.

## 8. Media pipeline (audio and video)

1. `ffprobe` to get duration and streams; fail with `empty` if there is no audio stream (video without audio is P2: keyframe captions only).
2. `ffmpeg` → 16 kHz mono WAV in a temporary folder.
3. **faster-whisper** (`media.whisper_model`, default `small`; `medium` in the full profile) with voice activity detection, language auto-detected, word timestamps off.
4. Segments are merged into **windows of about 60 s**, never splitting a segment. Each window becomes a section with `t_start` and `t_end`.
5. Transcript saved to `<data>/artifacts/<file_id>/transcript.json` for the viewer.
6. **Video keyframes (P2):** sampled by `ffmpeg` scene detection (at most one frame per 30 s), captioned by the vision model, and inserted as `[Frame at mm:ss: …]`.

Progress is reported as the share of audio duration processed.

## 9. Plain-text pipeline (TXT, MD, CSV, JSON, code)

- Encoding detected with `charset-normalizer`.
- Markdown headings are kept as structure; other text is split on blank lines.
- Location = line range.

## 10. Normalized document

All pipelines produce the same structure, so chunking and embedding are format-agnostic:

```python
@dataclass
class Location:
    page: int | None            # 1-based page or slide
    sheet: str | None
    line_start: int | None
    line_end: int | None
    t_start: float | None       # seconds, media
    t_end: float | None
    bboxes: list[BBox]          # region(s) on the page or image, may be empty

@dataclass
class Block:
    kind: Literal["heading", "paragraph", "list", "table", "caption", "transcript", "notes"]
    text: str                   # Markdown
    heading_path: list[str]     # e.g. ["3 Termination", "3.2 Notice"]
    location: Location
    source: Literal["text_layer", "ocr", "vision", "asr", "native"]
    confidence: float | None

@dataclass
class NormalizedDocument:
    file_id: str
    title: str | None
    blocks: list[Block]
    pages: list[PageRecord]     # classification, engine, confidence per page
    warnings: list[str]
```

## 11. Chunking

- **Structure-aware.** Blocks are packed into chunks of **~512 tokens** (target), hard max 800, measured with the embedding model's tokenizer.
- **Boundaries.** A chunk never crosses a top-level section where avoidable. Tables are kept whole when ≤ 800 tokens; larger tables are split by rows with the header repeated. Transcript windows are never split.
- **Overlap.** The last ~60 tokens of the previous chunk are carried over within the same section; there is no overlap across sections.
- **Contextual text for embedding.** Each chunk gets a prefix that is embedded but not shown:
  ```
  File: lease_2024.pdf | Section: 3 Termination > 3.2 Notice | Page 3
  ```
  This improves retrieval of chunks whose own text lacks the topic words.
- **Location of a chunk.** The page range and the union of its blocks' bounding boxes per page, so a citation can highlight exactly the cited passage.
- **Source flag.** `ocr` or `vision` if any block came from those sources; the UI shows a "scanned" tag.
- Docling's `HybridChunker` is used for Docling documents and the same rules are applied to media and plain-text documents.

## 12. Embedding and write

- Embedding role (default `bge-m3` via Ollama, 1,024 dimensions), batches of 32, retried on timeout.
- The text embedded is `context_prefix + "\n" + chunk_text`.
- **Write order** (consistency rule from [ADR-0004](adr/0004-embedded-storage.md)):
  1. LanceDB: `delete where file_id = ?`, then insert the new chunks.
  2. SQLite (one transaction): replace `pages`, set `files.status = ready`, `sha256`, `parser_version`, `embed_model`, `indexed_at`, chunk count; mark the job done.

  If the worker dies between 1 and 2, the job is retried and step 1 is idempotent.
- The full-text index on LanceDB is refreshed after each batch of files (at most every 30 s) rather than per file.

## 13. Model loading and memory

- The vision model is called with Ollama `keep_alive = 5m`, so it unloads when ingestion goes quiet and leaves memory for the chat model.
- Embedding and vision calls are serialized per model to avoid concurrent loads on low-RAM machines (`lite` profile).
- OCR and Docling layout models run in-process; at most `worker.page_concurrency` pages (default 2) are processed at the same time.

## 14. Progress and status

- `files.status`: `queued → processing → ready | failed | deleted`, plus `progress` (0–1) and `stage` (`classifying`, `reading`, `ocr`, `vision`, `transcribing`, `embedding`).
- The worker updates progress at most twice per second; the API exposes it for the Library screen and the status bar.

```mermaid
stateDiagram-v2
    [*] --> queued: discovered
    queued --> processing: claimed
    processing --> ready: indexed
    processing --> failed: permanent error / retries exhausted
    processing --> queued: transient error (retry)
    ready --> queued: content changed / reindex
    failed --> queued: file changed / manual re-read
    ready --> deleted: removed from folder
    failed --> deleted: removed from folder
    deleted --> [*]
```

## 15. Configuration keys (ingestion)

| Key | Default | Notes |
|---|---|---|
| `watch.folders` | `["<data>/inbox"]` | One or more folders |
| `watch.ignore` | see §2.1 | gitignore syntax |
| `watch.rescan_seconds` | 60 | |
| `limits.max_file_mb` | 500 | |
| `limits.max_pages` | 2000 | |
| `limits.max_media_minutes` | 240 | |
| `ocr.engine` | `auto` | `auto`, `ocrmac`, `rapidocr`, `tesseract` |
| `ocr.languages` | `["en"]` | |
| `ocr.min_confidence` | 0.80 | Below this, escalate to vision |
| `vision.enabled` | profile-dependent | Off in `lite` |
| `vision.max_pages_per_file` | 30 | |
| `vision.max_captions_per_file` | 50 | |
| `vision.min_picture_px` | 200 | |
| `media.whisper_model` | `small` | `medium` in the full profile |
| `chunking.target_tokens` | 512 | |
| `chunking.max_tokens` | 800 | |
| `chunking.overlap_tokens` | 60 | |
| `worker.page_concurrency` | 2 | |

## 16. Test cases (ingestion)

See [10](10-testing-and-evaluation.md) for the fixture set. Ingestion-specific cases include: digital PDF; fully scanned PDF; PDF mixing typed pages, scanned pages and screenshots; PDF with a garbled text layer; scanned PDF with an existing OCR layer; encrypted PDF; PPTX with text slides; PPTX with image-only slides; DOCX with embedded screenshots; photo of a document rotated 90° via EXIF; HEIC image; multi-sheet XLSX; audio with speech; video without audio; a file still being copied; a rename; a delete; a file whose content changes but keeps its name; and a restart mid-file.
