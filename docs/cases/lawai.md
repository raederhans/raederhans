# LawAI

A private, case-centred workspace for legal and document review. It connects case materials, the paragraphs that support each finding, reviewer decisions, missing-evidence follow-ups and exported work records.

**Stack:** Python, FastAPI, React, TypeScript, SQLite. The separate document-audit engine uses the OpenAI Agents SDK and document-parsing tools.

![Review screen: pending findings on the left, the cited source paragraph highlighted on the right](../../assets/projects/lawai-evidence.webp)

## How a matter moves through the workspace

1. **Open a matter** and collect its materials, sessions and work products in one place.
2. **Read and review.** Each finding cites the material paragraphs behind it. A reviewer accepts it, rejects it or asks for more evidence, and the history of each decision is kept.
3. **Follow up.** Missing evidence becomes a to-do on the matter, grouped as *to supply*, *to review*, *in progress* and *done*.
4. **Research.** Legal research briefs separate confirmed sources from those still to check, and show each statute's effective date where the text states it.
5. **Deliver.** Drafts, evidence catalogues (CSV or Word) and the matter's work record export as drafts for a lawyer to finish.

| Matter to-dos | Research brief |
| --- | --- |
| ![Matter detail with to-dos grouped by status](../../assets/projects/lawai-matter.webp) | ![Research brief with source counts and review status](../../assets/projects/lawai-research.webp) |

## Recent work (October 2026)

- Chat and assistant sessions bind to a matter, and what they hand off is filed under that matter automatically.
- AI usage is grouped by matter and module, with an optional soft budget per matter that warns at 80% and 100% without blocking work.
- Material review keeps its review history when inputs change, and can compile and export an evidence catalogue.
- Statute effective dates are parsed from the source text. A diff report lists what changed between two index builds and which research packs cite the changed documents.

## Samples shown here

The screenshots come from the offline demo build. It contains three cases:

- **Service-fee dispute:** fictional materials (contract, payment receipt, supplementary statement).
- **Private lending, repayment evidence:** based on a public guiding-case summary from China's Supreme People's Procuratorate (Guiding Case No. 154).
- **Singapore invoice allocation:** based on a public Singapore Court of Appeal judgment ([2015] SGCA 71).

The demo shows saved analysis and lets you review it in the browser. It does not run new model analysis or OCR; those need the configured backend services.

## Boundaries

The source repository, real case files and deployment links remain private. LawAI builds on an existing document-audit engine whose original authorship is retained; this overview does not claim sole authorship of that engine or any production deployment.
