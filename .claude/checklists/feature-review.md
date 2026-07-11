# Feature File Review Checklist

**Use when reviewing Gherkin feature files before implementation.**

---

## Structure

- [ ] Feature name clearly describes the capability
- [ ] User story present: *As a… I want… So that…* (who, what, why)
- [ ] Benefit is clear

**Good:**
```gherkin
Feature: Toggle colour theme
  As a user
  I want to switch between light and dark themes
  So that the app is comfortable to read in any lighting
```

**Bad:**
```gherkin
Feature: Theme
  To change theme
```

## Scenarios

- [ ] At least one complete happy-path scenario
- [ ] Key edge cases covered (empty state, invalid input, boundaries, errors)
- [ ] Expected behaviour is explicit

## Step Quality

- [ ] Steps written from the user's perspective, no implementation detail
- [ ] Steps are atomic and reusable
- [ ] Proper Given (setup) / When (action) / Then (outcome)

**Good:**
```gherkin
When I toggle the theme
Then the theme should be "dark"
```

**Bad:**
```gherkin
When I click the #theme-btn and read localStorage
```

## Language & Clarity

- [ ] Reads like plain English; understandable without technical knowledge
- [ ] Concrete values, not "some" / "a few"
- [ ] Quantifiable, verifiable assertions

**Good:** `Then the theme should be "dark"`
**Bad:** `Then the theme should look right`

## Independence

- [ ] Each scenario runs independently
- [ ] `Background` used for common setup
- [ ] Clean state between scenarios

## Testability

- [ ] Every scenario is testable and its outcome verifiable
- [ ] No untestable requirements

---

## Red Flags

❌ Testing implementation instead of behaviour ❌ Vague language ❌ Missing edge cases ❌ UI-selector-dependent steps (fragile) ❌ Scenarios > ~10 steps ❌ No `Background` when setup repeats

---

## Example: before → after

**Before**
```gherkin
Feature: Toggle
  Scenario: Toggle
    When I toggle
    Then it works
```
Issues: no user story, vague scenario, no concrete outcome — what does "works" mean?

**After**
```gherkin
Feature: Toggle colour theme
  As a user
  I want to switch between light and dark themes
  So that the app is comfortable in any lighting

  Background:
    Given the app is open with the default dark theme

  Scenario: Switch to light theme
    When I toggle the theme
    Then the theme should be "light"
    And my choice should persist after a page reload

  Scenario: Respect OS preference on first visit
    Given I have no saved theme preference
    And my operating system prefers light mode
    When I open the app
    Then the theme should be "light"
```

---

## Related

- [ATDD Workflow](../rules/atdd-workflow.md)
- [Testing Rules](../rules/testing.md)

**Remember:** feature files are living documentation — clear, complete, and approved before implementation.
