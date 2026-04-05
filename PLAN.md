# Forge — Development Plan

## Overview

Build a Claude Code plugin that scans any codebase and generates a complete `.claude/` ecosystem — CLAUDE.md, primitives, agents, skills, and development plans.

## Phases

| Phase | Name | Status |
|-------|------|--------|
| 1 | Core Architecture | DONE |
| 2 | Setup Skill | DONE |
| 3 | Plan Skill | DONE |
| 4 | Audit Skill | DONE |
| 5 | Polish & Ship | IN PROGRESS |

---

## Phase 1: Core Architecture (DONE)

- [x] Plugin structure (`.claude-plugin/plugin.json`, `marketplace.json`)
- [x] Command files (`commands/setup.md`, `commands/plan.md`, `commands/audit.md`)
- [x] Reference architecture (archetypes, primitives, agents, skills, scan patterns)
- [x] Template system (`templates/claude-md.md`, `templates/plan-md.md`, etc.)

## Phase 2: Setup Skill (DONE)

- [x] 9-phase setup flow
- [x] Silent codebase scanning (package.json, *.csproj, tsconfig, app.css)
- [x] Archetype detection and matching
- [x] Primitive, agent, and skill selection with user confirmation
- [x] CLAUDE.md generation from template
- [x] .claude/ folder generation (primitives, agents, skills, prompts)
- [x] Plugin recommendations (market-lens, cross-lens)
- [x] Personal references injection

## Phase 3: Plan Skill (DONE)

- [x] 6-phase plan flow
- [x] Existing codebase analysis (what's already built)
- [x] Archetype-based feature proposal
- [x] Sprint Contract generation with task breakdowns
- [x] Dependency graph generation (ASCII format)
- [x] Master plan README with status table

## Phase 4: Audit Skill (DONE)

- [x] 6-phase audit flow
- [x] Deep scan comparing CLAUDE.md vs actual codebase
- [x] Traffic light report (red/yellow/green)
- [x] Automatic fix mode (update all / selective / report only)
- [x] Plugin gap detection
- [x] Summary with before/after comparison

## Phase 5: Polish & Ship (IN PROGRESS)

- [x] README.md
- [x] Landing page (docs/index.html)
- [ ] Marketplace submission
- [ ] GitHub release v1.0.0
- [ ] Cross-test on 3+ real projects
