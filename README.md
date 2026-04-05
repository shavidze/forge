# Forge

Stop starting from scratch. Forge analyzes your codebase and generates a complete Claude Code ecosystem — `CLAUDE.md`, primitives, agents, skills, and development plans.

## What It Does

Every Claude Code project needs a `.claude/` folder with rules, agents, and skills. Most developers either skip this entirely or copy-paste from old projects. Forge reads your actual code and generates everything tailored to your stack.

## Commands

| Command | What It Does | Duration |
|---------|-------------|----------|
| `/forge:setup` | Scan project → generate CLAUDE.md + full .claude/ ecosystem | ~3 min |
| `/forge:plan` | Generate development plans with Sprint Contracts and dependency graphs | ~5 min |
| `/forge:audit` | Audit existing setup — find gaps, outdated info, fix them | ~2 min |

## Supported Stacks (v1)

### Frontend
- React / Next.js / Remix
- Tailwind CSS v4
- TypeScript (strict)
- Biome linter

### Backend
- .NET (ASP.NET Core)
- MSSQL (EF Core + Dapper)
- JWT auth

### Project Types
- **Portfolio** — artist, designer, developer sites
- **Marketplace** — two-sided platforms (buyer/seller)
- **SaaS** — booking systems, dashboards, management tools
- **E-Commerce** — digital or physical product stores
- **API-Only** — backend services without frontend

## Plugin Ecosystem

Forge recommends companion plugins based on your project type:

- **[market-lens](https://github.com/shavidze/market-lens)** — Product audit through Kotler's marketing lenses
- **[cross-lens](https://github.com/shavidze/cross-lens)** — Cross-discipline analysis (behavioral design, systems thinking, game theory)

## Install

```bash
/plugin marketplace add shavidze/forge
```

## Author

Built by [shavidze](https://github.com/shavidze)

## License

MIT
