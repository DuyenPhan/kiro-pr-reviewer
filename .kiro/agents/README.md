# test-reviewer Agent

AI agent for reviewing any PR in the `manager_neo` repository — Playwright E2E tests, CI/infrastructure, source code, documentation, or mixed — as a Senior QA reviewer.

---

## File Structure

```
.kiro/agents/
├── test-reviewer.json                    # Agent definition (tools, permissions)
├── outputs/                              # Review reports saved here (auto-generated)
├── knowledge/
│   ├── criteria_matrix.md               # Review criteria by PR type
│   ├── historical_patterns.md           # Patterns learned from past PRs
│   └── decision_trees.md               # Decision guides for uncertain cases
└── prompts/
    └── test-reviewer.md                 # Role and step-by-step process
```

---

## Getting Started

1. Open Kiro IDE
2. Open the cloned folder as workspace
3. Add your GitHub token to `.kiro/settings/mcp.json`
4. In the Kiro chat panel, type:

```
@test-reviewer Review PR #{number} in lifull/manager_neo
```

Example:
```
@test-reviewer Review PR #3282 in lifull/manager_neo
```

> **Note:** Do NOT use `#test-reviewer.md` in chat — that attaches the file as context but does not run the agent.

---

## Usage

### Review a PR
```
@test-reviewer Review PR #3282 in lifull/manager_neo
```
The agent will fetch the PR from GitHub, detect the PR type, apply the appropriate criteria, and save the report to `outputs/`.

### Learn from a past PR (update knowledge)
```
@test-reviewer Learn from PR: #3282 in lifull/manager_neo
```
The agent reads the diff and review comments, then updates `historical_patterns.md` automatically.

---

## Review Process

1. **Fetch PR** — Gets PR details and changed files from GitHub via MCP
2. **Classify PR type** — Detects whether it's Playwright E2E, CI/Infrastructure, Source code, Documentation, or Mixed
3. **Apply criteria** — Applies the relevant criteria for the detected PR type
4. **Match historical patterns** — Cross-references findings with `historical_patterns.md`
5. **Generate report** — Outputs findings classified as Critical / Major / Minor with suggested fixes
6. **Save output** — Saves report to `outputs/pr-{number}-{YYYY-MM-DD}.md`

---

## Criteria by PR Type

### Playwright E2E Tests (`.spec.ts`, `.spec.js` under `tests/e2e/`)

| # | Criteria | Severity |
|---|----------|-----------|
| 1 | File placement | Major |
| 2 | test.describe name | Major |
| 3 | test name | Major |
| 4 | Login & navigation | Critical |
| 5 | Locator quality | Critical |
| 6 | Visibility check | Major |
| 7 | Assertion correctness | Critical |
| 8 | URL assertion | Critical |
| 9 | New tab handling | Major |
| 10 | runTest pattern | Major |
| 11 | Page return | Major |
| 12 | Timeout values | Minor |
| 13 | Environment variables | Critical |
| 14 | Error reporting | Major |
| 15 | No Japanese in locators | Critical |
| 16 | Local test executed | Critical |

### CI/Infrastructure (`.yml`, `.yaml`, `Dockerfile`, etc.)

| # | Criteria | Severity |
|---|----------|-----------|
| 1 | Trigger correctness | Major |
| 2 | Step logic | Major |
| 3 | Security | Critical |
| 4 | Environment variables | Critical |
| 5 | Impact on existing pipeline | Critical |
| 6 | Configuration validity | Major |
| 7 | Documentation | Minor |

### Source Code

| # | Criteria | Severity |
|---|----------|-----------|
| 1 | Correctness | Critical |
| 2 | Side effects | Critical |
| 3 | Code quality | Major |
| 4 | Security | Critical |
| 5 | Test coverage | Major |

### Documentation

| # | Criteria | Severity |
|---|----------|-----------|
| 1 | Accuracy | Critical |
| 2 | Clarity | Major |
| 3 | Completeness | Major |

See `knowledge/criteria_matrix.md` for full details and code examples.

---

## Improving the Agent

- If the agent misses an issue → update `prompts/test-reviewer.md` or `knowledge/criteria_matrix.md`
- To teach the agent patterns from a past PR → use `Learn from PR: #NNN`
- Learned knowledge is saved to `historical_patterns.md` and applied to future reviews

**The more you use it, the more accurate it becomes.**
