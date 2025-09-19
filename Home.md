# SarcasticPromptHelper Wiki

Welcome to the SarcasticPromptHelper project documentation.

## Quick Start
1. Clone repository.
2. Install dependencies: `npm install` (or `pnpm install`).
3. Run tests/lint: `npm test` / `npm run lint`.
4. Follow milestone roadmap sequentially (no skipping schema evolution rules).

## Core Principles
- Incremental, milestone‑driven delivery.
- Schema is extend‑only until Milestone M7 freeze.
- Pure builders (request construction) separate from side‑effect adapters.
- Each milestone introduces one crisp invariant + minimal test coverage.
- Rollback plan: each feature isolated to a small folder / adapter—easy reversion.

## High‑Value Entry Points
| Topic | Page |
|-------|------|
| Roadmap & status | [Roadmap & Milestones](Roadmap-and-Milestones) |
| Architecture overview | [Architecture](Architecture) |
| Generation settings schema timeline | [Generation Settings Schema](Generation-Settings-Schema) |
| Request payload builder | [Request Builder Spec](Request-Builder-Spec) |
| Scene / state lifecycle | [State Management](State-Management) |
| Tags & prompt assembly | [Tag & Prompt System](Tag-and-Prompt-System) |
| Profile persistence | [Profiles](Profiles) |
| Testing strategy | [Testing Strategy](Testing-Strategy) |
| Naming & conventions | [Conventions](Conventions) |
| Release/milestone closure | [Release & Milestone Checklist](Release-Milestone-Checklist) |
| Future / spikes | [Future & Spikes](Future-and-Spikes) |
| Changelog template | [Changelog](Changelog) |

## Active Issues (Selected)
- M1 Core Scene: #7
- M3B Real Output: #10
- M6 Profile Management: #13
- M9 Video Stub: #16

(See Roadmap page for full list & placeholders.)

## Contributing
1. Confirm target milestone scope.
2. Avoid adding schema fields early—open an adapter if transformation is required.
3. Add/adjust tests for the singular invariant introduced.
4. Update Roadmap status row when merged.

## License / Governance
(Insert license or governance notes here.)

---
_Last updated: (replace with date when editing)_