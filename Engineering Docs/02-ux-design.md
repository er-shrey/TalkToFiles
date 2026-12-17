# 02 · Product and UX Design

| | |
|---|---|
| Status | Draft v0.1 |
| Applies to | Developer version (web UI served locally). The packaged app later reuses these screens and adds a first-run wizard |

## 1. Design principles

1. **The folder is the product.** Users add knowledge by putting files in a folder. The UI never requires uploading or tagging, though it allows it.
2. **Show the source, always.** An answer without a visible source is treated as a bug.
3. **Say "I don't know" plainly.** A clear "not found" beats a confident wrong answer.
4. **Plain language.** Status and errors describe what happened and what to do, never a stack trace.
5. **Privacy is visible.** The user can always see whether the current model is local or cloud.

## 2. Information architecture

```
TalkToFiles (http://127.0.0.1:8765)
├── Chat            ← default screen
│   ├── Conversation list (left)
│   ├── Conversation (center)
│   └── Source viewer (right, opens on citation click)
├── Library         ← files, status, failures
└── Settings
    ├── Folders
    ├── Models
    └── Privacy & data
```

## 3. Screens

### 3.1 Chat

```
┌───────────────┬──────────────────────────────────────────┬──────────────────────────┐
│ + New chat    │  Rental agreement questions          ⓘ   │  lease_2024.pdf · p.3    │
│               │                                          │ ┌──────────────────────┐ │
│ Today         │  You: What is the notice period?         │ │ … either party may   │ │
│ ▸ Rental agr… │                                          │ │ ███████████████████  │ │
│ ▸ Q3 deck     │  TalkToFiles:                            │ │ ██ terminate with ██ │ │
│               │  The notice period is two months, given  │ │ ██ two months' notice│ │
│ Last week     │  in writing [1]. During the first year   │ │ ███████████████████  │ │
│ ▸ Meeting …   │  it is three months [2].                 │ │ in writing …         │ │
│               │                                          │ └──────────────────────┘ │
│               │  Sources                                 │  ◀ p.2   p.3 / 9   p.4 ▶ │
│               │  [1] lease_2024.pdf · page 3  (scanned)  │  Open file ↗             │
│               │  [2] lease_2024.pdf · page 4  (scanned)  │                          │
│               │                                          │                          │
│               │  ┌────────────────────────────────────┐  │                          │
│               │  │ Ask about your files…          ➤   │  │                          │
│ ⚙  📚         │  └────────────────────────────────────┘  │                          │
│ 🔒 Local · qwen3:8b · 1,204 files ready · 12 reading…    │                          │
└───────────────┴──────────────────────────────────────────┴──────────────────────────┘
```

- **Citations** `[n]` in the answer are clickable and match the numbered **Sources** list under the answer.
- Each source shows file name, location (page, slide or `mm:ss–mm:ss`), and a tag if the text came from OCR or a vision model, so the user knows it may contain recognition errors.
- **Source viewer:**
  - PDFs and images render the page with the cited regions highlighted.
  - Slides render as a page image when available, otherwise as extracted text.
  - Audio and video open a player at the cited timestamp with the transcript segment shown.
  - Text and Markdown scroll to the cited lines.
- **Status bar:** local or cloud badge, current chat model, number of files ready, and indexing progress. Clicking the progress goes to Library.
- **Scope chip** (P1): "All files ▾" above the input lets the user restrict the question to folders or files.

### 3.2 Answer states

| State | What the user sees |
|---|---|
| Streaming | Text appears progressively; sources appear once the answer is complete |
| Answer found | Answer with inline citations and sources list |
| Not found | "I couldn't find this in your files." plus up to 3 "Closest matches" as clickable sources, and a hint: "Try different words, or check the file is in your folder." |
| Partly found | The answer covers what was found and states what wasn't |
| Citations failed validation | Answer shown with a notice: "Some statements couldn't be matched to a source." Unmatched citation markers are removed |
| Still indexing | If indexing is in progress: "12 files are still being read; the answer may change once they're done." |
| Model unreachable | "The model isn't responding. Is Ollama running?" with a **Retry** button and a link to Settings → Models |
| Empty library | Chat input disabled, with: "Add files to your folder to get started" and the folder path with an **Open folder** button |

### 3.3 Library

```
┌────────────────────────────────────────────────────────────────────────────────┐
│ Library                          Folder: ~/TalkToFiles/inbox  [Open] [+ Add]   │
│ 1,204 ready · 12 reading · 3 couldn't be read          [Search files…]  [⟳ Re-read all] │
├──────────────────────────┬────────┬───────────┬──────────────┬────────────────┤
│ File                     │ Type   │ Pages     │ Status       │ Notes          │
├──────────────────────────┼────────┼───────────┼──────────────┼────────────────┤
│ lease_2024.pdf           │ PDF    │ 9         │ ✓ Ready      │ 9 scanned (OCR)│
│ q3_review.pptx           │ Slides │ 24        │ ✓ Ready      │ 6 image slides │
│ standup_0412.m4a         │ Audio  │ 31:04     │ ◐ Reading 40%│ Transcribing   │
│ tax_2023.pdf             │ PDF    │ —         │ ✕ Couldn't   │ Password-      │
│                          │        │           │   read       │ protected      │
└──────────────────────────┴────────┴───────────┴──────────────┴────────────────┘
```

- Row actions: **Re-read**, **Show in folder**, **View details** (per-page processing: text layer, OCR or vision model, confidence).
- Filters: status, type.
- **+ Add** copies chosen files into the watched folder; it doesn't upload anywhere.

### 3.4 Settings

**Folders**
- Watched folders, with add and remove.
- Ignore patterns.

**Models.** One card per role:

| Role | Fields |
|---|---|
| Chat | Provider (Ollama / OpenAI-compatible / Anthropic), base URL, model, API key (stored outside the database), **Test** button |
| Vision | Same fields, plus **Off** (OCR only) |
| Embeddings | Same fields; changing it shows: "Changing this re-reads all files (about N minutes)" and asks to confirm |

**Privacy & data**
- **Local-only mode** toggle. When on, non-local endpoints are rejected with an explanation.
- Data folder location and size.
- **Reset index** (keeps the files, deletes the index) and **Delete chat history**, both with confirmation.

## 4. Plain-language error catalog

Every ingestion failure maps to a stable code with user-facing text.

| Code | Shown text | Typical cause |
|---|---|---|
| `encrypted` | Password-protected. Remove the password and save it again. | Encrypted PDF or Office file |
| `corrupt` | This file seems damaged and couldn't be opened. | Truncated download, invalid file |
| `unsupported` | This file type isn't supported yet. | Unknown extension |
| `too_large` | This file is larger than the limit (configurable). | Size above `max_file_mb` |
| `empty` | No readable content was found. | Blank pages, silent audio |
| `ocr_failed` | Some pages couldn't be read, even with text recognition. | Very poor scans |
| `media_tool_missing` | Audio and video need ffmpeg. Run the installer again. | ffmpeg not installed |
| `model_unavailable` | The vision model isn't available, so images were read with OCR only. | Vision model off or not pulled (warning, not failure) |
| `internal` | Something went wrong reading this file. Details are in the log. | Unexpected error |

## 5. Developer-version first run

There is no wizard in v1. The `start` script prints:

```
TalkToFiles is running at http://127.0.0.1:8765
Drop files into: <data-root>/inbox
Chat model: qwen3:8b (local) · Vision: qwen3-vl:8b (local) · Embeddings: bge-m3 (local)
Press Ctrl+C to stop.
```

It then opens the browser. The packaged version (later) adds a wizard: choose folder → choose Private or Cloud → model profile detected from RAM → download with progress.

## 6. Accessibility and polish

- Keyboard: `Enter` sends, `Shift+Enter` for a new line, `Cmd/Ctrl+K` for a new chat, `Esc` closes the viewer.
- Citations are real links, reachable with the keyboard; the viewer has a text alternative for page images.
- Light and dark themes follow the OS.
- Text contrast meets WCAG AA.
