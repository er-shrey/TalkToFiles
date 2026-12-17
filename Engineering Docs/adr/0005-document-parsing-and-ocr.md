# ADR-0005: Docling with a per-page OCR escalation ladder

- **Status:** Accepted
- **Date:** 2026-12-17

## Context
Real-world folders contain scanned PDFs, slide decks made of screenshots, PDFs that mix a text layer with images of text, PDFs whose text layer is garbled, photos of documents, and complex tables. Deciding per *file* is wrong: one PDF can have typed pages, scanned pages and screenshots.

## Decision
- Use **Docling** as the main parser (PDF, DOCX, PPTX, XLSX, HTML, images). It provides layout analysis, reading order, table structure, OCR integration and structure-aware chunking.
- Before parsing, **classify each page** with PyMuPDF: `text`, `scanned`, `mixed`, or `broken_text_layer`.
- Apply an **escalation ladder** per page:
  1. Use the text layer when it is good.
  2. Run OCR on scanned pages, broken text layers, and image regions inside text pages: **Apple Vision (ocrmac)** on macOS when available, otherwise **RapidOCR**; Tesseract as an optional fallback.
  3. Send the page to the **vision model** (default `qwen3-vl:8b`) when OCR confidence is low or the page is mostly a table or handwriting, within a per-file budget.
- Caption charts, diagrams and photos with the vision model so they are searchable by meaning.

Details: [04-lld-ingestion](../04-lld-ingestion.md).

## Consequences
- ✅ Scanned, mixed and broken pages are all handled, and the record of how each page was read is kept for the UI and for debugging.
- ✅ Expensive vision-model calls are used only where they help.
- ❌ Docling pulls in PyTorch and layout models (large install, slower first run).
- ❌ OCR engines differ by platform, so results can differ slightly between macOS and other OSes; evaluation runs on both.
