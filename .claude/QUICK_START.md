<!-- Human onboarding guide -->
# Quick Start

**5-minute guide to contributing to a project built on this template.**

---

## The Golden Rules

### 1. Tests first, always
Feature file → review & approval → implementation. Never write code before a failing test.

### 2. No classes, only factory functions
```javascript
// ✅ factory
export const createTheme = (deps) => ({ resolve: () => {}, toggle: () => {} })
// ❌ never
export class Theme {}
```

### 3. Quality gates before every commit
```bash
pnpm test && pnpm build && pnpm lint
```
All three must pass. No exceptions.

---

## Workflow for a new feature

1. **Write the feature file** — `features/{domain}/my-feature.feature` (Gherkin).
2. **Get approval** — STOP and present it. Do not code without approval.
3. **Red** — add step definitions in `features/step-definitions/`, run `pnpm test:acceptance`, watch them fail.
4. **Green** — write the minimum code to pass.
5. **Refactor** — clean up while tests stay green.
6. **Quality gate** — `pnpm test && pnpm build && pnpm lint`.

See [rules/atdd-workflow.md](rules/atdd-workflow.md) for detail.

---

## Project structure (five layers)

```
src/            # Svelte 5 components + entry (App.svelte, main.js)
core/           # pure JS logic (theme.js) — no framework, no side effects
content/        # user-facing strings (en.json)
design-system/  # Tailwind v4 @theme tokens (tokens.css)
services/       # fetch / API wrappers (api.js)

features/       # Gherkin .feature files + step-definitions/
tests/          # unit/ (Vitest) and e2e/ (Playwright)
```

`src/` imports from the other four; they never import from `src/`. See [guides/architecture.md](guides/architecture.md).

---

## Code style cheat sheet

### Svelte 5 component (runes)
```svelte
<script>
  import content from '../content/en.json'
  let { label } = $props()
  let count = $state(0)
  const handleClick = () => (count += 1)
</script>

<button data-testid="counter" onclick={handleClick}>{label}: {count}</button>
```

### Core factory (injected deps → testable)
```javascript
export const createTheme = ({ storage, prefersDark }) => ({
  resolve: () => storage.getItem('theme') ?? (prefersDark() ? 'dark' : 'light'),
  toggle: (current) => (current === 'dark' ? 'light' : 'dark'),
})
```

---

## Commands

```bash
pnpm dev              # dev server (http://localhost:5173)
pnpm test             # unit tests (Vitest)
pnpm test:acceptance  # acceptance tests (Cucumber)
pnpm test:e2e         # E2E tests (Playwright)
pnpm test:all         # everything
pnpm build            # production build
pnpm test && pnpm build && pnpm lint   # quality gate
```

---

## Essential reading

1. [rules/javascript-svelte.md](rules/javascript-svelte.md) — code style
2. [rules/atdd-workflow.md](rules/atdd-workflow.md) — TDD process
3. [rules/quality-verification.md](rules/quality-verification.md) — quality gates
4. [examples/factory-functions.md](examples/factory-functions.md) — the no-classes pattern

**Questions?** See [INDEX.md](INDEX.md).
