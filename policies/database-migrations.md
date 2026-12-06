# Policy: Database Migrations

**Scope:** All SQL migrations across Son of Anton projects.
**Origin:** Defect log — `untested-infra` pattern (2026-03-24). 9 fragmented migration files shipped without platform validation. Missing functions, HNSW index exceeding Supabase 2000-dim cap, circular dependencies.
**Last updated:** 2026-05-23 (MCP apply_migration path, KIN-482)

---

## Why This Policy Exists

Migration files were shipped to Brandon without being tested against the target platform (Supabase). Local Postgres accepted syntax that Supabase rejected. Fragmented files created circular dependencies. The "fix-forward spiral" pattern emerged: each fix surfaced a new error, compounding frustration.

## Rules

1. **Single-file migrations.** Every migration is one self-contained SQL file. All dependencies (functions, extensions, types) must be created before first use within the same file. No cross-file references.

2. **Apply against dev Supabase before push.** Two equally-valid paths — pick whichever the project supports:
   - **(Preferred when available, e.g. Kinetic)** Apply via the Supabase MCP tools — `mcp__supabase__apply_migration` ships the SQL in one call; `mcp__supabase__execute_sql` invokes the function for the §2a verification gate. Same call shape applies to dev *and* prod project refs.
   - **(Fallback)** Paste the migration into the dev Supabase SQL Editor manually and confirm it runs without errors.

   Local Postgres is not sufficient either way — Supabase has platform-specific constraints (extension availability, index limits, function syntax) that local won't catch.

2a. **A function that was created is not a function that works.** `CREATE FUNCTION` succeeding proves nothing for plpgsql — bodies, and especially dynamic `EXECUTE format(...)` strings, are not checked until runtime. Every migration that creates or replaces a function/RPC must be **invoked with representative arguments** and confirmed to return the expected result before it ships. The KIN-476 `match_chunks` `operator does not exist: uuid = text` bug (migration `20260518000001`, fixed by `20260521000001`) shipped and broke prod KB search for days because the RPC was created but never called.

3. **Idempotent where possible.** Use `CREATE ... IF NOT EXISTS`, `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`. This allows safe re-runs.

4. **No ad-hoc patch files.** If a migration has a bug, fix the source migration file. Don't create a separate "fix" migration to patch the original.

5. **After second failed fix attempt: stop.** Do not continue the fix-forward spiral. Step back, diagnose ALL errors in the migration, and produce a single corrected file. See defect pattern: `fix-forward-spiral`.

6. **Non-atomic operations.** Any read-then-write sequence on the same row must use a transaction or single UPDATE with a WHERE clause. No separate SELECT then UPDATE — race conditions will occur under concurrent requests.

7. **Timestamp handling.** Never pass the string `"now()"` to Supabase `.insert()`/`.update()`. Use `datetime.utcnow().isoformat()` in Python or `DEFAULT` in the schema. The string literal `"now()"` is stored as text, not evaluated as SQL.

## Checklist

Before shipping a migration (push to main, or hand off to Brandon):

- [ ] Single self-contained file — no cross-file dependencies
- [ ] Applied against dev Supabase (MCP `apply_migration` or SQL Editor paste) — runs without errors
- [ ] Any function/RPC created or replaced was **invoked** with representative args (via `mcp__supabase__execute_sql` or SQL Editor) — not just created
- [ ] Idempotent: uses IF NOT EXISTS where applicable
- [ ] No separate patch files — fixes go in the source migration
- [ ] Schema spec (`db-schema-spec.md`) updated to match
