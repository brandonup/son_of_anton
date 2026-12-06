# Policy: GenAI Development

**Scope:** All LLM-powered features, prompt management, model selection, and evals.
**Origin:** conventions-reference.md (consolidated 2026-04-08)
**Last updated:** 2026-04-08

---

## Prompt Management

- Prompts are code. Version-control them.
- No hardcoded prompts in application logic — use a prompts module
- Every prompt gets an ID and version: `decision-review-v1`, `signal-extract-v2`

## Model Selection

- Default to the smallest model that handles the task reliably
- Document model choices and rationale in the relevant ADR

## Evals

- Every LLM-powered feature needs at least a basic eval before shipping
- Store evals in `projects/[project-name]/evals/`

## Embedding-Model Migrations

When changing the platform embedding model (e.g. OpenAI ↔ Gemini), retune *all* similarity-based gates AND audit dependent assets. **Different embedding models have different similarity-score distributions** — thresholds tuned for one will misfire on another (`text-embedding-3-large`'s wide range vs `gemini-embedding-001`'s compressed range was the KIN-497 incident; off-topic scored 0.55 on Gemini where it would have been 0.15 on OpenAI, so the 0.3 floor admitted everything).

**Required checklist before declaring the migration shipped:**

1. **Retune every similarity threshold.** Sweep against a fresh eval dataset at {old, old+0.1, ..., old+0.5}, pick the lowest value that satisfies launch bars. Currently in scope:
   - `app/core/config.py` `SIMILARITY_THRESHOLD` (RAG retrieval gate)
   - `app/services/rag/framework_selection.py` `FRAMEWORK_MIN_SIMILARITY` and `HIGH_CONFIDENCE_THRESHOLD` (framework selection gates)
   - Any future `*_THRESHOLD` constant against a similarity score
2. **Regenerate eval datasets.** `should_retrieve` / `expected` UUIDs and synthetic queries are tied to the old corpus state — regenerate via `generate_dataset.py` against the current production corpus.
3. **Update test fixtures.** Unit tests using mock similarity values (e.g. `tests/test_framework_selection.py`) must be retuned to the new regime or they will fail on values that used to be above the gate.
4. **Audit eval metric definitions.** Threshold change can interact with metric choice — KIN-497 needed to switch `precision_at_8` from chunk-level to doc-level because the new (denser-output) retrieval was finding multiple topically-relevant docs that chunk-level p@8 mis-counted as false positives.
5. **Publish a new eval baseline.** New baseline report goes in `docs/evals/YYYY-MM-DD-kin###-<eval-name>-<model>.md`. Mark the pre-migration baseline as `Status: Stale plan — pending re-run` rather than deleting (audit trail).
6. **Reference incident:** KIN-497 (Gemini retune) is the worked example.
