# Claude Development Rules

Development rules and guidelines for projects built on this Svelte 5 template. They keep code quality, consistency, and conventions stable across contributors — human or agent.

## Rule files

### Core (read first)

1. **[quality-verification.md](rules/quality-verification.md)** — mandatory `pnpm test && pnpm build && pnpm lint` after every change; pre-commit checklist.
2. **[javascript-svelte.md](rules/javascript-svelte.md)** — functional style (no classes), Svelte 5 runes, formatting, factory-function pattern.
3. **[atdd-workflow.md](rules/atdd-workflow.md)** — test-first development, feature-file approval, Red-Green-Refactor.

### Testing and UI

4. **[testing.md](rules/testing.md)** — testing pyramid, Vitest / Playwright / Cucumber patterns.
5. **[ui-patterns.md](rules/ui-patterns.md)** — Tailwind v4 usage, tokens, component patterns, accessibility.

Full topic index: [rules/_INDEX.md](rules/_INDEX.md).

## Quick reference

### Functional style
```javascript
// ✅ factory function
export const createService = (deps) => ({ doSomething: () => {} })
// ❌ never a class
export class Service {}
```

### Quality gate (after every change)
```bash
pnpm test && pnpm build && pnpm lint
```

### Test-first
Feature file (Gherkin) → approval → failing tests → minimal code → refactor → quality gate.

## Skills

`.claude/skills/` ships two workflows (feature planning and TDD implementation come from your global toolchain):

- `new-component/` — add a Svelte 5 component
- `semgrep-analyze/` — security & code-quality scan

See [skills/_GUIDE.md](skills/_GUIDE.md).

## Enforcement

All code must: use functional style (no classes), pass `pnpm test`, build with `pnpm build`, pass `pnpm lint`, follow test-first, and add `data-testid` on elements acceptance tests touch.

## Questions?

Start with the main [CLAUDE.md](../CLAUDE.md) or the specific rule file.
