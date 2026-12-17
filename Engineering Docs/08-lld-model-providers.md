# 08 · LLD: Model Providers

| | |
|---|---|
| Status | Draft v0.1 |
| Code | `backend/talktofiles/providers/` |
| Related | [ADR-0002](adr/0002-swappable-model-providers.md) |

## 1. Roles

| Role | Used for | Swappable via provider | Default (local) |
|---|---|---|---|
| `chat` | Query rewrite, answers | Yes | Ollama `qwen3:8b` (standard profile) |
| `vision` | Page transcription, picture captions | Yes | Ollama `qwen3-vl:8b` |
| `embeddings` | Chunk and query vectors | Yes | Ollama `bge-m3` |
| reranker | Rerank passages | No (in-process, configurable model name) | `BAAI/bge-reranker-v2-m3` |
| OCR | Text recognition | No (engine choice) | `auto` (ocrmac on macOS, else RapidOCR) |
| speech-to-text | Transcription | No (model size) | faster-whisper `small` |

## 2. Interfaces

```python
class ChatProvider(Protocol):
    name: str
    is_local: bool
    async def stream(self, messages: list[ChatMessage], *, temperature: float,
                     max_tokens: int, num_ctx: int | None = None,
                     stop: list[str] | None = None) -> AsyncIterator[str]: ...
    async def complete(self, messages: list[ChatMessage], **kw) -> str: ...
    async def context_length(self) -> int: ...
    async def list_models(self) -> list[str]: ...

class VisionProvider(Protocol):
    name: str
    is_local: bool
    async def describe(self, image: bytes, prompt: str, *, max_tokens: int) -> str: ...

class EmbeddingProvider(Protocol):
    name: str
    model: str
    dim: int
    is_local: bool
    async def embed(self, texts: list[str], *, kind: Literal["document", "query"]) -> list[list[float]]: ...
```

`ChatMessage` is `{role: system|user|assistant, content: str}`. Images for vision are sent as base64 PNG or WebP.

## 3. Adapters

| Adapter | Roles | Endpoint(s) | Notes |
|---|---|---|---|
| `ollama` | chat, vision, embeddings | `/api/chat`, `/api/embed`, `/api/show`, `/api/tags`, `/api/pull` | Native API: sets `num_ctx` and `keep_alive`, reads context length, can pull models |
| `openai_compatible` | chat, vision, embeddings | `/v1/chat/completions`, `/v1/embeddings`, `/v1/models` | LM Studio, vLLM, llama.cpp server, Ollama `/v1`, OpenAI, OpenRouter, Groq and other hosted APIs |
| `anthropic` | chat, vision | `/v1/messages` | Streaming via SSE; system prompt as a top-level field |

All adapters use `httpx.AsyncClient` with:
- Connect timeout 5 s; read timeout 120 s for generation, 60 s for embeddings.
- Retries on connection errors and 429/5xx: 2 retries with jittered backoff; no retry once streaming has started.
- Errors mapped to `model_unavailable`, `model_timeout`, `model_auth` (401/403), `model_not_found` (404), `model_rate_limited` (429).

## 4. Configuration

```toml
[privacy]
local_only = true

[chat]
provider = "ollama"
base_url = "http://127.0.0.1:11434"
model = "qwen3:8b"
num_ctx = 16384
# api_key: env TTF_CHAT_API_KEY or OS keychain, never here

[vision]
enabled = true
provider = "ollama"
base_url = "http://127.0.0.1:11434"
model = "qwen3-vl:8b"

[embeddings]
provider = "ollama"
base_url = "http://127.0.0.1:11434"
model = "bge-m3"
query_prefix = ""        # e.g. "search_query: " for nomic-embed-text
document_prefix = ""     # e.g. "search_document: "

[reranker]
enabled = true
model = "BAAI/bge-reranker-v2-m3"
device = "auto"          # auto|mps|cuda|cpu
```

Example: a hosted chat model with everything else local.

```toml
[privacy]
local_only = false

[chat]
provider = "openai_compatible"
base_url = "https://api.example-provider.com/v1"
model = "<model-id>"
```

### 4.1 Local-only enforcement

When `privacy.local_only = true`, every role's `base_url` host must resolve to a loopback address (`127.0.0.0/8`, `::1`) or a private network (`10/8`, `172.16/12`, `192.168/16`, `fc00::/7`), so a model server elsewhere on the user's LAN is allowed. The check runs when settings change **and** before each request (to catch DNS changes). Violations raise `local_only_violation`. In-process models (reranker, OCR, whisper) download weights from the internet once; after that they run offline. `doctor` reports which weights are present.

`is_local` for each provider is derived from the same check and drives the 🔒 Local / ☁ Cloud badge in the UI.

## 5. Model profiles

The installer picks a profile from total RAM (overridable with `--profile`):

| Profile | RAM | Chat | Vision | Embeddings | Whisper | `num_ctx` | Approx. download |
|---|---|---|---|---|---|---|---|
| `lite` | < 16 GB | `qwen3:4b` | off (OCR only) | `bge-m3` | `base` | 8,192 | ~4 GB |
| `standard` | 16–23 GB | `qwen3:8b` | `qwen3-vl:8b` | `bge-m3` | `small` | 16,384 | ~13 GB |
| `full` | ≥ 24 GB | `qwen3:14b` | `qwen3-vl:8b` | `bge-m3` | `medium` | 16,384 | ~18 GB |

Download sizes include the reranker (~2 GB) and OCR and whisper weights, and are estimates. Model tags are defaults, not requirements: any model available to the configured provider works, and the profile table is updated as better local models appear.

## 6. Prompt portability

- Prompts avoid model-specific chat-template features; the system prompt is plain text.
- **Thinking models** (e.g. Qwen3 in thinking mode): the adapter disables thinking for query rewrite (`think: false` on Ollama) and strips any `<think>…</think>` block from streamed output before it reaches the UI or citation parser. Thinking for answers is a setting (`chat.think`, default `false`, for latency).
- Citation validation ([05 §2.9](05-lld-retrieval-and-answering.md#29-citation-validation)) is the safety net for models that follow the citation format loosely.

## 7. Adding a provider

1. Implement the protocol(s) in `providers/<name>.py`.
2. Register it in `providers/__init__.py` with its config schema.
3. Add a contract test in `tests/providers/` using recorded HTTP fixtures (no live calls in CI).
4. Document its settings in this file.
