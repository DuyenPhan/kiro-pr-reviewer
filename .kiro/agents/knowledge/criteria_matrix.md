# Review Criteria Matrix

Criteria for reviewing PRs in `manager_neo`. Applied based on PR type — not all criteria apply to every PR.

---

## PR Type Detection

| PR Type | Indicators |
|---------|----------|
| Playwright E2E | `.spec.ts`, `.spec.js` under `tests/e2e/` |
| CI/Infrastructure | `.yml`, `.yaml`, `Dockerfile`, `keel_*.yaml`, `.github/` |
| Source code | `.js`, `.ts`, `.rb`, `.py`, app logic files |
| Documentation | `.md`, `README` |
| Mixed | Combination of above |

---

## Criteria by PR Type

### Playwright E2E Test Criteria

| # | Criteria | Severity | What to check |
|---|----------|----------|--------------|
| 1 | File placement | Major | Under `tests/e2e/` in correct subdirectory |
| 2 | test.describe name | Major | Clear page/feature scope |
| 3 | test name | Major | Clearly describes the behavior being verified |
| 4 | Login & navigation | Critical | Uses `login()` + `process.env.BASE_URL` |
| 5 | Locator quality | Critical | Stable selectors (`gtm-event-label`, id, name) — no Japanese, no data-dependent values |
| 6 | Visibility check | Major | Uses `isVisible()` for conditional/contract-dependent elements |
| 7 | Assertion correctness | Critical | `expect()` verifies real behavior, not false positives |
| 8 | URL assertion | Critical | Uses `toContain()` with specific action/query params |
| 9 | New tab handling | Major | Uses `waitForEvent('page')` for external links |
| 10 | runTest pattern | Major | Follows error collection pattern |
| 11 | Page return | Major | Returns to top page after each test |
| 12 | Timeout values | Minor | Uses appropriate constants (120000 / 30000) |
| 13 | Environment variables | Critical | No hardcoded URLs |
| 14 | Error reporting | Major | Collects errors and throws summary at end |
| 15 | No Japanese in locators | Critical | ASCII/romaji only |
| 16 | Local test executed | Critical | Evidence of local run (logs, CI, comments) |

### CI/Infrastructure Criteria

| # | Criteria | Severity | What to check |
|---|----------|----------|--------------|
| 1 | Trigger correctness | Major | Correct branches, events, conditions |
| 2 | Step logic | Major | Steps in correct order, no missing dependencies |
| 3 | Security | Critical | No exposed secrets, no overly broad permissions |
| 4 | Environment variables | Critical | Secrets via env vars, not hardcoded |
| 5 | Impact on existing pipeline | Critical | Does not break or conflict with current CI |
| 6 | Configuration validity | Major | Correct syntax, valid values |
| 7 | Documentation | Minor | README or comments explain non-obvious config |

### Source Code Criteria

| # | Criteria | Severity | What to check |
|---|----------|----------|--------------|
| 1 | Correctness | Critical | Logic is correct and handles edge cases |
| 2 | Side effects | Critical | Changes don't break existing tests or functionality |
| 3 | Code quality | Major | Readable, no duplication, follows existing patterns |
| 4 | Security | Critical | No hardcoded credentials, no unsafe operations |
| 5 | Test coverage | Major | Tests exist for new/changed logic |

### Documentation Criteria

| # | Criteria | Severity | What to check |
|---|----------|----------|--------------|
| 1 | Accuracy | Critical | Content matches actual implementation |
| 2 | Clarity | Major | Clear and understandable |
| 3 | Completeness | Major | No missing steps or important details |

---

## Playwright Code Examples

### Locator Rules

```js
// ✅ Good — stable, data-independent
page.locator('a[gtm-event-label="inquiry_list1"]')
page.locator('input#rb1[name="lg_mid"]')
page.locator('form[name="bknSch4"] input[name="subnumber"]')

// ❌ Bad — depends on displayed data (changes with test data)
page.getByRole('link', { name: '3,220件' })
page.locator('a').filter({ hasText: /^0件$/ })

// ❌ Bad — Japanese text in locator
page.getByRole('link', { name: '登録物件数' })
page.locator('text=メール問合せ')
```

### Assertion Rules

```js
// ✅ Good — URL-based assertions
expect(page.url()).toContain('action=rent_inquiry_list');
expect(page.url()).toContain('reply_status=-1');
expect(page.url()).not.toContain('src_keisai=1');

// ✅ Good — element visibility
await expect(page.locator('#error_id')).toBeVisible();

// ❌ Bad — too broad, always passes
expect(page.url()).toContain('homes.co.jp');

// ❌ Bad — matching Japanese text
expect(page.locator('text=エラー')).toBeVisible();
```

### runTest Pattern

```js
// ✅ Correct pattern
const runTest = async (testName, testFn) => {
  try {
    await testFn();
    console.log(`[PASS] ${testName}`);
  } catch (error) {
    errors.push({ test: testName, error: error.message });
  }
  try {
    await page.goto(`${baseURL}/index.php?action=rent_top`, { timeout: PAGE_LOAD_TIMEOUT });
  } catch (e) {}
};

if (errors.length > 0) {
  throw new Error(`${errors.length} test(s) failed`);
}
```

### New Tab Handling

```js
// ✅ Correct
const [newPage] = await Promise.all([
  page.context().waitForEvent('page'),
  link.click({ force: true, timeout: 10000 })
]);
expect(newPage.url()).toContain('teachme.jp/...');
await newPage.close();

// ❌ Wrong
await link.click();
expect(page.url()).toContain('teachme.jp');
```

### Environment Variables

```js
// ✅ Good
const baseURL = process.env.BASE_URL;

// ❌ Bad
const baseURL = 'https://manager-test.homes.co.jp';
```
