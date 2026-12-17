# Architecture Decision Records

Each record captures one significant decision: the context, what was decided, and its consequences. Records are never rewritten after acceptance; a change of mind gets a new record that supersedes the old one.

| # | Decision | Status |
|---|---|---|
| [0001](0001-rag-not-fine-tuning.md) | Use retrieval-augmented generation, not fine-tuning | Accepted |
| [0002](0002-swappable-model-providers.md) | Local-first, swappable model providers | Accepted |
| [0003](0003-native-install-scripts.md) | Native install scripts instead of Docker | Accepted |
| [0004](0004-embedded-storage.md) | Embedded storage: SQLite + LanceDB | Accepted |
| [0005](0005-document-parsing-and-ocr.md) | Docling with a per-page OCR escalation ladder | Accepted |
| [0006](0006-web-ui-now-desktop-later.md) | Local web UI now, packaged desktop app later | Accepted |

Template for new records: copy any existing file, number it next, and set status to *Proposed* until agreed.
