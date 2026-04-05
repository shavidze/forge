# Dependency Graph Template

This template is used to generate `plans/v{N}/DEPENDENCY_GRAPH.md`. The Plan skill fills in the ASCII art based on feature dependencies.

---

```markdown
# Dependency Graph — {{PLAN_VERSION}}

## Legend
- `[DONE]` — feature is complete
- `[TODO]` — feature not yet started
- `[PARTIAL]` — feature is partially complete
- `→` — depends on (must be done first)
- `||` — can run in parallel

## Feature Dependencies

```
{{DEPENDENCY_ASCII}}
```

### Example Format

```
[DONE] Foundation
  ├→ [PARTIAL] Core Pages
  │    ├→ [TODO] Content System (Sanity)
  │    │    ├→ [TODO] i18n
  │    │    └→ [TODO] Polish
  │    │         └→ [TODO] Launch
  │    └→ [TODO] Polish
  └→ [TODO] Content System (Sanity)
```

## Critical Path

The longest chain of dependent features determines the minimum timeline:

```
{{CRITICAL_PATH_ASCII}}
```

**Critical path length:** {{CRITICAL_PATH_HOURS}} hours estimated

## Parallel Tracks

These features can be worked on simultaneously (no dependencies between them):

{{#PARALLEL_GROUPS}}
### Track {{TRACK_NUMBER}}
{{TRACK_FEATURES}}
{{/PARALLEL_GROUPS}}

## Blocked Features

Features that cannot start until their dependencies are complete:

| Feature | Blocked By | Estimated Unblock |
|---------|-----------|-------------------|
{{#BLOCKED_ROWS}}
| {{FEATURE_NAME}} | {{BLOCKED_BY}} | After Sprint {{UNBLOCK_SPRINT}} |
{{/BLOCKED_ROWS}}
```
