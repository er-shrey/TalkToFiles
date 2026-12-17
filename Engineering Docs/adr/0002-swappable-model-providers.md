# ADR-0002: Local-first, swappable model providers

- **Status:** Accepted
- **Date:** 2026-12-17

## Context
Privacy favours local models (Ollama). Local models are weaker than hosted frontier models, and hardware varies widely. Users may want a hosted model for harder questions, and the best local model changes every few months.

## Decision
- Define one provider interface per role: **chat**, **vision**, **embeddings** (the reranker, OCR and speech-to-text run in-process).
- Ship adapters for **Ollama** (native API, needed for model pulls and embeddings), any **OpenAI-compatible** endpoint (Ollama `/v1`, LM Studio, vLLM, OpenAI, OpenRouter and others), and **Anthropic**.
- Each role is configured independently (base URL, model, key).
- Default: all roles local via Ollama, with `privacy.local_only = true`, which rejects non-local endpoints.

## Consequences
- ✅ Changing models is configuration, not code.
- ✅ Users can mix, e.g. local embeddings and vision with a hosted chat model; only the retrieved passages and the question go to the hosted model.
- ✅ Embeddings stay local by default, so switching the chat provider never forces a re-index.
- ❌ Prompts must work across model families; the citation format and validation are designed to tolerate weaker instruction-following.
- ❌ Changing the **embedding** model requires a full re-index; the UI must make that explicit.
