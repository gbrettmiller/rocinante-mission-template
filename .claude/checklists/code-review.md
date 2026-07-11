# Code Review Checklist

**Use when reviewing changes before merge.**

---

## Purpose & Scope

- [ ] Description explains what changed and why
- [ ] Changes match the stated purpose; no scope creep
- [ ] Breaking changes documented

## Quality Gates

- [ ] `pnpm test` passes
- [ ] `pnpm build` succeeds
- [ ] `pnpm lint` passes
- [ ] New code has unit tests; new features have acceptance tests
- [ ] Tests are meaningful (assert behaviour, not just coverage)

## Code Style

### Functional style
- [ ] **No ES6 classes** — factory functions only
- [ ] No `this`; pure functions where possible
- [ ] No global mutable state

Red flags: `class X {}`, `new X()`, `function () { this.x = … }`

### Svelte components
- [ ] Runes for reactivity (`$state`, `$derived`, `$effect`) — no legacy store API
- [ ] Props via `$props()` destructuring
- [ ] Events use `onclick={}` (not `on:click`)
- [ ] `data-testid` on elements acceptance tests touch
- [ ] No business logic in components — it lives in `core/`

### Naming
- [ ] `camelCase` variables/functions, `PascalCase` components, `SCREAMING_SNAKE_CASE` constants
- [ ] Factory functions prefixed `create`

## Architecture (five layers)

- [ ] Files in the correct layer (`src/`, `core/`, `content/`, `design-system/`, `services/`)
- [ ] Import direction respected — only `src/` imports from other layers; `core/` imports nothing outside itself
- [ ] No API calls in components (use `services/`)
- [ ] No hardcoded strings (use `content/`) or raw colour/spacing values (use `design-system/` tokens)

## Security

- [ ] No secrets/credentials in code; no `.env` committed
- [ ] User input validated at boundaries; output escaped

## Clean Code

- [ ] No `console.log` / `debugger` / commented-out code
- [ ] No magic numbers (named constants)
- [ ] Functions small and focused; nesting ≤ 3 levels; files ≤ ~200 lines

## Accessibility

- [ ] Semantic HTML; labels on inputs; accessible button text
- [ ] `aria-label` on icon buttons; keyboard navigation works

## Git Hygiene

- [ ] Atomic commits; Conventional Commits messages
- [ ] Only intended files staged

---

## Red Flags

❌ ES6 classes · ❌ business logic in components · ❌ API calls in components · ❌ hardcoded colours/strings · ❌ `console.log` left in · ❌ no tests for new behaviour · ❌ functions > 50 lines · ❌ nesting > 3 levels

## Quick checks

```bash
git checkout <branch> && pnpm test && pnpm build && pnpm lint
grep -rn "class " src/ --include="*.js" --include="*.svelte"   # expect none
grep -rn "console.log" src/ --include="*.js" --include="*.svelte"  # expect none
```

## Related

- [javascript-svelte.md](../rules/javascript-svelte.md) · [quality-verification.md](../rules/quality-verification.md) · [testing.md](../rules/testing.md) · [pre-commit.md](pre-commit.md)
