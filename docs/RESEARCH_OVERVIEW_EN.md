# Research overview

The local retrieval pipeline combines lexical evidence, concept links and classification filters. The language model proposes drafts. CIV compares linguistic and structural features, semantic embeddings, constitutional context and international excerpts. Its eight sections cover summary, language, novelty, semantics, constitutional context, international evidence, recommendations and limitations.

The generation model documented in the project is Qwen3-4B-Instruct-2507. The semantic model is multilingual-e5-small. The application also uses local classification and adapter resources. No model weights are distributed in this package.

## Observations
The pilot used 30 queries across three documents and returned 89 positions. There were two empty results. Twelve punctuation variants and 15 K runs reuse queries. Of 19 saved CIV cases, 18 had zero textual coverage. Of 24 synthetic CIV calls, 16 had no international sources, four had partial indicators and four lacked direct corroboration. These observations do not measure legal accuracy.

In one overlap experiment, comparisons fell from 48 to 32. Runtime speed was not measured. Three classifier calls were recorded without device information. CPU was confirmed for the CIV research bench only.

## User workflow
Select a constitution, enter a topic and search. Review each proposed addition and its CIV evidence. Save or reject each decision. Assemble and save a revision, then export to DOCX, PDF, TXT or JSON. Independent legal review is required.

The Russian guide and scientific report provide further details. Independent expert validation and protected runtime acceptance remain pending.
