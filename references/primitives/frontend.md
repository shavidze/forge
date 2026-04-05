# Frontend Primitives Catalog

7 primitives for frontend projects. Each primitive includes the full content template that gets written to `.claude/primitives/{NAME}.md`.

---

## 1. TAILWIND_FIRST

**Trigger:** Tailwind CSS detected in dependencies
**Description:** Utility-first CSS — no @apply in components, no custom CSS unless absolutely necessary

### Template Content

```markdown
# TAILWIND_FIRST

## Rule
Use Tailwind utility classes directly in JSX. Never use `@apply` in component-level CSS. Custom CSS is only allowed in the global `app.css` for:
- `@theme` block (design tokens)
- Base element styles (`html`, `body`)
- Third-party library overrides

## Do
```tsx
<button className="rounded-lg bg-primary px-4 py-2 text-sm font-medium text-white hover:bg-primary/90 transition-colors">
  Submit
</button>
```

## Don't
```css
/* component.css */
.submit-button {
  @apply rounded-lg bg-primary px-4 py-2 text-sm font-medium text-white;
}
```

## Exceptions
- Complex animations that require `@keyframes`
- Styles that must target third-party component internals
- Print stylesheets
```

---

## 2. TYPESCRIPT_STRICT

**Trigger:** TypeScript detected with `strict: true` in tsconfig
**Description:** Strict TypeScript — no `any`, explicit return types on exports, interfaces over types for objects

### Template Content

```markdown
# TYPESCRIPT_STRICT

## Rule
TypeScript strict mode is enabled. Follow these rules without exception:

1. **No `any`** — use `unknown` and narrow, or define a proper type
2. **Explicit return types** on all exported functions and public methods
3. **Interface for objects** — use `interface` for object shapes, `type` for unions/intersections/primitives
4. **No non-null assertions** (`!`) — use proper null checks or optional chaining
5. **No type assertions** (`as`) unless absolutely necessary and commented why

## Do
```tsx
interface ButtonProps {
  variant: "primary" | "secondary" | "ghost";
  size?: "sm" | "md" | "lg";
  children: React.ReactNode;
  onClick?: () => void;
}

export function Button({ variant, size = "md", children, onClick }: ButtonProps): React.JSX.Element {
  return <button onClick={onClick}>{children}</button>;
}
```

## Don't
```tsx
export function Button(props: any) {
  return <button onClick={props.onClick}>{props.children}</button>;
}
```
```

---

## 3. DESIGN_TOKENS

**Trigger:** `@theme` block detected in CSS or CSS custom properties in `:root`
**Description:** Use design tokens from the CSS custom properties — never hardcode colors, spacing, or font values

### Template Content

```markdown
# DESIGN_TOKENS

## Rule
All visual values must come from design tokens defined in `app.css` (or `globals.css`). Never hardcode:
- Colors — use `text-primary`, `bg-surface`, `border-muted`
- Spacing — use Tailwind spacing scale (which maps to `--spacing-*`)
- Font sizes — use `text-sm`, `text-base`, `text-lg` (mapped to `--font-size-*`)
- Border radius — use `rounded-sm`, `rounded-md`, `rounded-lg`

## Token Source
Tokens are defined in the `@theme` block:
```css
@theme {
  --color-primary: #f97316;
  --color-surface: #141416;
  --color-border: #23232a;
  --font-sans: 'Inter', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
}
```

## Do
```tsx
<div className="bg-surface border-border text-primary" />
```

## Don't
```tsx
<div className="bg-[#141416] border-[#23232a] text-[#f97316]" />
```
```

---

## 4. GIT_RULES

**Trigger:** Always included (git is universal)
**Description:** Conventional commits, branch naming conventions, PR size limits

### Template Content

```markdown
# GIT_RULES

## Commit Messages
Format: `type(scope): description`

Types:
- `feat` — new feature
- `fix` — bug fix
- `refactor` — code restructuring without behavior change
- `style` — formatting, missing semicolons, etc.
- `docs` — documentation changes
- `test` — adding or updating tests
- `chore` — build process, dependencies, tooling

Examples:
- `feat(auth): add JWT refresh token rotation`
- `fix(cart): prevent duplicate items on rapid click`
- `refactor(api): extract validation into middleware`

## Branch Naming
Format: `type/short-description`

Examples:
- `feat/user-authentication`
- `fix/cart-duplicate-items`
- `refactor/api-validation`

## PR Rules
- Max 400 lines changed per PR (excluding auto-generated files)
- One feature per PR
- PR title matches commit message format
- Description includes what changed and why
```

---

## 5. BIOME_LINTING

**Trigger:** Biome detected in devDependencies or `biome.json` exists
**Description:** Biome handles formatting and linting — no Prettier, no ESLint conflicts

### Template Content

```markdown
# BIOME_LINTING

## Rule
Biome is the single source of truth for formatting and linting. Do not:
- Add Prettier config files
- Add ESLint config files
- Use editor-specific formatting that conflicts with Biome

## Configuration
Biome config lives in `biome.json` (or `biome.jsonc`) at the project root.

## Running
```bash
# Check
npx biome check .

# Fix
npx biome check --write .

# CI
npx biome ci .
```

## Integration
- Pre-commit hook runs `biome check --write` on staged files
- CI pipeline runs `biome ci .` and fails on violations
```

---

## 6. SEMICOLONS

**Trigger:** Detected from Biome config or existing code patterns
**Description:** Enforce consistent semicolon usage (typically: always use semicolons)

### Template Content

```markdown
# SEMICOLONS

## Rule
Always use semicolons at the end of statements. This is enforced by Biome.

## Do
```tsx
const name = "forge";
const items = getItems();
export function setup(): void {
  console.log("ready");
}
```

## Don't
```tsx
const name = "forge"
const items = getItems()
export function setup(): void {
  console.log("ready")
}
```
```

---

## 7. FORWARDREF_COMPONENT

**Trigger:** React detected in dependencies
**Description:** Component pattern using `React.forwardRef` for reusable UI components that need ref forwarding

### Template Content

```markdown
# FORWARDREF_COMPONENT

## Rule
Reusable UI components (buttons, inputs, cards, etc.) MUST use `React.forwardRef` to allow parent components to access the underlying DOM element.

## Pattern
```tsx
import { forwardRef, type ComponentPropsWithoutRef } from "react";

interface ButtonProps extends ComponentPropsWithoutRef<"button"> {
  variant?: "primary" | "secondary" | "ghost";
  size?: "sm" | "md" | "lg";
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  ({ variant = "primary", size = "md", className, children, ...props }, ref) => {
    return (
      <button
        ref={ref}
        className={cn(buttonVariants({ variant, size }), className)}
        {...props}
      >
        {children}
      </button>
    );
  }
);

Button.displayName = "Button";
```

## When to Use
- Any component that renders a single DOM element (button, input, div, etc.)
- Components used in forms (need ref for focus management)
- Components used with animation libraries (need ref for measurements)

## When NOT to Use
- Page-level components
- Layout components
- Components that don't render a single focusable element
```
