# Skills Guide

**The workflows shipped with this template.**

This template ships two focused skills. Feature planning and TDD implementation are provided by your global toolchain (e.g. agentic-dev-team's `/specs` and `/build`) rather than duplicated here; the ATDD rules live in [../rules/atdd-workflow.md](../rules/atdd-workflow.md).

---

## Available skills

### new-component
Create a new Svelte 5 component that respects the five-layer architecture — runes for state, strings from `content/`, tokens from `design-system/`, `data-testid` hooks for acceptance tests.

**Use when:** adding any UI component.
**Example:** "Create a ThemeToggle component."
→ [new-component/SKILL.md](new-component/SKILL.md)

### semgrep-analyze
Run Semgrep static analysis for security and code-quality issues, then produce a prioritized fix plan.

**Use when:** auditing the codebase before a release, or checking a change for vulnerabilities.
**Example:** "Analyze the code for security issues."
→ [semgrep-analyze/SKILL.md](semgrep-analyze/SKILL.md)

---

## When NOT to use a skill

- Bug fixes — fix directly using TDD.
- Refactoring — refactor while keeping tests green.
- Docs / config tweaks — edit directly.

## Related

- [Architecture Guide](../guides/architecture.md)
- [ATDD Workflow](../rules/atdd-workflow.md)
- [Pre-Commit Checklist](../checklists/pre-commit.md)
