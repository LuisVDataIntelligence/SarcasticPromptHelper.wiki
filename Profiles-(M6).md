Persist and restore full scene snapshots including generation settings & relevant arrays.

## Use Cases
- User reuses configuration.
- Team shares repeatable setup via export/import.

## Snapshot Structure
```ts
interface ProfileSnapshot {
  id: string;              // profile id
  schemaVersion: string;   // generationSettings version
  createdAt: string;
  scene: Scene;            // sanitized
}
```

## Operations
| Operation | Description |
|-----------|-------------|
| saveProfile(scene) | POST snapshot to backend |
| listProfiles() | GET profile metadata list |
| loadProfile(id) | Fetch + upgrade + insert |
| exportProfile(id) | Download JSON file |
| importProfile(json) | Validate + upgrade + store |

## Upgrade Flow
1. Parse JSON.
2. Validate structural shape.
3. Apply generationSettings upgrade adapter.
4. Insert via `loadScene`.

## Roundtrip Test (Gate)
- Save current scene.
- Load profile.
- Deep compare (excluding generated IDs/time).

## Version Tagging
`schemaVersion` stored to drive future migrations; if missing treat as legacy (derive from heuristics).

## Security / Integrity
- Reject unknown fields (warn).
- Sanitize arrays (no executable code).
- Future: hash signature (out of scope M6).