# Policy: Document Standards

**Scope:** All documents written across Son of Anton projects.
**Origin:** conventions.md (consolidated 2026-04-08)
**Last updated:** 2026-04-08

---

## File Naming

- Lowercase, hyphen-separated: `prd-decision-review.md`, `adr-001-database-choice.md`
- ADRs numbered sequentially: `adr-001-`, `adr-002-`, etc.
- PRDs named by feature: `prd-[feature-name].md`
- Reviews date-prefixed: `2026-03-09-auth-review.md`

## Document Status

All PRDs and ADRs must have a status header: `Draft | In Review | Approved | Deprecated`

## Markdown

H2 for top-level, H3 for subsections. Tables for comparisons. No padding paragraphs.

## Prompts in Responses

When Brandon asks for a prompt (system prompt, user prompt, LLM instruction, agent instruction), always deliver it as a fenced markdown code block. Never use a table. Tables are not copy-pasteable as prompt text.
