# Policy: Code Style

**Scope:** All code written across Son of Anton projects.
**Origin:** conventions.md (consolidated 2026-04-08)
**Last updated:** 2026-04-08

---

## Language Defaults

- **Python** for backend services, scripts, data pipelines, and GenAI application logic
- **TypeScript** (strict mode always on) for frontend and any Node.js services
- **React** for UI (functional components, hooks — no class components)
- No JavaScript without TypeScript. No exceptions.

## Python Style

Python 3.11+. `ruff` for linting/formatting. Type hints on all signatures. Pydantic for validation. No bare `except:`. Google-style docstrings.

## TypeScript Style

`strict: true` always. No `any` without comment. `const` over `let`, never `var`. Named exports over default. When `npx` is sandbox-blocked, use `./node_modules/.bin/<tool>` directly.

## Testing

- Every feature ships with tests
- Python: `pytest` with `pytest-asyncio` for async code
- TypeScript: `vitest` preferred; `jest` acceptable
- Coverage target: 80% minimum; 100% for core business logic
- Test file naming: `test_[module].py` or `[module].test.ts`

## API Design

- REST by default
- Versioning: `/api/v1/...`
- Error shape: `{ error: { code, message, details? } }`
- Validate inputs at the API boundary (Pydantic for Python, Zod for TypeScript)
