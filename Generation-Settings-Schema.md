Central structured config controlling generation parameters. Maintained via extend-only policy until M7.

## Version Timeline
| Version | Milestone | Added Fields |
|---------|-----------|--------------|
| v0 | M0 | model, sampler_name, scheduler |
| v0.1 | M3 (payload shape) | + width, height, steps, seed (placeholder) |
| v0.2 | M4 | (no additions; LoRA & ControlNet external arrays) |
| v0.3 | M5 | (no additions) |
| v1 | M7 | + cfg, vae, denoise?, batch, count, LoRA strengths, ControlNet weights, enhancementProfile, randomizationSeed |

## v0 (Initial)
```ts
export interface GenerationSettingsV0 {
  model: string | null;
  sampler_name: string | null;
  scheduler: string | null;
}
```

## Candidate v1 (Projected)
```ts
export interface GenerationSettingsV1 {
  version: 'v1';
  model: string | null;
  sampler_name: string | null;
  scheduler: string | null;
  width: number;
  height: number;
  steps: number;
  seed: number | null;
  cfg: number;
  vae: string | null;
  denoise?: number | null;           // optional, gating diffusion step
  batch: number;                     // batches to process
  count: number;                     // images per batch
  enhancementProfile?: string | null;
  randomizationSeed?: number | null; // applied to orchestrated randomness
  // LoRA & ControlNet strengths not embedded if kept external; if embedded:
  // loraStrengths?: Record<string, number>;
  // controlNetWeights?: Record<string, number>;
}
```

## Policy
1. No rename/remove before M7 freeze.
2. Upgrades performed with pure function:
```ts
function upgradeGenSettings(anyVersion: unknown): GenerationSettingsV1 { /* fill defaults */ }
```
3. Profiles store `schemaVersion` to drive upgrade path.

## Defaulting Strategy
| Field | Default | Justification |
|-------|---------|---------------|
| width/height | 512 | Common baseline |
| steps | 20 | Balanced speed/quality |
| seed | null | Allows backend randomization |
| cfg | 7.0 | Typical guidance |
| batch | 1 | Minimal |
| count | 1 | Determinism |
| denoise | null | Only for img2img style flows |
| randomizationSeed | null | Optional reproducibility layer |

## Validation (Example)
```ts
function validate(settings: GenerationSettingsV1) {
  if (settings.width % 8 !== 0) throw new Error('Width multiple of 8 required');
  // additional bounds checks...
}
```

## Upgrade Adapters
- `upgrade-v0-to-v1.ts`
- Chain capability (future) but aim to keep linear.

## Rationale for External LoRA / ControlNet
- Keeps generationSettings stable.
- Arrays may be large / dynamic.
- Strength & weight semantics distinct from base sampler fields.