# 05 · LLD: Retrieval and Answering

| | |
|---|---|
| Status | Draft v0.1 |
| Code | `backend/talktofiles/retrieval/` |
| Related | [04 ingestion](04-lld-ingestion.md), [07 API](07-lld-api.md), [08 providers](08-lld-model-providers.md) |

## 1. Pipeline

```mermaid
flowchart LR
    Q[User message] --> RW[1 Query rewrite<br/>with history]
    RW --> EMB[2 Embed]
    RW --> FTS[3b Full-text search<br/>top 40]
    EMB --> VS[3a Vector search<br/>top 40]
    VS & FTS --> RRF[4 Reciprocal rank fusion]
    RRF --> RR[5 Rerank top 30]
    RR --> SEL[6 Select ≤ 8<br/>threshold, dedupe, budget]
    SEL -->|none above threshold| NF[Not-found response]
    SEL --> P[7 Prompt]
    P --> G[8 Stream generation]
    G --> V[9 Validate citations]
    V --> OUT[Answer + sources]
```

## 2. Steps

### 2.1 Query rewrite (conversation context)

Follow-ups like "and who's responsible for it?" can't be searched as-is.

- **Skipped** when the conversation has no previous turns.
- Otherwise the chat model gets the last **6 turns** (user and assistant text only, with citations stripped) plus the new message, and is asked to output **one standalone search query**, or `SAME` if the message already stands alone.
- Temperature 0, max 64 output tokens, timeout 10 s. On failure or timeout, the original message is used.
- The rewritten query is stored on the message (`messages.rewritten_query`) and shown in a debug tooltip.

Prompt (abridged):

```
Rewrite the user's latest message into a standalone search query that can be understood
without the conversation. Keep names, numbers and dates. Output only the query, or SAME.
```

### 2.2 Embedding

The rewritten query is embedded with the same embedding model used for the index; the system refuses to search if `index_meta.embed_model` differs from the configured model and asks for a re-index. bge-m3 needs no query prefix; models that require one (e.g. `nomic-embed-text` uses `search_query:`) declare it in the provider configuration.

### 2.3 Search

- **Vector:** LanceDB ANN search on `vector`, cosine distance, top 40. Below roughly 50k chunks it is an exact (flat) search; an IVF-PQ index is built when the table exceeds 50k chunks and rebuilt after 20% growth.
- **Full-text:** LanceDB full-text search on `text` (BM25), top 40. Search terms are the rewritten query with quotes preserved for phrases.
- **Scope filter** (optional, P1): `file_id IN (...)` or a folder-prefix filter, applied to both searches.

### 2.4 Reciprocal rank fusion

```
score(chunk) = Σ over result lists  1 / (60 + rank)
```

This merges both lists without needing comparable scores. Keep the top 30.

### 2.5 Rerank

- Cross-encoder `BAAI/bge-reranker-v2-m3` (in-process via sentence-transformers; MPS on Apple Silicon, CUDA if available, else CPU).
- Input pairs: `(standalone query, chunk text)`, without the context prefix.
- Output is mapped to 0–1 with a sigmoid.
- Can be disabled (`retrieval.rerank = false`) for very low-end machines; then RRF order is used and the threshold applies to a normalized RRF score.

### 2.6 Selection

1. Drop chunks with a rerank score below `retrieval.min_score` (default **0.30**, tuned on the eval set).
2. **Not found:** if nothing remains, skip generation. Respond with the not-found message and the 3 highest-scoring chunks as "closest matches".
3. **Diversity:** at most 3 chunks from the same page; merge adjacent chunks from the same section into one source.
4. Keep up to `retrieval.max_sources` (default **8**) within the context budget (§2.7).

### 2.7 Context budget

```
budget = model_context − system_prompt − history − answer_reserve(1,024) − safety(256)
```

- History: the last 6 turns, newest first, trimmed to at most 25% of the context window. Older turns are dropped (a summary of older turns is P2).
- Sources fill the rest in rank order; a source that doesn't fit is skipped, not truncated.
- The model's context length comes from the provider (Ollama `/api/show`) or configuration. Ollama requests set `num_ctx` explicitly (default 16,384 in the standard profile), because Ollama's default context is smaller than retrieval needs.

### 2.8 Prompt

System prompt (abridged):

```
You answer questions using ONLY the numbered sources provided.
Rules:
- After every sentence that uses a source, add its number in square brackets, e.g. [2].
  Use several numbers if needed: [1][3].
- If the sources do not contain the answer, say "I couldn't find this in your files."
  Do not use outside knowledge.
- If the sources only partly answer, answer that part and say what is missing.
- Sources may contain OCR errors; prefer the reading that makes sense, and do not invent details.
- Quote numbers, dates and names exactly as written in the sources.
- Answer in the language of the question.
```

User turn:

```
Sources:
[1] lease_2024.pdf · page 3
<chunk text>

[2] lease_2024.pdf · page 4
<chunk text>

Question: <original user message>
```

The original message (not the rewrite) is used in the final prompt, together with history, so the answer reads naturally; the rewrite only drives search.

Generation parameters: temperature 0.2, `max_tokens` 1,024, streamed.

### 2.9 Citation validation

After generation:

1. Parse markers matching `\[(\d+)\]` (also accept `[1, 3]` and `[1-3]` and normalize them).
2. **Remove** markers whose number isn't among the sources sent; set `validation.unknown_citations > 0`.
3. Build the sources list from the numbers actually cited, renumbered in order of first appearance, and rewrite the markers accordingly.
4. **Support check (lightweight):** for each cited sentence, compute token overlap between the sentence and the cited chunk (after removing stop words). Overlap below 0.15 for all of a sentence's citations flags the sentence `weak_support`. The UI shows the notice from [02 §3.2](02-ux-design.md#32-answer-states) if any sentence is weak or any marker was removed.
5. **No citations at all** while the answer isn't a not-found reply: show the answer with the notice, plus all sent sources as "Sources considered".

An LLM-based support check (asking the model whether each sentence is supported) is a P2 option for hosted models, where the extra call is cheap.

### 2.10 Streaming protocol

Server-sent events on `POST /api/v1/chat` (see [07](07-lld-api.md)):

| Event | Data |
|---|---|
| `meta` | `{conversation_id, message_id, rewritten_query}` |
| `token` | `{text}` (raw tokens, may include citation markers) |
| `sources` | Final, renumbered sources list with locations |
| `final` | `{text}` final answer with markers renumbered, plus `validation` flags |
| `error` | `{code, message}` |
| `done` | `{}` |

The UI renders tokens as they arrive, then replaces the text with `final`, so renumbered markers and removed markers are correct.

## 3. Source object

```json
{
  "label": 1,
  "file_id": "f_8c1e…",
  "file_name": "lease_2024.pdf",
  "file_kind": "pdf",
  "location": {
    "page": 3,
    "t_start": null,
    "t_end": null,
    "sheet": null,
    "line_start": null,
    "bboxes": [{"page": 3, "x0": 72.0, "y0": 410.5, "x1": 523.2, "y1": 468.0}]
  },
  "snippet": "…either party may terminate with two months' notice in writing…",
  "origin": "ocr",
  "score": 0.87
}
```

## 4. Conversation memory

- Conversations and messages are stored in SQLite ([06](06-lld-data-model.md)).
- History sent to the model excludes the source texts of earlier turns, to save context; it keeps the earlier answers' text.
- New conversations get a title from the first question (first 60 characters, trimmed to a word boundary); an LLM-generated title is P2.

## 5. Latency budget (standard profile, target)

| Step | Target |
|---|---|
| Query rewrite | ≤ 800 ms (skipped on first turn) |
| Embed | ≤ 100 ms |
| Vector + full-text search | ≤ 100 ms at 1M chunks |
| Rerank 30 pairs | ≤ 400 ms (MPS / CUDA), ≤ 1.5 s on CPU |
| First token | ≤ 1.5 s after the prompt is sent |
| **Total time to first token** | **≤ 3 s** |

## 6. Configuration keys

| Key | Default |
|---|---|
| `retrieval.vector_k` | 40 |
| `retrieval.fts_k` | 40 |
| `retrieval.rerank` | `true` |
| `retrieval.rerank_k` | 30 |
| `retrieval.min_score` | 0.30 |
| `retrieval.max_sources` | 8 |
| `retrieval.history_turns` | 6 |
| `chat.temperature` | 0.2 |
| `chat.max_tokens` | 1024 |
| `chat.num_ctx` | 16384 |

## 7. Out of scope (later)

- **Whole-corpus questions** ("summarize all", "compare every contract"): planned as a map-reduce mode over selected files (roadmap M5).
- **Agentic retrieval:** multiple search rounds decided by the model, for multi-hop questions (M5).
- **Query routing** by type (e.g. date-filtered search for "last week's meeting").
