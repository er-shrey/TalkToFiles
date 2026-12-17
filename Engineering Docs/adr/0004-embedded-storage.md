# ADR-0004: Embedded storage: SQLite + LanceDB

- **Status:** Accepted
- **Date:** 2026-12-17

## Context
The app needs bookkeeping (files, pages, jobs, chats, settings) and a search index (vectors plus keywords). It runs on one machine for one user, and must eventually be installable by non-technical people, so a database server is not acceptable.

Options considered:
- PostgreSQL + pgvector: needs a server.
- Qdrant, Weaviate or Elasticsearch servers: need a server.
- SQLite only with `sqlite-vec` + FTS5: simplest, but brute-force vector search slows down past roughly 100k–200k chunks.
- **SQLite + LanceDB:** both embedded (files on disk); LanceDB has ANN vector indexes and full-text search, and scales to millions of chunks.

## Decision
Use **SQLite** (WAL mode) for bookkeeping and **LanceDB** for chunks, vectors and full-text search. Both live in the data folder. All access goes through two small repository modules (`db/`, `index/`) so that a server database could replace them for a future team edition.

## Consequences
- ✅ Nothing to install or run; backup is a folder copy; reset is a folder delete.
- ✅ Hybrid (vector + keyword) search without a second engine.
- ❌ Two stores must be kept consistent; the worker treats LanceDB writes per file as replace-all (delete then insert) and records success in SQLite last, so a crash leaves the file queued for retry rather than half-indexed.
- ❌ One writer for LanceDB (the worker); the API only reads.
