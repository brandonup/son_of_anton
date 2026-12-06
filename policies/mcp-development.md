# Policy: MCP Server Development

**Scope:** All projects building MCP servers — Kinetic, Brain, and any future project.
**Origin:** KIN-464 post-incident (Cowork connector breakage from hand-rolled MCP implementation).
**Last updated:** 2026-04-06

---

## 1. Always Use the Official MCP SDK

**Rule:** Never hand-roll MCP JSON-RPC. Use `@modelcontextprotocol/sdk` with the appropriate transport adapter.

**Why:** Kinetic shipped a hand-rolled JSON-RPC implementation (KIN-433) that worked initially but broke when Cowork tightened MCP protocol compliance. The hand-rolled server returned 405 for GET requests — the MCP Streamable HTTP spec requires GET for the SSE stream. The official SDK handles this and all other protocol edge cases automatically. Diagnosing and porting took a full session (KIN-464).

**Stack for Supabase Edge Functions (Deno):**

```
@modelcontextprotocol/sdk  — McpServer, tool/prompt registration
@hono/mcp                  — StreamableHTTPTransport (Hono adapter)
hono                       — HTTP routing
zod                        — Input schema validation
```

**Stack for Node.js servers:**

```
@modelcontextprotocol/sdk  — McpServer
express or hono            — HTTP routing
@modelcontextprotocol/sdk/server/streamableHttp.js — StreamableHTTPServerTransport
zod                        — Input schema validation
```

**Reference implementation:** `projects/brain/supabase/functions/open-brain-mcp/index.ts`

---

## 2. Accept Header Patch is Mandatory

**Rule:** Every MCP server must patch the `Accept` header for clients that omit `text/event-stream`.

**Why:** Claude Desktop and Cowork connectors don't always send `Accept: text/event-stream`, which `StreamableHTTPTransport` requires to negotiate the response format. Without the patch, the transport falls back to JSON responses that the client may not handle correctly — or rejects the request entirely.

**Implementation (Deno/Hono):**

```typescript
if (!c.req.header("accept")?.includes("text/event-stream")) {
  const headers = new Headers(c.req.raw.headers);
  headers.set("Accept", "application/json, text/event-stream");
  const patched = new Request(c.req.raw.url, {
    method: c.req.raw.method,
    headers,
    body: c.req.raw.body,
    // @ts-ignore -- duplex required for streaming body in Deno
    duplex: "half",
  });
  Object.defineProperty(c.req, "raw", { value: patched, writable: true });
}
```

Place this **after auth** and **before** `transport.handleRequest(c)`.

---

## 3. Supabase Edge Function Deploy Flags

**Rule:** Always deploy with `--no-verify-jwt` when the function uses custom auth (not Supabase Auth JWTs).

```bash
supabase functions deploy <function-name> --no-verify-jwt --project-ref <ref>
```

**Why:** Without `--no-verify-jwt`, Supabase's API gateway rejects all requests that don't carry a valid Supabase JWT in the Authorization header. MCP servers use their own Bearer tokens (`mcp_` prefix), not Supabase JWTs. The flag must be included on **every deploy** — it does not persist from previous deployments.

**Failure mode:** The Edge Function deploys successfully but returns auth errors to all clients. Logs show zero invocations because the gateway rejects before the function runs.

---

## 4. Static vs. Dynamic Tool/Prompt Registration

**Rule:** If tools and prompts are the same for all users, create `McpServer` once at module level (singleton). If prompts or tools vary per user, create `McpServer` per request inside the handler.

| Pattern | When to use | Example |
|---|---|---|
| **Singleton server** | Tools and prompts are static, same for everyone | Brain MCP (4 fixed tools, no prompts) |
| **Per-request server** | Prompts or tools depend on the authenticated user | Kinetic MCP (6 tools + dynamic prompts per user's agents) |

**Per-request pattern (Deno/Hono):**

```typescript
app.all("*", async (c) => {
  // 1. Auth
  const { userId } = await authenticate(c.req.raw, supabase);
  // 2. Accept header patch
  // 3. Create server with user context
  const server = await createMcpServer(supabase, userId);
  // 4. Connect transport and handle
  const transport = new StreamableHTTPTransport();
  await server.connect(transport);
  return transport.handleRequest(c);
});
```

**Tradeoff:** Per-request creation adds latency from prompt registration (DB queries for user's agents). This is acceptable for Edge Functions where the overhead is ~50ms. If it becomes a bottleneck, cache prompt lists per-user with a short TTL.

---

## 5. CORS Headers

**Rule:** Include these CORS headers on all MCP servers. At minimum, the OPTIONS preflight handler must return them.

```typescript
const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET, POST, OPTIONS, DELETE",
  "Access-Control-Allow-Headers":
    "authorization, content-type, accept, mcp-session-id",
  "Access-Control-Expose-Headers": "Mcp-Session-Id",
};
```

**Why:** `Mcp-Session-Id` must be in `Expose-Headers` for clients to read the session ID from responses. `GET` and `DELETE` must be allowed — the MCP Streamable HTTP spec uses GET for the SSE stream and DELETE for session termination. Omitting either causes silent connector failures.

---

## 6. Deno Import Map (`deno.json`)

**Rule:** Use `npm:` specifiers with pinned versions. Match the versions from the reference implementation unless there's a reason to upgrade.

```json
{
  "imports": {
    "@hono/mcp": "npm:@hono/mcp@0.1.1",
    "@modelcontextprotocol/sdk": "npm:@modelcontextprotocol/sdk@1.24.3",
    "hono": "npm:hono@4.9.2",
    "zod": "npm:zod@4.1.13",
    "@supabase/supabase-js": "npm:@supabase/supabase-js@2.47.10"
  }
}
```

**Why:** `https://esm.sh/` and `https://deno.land/x/` specifiers can resolve to different versions on different deploys. `npm:` with pinned versions is deterministic. The `@modelcontextprotocol/sdk` sub-path imports (e.g., `@modelcontextprotocol/sdk/server/mcp.js`) resolve correctly when the base package is in the import map.

---

## 7. Tool Error Handling

**Rule:** Tool errors go in the response content with `isError: true` — never as protocol-level JSON-RPC errors.

```typescript
// Correct: error in tool response
return {
  content: [{ type: "text", text: "Error: Agent 'foo' not found" }],
  isError: true,
};

// Wrong: throwing a JSON-RPC error from a tool handler
throw { code: -32602, message: "Agent not found" };
```

**Why:** Protocol-level errors (JSON-RPC `-32xxx` codes) signal that the MCP protocol itself failed — the client may disconnect or retry. Tool-level errors signal that the operation failed but the server is healthy — the client can try a different tool or show the error to the user.

---

## 8. Prompt Template Syntax

**Rule:** MCP prompt templates must use JSON function-call syntax, not natural language instructions.

```
// Correct — LLM copies the function call
assemble_context({"agent": "nate", "query": "<the user's message>"})

// Wrong — LLM may omit required params
Call assemble_context with agent "nate" and the user's query
```

**Why:** LLMs reliably copy structured function-call syntax but frequently drop parameters from natural language instructions. Always validate required params server-side too — return an actionable error with the correct syntax if params are missing.

---

## 9. Testing MCP Connectors

**Rule:** After deploying an MCP server change, always remove and re-add the connector in Cowork before testing.

**Why:** Cowork caches the tool list, prompt list, and transport state from the initial connection. A deploy that changes tool schemas, adds tools, or changes transport behavior won't be picked up until the connector is reconnected. "It's not working" after a deploy is almost always a stale connector.

**Test sequence:**
1. Deploy the Edge Function
2. In Cowork: Settings → Connectors → remove the connector
3. Re-add with the same URL and token
4. Verify tools appear in the connector panel
5. Test a tool call (e.g., `/nate` with a question)

---

## 10. Auth for MCP Servers on Supabase

**Rule:** Use Bearer token auth with SHA-256 hashing against an `mcp_tokens` table. Support both `Authorization: Bearer mcp_<token>` header and `?key=mcp_<token>` query parameter.

**Why:** Native Connectors in Claude Desktop don't support custom headers — the only auth path is the query parameter. The header path is for programmatic clients. Both must work. Tokens are hashed with SHA-256 before DB lookup to prevent plaintext token storage.

**Rate limiting:** Implement via a `SECURITY DEFINER` RPC that atomically increments and checks a daily counter. Fail open on RPC errors — rate limit infrastructure issues should never block user requests.

---

## Checklist: New MCP Server

Before shipping any new MCP server, verify:

- [ ] Uses official `@modelcontextprotocol/sdk` — no hand-rolled JSON-RPC
- [ ] Accept header patch included
- [ ] CORS headers include `Mcp-Session-Id` in `Expose-Headers`
- [ ] `GET`, `POST`, `OPTIONS`, `DELETE` all handled (not just POST)
- [ ] Deploy command includes `--no-verify-jwt` (if Supabase Edge Function with custom auth)
- [ ] Tool errors use `isError: true` in content, not JSON-RPC error codes
- [ ] Prompt templates use function-call syntax, not natural language
- [ ] Dependencies pinned with `npm:` specifiers (Deno) or exact versions (Node)
- [ ] Connector removed and re-added in Cowork after deploy for testing
