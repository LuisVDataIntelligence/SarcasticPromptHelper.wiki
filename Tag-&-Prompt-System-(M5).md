
Provides lightweight tagging + prompt assembly for generation.

## Components
| Component | Role |
|-----------|------|
| tagStore | Maintains available tags & categories |
| tagSelection | Per-scene tag activation map |
| promptAssembler | Deterministic string builder |

## Tag Data (Example)
```ts
interface Tag {
  key: string;
  label: string;
  category?: string;
  weight?: number; // future
}

type TagSelection = Record<string, boolean>;
```

## Autocomplete (M5 Scope)
- Prefix match on tag `key` or `label`.
- Case-insensitive.
- Returns limited list (e.g., top 10).

## Assembly Rule
1. Gather active tags (in insertion order OR chosen stable ordering).
2. Join with `, `.
3. Optional user freeform prefix/suffix (future extension).

Example:
```
["masterpiece", "cinematic lighting", "sharp focus"] 
→ "masterpiece, cinematic lighting, sharp focus"
```

## Determinism Requirement
Identical active tag set & ordering strategy → identical prompt string.

## Tests
- Adding a tag sets selection to true.
- Removal clears from assembled prompt.
- Autocomplete returns expected suggestions for given prefix.

## Future Enhancements (Out of Scope M5)
- Weighted tags `(tag:1.2)`
- Negative prompts
- Category filtering logic