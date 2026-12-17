# ADR-0001: Use retrieval-augmented generation, not fine-tuning

- **Status:** Accepted
- **Date:** 2026-12-17

## Context
Users want to ask questions about arbitrary files and get answers with references. The file set changes constantly as files are added, edited and deleted. Two broad approaches exist: fine-tune a model on the files, or retrieve relevant passages at question time and give them to a model (RAG).

## Decision
Use RAG. Files are parsed, chunked and indexed; at question time the most relevant chunks are retrieved and the model answers from them, citing them.

## Consequences
- ✅ Every answer can cite the file and page, slide or timestamp it came from. Fine-tuned weights cannot.
- ✅ New files are searchable seconds to minutes after they are added; deleted files disappear from answers immediately.
- ✅ Works with any model, including small local ones; no GPU training needed.
- ✅ Lower hallucination risk, because answers are grounded in retrieved text and can be validated.
- ❌ Answer quality is capped by parsing and retrieval quality, so ingestion and search need serious investment.
- ❌ Questions that need the whole corpus at once ("summarize everything") don't fit top-k retrieval; they need a separate map-reduce feature (roadmap M5).
- Fine-tuning remains an option later for *style or format* only, never as the knowledge store.
