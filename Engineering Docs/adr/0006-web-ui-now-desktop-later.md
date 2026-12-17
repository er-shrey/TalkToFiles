# ADR-0006: Local web UI now, packaged desktop app later

- **Status:** Accepted
- **Date:** 2026-12-17

## Context
The first audience is developers; the eventual audience includes non-technical users who need an installer. Building a desktop shell first would slow down work on the parts that decide answer quality (ingestion and retrieval).

## Decision
- v1: Python backend (FastAPI) serving a React web UI on `127.0.0.1`, started with a script that opens the browser.
- Later (roadmap M6): wrap the same backend and UI in a **Tauri** desktop app, with the Python backend packaged as a sidecar and Ollama bundled or detected, plus a first-run wizard, auto-update and code signing.

## Consequences
- ✅ Fast iteration; the UI and API built now are reused unchanged in the bundle.
- ✅ Keeps the backend free of desktop-specific code.
- ❌ Packaging PyTorch-based Docling with PyInstaller is a known risk for M6; prefer ONNX models where possible to keep the bundle small and reliable.
- ❌ Code signing for macOS and Windows will need developer accounts and certificates at M6.
