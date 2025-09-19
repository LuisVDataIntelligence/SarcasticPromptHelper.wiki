## High-Level Flow
Scene State → (User edits generation settings / tags) → Request Builder → Adapter (Mock or Real Backend) → Output Module → (Profiles / Persistence).

## Module Map
| Module | Purpose | Introduced |
|--------|---------|------------|
| scene_state | Creates/switches scene objects | M1 |
| generation_panel | UI for selecting base generation settings | M2 |
| output | Orchestrates build + dispatch + status | M3A/B |
| lora / control | Manage LoRA & ControlNet arrays | M4 |
| tags | Tag store + prompt assembly | M5 |
| profile | Save/load/export/import of scene snapshots | M6 |
| video | Future stub for video pipeline | M9 |
| adapters | Upgrade or external API transformations | As needed |
| requestBuilder | Pure function building payload | M3A |

## Data Contracts
### Scene Object (Evolving)
```ts
interface Scene {
  id: string;
  title: string;
  generationSettings: GenerationSettings; // versioned
  tags: Record<string, boolean>;          // or Tag[] depending on M5 choice
  loras?: LoRARef[];                      // M4
  controlNets?: ControlNetRef[];          // M4
  meta?: { schemaVersion?: string };      // evolves
}
```

### Generation Settings (See dedicated page)
Extend-only until freeze at M7.

## Separation of Concerns
| Concern | Layer |
|---------|-------|
| State | scene_state store |
| UI | components/modules/* |
| Pure payload | requestBuilder |
| Backend IO | adapters/output |
| Persistence | profile / persistenceAdapter |
| Upgrade logic | adapters/upgrade-* |
| Schema constants | schema/generationSettings.ts |

## Purity Strategy
- `requestBuilder` must have zero side-effects (no random unless seeded).
- Adapters handle status transitions & network.
- Tests target invariants at each layer boundary.

## Error Handling
- Output module drives `pending -> done | error` states.
- Errors surfaced with message; no cascade crash.
- Profiles and schema upgrades fail gracefully with default fill-ins.

## Future Extensibility
- Video module replicates pattern: builder (video variant) + adapter.
- Model inventory system slots under `modules/model_inventory`.