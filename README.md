# CONSTITUTION AI 2.0 GLOBAL — KHACHSTD

![CAI logo](images/logo.png)

Local constitutional research assistant. Stable research baseline **2.0.16**. This repository staging contains documentation and research summaries. The protected application, source, models, corpus and installers are excluded.

The application supports selecting a constitution, searching articles, reviewing proposed additions and alternatives, inspecting CIV findings, saving and reopening revisions, and exporting DOCX, PDF, TXT and JSON. A researcher decides which additions to accept. Outputs require independent legal review.

**Author:** Khachatur Poghosyan · **KHACHSTD**

## Architecture
The local corpus and indexes supply article identities and text. Retrieval combines lexical and concept signals and can merge query branches. The local language model proposes research drafts. CIV evaluates structure, language, semantic similarity, constitutional context and international source evidence. The interface presents the findings and preserves user decisions. Similarity alone does not establish legal equivalence.

The project inventory includes Qwen3.5-9B with a generation adapter, Qwen3-4B-Instruct-2507 with earlier generation and classification adapters, and multilingual-e5-small for semantic representations. The inventory describes resources and does not establish which adapter ran in every session. Exact deployed revisions and redistribution rights must be verified before distributing any weights. No weights are included here.

## Start here
- [Russian documentation](README_RU.md)
- [User guide](docs/USER_GUIDE.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Scientific report](docs/SCIENTIFIC_REPORT.md)
- [Demonstrations](docs/DEMONSTRATIONS.md)
- [Licensing and citation](docs/LICENSING.md)
- [Change history](CHANGELOG.md) · [Roadmap](ROADMAP.md)

## Citation

Khachatur Poghosyan. *Constitution AI 2.0 GLOBAL*, version 2.0.16, 2026. See [CITATION.cff](CITATION.cff).

## Status
Core functionality was accepted by the owner for the research baseline. Independent expert validation is pending. Production readiness is not claimed. Protected GUI launch, independent CPU/GPU hardware acceptance and protected PDF opening remain subject to runtime evidence. This documentation package does not install or run the application.

The substantive CIV screenshot for 2.0.16 and the original CAI logo await verification. The guide shows the available candidate screen with no finding.

Copyright © 2026 Khachatur Poghosyan. All rights reserved.
