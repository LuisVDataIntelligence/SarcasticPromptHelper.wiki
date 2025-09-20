Milestone-driven minimalist tests ensure forward momentum without over-fitting early.

## Philosophy
- Each milestone introduces exactly one primary invariant (gate).
- Prefer pure functions & snapshot/structural tests.
- Add integration once per pipeline step (scene → builder → adapter).

## Tooling
- Jest (unit + integration)
- ESLint (static)
- Optionally Playwright (later for accessibility in M8)

## Invariants by Milestone
| Milestone | Invariant |
|-----------|-----------|
| M1 | Scene switch resets generationSettings to defaults |
| M2 | UI dropdown change persists & reflects on scene switch |
| M3 | Builder pure & deterministic payload shape |
| M4 | LoRA / ControlNet arrays included in payload |
| M5 | Prompt assembly includes active tags |
| M6 | Save→Load profile deep equality (upgrade consistent) |
| M7 | Full payload contains every field once |
| M8 | a11y: keyboard traversal + ARIA labels + no console errors |

## Example Test Skeleton
```ts
test('M3 builder deterministic', () => {
  const a = buildRequest(input);
  const b = buildRequest(clone(input));
  expect(a).toEqual(b);
});
```

## Mutation Guards
Freeze inputs before calling pure functions to detect unintended writes.

## Accessibility (M8)
- Use axe-core to validate no critical violations.
- Test tab order sequence over primary controls.

## Regression Handling
- On bug fix: add failing test first.
- Keep test names prefixed with milestone for traceability:
  `M3_payload_shape_includes_steps`.