# Policy: Memory Hygiene

**Scope:** All MEMORY.md entries, agent memory files, and session-end memory updates.
**Origin:** conventions.md + conventions-reference.md (consolidated 2026-04-08)
**Last updated:** 2026-04-08

---

## MEMORY.md Entry Rules

Keep MEMORY.md small. Bloated memory files degrade agent performance.

- **Max 2 sentences per entry.** If you need more, write a doc and reference it.
- **Never duplicate spec content.** Format: `[Topic] decided. See [doc].`
- **Delete superseded entries** outright.
- **At session end**, compress any entry you wrote that exceeds 2 sentences.

## Agent Memory File Cap

Agent memory files (`agents/*-memory.md`) must stay under **40 lines**. When a file exceeds 40 lines at session end, archive the oldest entries to `agents/{agent}-memory-archive.md`. Archive files are read on demand, not loaded by default.

## Agent Memory: Lessons Only, Not State

Agent memory files must contain only **lessons and gotchas** — things that change future behavior. Examples:

- **Good (lesson):** "Supabase `.single()` throws PGRST116 when 0 rows match — use `.maybe_single()` for ownership checks."
- **Bad (state):** "MCP is configured via `claude_desktop_config.json`." — This describes how something works *right now* and becomes wrong the moment it changes. It belongs in docs or MEMORY.md, not agent memory.

**Test:** "If the platform changed tomorrow, would this entry mislead an agent?" If yes, it's a state description — don't store it in agent memory.

## MEMORY.md State Entries: Tie to Source

When MEMORY.md describes implementation status, reference the ticket that established it (e.g., "KIN-428"). When a later ticket changes the same area, the old description must be updated or deleted in the same session.

## Staleness Sweep at Session End

If a session changed how a feature works (new implementation, replaced an approach, changed a config method), the retrospective must scan all memory files for references to the old behavior and update or delete them. Do not leave stale entries for a future session — the session that makes the change owns the cleanup.
