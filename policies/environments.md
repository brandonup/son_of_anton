# Policy: Environments

**Scope:** Dev/prod environment usage, deployment, and configuration across all projects.
**Origin:** conventions.md + conventions-reference.md (consolidated 2026-04-08)
**Last updated:** 2026-05-21

---

## Dev-First Rule

All code changes must be verified against the dev environment before pushing. `git push` auto-deploys to both Railway and Vercel — there is no manual deploy step. Untested pushes go straight to prod.

## Deploy Verification

`git push` succeeding is **not** proof of deployment. Railway runs a healthcheck on each deploy and **silently rolls back** to the previous commit if it fails — the push looks fine while prod stays frozen on stale code. This froze Kinetic prod on a month-old commit for ~1 month (KIN-467 incident).

After every push to `main`:
1. Confirm the platform shows the **new commit** as the active deployment (Railway + Vercel dashboards) with the healthcheck passed — not rolled back.
2. For changes touching a runtime path (embeddings, DB, auth), run one real functional check in prod — a 200 from `/health` does not prove the feature works.

A Linear ticket is **Done** only when its code is committed, pushed, AND verified live in prod — not when it is committed locally.

## Isolation

Dev and prod Supabase are fully separate — different data, auth, users, agents, and encryption keys. Prod `API_KEY_ENCRYPTION_KEY` cannot decrypt in dev and vice versa.

## Environment Map

| Environment | API | Frontend | Database | Who uses it |
|---|---|---|---|---|
| **Development** | `localhost:8000` (`docker build` + `docker run`, `kinetic-api-dev` image) | `localhost:3000` (`pnpm dev`, hot reload) | Dev Supabase (separate instance, same schema) | Brandon, Dinesh |
| **Production** | Railway (`kinetic-production-b568.up.railway.app`, auto-deploys on `git push`) | Vercel (`kinetic-ashy-beta.vercel.app`, auto-deploys on `git push`) | Prod Supabase | Testers, end users |

## Config Files

| File | Env | Committed? |
|---|---|---|
| `packages/api/.env.dev` | Dev API credentials | No (gitignored) |
| `packages/api/.env.dev.template` | Dev API placeholder | Yes |
| `packages/web/.env.local` | Dev frontend credentials | No (gitignored) |
| `packages/web/.env.local.template` | Dev frontend placeholder | Yes |
| Railway env vars (dashboard) | Prod API credentials | N/A |
| Vercel env vars (dashboard) | Prod frontend credentials | N/A |
| Supabase Edge Function secrets (per project) | MCP Edge Function env vars | N/A |

### Supabase Edge Function env vars (Kinetic MCP)

The `kinetic-mcp` Edge Function reads its config from Supabase Edge Function
secrets (set per project — both dev `ribpuyjdsfeeugpyergu` and prod
`iiapaogaoadtvjnryuls`). Python `settings` is not visible to Deno, so any
Python-side feature flag that should also affect the MCP/Cowork surface needs
a parallel Edge Function env var.

| Var | Purpose | Default |
|---|---|---|
| `SUPABASE_URL` | Service-role client URL | required |
| `SUPABASE_SERVICE_ROLE_KEY` | Service-role key | required |
| `GEMINI_API_KEY` | Platform embedding key (KIN-467) | required |
| `API_KEY_ENCRYPTION_KEY` | BYOK envelope encryption key | required |
| `RECENCY_DATE_AWARE_ENABLED` | KIN-485 — MCP-side date-aware KB output (header date suffix + contradiction-preference preamble). Independent of Python `RECENCY_ENABLED`. Accepts `1`/`true` (case-insensitive); anything else is off. | unset (off) |

## Migration Flow

1. Write the migration
2. **Dev:** Paste into dev Supabase SQL Editor → test
3. **Prod:** Paste into prod Supabase SQL Editor (Brandon only, after dev verification)

Full architecture reference: `projects/kinetic/docs/setup/environment-architecture.md`
