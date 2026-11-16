# Week 4 add-on: make the timesheet agent-ready with an MCP server

`server.js` wraps the timesheet API in three Model Context Protocol tools (`list_visits`,
`add_visit`, `hours_by_nurse`). Any MCP-capable assistant (Gemini CLI, GitHub Copilot CLI,
Claude Code, Kiro, Antigravity) can then read and record visits by talking to the server,
and the server enforces the compliance rule in its schema: `patientCode` must look like
`P-1042`, so an agent cannot write a patient name even if a nurse types one.

```bash
cd mcp && npm install
TIMESHEET_API=http://localhost:5001 npm test      # against the Lab 4.3 backend container
```

Register it with an assistant (Gemini CLI example, `~/.gemini/settings.json`):

```json
{ "mcpServers": { "timesheet": { "command": "node", "args": ["/path/to/mcp/server.js"], "env": { "TIMESHEET_API": "http://localhost:5001" } } } }
```

Then ask: *"Record 1.5 hours for R. Alder with patient P-1042 on 2026-11-10, then total
everyone's hours."* The assistant calls `add_visit` and `hours_by_nurse`; watch the schema
reject a patient name.

Discussion for the compliance lead: in Lab 4.5 the browser goes through IAP. An agent's
MCP server would need the same identity check; the 2026 pattern is IAP in front of the API
plus a short-lived token the agent presents, not a shared key.
