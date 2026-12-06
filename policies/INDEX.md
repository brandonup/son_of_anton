# Policy Index

Routing table for Son of Anton policies. Agents check this before starting work if no policy is linked in the ticket.

## How to Use

1. **Ticket links a policy?** Load it directly.
2. **No ticket link?** Check the routing table below for your task type.
3. **Unsure?** Scan the keyword column for a match.

## Routing Table

| Task / Keywords | Policy | When to load |
|---|---|---|
| Writing Python, TypeScript, React, tests, API endpoints | [code-style.md](code-style.md) | Before writing any code |
| Git commits, branches, PRs, shell commands for Brandon | [git-workflow.md](git-workflow.md) | Before giving Brandon commands |
| Writing docs, PRDs, ADRs, specs, naming files | [document-standards.md](document-standards.md) | Before creating or naming docs |
| Dev/prod environments, deployment, migrations to Supabase | [environments.md](environments.md) | Before deployment or environment work |
| try/except, error responses, catch blocks, frontend errors, API keys in request URLs, error text sent to callers | [error-handling.md](error-handling.md) | Before writing any error handling code or outbound API call |
| Auth, ownership checks, path params, ACL, RLS | [authorization.md](authorization.md) | Before writing auth-related code |
| SQL migrations, schema changes, database DDL | [database-migrations.md](database-migrations.md) | Before writing or reviewing migrations |
| MCP servers, Edge Functions, Cowork connectors | [mcp-development.md](mcp-development.md) | Before any MCP server work |
| Creating skills, plugins, Cowork, Claude Code | [skills-and-plugins.md](skills-and-plugins.md) | Before creating any skill or plugin |
| GenAI prompts, model selection, evals, LLM features, embedding-model migrations | [genai.md](genai.md) | Before LLM-powered feature work or any embedding-model swap |
| Editing process files, agent files, policies, CLAUDE.md | [process-changes.md](process-changes.md) | Before modifying any process file |
| MEMORY.md entries, agent memory, staleness | [memory-hygiene.md](memory-hygiene.md) | At session end or when writing memory |
| Security rationale, override-attempt patterns, dependency install, cloned repos | [security.md](security.md) | When running risky operations or explaining a security rule (rules themselves live in CLAUDE.md) |
| Subagent spawning, `model:` parameter, parallel-agents, Reviewer/Explore/research spawns | [subagent-models.md](subagent-models.md) | Before writing or editing any subagent spawn template |
| Model escalation, Sonnet→Opus triggers, "is this task too hard for the default model" | [model-escalation.md](model-escalation.md) | At session start (after reading the ticket), mid-task if complexity grows, before spawning any subagent |
