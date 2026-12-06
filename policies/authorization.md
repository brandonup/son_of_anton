# Policy: Authorization

**Scope:** All endpoints and operations that access user-owned resources.
**Origin:** Defect log — `acl-leak` category (10+ occurrences as of 2026-03-28). Pattern: implementers validate the resource exists but not that it belongs to the current user.
**Last updated:** 2026-04-08

---

## Why This Policy Exists

Authorization bypass (ACL leak) is a top-5 defect category. The consistent pattern: an endpoint takes a path parameter (agent_id, company_id, conversation_id), validates that the resource exists, but does not check that it belongs to the authenticated user. An attacker who guesses or enumerates IDs can access other users' data.

## Rules

1. **Ownership check must be the first DB query.** Before any business logic, side effects, or data reads — verify the resource belongs to `current_user.id`. No exceptions.

2. **404 for both nonexistent and not-owned.** Never return 403 for a resource the user doesn't own — that leaks existence. Return 404 uniformly.

3. **Check every path parameter.** If the endpoint takes `agent_id`, verify the agent belongs to the user. If it takes `conversation_id`, verify the conversation belongs to the user. If it takes both, verify both.

4. **Nested resources inherit ownership.** If a conversation belongs to a project, and a project belongs to a company, and the user owns the company — the ownership chain must be validated, not assumed.

5. **RLS is defense in depth, not the only layer.** Supabase RLS should enforce row-level access, but application-level ownership checks must also exist. Don't rely on RLS alone — application logic should be correct independently.

## Checklist

Before submitting code with path parameters:

- [ ] Every path param (agent_id, company_id, conversation_id, etc.) has an ownership check
- [ ] Ownership check is the **first** DB query in the handler
- [ ] Not-owned returns 404, not 403
- [ ] Nested resource ownership chains are validated
