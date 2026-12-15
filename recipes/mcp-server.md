# Recipe: MCP server

**Use it for:** giving the agent new, controlled capabilities (data, APIs, actions). It is the piece closest to building an API.

## Anatomy
- **SDK:** `@modelcontextprotocol/sdk` (TypeScript).
- **Server:** name and version.
- **Tools:**

| Part | What it is |
|---|---|
| Name | the tool identifier |
| Description | written for the model, so it must be unambiguous |
| Input schema | zod |
| Handler | the logic that runs |
| Result | text or structured content |

- **Transport:** `stdio` for local use, HTTP for remote.
- **Registration:** `claude mcp add <name> -- <command>`.

## Steps (like designing an API)
1. **Interface design:** few tools, each doing one thing, with clear inputs and outputs.
2. **Permissions first:**
   - read-only whenever possible;
   - credentials via environment variables;
   - decide what data the model must never see.
3. **Validation:** strict schemas, and errors that help the model correct itself.
4. **Handler:** thin, reusing your data layer.
5. **Test without the model:** MCP Inspector (`npx @modelcontextprotocol/inspector`).
6. **Test with the model:** natural requests. Does it choose the right tool and pass correct arguments?
7. **Unit tests** for handlers.

## Checklist
- [ ] Minimal tool surface
- [ ] No PII or secrets in outputs
- [ ] Least-privilege credentials (a read-only database role)
- [ ] Pagination and limits on list tools
- [ ] Actionable error messages
- [ ] README with setup and an example session

## Pitfalls
- Many similar tools: the model can't tell which to use.
- Returning huge payloads: they waste context and can leak data.
