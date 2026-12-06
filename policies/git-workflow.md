# Policy: Git Workflow

**Scope:** All git operations and commands given to Brandon.
**Origin:** conventions.md (consolidated 2026-04-08)
**Last updated:** 2026-04-08

---

## Commit Messages

Format: `[type]: [imperative description]`

Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`

One commit per logical change. Don't batch unrelated changes. Don't commit commented-out code.

## Branches

- `main` is always deployable
- **Agent commits and pushes directly to `main`. No feature branches, no PRs.** This was Brandon's explicit directive (2026-05-23). Railway auto-deploys from `main`.
- Pre-commit code review happens in-session via the Reviewer agent (per `agents/reviewer.md`) — there is NO post-commit human gate. Reviewer is load-bearing.
- Force-push, mirror-push, all-branches-push, branch deletion of main/master, and delete-main (`:main`) are still hard-blocked at the settings.json layer.
- If the sandbox blocks an operation, write a shell script to `/private/tmp/claude-501/` and tell Brandon to run it immediately.

## PRs / Code Review

- **Never run `gh pr create`.** It is hard-blocked in `settings.json` (`Bash(gh pr create*)` denied).
- Pre-commit code review by the Reviewer agent replaces the PR-review gate. Invoke Reviewer before any commit per `agents/dinesh.md` / `requesting-code-review` skill.
- If a change is risky enough that human approval is genuinely needed before it lands, stop and flag it to Brandon in the chat — do NOT route it through a PR.

## Commands for Brandon

**Every shell command must include the directory.** Either start with `cd /path && ` or make it obvious from context. Brandon runs commands from wherever his terminal is — without the directory, the command runs in the wrong place and wastes time.

**Every deliverable goes in a fenced code block** — ready to copy. Never say "see the file at X" or "run the command at Y." Paste the actual content.

**Correct:**
```
cd ~/kinetic && git add packages/api/routes/agents.py && git commit -m "feat: add agent activation endpoint"
```

**Incorrect:** `git add packages/api/routes/agents.py` (no directory)

## No Placeholders — Look Up Real Values

Never put a placeholder like `<your-project-ref>`, `<agent-id>`, or `YOUR_KEY_HERE` in a command if the actual value can be found. Check these sources in order:

1. **Project MEMORY.md** — Supabase project refs, URLs, team IDs
2. **Auto-memory reference files** — stored values (e.g., Supabase refs, Linear team, GitHub repo)
3. **Config files in the repo** — `.env.example`, `docker-compose.yml`, `vercel.json`, deployment docs
4. **The database** — agent IDs, user IDs, company IDs (query via Supabase MCP or API)
5. **Linear** — ticket IDs, cycle numbers

Only use a placeholder if the value genuinely cannot be determined. Mark unavoidable placeholders: `⚠️ BRANDON: replace <value> with ...`

**Correct:**
```bash
supabase functions deploy kinetic-mcp --no-verify-jwt --project-ref iiapaogaoadtvjnryuls
```

**Incorrect:**
```bash
supabase functions deploy kinetic-mcp --no-verify-jwt --project-ref <your-project-ref>
```
