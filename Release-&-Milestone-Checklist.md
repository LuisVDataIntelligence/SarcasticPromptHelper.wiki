Use this list when closing a milestone or preparing a tagged release.

## Pre-Closure
- [ ] All milestone issues closed or deferred explicitly.
- [ ] Generation settings changes (if any) documented.
- [ ] Test suite green (CI).
- [ ] No unreviewed TODO comments in affected modules.
- [ ] Roadmap status updated.

## Documentation
- [ ] Wiki pages touched updated (Architecture, Schema if needed).
- [ ] Changelog entry drafted.
- [ ] Any new adapters listed.

## Quality
- [ ] Lint & type checks pass.
- [ ] No console errors during smoke test.
- [ ] Accessibility scan (for UI milestones) passes critical issues.

## Rollback Notes
- [ ] List single folder revert path.
- [ ] Note migration/adapter reversibility.

## Tagging (Optional)
```
git tag -a v0.x.y -m "Milestone M# completion"
git push origin v0.x.y
```

## Communication
- [ ] Summarize: scope, highlights, limitations.
- [ ] Flag deferred items (carry to next milestone).