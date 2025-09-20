## Issue Naming
`feat(M#): concise description`  
`chore(M#): maintenance/polish`  
`spike(M#): exploratory/investigation`

## Directory Structure (Progressive)
```
modules/
  scene_state/
  generation_panel/
  output/
  lora/
  control/
  tags/
  profile/
  video/             (M9)
adapters/
schema/
tests/
```

## Schema Extension Policy
- Extend-only until M7 freeze.
- Use upgrade adapters for legacy snapshots.
- Document new fields in Generation Settings page before code merge.

## Code Style
- Prefer `camelCase` for vars, `PascalCase` for types/interfaces.
- Keep pure functions in isolation; append `Pure` suffix optionally for emphasis (optional convention).

## Commit Messages
`M3B: implement backend output adapter`
`M5: add prompt assembly deterministic ordering`

## Testing
- File naming: `*.test.ts`.
- Milestone prefix in test description.

## Rollback Strategy
Each milestone touches confined modules. To rollback:
1. Revert module folder.
2. Remove references in central index exports.
3. Confirm tests green.

## Adapter Naming
`backendOutputAdapter.ts`
`mockOutputAdapter.ts`
`upgrade-v0-to-v1.ts`

## Environment Variables (Future)
Document under dedicated page if >3 required (currently none formalized).