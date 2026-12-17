# 09 · LLD: Install, Start and Doctor Scripts

| | |
|---|---|
| Status | Draft v0.1 |
| Code | `scripts/` |
| Related | [ADR-0003](adr/0003-native-install-scripts.md) |

## 1. Goals

- A developer on a clean macOS, Linux or Windows machine runs **one script** and ends with a working app.
- **Idempotent:** re-running skips what is already installed and repairs what is missing.
- **Transparent:** each step prints what it is doing and why; anything needing admin rights or a large download asks first.
- **No surprise system changes:** prefer per-user installs; never change shell profiles silently.

## 2. Files

```
scripts/
├── install.sh      # macOS + Linux (bash, POSIX-friendly where possible)
├── install.bat     # Windows entry point: runs install.ps1 with -ExecutionPolicy Bypass for this process only
├── install.ps1     # Windows logic
├── start.sh / start.bat
├── doctor.sh / doctor.bat    # thin wrappers over `talktofiles doctor`
└── lib/            # shared helpers (logging, prompts, OS detection)
```

## 3. Install steps

| # | Step | macOS | Linux | Windows |
|---|---|---|---|---|
| 1 | Detect OS, CPU architecture, RAM, free disk | `uname`, `sysctl` | `uname`, `/proc/meminfo` | `Get-CimInstance` |
| 2 | Check free disk ≥ profile size + 5 GB | | | |
| 3 | Package manager | Homebrew if present; if missing, offer to install it or fall back to direct installers | apt / dnf / pacman detected | `winget` (built into Windows 10/11) |
| 4 | **uv** | Official installer (per-user) | Official installer (per-user) | Official PowerShell installer (per-user) |
| 5 | **Python 3.12** | `uv python install 3.12` (managed by uv; the system Python is untouched) | same | same |
| 6 | **Ollama** | `brew install ollama` or the official app | Official Linux install script (asks for `sudo`, explains why: system service) | `winget install Ollama.Ollama` |
| 7 | **ffmpeg** | `brew install ffmpeg` | package manager | `winget install Gyan.FFmpeg` |
| 8 | **Tesseract** (optional, `--with-tesseract`) | `brew install tesseract` | package manager | `winget install UB-Mannheim.TesseractOCR` |
| 9 | **Node.js 20+** (to build the UI) | brew | NodeSource or distro package | `winget install OpenJS.NodeJS.LTS` |
| 10 | Python dependencies | `uv sync` in `backend/` (adds `ocrmac` extra on macOS; CUDA wheels on Linux/Windows with an NVIDIA GPU) | | |
| 11 | Build UI | `npm ci && npm run build` in `frontend/` | | |
| 12 | Data folder | Create `<data>/` layout and `talktofiles.toml` from `talktofiles.example.toml` with the profile's models | | |
| 13 | Start Ollama if not running | `ollama serve` in the background, or the app | systemd service | Ollama app |
| 14 | **Models** | Show the list with sizes for the profile; ask once; `ollama pull` each with progress. Pre-download reranker, OCR and whisper weights | | |
| 15 | `doctor` | Run all checks; print a summary and the next command | | |

Each step is a function that **checks first** (`command -v`, version check, model present) and only acts if needed.

### 3.1 Flags

| Flag (sh / ps1) | Effect |
|---|---|
| `--profile lite|standard|full` / `-Profile` | Override RAM-based profile |
| `--yes` / `-Yes` | Answer yes to all prompts (CI and unattended installs) |
| `--no-models` / `-NoModels` | Skip model downloads |
| `--with-tesseract` / `-WithTesseract` | Install Tesseract |
| `--data-dir PATH` / `-DataDir` | Custom data folder (written to the start scripts' environment file) |
| `--dry-run` / `-DryRun` | Print what would be done, change nothing |

### 3.2 Output style

```
TalkToFiles installer
  System: macOS 15 · Apple Silicon · 24 GB RAM · 210 GB free → profile: full

  ✓ uv 0.9.x                   already installed
  ✓ Python 3.12                already installed (managed by uv)
  ✓ Ollama                     already installed
  → ffmpeg                     installing with Homebrew…  done
  – Tesseract                  skipped (optional; use --with-tesseract)
  → Python packages            installing…  done
  → Web UI                     building…  done

  Models to download (about 18 GB):
    qwen3:14b        9.3 GB   chat
    qwen3-vl:8b      6.1 GB   reading scanned pages and images
    bge-m3           1.2 GB   search
    reranker         2.3 GB   search quality
  Download now? [Y/n]
```

Exact versions and sizes in the output are filled in at runtime.

### 3.3 Failure handling

- Any failed step stops the script with: what failed, the command that failed, its last 20 lines of output, and a suggested fix.
- Partial state is safe: re-running continues from the first incomplete step.
- Logs go to `<data>/logs/install-<timestamp>.log`.

## 4. Start

`start.sh` / `start.bat`:

1. Load the optional environment file `<data>/.env` (`TTF_*` variables, API keys).
2. Ensure Ollama is reachable when any role uses it; start it if not.
3. `uv run talktofiles serve`, which starts the API and worker processes ([03 §2](03-architecture.md#process-model-developer-version)).
4. Wait for `/api/v1/health`, then open `http://127.0.0.1:8765` in the default browser (`--no-browser` to skip).
5. `Ctrl+C` stops both processes cleanly; the worker finishes or releases its current job.

Developer mode: `talktofiles serve --dev` runs the API with auto-reload and expects `npm run dev` (Vite on port 5173, proxying `/api`).

## 5. Doctor

`talktofiles doctor` (also `GET /api/v1/doctor`) checks:

| Check | Pass condition | Fix hint |
|---|---|---|
| Python | 3.12.x via uv | Re-run installer |
| Packages | Import of key packages works; `parser_version` matches | `uv sync` |
| Data folder | Exists, writable, free space ≥ 2 GB | Free space or set `--data-dir` |
| SQLite | Opens; migrations current; integrity check | — |
| LanceDB | Opens; embed model matches config | Re-index from Settings |
| Ollama | Reachable at configured URL | Start Ollama |
| Models | Each configured model available (`/api/tags`) | `ollama pull <model>` |
| Model round trip | Chat, vision and embeddings respond within timeouts | Check model name, memory |
| Reranker / OCR / whisper weights | Present in cache | Re-run installer (needs internet once) |
| ffmpeg | On PATH, version ≥ 5 | Re-run installer |
| OCR engine | Configured engine importable (`ocrmac` on macOS, RapidOCR, Tesseract binary) | — |
| Port | 8765 free, or used by TalkToFiles itself | Set `server.port` |
| Privacy | `local_only` on and all roles local, or a clear note of which roles use the cloud | — |
| Watched folders | Exist and readable | Fix path in Settings |

Output: one line per check with ✓ / ⚠ / ✕, then a summary. Exit code 0 when no ✕.

## 6. Uninstall

`talktofiles uninstall` (documented, not automatic):
- Deletes the data folder after confirmation (user files in watched folders are never touched; `inbox/` is kept unless `--include-inbox`).
- Prints commands to remove Ollama models and the tools the installer added, without running them, since the developer may use them elsewhere.

## 7. Testing the scripts

| Platform | How |
|---|---|
| macOS (Apple Silicon) | Real machine; clean user account for first-install runs |
| Linux | GitHub Actions `ubuntu-latest` plus a Fedora container, with `--yes --no-models` and a separate job that pulls a tiny model |
| Windows | GitHub Actions `windows-latest` with `-Yes -NoModels`, plus a manual run on a real Windows 11 machine before each milestone |

Static checks: `shellcheck` for `.sh`, `PSScriptAnalyzer` for `.ps1`.
