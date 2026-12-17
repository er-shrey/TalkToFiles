# ADR-0003: Native install scripts instead of Docker

- **Status:** Accepted (supersedes an earlier idea of a Docker dev setup)
- **Date:** 2026-12-17

## Context
A Docker setup was considered for the developer version. On macOS, Docker runs a Linux VM that **cannot use the Apple Silicon GPU**, so local models in the container run on CPU only (roughly 5–10× slower), and macOS-only OCR (Apple Vision) is unavailable. File-system events through Docker's macOS folder mounts are also unreliable. The long-term goal is a native desktop app, so Docker would be a detour.

## Decision
Provide native install scripts:
- `scripts/install.sh` for macOS and Linux.
- `scripts/install.bat` (a thin wrapper) plus `scripts/install.ps1` (the logic) for Windows.

They install `uv` (which provides Python 3.12), Ollama, ffmpeg, optional Tesseract and Node.js, set up the project, pull models after confirmation, and run `doctor`. See [09](../09-lld-install-and-setup.md).

## Consequences
- ✅ Full GPU acceleration for local models; Apple Vision OCR available on Mac.
- ✅ The same native setup becomes the base of the later desktop bundle.
- ❌ Three OS paths to maintain and test; Windows needs CI and a real-machine check.
- ❌ The scripts touch the developer's system (package managers); they must be idempotent, explain each step, and avoid `sudo` unless the package manager needs it.
