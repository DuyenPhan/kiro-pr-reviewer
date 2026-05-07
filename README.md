# kiro-pr-reviewer

Kiro agent for reviewing any PR in `manager_neo` — Playwright E2E tests, CI/infrastructure, source code, documentation, or mixed — as a Senior QA reviewer.

## Setup

1. Clone this repo
2. Open the cloned folder in Kiro IDE
3. Add your GitHub token to `.kiro/settings/mcp.json`:
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "<your-github-token-here>"
      }
    }
  }
}
```
4. Start reviewing:
```
@test-reviewer Review PR #3282 in lifull/manager_neo
```

See `.kiro/agents/README.md` for full documentation.
