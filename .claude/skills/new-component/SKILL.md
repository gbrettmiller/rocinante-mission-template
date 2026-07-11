---
name: new-component
description: Create a new Svelte 5 component following project conventions (runes, content layer, design tokens, test ids)
user-invocable: true
allowed-tools: Read, Write, Edit, Grep, Glob
---

# Skill: Create New Svelte Component

Create a new Svelte 5 component that respects the template's five-layer architecture.

## Usage

```
/new-component <ComponentName> [subdirectory]
```

## Prerequisites

Typically part of implementing a feature. Ensure a Gherkin feature file describes the behavior first (see `rules/atdd-workflow.md`).

## Steps

1. Create the component at `src/{subdirectory}/{ComponentName}.svelte` (PascalCase).
2. Declare props with the `$props()` rune; local state with `$state`, derived values with `$derived`.
3. Pull user-facing strings from `content/en.json` — no hardcoded copy.
4. Style with Tailwind utility classes backed by `design-system/` tokens — no raw colour/spacing values.
5. Add `data-testid` attributes for any element acceptance tests interact with.
6. Keep business logic out of the component — put pure logic in `core/` and import it.

## Template

```svelte
<!-- src/{subdirectory}/{ComponentName}.svelte -->
<script>
  import content from '../content/en.json'
  // import { createThing } from '../core/thing.js'  // logic lives in core/

  let { label, count = 0 } = $props()
  let internal = $state(count)
  const doubled = $derived(internal * 2)

  const handleClick = () => (internal += 1)
</script>

<section data-testid="{component-name}" class="rounded-lg p-4">
  <h2>{content.{componentName}.title}</h2>
  <button data-testid="{component-name}-button" onclick={handleClick}>
    {label} ({doubled})
  </button>
</section>
```

## Conventions

- Component files: `PascalCase.svelte`
- Test ids: kebab-case (`data-testid="theme-toggle"`)
- Events: Svelte 5 `onclick={handler}` (not `on:click`)
- Reactivity: runes (`$state`, `$derived`, `$effect`) — never the legacy store API

## Acceptance-test hook

```javascript
// features/step-definitions/*.steps.js
When('I click the toggle', async function () {
  await this.page.click('[data-testid="theme-toggle-button"]')
})
```
