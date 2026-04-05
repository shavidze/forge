# Sprint Contract Template

This template is used to generate `plans/v{N}/{NN}-{feature}/PLAN.md`. Each Sprint Contract is a self-contained work unit.

---

```markdown
# Sprint Contract: {{FEATURE_NAME}}

**Sprint:** {{SPRINT_NUMBER}}
**Status:** {{STATUS}}
**Estimated effort:** {{ESTIMATED_HOURS}} hours
**Generated:** {{DATE}}

## Description

{{FEATURE_DESCRIPTION}}

## Rules

1. **Complete all tasks in order** — tasks are sequenced for a reason
2. **One task = one commit** — keep commits atomic and reviewable
3. **Test as you go** — don't save all testing for the end
4. **Update status** — mark tasks done as you complete them
5. **Don't gold-plate** — implement what's specified, nothing more
6. **Ask if stuck** — if a task is unclear, ask before implementing

## Dependencies

### Upstream (must be done before this sprint)
{{#UPSTREAM_DEPS}}
- [{{DEP_STATUS}}] {{DEP_NAME}} — {{DEP_REASON}}
{{/UPSTREAM_DEPS}}

{{#IF_NO_UPSTREAM}}
- None — this sprint can start immediately
{{/IF_NO_UPSTREAM}}

### Downstream (unlocked after this sprint)
{{#DOWNSTREAM_DEPS}}
- {{DEP_NAME}} — {{DEP_REASON}}
{{/DOWNSTREAM_DEPS}}

{{#IF_NO_DOWNSTREAM}}
- None — this is a leaf sprint
{{/IF_NO_DOWNSTREAM}}

## Tasks

{{#TASK_SECTIONS}}
### {{TASK_GROUP_NAME}}

{{#TASKS}}
- [ ] **{{TASK_NAME}}** ({{TASK_HOURS}}h)
  {{TASK_DESCRIPTION}}
  {{#IF_TASK_NOTES}}
  > {{TASK_NOTES}}
  {{/IF_TASK_NOTES}}
{{/TASKS}}

{{/TASK_SECTIONS}}

## Acceptance Criteria

When this sprint is complete, ALL of the following must be true:

{{#ACCEPTANCE_CRITERIA}}
- [ ] {{CRITERION}}
{{/ACCEPTANCE_CRITERIA}}

## Technical Notes

{{TECHNICAL_NOTES}}

## Files to Create/Modify

| Action | Path | Description |
|--------|------|-------------|
{{#FILE_ROWS}}
| {{ACTION}} | `{{FILE_PATH}}` | {{FILE_DESCRIPTION}} |
{{/FILE_ROWS}}

## Definition of Done

- [ ] All tasks checked off
- [ ] All acceptance criteria met
- [ ] Code reviewed (by code-reviewer agent or manually)
- [ ] No TypeScript errors (`tsc --noEmit`)
- [ ] Linter passes (`biome check .`)
- [ ] Tested on mobile and desktop
- [ ] Committed with conventional commit message
```
