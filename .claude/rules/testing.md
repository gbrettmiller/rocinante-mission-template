# Testing Standards

## Test-First Development (TDD)

**Tests are written before implementation.**

1. Write the failing test(s) first.
2. Verify they fail for the expected reason.
3. Write the minimum code to pass.
4. Refactor while keeping tests green.

Applies to acceptance tests (feature files first), unit tests, and integration tests.

## Testing Pyramid

1. **Acceptance** (Cucumber) — user-facing behaviour. See [atdd-workflow.md](atdd-workflow.md).
2. **Integration** — how modules work together (e.g. a component consuming `core/` + `services/`).
3. **Unit** (Vitest) — pure functions in `core/` and `services/`.

## Unit Tests

Cover pure logic and utilities. Organize tests to mirror the layer under test — keep them in `tests/`, not inside `src/`.

```
tests/
├── unit/
│   ├── core/
│   │   └── theme.test.js       # tests core/theme.js
│   └── services/
│       └── api.test.js         # tests services/api.js
└── e2e/
    └── app.spec.js             # Playwright end-to-end
```

**Naming:** `{moduleName}.test.js` for unit, `{feature}.spec.js` for E2E.

### Example

```javascript
import { describe, it, expect } from 'vitest'
import { createTheme } from '../../core/theme.js'

describe('createTheme', () => {
  it('falls back to OS preference when storage is empty', () => {
    const theme = createTheme({
      storage: { getItem: () => null, setItem: () => {} },
      prefersDark: () => true,
    })
    expect(theme.resolve()).toBe('dark')
  })
})
```

## E2E Tests

Playwright drives the running app to verify user-visible behaviour and (optionally) visual regression against design tokens.

## Test Commands

```bash
pnpm test             # unit tests
pnpm test:coverage    # unit tests with coverage
pnpm test --watch     # watch mode (TDD)
pnpm test:acceptance  # Cucumber acceptance tests
pnpm test:e2e         # Playwright
pnpm test:all         # everything
```

## Coverage Goals

Focus on meaningful coverage, not a number:

- `core/` pure logic: 90%+
- `services/`: 80%+ (mock `fetch`)

Acceptance tests cover user-facing behaviour and don't need coverage metrics.
