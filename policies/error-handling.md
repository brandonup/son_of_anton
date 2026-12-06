# Policy: Error Handling

**Scope:** All error handling in Python backend and TypeScript frontend code, plus where secrets go in outbound requests (rules 8–9, any language).
**Origin:** Defect log — `error-swallow` category (18+ occurrences as of 2026-03-28). Persisted despite being documented in conventions.md and agent memory files. Rules 8–9: BRA-84 (2026-12-06), where a Gemini key in request URLs could leak through fetch error text.
**Last updated:** 2026-12-06

---

## Why This Policy Exists

Error swallowing is the most frequent defect category in the project's history. It has been caught 18+ times across multiple sprints. Adding the rule to conventions.md and agent memory did not reduce occurrences — Gilfoyle continued catching it every sprint. This policy exists as the single authoritative source for error handling rules.

## Rules

### Backend (Python/FastAPI)

1. **Never return a default in a catch block on write operations.** No `return None`, `return []`, `return False` in a `try/except` on any operation that modifies data. Raise the exception or log-and-raise.

2. **No bare `except:`.** Always catch a specific exception type. If you must catch broadly, use `except Exception as e:` and log with `exc_info=True`.

3. **No `pass` in catch blocks.** Every catch block must either raise, log-and-raise, or return an explicit error response.

4. **No HTTP 200 for error conditions.** If the operation failed, return the appropriate error status code (400, 404, 422, 500).

5. **Read-path fail-open is acceptable ONLY when documented.** If a read operation fails gracefully (returns empty list, returns None), add a comment explaining why fail-open is the correct behavior. Example: background enrichment that shouldn't block the user.

### Frontend (TypeScript/React)

6. **Every `catch` block must show user-visible feedback.** Toast notification, inline error message, or redirect to an error state. No silent `console.error` only — the user must know something went wrong.

7. **Never swallow API errors in data fetching.** If a fetch/API call fails, surface it to the user or to a parent error boundary. Don't return stale data without indicating the refresh failed.

### Secrets in requests and error text (any language)

8. **Never put a secret in a request URL.** Send API keys and tokens in a header (`x-goog-api-key`, `Authorization`), never in a query string. Runtimes put the URL in their own error text (Deno's `fetch` does), so a key in the URL goes wherever that error goes: tool results, chat replies, HTTP 500 bodies and logs. Incident: BRA-84, Brain's Gemini calls.

9. **Send callers fixed error text, not an upstream library's message.** Say what failed ("embedding request failed") and keep the detail for the server log, with URLs and secret values replaced in case the error repeats one. Rules 6 and 7 still hold: the user learns that it failed, just not from the raw error string.

## Checklist

Before submitting code with error handling or outbound API calls:

- [ ] Every `try/except` on a write path raises or returns an error response
- [ ] No bare `except:` — specific exception types caught
- [ ] No `pass` in any catch block
- [ ] Frontend: every `catch` shows user-visible feedback
- [ ] Read-path fail-open has an explicit comment explaining why
- [ ] No secret in any request URL; keys and tokens go in headers
- [ ] Error text sent to a caller is fixed text, not a raw upstream message
