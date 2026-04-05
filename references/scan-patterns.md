# Scan Patterns

Detection rules used by the Setup skill to identify the project's technology stack. Each pattern defines what to look for and what it means.

---

## Package Detection

### Node.js (package.json)
```
File: package.json
Read: dependencies, devDependencies, scripts, name, version
Extract:
  - All dependency names and versions
  - Script commands (dev, build, start, lint, test)
  - Package manager (check for yarn.lock, pnpm-lock.yaml, package-lock.json)
```

### .NET (*.csproj)
```
File: *.csproj (glob for all)
Read: TargetFramework, PackageReference items
Extract:
  - .NET version (net8.0, net9.0, net10.0)
  - All NuGet package names and versions
  - Project type (Web, API, Library)
```

### Other Ecosystems
```
composer.json → PHP (Laravel, Symfony)
Cargo.toml → Rust
go.mod → Go
pyproject.toml / requirements.txt → Python
Gemfile → Ruby
```

---

## Framework Detection

| Signal | Framework | Version Source |
|--------|-----------|---------------|
| `next` in dependencies | Next.js | package.json version |
| `next.config.*` exists | Next.js | confirm from config |
| `@remix-run/react` in dependencies | Remix | package.json version |
| `remix.config.*` exists | Remix | confirm |
| `vite` in devDependencies + `@vitejs/plugin-react` | React + Vite | package.json |
| `angular` in dependencies | Angular | package.json |
| `vue` in dependencies | Vue.js | package.json |
| `svelte` in dependencies | Svelte | package.json |
| `Microsoft.AspNetCore` in csproj | ASP.NET Core | TargetFramework |
| `Program.cs` with `WebApplication.CreateBuilder` | .NET Minimal API | csproj |

### Next.js App Router vs Pages Router
```
app/ directory exists → App Router
pages/ directory exists → Pages Router
Both exist → Hybrid (note in scan results)
```

---

## Styling Detection

| Signal | Technology | Version |
|--------|-----------|---------|
| `tailwindcss` in dependencies | Tailwind CSS | Check version number |
| `@theme` block in any CSS file | Tailwind CSS v4 | v4 confirmed |
| `tailwind.config.js` exists | Tailwind CSS v3 | v3 (config-based) |
| `@tailwind base` in CSS | Tailwind CSS | Either v3 or v4 |
| `styled-components` in deps | Styled Components | package.json |
| `@emotion/styled` in deps | Emotion | package.json |
| `*.module.css` files exist | CSS Modules | N/A |
| `sass` or `node-sass` in deps | Sass/SCSS | package.json |

---

## Design Token Detection

### Tailwind v4 Tokens
```
File: app.css, globals.css, or any CSS file with @theme
Pattern: @theme { ... }
Extract all custom properties:
  --color-* → color tokens
  --font-* → typography tokens
  --spacing-* → spacing tokens (if custom)
  --radius-* → border radius tokens
  --shadow-* → shadow tokens
```

### CSS Custom Properties
```
File: any CSS file
Pattern: :root { --variable-name: value; }
Extract all custom properties as potential tokens
```

### Tailwind v3 Config Tokens
```
File: tailwind.config.js
Pattern: theme.extend.colors, theme.extend.fontFamily, etc.
Extract extended theme values
```

---

## Backend Detection

| Signal | Technology |
|--------|-----------|
| `Microsoft.AspNetCore.App` framework reference | ASP.NET Core |
| `Program.cs` with builder pattern | .NET 6+ Minimal Hosting |
| `Startup.cs` with ConfigureServices | .NET 5 or earlier hosting |
| `express` in dependencies | Express.js (Node) |
| `fastify` in dependencies | Fastify (Node) |
| `django` in requirements | Django (Python) |
| `flask` in requirements | Flask (Python) |
| `laravel` in composer.json | Laravel (PHP) |

---

## Database Detection

| Signal | Technology |
|--------|-----------|
| `Microsoft.EntityFrameworkCore.SqlServer` | MSSQL via EF Core |
| `Npgsql.EntityFrameworkCore.PostgreSQL` | PostgreSQL via EF Core |
| `Pomelo.EntityFrameworkCore.MySql` | MySQL via EF Core |
| `Microsoft.EntityFrameworkCore.Sqlite` | SQLite via EF Core |
| `Dapper` in csproj | Dapper (raw SQL) |
| `prisma` in dependencies | Prisma (Node) |
| `drizzle-orm` in dependencies | Drizzle (Node) |
| `mongoose` in dependencies | MongoDB (Node) |
| Connection string containing `Server=` | MSSQL likely |
| Connection string containing `Host=` | PostgreSQL likely |

---

## Infrastructure Detection

### Docker
```
Dockerfile exists → Docker support
docker-compose.yml exists → Multi-container setup
.dockerignore exists → Docker configured
```

### CI/CD
```
.github/workflows/*.yml → GitHub Actions
.gitlab-ci.yml → GitLab CI
Jenkinsfile → Jenkins
.circleci/config.yml → CircleCI
bitbucket-pipelines.yml → Bitbucket Pipelines
```

### Deployment
```
fly.toml → Fly.io
vercel.json or .vercel/ → Vercel
render.yaml → Render
netlify.toml → Netlify
Procfile → Heroku
```

---

## Linter Detection

| Signal | Linter |
|--------|--------|
| `biome.json` or `biome.jsonc` exists | Biome |
| `@biomejs/biome` in devDependencies | Biome |
| `.eslintrc*` exists | ESLint |
| `eslint` in devDependencies | ESLint |
| `.prettierrc*` exists | Prettier |
| `prettier` in devDependencies | Prettier |

**Priority:** If both Biome and ESLint are detected, note both but prefer Biome as the primary linter.

---

## i18n Detection

| Signal | Library |
|--------|---------|
| `next-intl` in dependencies | next-intl |
| `react-intl` in dependencies | react-intl |
| `i18next` in dependencies | i18next |
| `[locale]` folder in app/ | Next.js i18n routing |
| `messages/` or `locales/` folder exists | Translation files |

### Language Detection
```
messages/en.json → English
messages/ka.json → Georgian
messages/de.json → German
(list all found locales)
```

---

## CMS Detection

| Signal | CMS |
|--------|-----|
| `sanity` or `@sanity/client` in dependencies | Sanity |
| `sanity.config.*` exists | Sanity (confirmed) |
| `contentful` in dependencies | Contentful |
| `strapi` in dependencies | Strapi |
| `@prismic/client` in dependencies | Prismic |
| `keystonejs` in dependencies | KeystoneJS |

---

## Auth Detection

| Signal | Auth Method |
|--------|-------------|
| `firebase` + `firebase/auth` in dependencies | Firebase Auth |
| `next-auth` or `@auth/core` in dependencies | NextAuth / Auth.js |
| `@clerk/nextjs` in dependencies | Clerk |
| `@supabase/auth-helpers` in dependencies | Supabase Auth |
| `AddAuthentication` + `JwtBearer` in .NET code | JWT Bearer (.NET) |
| `AddIdentity` in .NET code | ASP.NET Identity |

---

## Project Type Heuristics

Use these rules to guess the project type when not explicitly stated:

| Signals | Likely Type |
|---------|------------|
| Portfolio-like pages (about, work, contact) + CMS + image-heavy | **Portfolio** |
| Two user types + listings + reviews + payments | **Marketplace** |
| Dashboard + CRUD + auth + roles + charts | **SaaS** |
| Products + cart + checkout + payments | **E-Commerce** |
| API-only (.NET Web API) + no frontend deps + Swagger | **API-Only** |
| Blog + posts + categories + comments | **Blog** (treat as Portfolio) |
| Landing page only + no dynamic content | **Landing** (treat as Portfolio) |

If multiple signals conflict, ask the user to confirm.
