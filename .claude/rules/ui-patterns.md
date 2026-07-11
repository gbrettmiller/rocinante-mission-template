# UI/UX Patterns

## Tailwind CSS v4

Styling is Tailwind utility classes backed by tokens in `design-system/tokens.css`. Never hardcode raw colour/spacing/font values in components — reference tokens.

### Spacing

Use Tailwind's spacing scale consistently:

- `p-2` / `m-2` — tight spacing within components
- `p-4` / `m-4` — standard component padding
- `gap-4` — standard gap; `gap-6` / `gap-8` — section spacing

### Colours

Use token-backed semantic utilities (defined via the `@theme` block in `tokens.css`) rather than raw palette values or hex. Dark theme is the default; light is the override, toggled via a class on `<html>`.

### Component patterns (Svelte)

```svelte
<!-- Card -->
<div class="bg-surface rounded-lg shadow-md p-4">...</div>

<!-- Form input -->
<input
  class="w-full px-3 py-2 border rounded-md focus:outline-none focus:ring-2"
  bind:value={name}
/>

<!-- Primary button -->
<button
  class="px-4 py-2 rounded-md bg-accent text-on-accent hover:opacity-90 disabled:opacity-50"
  onclick={handleClick}
>
  {content.actions.save}
</button>
```

## Responsive Design

- Mobile-first.
- Breakpoints: `sm:640px`, `md:768px`, `lg:1024px`, `xl:1280px`.

```svelte
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">...</div>
```

## Accessibility

- Use semantic HTML elements.
- `aria-label` on icon-only buttons; `aria-hidden` on decorative elements.
- Ensure sufficient colour contrast and visible focus states.
- Keyboard navigation must work.

```svelte
<button aria-label={content.actions.delete} class="focus:ring-2 focus:ring-offset-2">
  <svg aria-hidden="true" ...></svg>
</button>
```

## Data Test Attributes

Add `data-testid` for any element acceptance tests interact with:

```svelte
<button data-testid="theme-toggle">{content.toggle.label}</button>
<div data-testid="status" data-state={state}>...</div>
```

## Loading States

```svelte
{#if loading}
  <div class="animate-pulse" data-testid="loading">
    <div class="h-4 bg-surface rounded w-3/4 mb-2"></div>
  </div>
{/if}
```
