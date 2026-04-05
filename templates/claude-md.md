# CLAUDE.md Template

This template uses `{{PLACEHOLDER}}` syntax. The Setup skill replaces all placeholders with values from the scan results.

---

```markdown
# {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}}

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
{{#STACK_ROWS}}
| {{LAYER}} | {{TECHNOLOGY}} | {{VERSION}} |
{{/STACK_ROWS}}

## Design System

{{#IF_DESIGN_TOKENS}}
### Tokens (from `@theme`)

| Token | Value | Usage |
|-------|-------|-------|
{{#TOKEN_ROWS}}
| `{{TOKEN_NAME}}` | `{{TOKEN_VALUE}}` | {{TOKEN_USAGE}} |
{{/TOKEN_ROWS}}

### Typography
- Sans: `{{FONT_SANS}}`
- Mono: `{{FONT_MONO}}`

### Breakpoints
- `sm` — 640px (mobile landscape)
- `md` — 768px (tablet)
- `lg` — 1024px (desktop)
- `xl` — 1280px (wide desktop)
{{/IF_DESIGN_TOKENS}}

{{#IF_NO_DESIGN_TOKENS}}
No design tokens detected. Define tokens in `app.css` using Tailwind v4's `@theme` block or CSS custom properties in `:root`.
{{/IF_NO_DESIGN_TOKENS}}

## Folder Structure

```
{{FOLDER_TREE}}
```

## Primitives

| Primitive | Description |
|-----------|-------------|
{{#PRIMITIVE_ROWS}}
| {{PRIMITIVE_NAME}} | {{PRIMITIVE_DESCRIPTION}} |
{{/PRIMITIVE_ROWS}}

Full definitions: `.claude/primitives/`

## Agents

| Agent | Role | When to Use |
|-------|------|-------------|
{{#AGENT_ROWS}}
| {{AGENT_NAME}} | {{AGENT_ROLE}} | {{AGENT_TRIGGER}} |
{{/AGENT_ROWS}}

Full definitions: `.claude/agents/`

## Skills

| Skill | Trigger |
|-------|---------|
{{#SKILL_ROWS}}
| {{SKILL_NAME}} | {{SKILL_TRIGGER}} |
{{/SKILL_ROWS}}

Full definitions: `.claude/skills/`

## Coding Rules

### General
- Language: TypeScript (strict mode)
- Linter: {{LINTER}} — run before every commit
- Commits: conventional commits (`type(scope): description`)
- Branches: `type/short-description`
- PRs: max 400 lines, one feature per PR

{{#IF_FRONTEND}}
### Frontend
- Styling: Tailwind utility classes only — no `@apply` in components
- Components: `forwardRef` for reusable UI elements
- State: minimize client state, prefer server data
- Images: always use `<Image>` with explicit dimensions and `alt`
- Loading: every async operation needs a loading state
- Errors: every async operation needs an error state
{{/IF_FRONTEND}}

{{#IF_BACKEND}}
### Backend
- API: always return `ApiResponse<T>` envelope
- Errors: use error taxonomy codes, never raw exception messages
- Controllers: thin — validate, call service, return response
- Data: EF Core for writes, Dapper for complex reads
- SQL: parameterized queries only, never concatenate user input
- Auth: JWT Bearer tokens, role-based authorization
{{/IF_BACKEND}}

{{#IF_I18N}}
### Internationalization
- Languages: {{LANGUAGES}}
- Translation files: `messages/{{LOCALE}}.json`
- Sanity fields: bilingual (`field_en`, `field_ka`)
- Every user-facing string must be translatable
{{/IF_I18N}}

## Environment Variables

{{#ENV_ROWS}}
- `{{ENV_NAME}}` — {{ENV_DESCRIPTION}}
{{/ENV_ROWS}}

{{#IF_NO_ENV}}
No `.env.example` found. Create one to document required environment variables.
{{/IF_NO_ENV}}

## Scripts

```bash
{{#SCRIPT_ROWS}}
{{SCRIPT_COMMAND}}  # {{SCRIPT_DESCRIPTION}}
{{/SCRIPT_ROWS}}
```

## Project-Specific Notes

{{PROJECT_NOTES}}
```
