# Policy: Process Changes

**Scope:** Any modification to process files (CLAUDE.md, agent files, policies, linear-workflow.md).
**Origin:** process.md § Change Protocol (consolidated 2026-04-08)
**Last updated:** 2026-04-08

---

## Policy Creation

**Owner:** Richard (diagnosis + drafting), Brandon (approval)

**Trigger:** A defect category hits 3+ occurrences, a process friction is identified, or Brandon requests a process change.

**Skill:** `write-policy` — gates every policy on evidence (3+ occurrences), uniqueness (no existing rule covers it), and enforceability (pass/fail check). Prevents policy bloat.

**Target files:** `policies/`, agent files (`agents/*.md`), `CLAUDE.md`.

**Never without Brandon's approval:** Agent constraint changes, workflow stage changes, security policy changes.

## Change Protocol

When modifying any process file:

1. **Check for dependents.** Identify all files that reference the file you're changing. Grep for the filename across `agents/`, `policies/`, `CLAUDE.md`, and the skills directories.
2. **Update dependents.** If you rename a section header, change an agent name, remove a workflow step, or restructure a file — update every file that references it.
3. **Verify with a sweep.** After changes, grep for the old term/name/reference to catch stragglers.

## Policy File Format

All policy files follow this structure:

```markdown
# Policy: [Name]

**Scope:** What this covers
**Origin:** Where the rules came from (defect pattern, convention, incident)
**Last updated:** Date

---

## Why This Policy Exists (if born from a defect pattern)

## Rules

## Checklist (if applicable)
```

## When to Split a Policy

If a policy file exceeds ~200 lines, split it into focused sub-policies. Each sub-policy is a separate file in `policies/`. Update `INDEX.md` with the new routing entries.
