# JavaScript & Svelte Coding Standards

## Code Formatting

Prettier is configured and runs on save + pre-commit. Do not hand-format.

- Single quotes (`'`)
- No semicolons
- 2-space indentation
- Trailing commas in ES5 contexts

## JavaScript

### Functional style (exclusively)

- **Never use ES6 classes** — use factory functions that return objects with methods (see [../examples/factory-functions.md](../examples/factory-functions.md)).
- **Encapsulate state with closures**, not `this`.
- **Pure functions** — no argument mutation, no hidden side effects. Inject dependencies that touch the environment.
- **Compose** small functions rather than inherit.

### Modern ES6+

- `const` by default, `let` only when reassigning; never `var`.
- Arrow functions, template literals, destructuring, spread for immutable updates.

### Naming

- `PascalCase` — Svelte components (`ThemeToggle.svelte`)
- `camelCase` — variables, functions, module files (`theme.js`)
- `SCREAMING_SNAKE_CASE` — constants
- Factory functions prefixed `create` (e.g. `createTheme`)

### JSDoc

Document exported functions:

```javascript
/**
 * Resolve the active theme from storage or OS preference.
 * @param {{ storage: Storage, prefersDark: () => boolean }} deps
 * @returns {{ resolve: () => string, toggle: (current: string) => string }}
 */
export const createTheme = ({ storage, prefersDark }) => { /* ... */ }
```

## Svelte 5

### Runes, not the legacy store API

```svelte
<script>
  let count = $state(0)              // reactive state
  const doubled = $derived(count * 2) // derived value
  $effect(() => {                     // side effect on change
    document.documentElement.classList.toggle('dark', count > 0)
  })
</script>
```

### Props

Use the `$props()` rune with destructuring and defaults — no PropTypes:

```svelte
<script>
  let { title, count = 0 } = $props()
</script>
```

### Events

Svelte 5 uses inline handler attributes (`onclick`), not `on:click`:

```svelte
<button onclick={handleClick}>{title}</button>
```

### Component structure

1. `<script>` — imports (external → `core/` → `content/` → `services/` → components), props, state, derived, effects, handlers
2. Markup
3. `<style>` only if a token/utility class cannot express it

Keep business logic out of components — put pure logic in `core/` and import it.

## Imports

```javascript
// external
import { mount } from 'svelte'
// core (pure logic)
import { createTheme } from '../core/theme.js'
// content
import content from '../content/en.json'
// services
import { get } from '../services/api.js'
```

## Data testability

Add `data-testid` on elements acceptance tests interact with:

```svelte
<button data-testid="theme-toggle">{content.toggle.label}</button>
```
