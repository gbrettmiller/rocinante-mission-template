# Factory Function Examples

**No classes. Use factory functions for object creation and stateful behavior.**

---

## Why Factory Functions?

This template uses functional style exclusively. Factory functions:

- Encapsulate state with closures (no `this` binding issues)
- Expose a controlled public API; keep helpers private
- Compose instead of inherit
- Are trivial to unit-test — inject dependencies, assert on the returned API

---

## Basic Factory

```javascript
/**
 * Create a counter with encapsulated state.
 * @param {number} start - initial value
 * @returns {{ increment: () => number, value: () => number }}
 */
export const createCounter = (start = 0) => {
  let count = start
  const increment = () => (count += 1)
  const value = () => count
  return { increment, value }
}
```

State (`count`) is private; only `increment` and `value` are exposed.

---

## Factory with Injected Dependencies

The real `core/theme.js` uses this pattern — dependencies that touch the environment are injected, so the function is pure from a test's perspective:

```javascript
/**
 * Resolve and toggle the active theme.
 * @param {{ storage: Storage, prefersDark: () => boolean }} deps
 */
export const createTheme = ({ storage, prefersDark }) => {
  const resolve = () =>
    storage.getItem('theme') ?? (prefersDark() ? 'dark' : 'light')

  const toggle = (current) => {
    const next = current === 'dark' ? 'light' : 'dark'
    storage.setItem('theme', next)
    return next
  }

  return { resolve, toggle }
}

// Production
const theme = createTheme({ storage: localStorage, prefersDark: systemPrefersDark })

// Test — no globals mocked
const theme = createTheme({
  storage: fakeStorage(),
  prefersDark: () => true,
})
```

---

## Factory with Private Helpers

```javascript
export const createValidator = (rules) => {
  const errors = []

  // private
  const check = (field, value) => {
    const rule = rules[field]
    if (rule.required && !value) errors.push(`${field} is required`)
    if (rule.min != null && value < rule.min) errors.push(`${field} < ${rule.min}`)
  }

  // public
  const validate = (data) => {
    errors.length = 0
    Object.keys(rules).forEach((f) => check(f, data[f]))
    return errors.length === 0
  }
  const getErrors = () => [...errors]

  return { validate, getErrors }
}
```

`check` is not returned, so it stays private.

---

## Composition over Inheritance

```javascript
const withId = (obj) => ({ ...obj, id: crypto.randomUUID() })
const withTimestamps = (obj) => ({ ...obj, createdAt: Date.now() })

export const createEntity = (data) => withTimestamps(withId(data))
```

---

## Anti-Patterns

```javascript
// ❌ classes and `new`
class Theme { constructor() { /* ... */ } }
const t = new Theme()

// ✅ factory
export const createTheme = (deps) => ({ /* ... */ })
const t = createTheme(deps)
```

---

## Testing

```javascript
import { describe, it, expect } from 'vitest'
import { createCounter } from '../../core/counter.js'

describe('createCounter', () => {
  it('starts at the given value and increments', () => {
    const c = createCounter(5)
    expect(c.value()).toBe(5)
    c.increment()
    expect(c.value()).toBe(6)
  })
})
```

---

## Related

- [JavaScript & Svelte Rules](../rules/javascript-svelte.md) — code style
- [Architecture Guide](../guides/architecture.md) — where `core/` factories live
- [Testing Rules](../rules/testing.md) — testing conventions
