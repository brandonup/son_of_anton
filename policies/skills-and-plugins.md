# Policy: Skills and Plugins

**Scope:** Creating, editing, or distributing skills and plugins for Claude Code and Cowork.
**Origin:** Multiple sessions of repeated mistakes — Brain plugin incident (30+ min wasted on a one-line fix), contradictory memory entries, wrong tools used.
**Last updated:** 2026-04-08

---

## Why This Policy Exists

The skill/plugin ecosystem has platform-specific behavior and known bugs that change between releases. Agents have repeatedly assumed they knew how it worked, built the wrong thing, then guessed at workarounds instead of researching. This wasted Brandon's time across multiple sessions.

## The Rule

**Any task involving skills or plugins → invoke `claude-code-guide` agent FIRST to verify current behavior. BEFORE writing any code or files.**

No exceptions. Even if you think you know. Research first, build second.

## Current Understanding (verify before relying)

| Goal | Tool | Output location |
|---|---|---|
| Skill for personal use (any client) | `/skill-creator` | `~/.claude/skills/` |
| Plugin for distribution to other users | `/create-cowork-plugin` | `.plugin` / `.zip` file |
| Customize existing plugin | `/cowork-plugin-customizer` | Modified plugin |

**Known platform behaviors (may change — always verify):**
- Cowork plugin upload may require `.zip` extension, not `.plugin` (known bug as of 2026-04-06)
- `/skill-creator` and `/create-cowork-plugin` are separate tools with separate discovery paths
- Skills in `~/.claude/skills/` may or may not appear in Cowork — verify current behavior before assuming

## Failure Loop to Avoid

1. Assume → 2. Build → 3. Fail → 4. Guess at workarounds → 5. Waste Brandon's time → 6. Eventually research and find a simple answer

**Break the loop at step 1.** Research first.

## Checklist

Before creating any skill or plugin:

- [ ] Clarified which app (Claude Code vs Cowork vs both)
- [ ] Invoked `claude-code-guide` to verify current installation method and file format
- [ ] Used the correct tool (`/skill-creator` vs `/create-cowork-plugin`)
- [ ] Tested in the target app
- [ ] Gave Brandon full absolute file paths, not partial paths
