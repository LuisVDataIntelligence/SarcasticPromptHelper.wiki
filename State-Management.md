## Scene Lifecycle
Operations:
- createScene(title?): returns new scene with default generationSettings.
- switchScene(id): sets active scene.
- resetScene(id): regenerates defaults (except preserved IDs).
- loadScene(snapshot): overwrites (no merge) per policy.

## Scene Shape (Simplified)
```ts
interface Scene {
  id: string;
  title: string;
  generationSettings: GenerationSettings;
  tags: Record<string, boolean>;
  loras?: LoRARef[];
  controlNets?: ControlNetRef[];
}
```

## Switching Behavior (M1 Gate)
- Active generationSettings replaced by target scene's set.
- Missing fields auto-filled by upgrade adapter.

## Defaults Provider
```ts
function defaultGenerationSettings(): GenerationSettingsVx { /* returns cloned baseline */ }
```

## Immutability Notes
- Scenes stored in map keyed by id.
- Provide read-only selectors to UI; mutations via dedicated actions.
- Encourages testable, compartmentalized logic.

## Reset vs Load
| Action | Purpose | Merge? |
|--------|---------|--------|
| resetScene | Return to fresh defaults | No |
| loadScene | Replace entire scene | No |
| applyPatch (future?) | Partial updates | Yes (if introduced later) |

## Persistence Interaction
- Profile load uses `loadScene` overwriting current scene (M6).
- Upgrades invoked prior to insertion.