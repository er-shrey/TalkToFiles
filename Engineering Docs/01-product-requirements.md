# 01 · Product Requirements (PRD)

| | |
|---|---|
| Product | TalkToFiles |
| Document | Product Requirements |
| Status | Draft v0.1 |
| Last updated | 2026-12-17 |

## 1. Summary

TalkToFiles lets a person drop any files they have (PDFs, slide decks, Word documents, scanned paper, photos, screenshots, audio and video) into a folder, then ask questions about them in plain language. Every answer shows the exact file and page, slide or timestamp it came from. Follow-up questions keep the conversation's context.

Everything runs on the user's own computer by default. The language model is swappable: a local model through Ollama, or a hosted model when the user chooses one.

## 2. Problem

People keep knowledge scattered across files in many formats. Much of it isn't searchable at all:

- Scanned PDFs and photographed documents have no text layer, so normal search finds nothing in them.
- Slide decks made of screenshots, and PDFs that mix text with images of text, are only partly searchable.
- Audio and video (meeting recordings, lectures) can't be searched without transcribing them first.
- Keyword search returns files, not answers. The user still has to open and read them.
- General chat assistants can answer questions, but they don't know the user's files, often can't prove where an answer came from, and usually need the files uploaded to a third party.

## 3. Goals

1. **Drop and ask.** Adding knowledge means copying files into a folder. No per-file setup.
2. **Every format readable**, including scanned pages, image-only slides and mixed text-and-image pages.
3. **Verifiable answers.** Each claim cites its source; a citation opens the document at the right place.
4. **Honest when unsure.** If the files don't contain the answer, the app says so instead of guessing.
5. **Conversational.** Follow-up questions ("and what about last year?") understand earlier turns.
6. **Private by default.** With local models, no file content leaves the machine.
7. **Swappable models.** Changing the model is a setting, not a code change.
8. **Easy to install.** One install script per OS for developers now; a packaged desktop app later.

## 4. Non-goals (v1)

- Fine-tuning or training models on the user's files (see [ADR-0001](adr/0001-rag-not-fine-tuning.md)).
- Multi-user accounts, sharing, permissions, or a hosted server.
- Editing, moving or organizing the user's files. TalkToFiles only reads them.
- Crawling websites, email, or cloud drives (possible later as extra "sources").
- Questions that need every file at once, like "summarize all 500 contracts". Planned for later (see [11-roadmap](11-roadmap.md)).
- A packaged desktop installer. v1 is the developer version, installed with scripts.

## 5. Users

| Persona | Description | Needs |
|---|---|---|
| **Developer (v1)** | Comfortable with a terminal; runs the install script, may change config or code | Quick setup, clear logs, swappable models, inspectable data |
| **Non-technical user (later)** | Never opens a terminal | Installer, first-run wizard, plain-language status and errors |
| **Privacy-sensitive user** | Legal, medical, finance, personal records | Guarantee that nothing leaves the machine; visible indicator of which model is in use |

## 6. Key use cases

1. "What is the notice period in my rental agreement?" The agreement is a scanned PDF. Answer with a citation to page 3, highlighted.
2. "Which slide shows Q3 revenue, and what was the number?" The deck's charts are images. Answer cites slide 12 using the chart's caption and OCR text.
3. "What did they decide about the budget in Monday's meeting?" The source is an audio recording. Answer cites 14:32–15:10 of the recording.
4. Follow-up: "And who is responsible for it?" This is understood in the context of the previous answer.
5. "What's the warranty period on my fridge?" The files don't say. The app answers that it couldn't find it, and shows the closest matches.
6. The user adds 200 files at once. The app shows progress and keeps answering from files already read.

## 7. Functional requirements

Priority: **P0** = v1 must have, **P1** = v1 should have, **P2** = later.

### 7.1 Ingestion

| ID | Requirement | Priority |
|---|---|---|
| ING-1 | Watch one or more configured folders, including subfolders; new, changed and deleted files are picked up automatically | P0 |
| ING-2 | Pick up changes even when file-system events are missed (periodic re-scan) | P0 |
| ING-3 | Read PDF, DOCX, PPTX, XLSX, HTML, Markdown, TXT, CSV | P0 |
| ING-4 | Detect **per page** whether it has a usable text layer, is scanned, or is mixed, and process it accordingly | P0 |
| ING-5 | OCR scanned pages and images, and OCR text that appears inside images embedded in documents | P0 |
| ING-6 | Detect a broken text layer (garbled characters) and fall back to OCR | P0 |
| ING-7 | Send pages where OCR is unreliable (low confidence, complex tables, handwriting) to a vision model | P1 |
| ING-8 | Describe charts, diagrams and photos with a vision model so they can be found by meaning | P1 |
| ING-9 | Read images: PNG, JPG, WEBP, TIFF, HEIC | P0 |
| ING-10 | Transcribe audio and video (MP3, M4A, WAV, MP4, MOV, MKV) with timestamps | P1 |
| ING-11 | Caption video keyframes | P2 |
| ING-12 | Skip unchanged files (content hash), re-index changed ones, remove deleted ones | P0 |
| ING-13 | Survive restarts: unfinished work resumes where it stopped | P0 |
| ING-14 | Report per-file status and a plain-language reason for every failure (password-protected, corrupt, unsupported, too large) | P0 |
| ING-15 | Answer questions from already-indexed files while others are still processing | P0 |
| ING-16 | Ignore system and temporary files (`.DS_Store`, `~$*.docx`, partial downloads) | P0 |

### 7.2 Asking and answering

| ID | Requirement | Priority |
|---|---|---|
| ASK-1 | Answer natural-language questions using only content from the indexed files | P0 |
| ASK-2 | Cite sources inline, e.g. `[1]`; each source shows file name and page, slide or timestamp | P0 |
| ASK-3 | Clicking a source opens the file at that place; for PDFs and images the passage is highlighted | P1 |
| ASK-4 | Say clearly when the answer isn't in the files, and show the closest matches | P0 |
| ASK-5 | Understand follow-up questions using the conversation's history | P0 |
| ASK-6 | Stream the answer as it is generated | P0 |
| ASK-7 | Keep conversation history across restarts; list, rename and delete conversations | P1 |
| ASK-8 | Optionally restrict a question to selected files or folders | P1 |
| ASK-9 | Answer in the language of the question, even when sources use another language (subject to the model) | P2 |

### 7.3 Models and settings

| ID | Requirement | Priority |
|---|---|---|
| MOD-1 | Chat, vision and embedding models are each configurable separately | P0 |
| MOD-2 | Support any OpenAI-compatible endpoint (Ollama, LM Studio, vLLM, hosted APIs) and Anthropic's API | P0 |
| MOD-3 | A **local-only mode** that refuses any non-local model endpoint | P0 |
| MOD-4 | Show which model answered and whether it ran locally or in the cloud | P1 |
| MOD-5 | Changing the embedding model triggers a guided re-index (vectors from different models can't be mixed) | P0 |
| MOD-6 | Hardware-based model profile suggested by the installer (lite, standard, full) | P1 |

### 7.4 Installation and operation

| ID | Requirement | Priority |
|---|---|---|
| OPS-1 | One install script for macOS/Linux and one for Windows, safe to re-run | P0 |
| OPS-2 | A `doctor` command that checks every dependency and explains how to fix what's missing | P0 |
| OPS-3 | One `start` command that launches everything and opens the browser | P0 |
| OPS-4 | All data in one folder; backing up or resetting means copying or deleting it | P0 |
| OPS-5 | Logs written to a file with rotation; no personal content in logs at the default level | P1 |

## 8. Non-functional requirements

| Area | Requirement |
|---|---|
| Privacy | With local models, no file content, question or answer leaves the machine. No telemetry. Network use is limited to model downloads and the model endpoints the user configures |
| Security | The server listens on `127.0.0.1` only. It serves only files that are registered in the index (no arbitrary paths). API keys come from environment variables or the OS keychain, never from the database |
| Platforms | macOS 13+ (Apple Silicon first-class, Intel best-effort), Ubuntu 22.04+ / Debian 12+, Windows 10/11 (x64) |
| Hardware | Minimum 8 GB RAM (lite profile); recommended 16 GB+; vision model on pages needs ~16 GB+ |
| Scale | 10,000 files and 1,000,000 chunks on one machine without a server database |
| Answer latency | First token within 3 s on the standard profile (Apple Silicon, 16 GB+) for a typical question. To be measured in M2 |
| Ingestion speed | Text pages ≥ 1 page/s; OCR pages ≥ 0.3 page/s; vision-model pages ~10–20 s each (estimates to validate) |
| Reliability | A crash or shutdown during ingestion loses at most the file being processed |
| Accuracy | Quality gates defined in [10-testing-and-evaluation](10-testing-and-evaluation.md) |

## 9. Success metrics

- **Retrieval recall@8 ≥ 0.85** on the evaluation set (the right passage is among the sources).
- **Citation precision ≥ 0.9**: cited sources actually support the sentence that cites them.
- **"Not found" accuracy ≥ 0.8** on questions whose answer isn't in the files.
- **Scanned-page coverage:** ≥ 95% of scanned pages in the test set yield usable text.
- **Install success:** a developer with a clean machine reaches a first answer within 20 minutes, most of it model download time.

## 10. Risks and open questions

| # | Risk or question | Mitigation or next step |
|---|---|---|
| R1 | Small local models ignore citation instructions | Citation validation after generation ([05](05-lld-retrieval-and-answering.md)); "standard" profile minimum for good results |
| R2 | OCR quality on poor scans, handwriting and complex tables | Escalation to vision model; per-page confidence tracking |
| R3 | Ingestion of large media libraries is slow | Priority queue (documents before media); progress shown; answer while indexing |
| R4 | Memory pressure when chat, vision and embedding models are loaded together | Load the vision model only during ingestion; profiles per RAM size |
| R5 | Windows install differences (paths, PowerShell policy) | Windows scripts tested in CI and on a real machine before M1 sign-off |
| Q1 | Should questions be restricted to one folder by default when several are watched? | Decide in M2 UX review |
| Q2 | Which hosted provider is the default "cloud" suggestion? | Decide in M2; the design supports any |
