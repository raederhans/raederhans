# LawAI

A private legal and document-review workspace that connects case materials, source references, reviewer decisions, and exported work records.

**Stack:** Python, FastAPI, React, TypeScript, SQLite. The separate document-audit engine uses the OpenAI Agents SDK and document-parsing tools.

The workspace supports a review sequence: read the material, locate supporting evidence, record a review decision, track missing information, and export the current work. It builds on an existing audit engine whose original authorship is retained.

The static demonstration contains saved analysis and browser-based review interactions. It does not run new model analysis or OCR. Those capabilities require the corresponding configured backend services.

The source repository, internal screenshots, case files, and deployment links remain private. This overview does not claim sole authorship of the engine or production deployment.
