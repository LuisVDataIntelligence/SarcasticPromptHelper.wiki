Tracks exploratory work that should not destabilize core features.

## M9: Video Pipeline Stub
Goal: Architectural placeholder without real video generation.
- Create `modules/video/`.
- Define interface `buildVideoRequest` (parallel to image builder).
- Provide mock adapter returning placeholder artifact (e.g., GIF or message).

## Potential Future Enhancements
| Idea | Description | Notes |
|------|-------------|-------|
| Model Inventory | Local caching & metadata display | Requires backend API alignment |
| Advanced Params | Refiner, tiling, upscale | Add after v1 schema freeze |
| Negative Prompt System | Parallel assembly for negatives | Integrate with request builder |
| Weighted Tagging | `(tag:1.2)` syntax | Extend prompt assembler |
| Multi-Scene Batch | Submit multiple scenes in single request | Orchestrator complexity increase |
| Parameter Presets | Named preset sets | Leverages profile infrastructure |

## Spike Guidelines
- Time-box (e.g., <= 1–2 days).
- Deliver a README or notes file with findings.
- No schema changes unless promoted via RFC issue.

## RFC Process (Lightweight)
1. Open `rfc: <topic>` issue.
2. Provide: Problem → Proposal → Impact → Alternatives.
3. After discussion, mark accepted and schedule milestone.