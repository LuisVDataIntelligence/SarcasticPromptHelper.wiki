Sequential delivery ensures minimal churn. Schema additions accumulate; no renames/removals until M7.

| Milestone | Pattern | Focus | Key Artifacts | Status | Issues |
|-----------|---------|-------|---------------|--------|--------|
| M0 | scaffold | Clean slate, base `generationSettings` stub, test harness | `/modules` skeleton, genSettings v0 | Planned | (create) |
| M1 | feat(M1) | Scene state create/switch/reset | `modules/scene_state` | Open | #7 |
| M2 | feat(M2) | Generation settings panel (UI only) | `modules/generation_panel` | Planned | (create) |
| M3A | feat(M3A) | Output mock pipeline | `requestBuilder`, mock adapter | Planned | (create) |
| M3B | feat(M3B) | Real backend output orchestration | backend adapter, status states | Open | #10 |
| M4 | feat(M4) | LoRA & ControlNet arrays & strengths | `modules/lora`, `modules/control` | Planned | (create) |
| M5 | feat(M5) | Prompt assist basics (tags + completion) | `modules/tags` | Planned | (create) |
| M6 | feat(M6) | Profile save/load + export/import | `modules/profile` | Open | #13 |
| M7 | feat(M7) | Full generationSettings expansion | schema v1 final | Planned | (create) |
| M8 | chore(M8) | UI polish & accessibility pass | tokens, aria/focus | Planned | (create) |
| M9 | spike(M9) | Video pipeline stub | `modules/video` | Open | #16 |

## Gates / Minimal Assertions
| Milestone | Gate (Primary Test) |
|-----------|---------------------|
| M1 | Switching scenes resets `generationSettings` to defaults |
| M2 | Model dropdown selection persists across scene switches |
| M3 | Request builder pure & deterministic; payload schema shape validated |
| M4 | LoRA & ControlNet arrays included in outgoing payload |
| M5 | Prompt assembly includes newly added tag; autocomplete prefix works |
| M6 | Save→Load profile roundtrip deep equality (with auto-upgrade) |
| M7 | Full payload contains each declared field exactly once |
| M8 | Keyboard navigation + ARIA labels + zero console errors |
| M9 | Video stub isolated; zero regression in image path |

## Schema Evolution Policy
- Extend-only from M0–M6.
- M7: finalize v1 (add all deferred fields).
- If a structural change needed earlier → create adapter layer (no breaking storage mutation).

## Issue Creation Pattern
`feat(M#): short description`  
`chore(M#): description` (non-feature)  
`spike(M#): investigation target`

## Status Legend
Planned = Not yet started  
Open = Issue exists & in progress  
Done = Merged / delivered  
(Keep updated manually or via script later.)

---
_Last updated: (replace with date)_