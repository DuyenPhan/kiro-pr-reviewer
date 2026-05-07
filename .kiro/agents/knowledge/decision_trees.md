# Decision Trees

Use these when uncertain during review.

---

## Which locator type to use?

```
Does the element have a gtm-event-label attribute?
├── Yes → ✅ Use: page.locator('a[gtm-event-label="..."]')
└── No → Does it have a stable id or name attribute?
    ├── Yes → ✅ Use: page.locator('#id') or page.locator('[name="..."]')
    └── No → Does it have a stable CSS class (not generated)?
        ├── Yes → ✅ Use: page.locator('.class-name a[href*="..."]')
        └── No → ⚠️ Use href pattern as fallback, flag for improvement
```

## Is the assertion correct?

```
What are you verifying?
├── Navigation to a page → expect(page.url()).toContain('action=...')
├── Specific query params → expect(page.url()).toContain('param=value')
├── Element is visible → await expect(page.locator('...')).toBeVisible()
├── External link URL → capture new tab, expect(newPage.url()).toContain(...)
└── Element does NOT exist → ⚠️ Verify this is intentional, not a false positive
```

## Is visibility check needed?

```
Is this element always present on the page?
├── Yes (e.g. login form) → visibility check optional
└── No (contract-dependent, data-dependent) → ✅ Required:
    if (await link.isVisible()) {
      // test
    } else {
      console.log('[SKIP] reason');
    }
```

## Does this link open a new tab?

```
Is the href an external domain (teachme.jp, etc.) or target="_blank"?
├── Yes → ✅ Must use waitForEvent('page'):
│   const [newPage] = await Promise.all([
│     page.context().waitForEvent('page'),
│     link.click(...)
│   ]);
└── No → Regular click + waitForURL or waitForLoadState
```

## Is the file in the right place?

```
Which page does this test cover?
├── Rent top page → tests/e2e/rent/top/
│   ├── Usage stats, inquiry, billing → usage-status/
│   └── Search, side panel → side-contents/
└── Sale top page → tests/e2e/sale/top/
    └── Search, side panel → side-contents/
```

## Does this test have actual assertions?

```
Does the test contain expect() calls?
├── Yes → Are they specific enough? (not just toContain('homes.co.jp'))
│   ├── Yes → ✅ OK
│   └── No → ❌ Too broad, request more specific assertion
└── No → Is it a TODO scaffold?
    ├── Yes → ⚠️ Flag: scaffold with no tests should not be merged as-is
    └── No → ❌ Missing assertions entirely
```
