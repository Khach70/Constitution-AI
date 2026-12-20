# CONSTITUTION AI 2.0 GLOBAL

Local constitutional research assistant. Stable research baseline **2.0.16**. This repository staging contains documentation and research summaries. The protected application, source, models, corpus and installers are excluded.

The application supports selecting a constitution, searching articles, reviewing proposed additions and alternatives, inspecting CIV findings, saving and reopening revisions, and exporting DOCX, PDF, TXT and JSON. A researcher decides which additions to accept. Outputs require independent legal review.

## Architecture
The local corpus and indexes supply article identities and text. Retrieval combines lexical and concept signals and can merge query branches. The local language model proposes research drafts. CIV evaluates structure, language, semantic similarity, constitutional context and international source evidence. The interface presents the findings and preserves user decisions. Similarity alone does not establish legal equivalence.

The documented model family includes Qwen3-4B-Instruct-2507 for generation and multilingual-e5-small for semantic representations. Local adapters and classification components may also be used. Exact deployed revisions and redistribution rights must be verified before distributing any weights. No weights are included here.

## Start here
- [Russian documentation](README_RU.md)
- [User guide](docs/USER_GUIDE.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Scientific report](docs/SCIENTIFIC_REPORT.md)
- [Demonstrations](docs/DEMONSTRATIONS.md)
- [Licensing and citation](docs/LICENSING.md)
- [Change history](CHANGELOG.md) · [Roadmap](ROADMAP.md)

## Status
Version 2.0.16 is the stable research baseline. The owner confirmed technical acceptance and installation. Closing the browser window directly may leave background processes; use the application shutdown button. WINDOW_CLOSE is planned for a future update. Independent expert validation remains pending. Production readiness is not claimed. This documentation package does not install or run the application.


[Руководство пользователя 2.0.16](docs/USER_MANUAL_RU.pdf) · [Markdown](docs/USER_MANUAL_RU.md)
