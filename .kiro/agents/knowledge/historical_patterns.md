# Historical Review Patterns

Patterns extracted from past PR reviews in `manager_neo`. Updated via "Learn from PR" mode.

---

## Key Checks (from recurring issues)

- **Locators**: Never use Japanese text or data-dependent values (counts, names). Prefer `gtm-event-label` attributes
- **Assertions**: URL assertions must include specific `action=` and query params that uniquely identify the destination
- **Visibility check**: Always use `isVisible()` before clicking contract-dependent or conditional elements
- **New tab**: External links (teachme.jp, etc.) open in new tab — must use `waitForEvent('page')`
- **runTest pattern**: All tests must follow the `runTest` helper pattern for consistent error collection
- **Page return**: Each `runTest` block must navigate back to the top page after the test
- **Environment variables**: Never hardcode URLs — always use `process.env.BASE_URL`
- **File placement**: Place test files under the correct `rent/` or `sale/` subdirectory matching the page
- **Local testing**: Require evidence that tests were run locally before PR submission

---

## Learned from Past PRs

### PR #3282 - Trial: test automation for TOP page
**Good patterns established:**
- `gtm-event-label` as primary locator — stable across data changes
- `isVisible()` guard before click — handles contract-dependent features gracefully with `[SKIP]` log
- URL-based assertions with specific query params — each test has unique `toContain()` combination
- `runTest` helper with error collection — all failures reported at end, not fail-fast
- `waitForEvent('page')` for external links (teachme.jp)
- Single login per test file, multiple sub-tests via `runTest`

**Patterns to watch for in future PRs:**
- Selectors using `.first()` when multiple elements match the same `gtm-event-label` — verify intentional
- `not.toContain()` assertions — verify the negative case is actually meaningful
- TODO scaffolds left in PR — `property-search.spec.js` files have no actual tests yet

---

*This file is updated automatically when "Learn from PR" mode is used.*
