# Portfolio Archetype

Personal or professional portfolio sites — artists, designers, developers, photographers, musicians.

## Typical Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js (App Router) |
| Styling | Tailwind CSS v4 |
| CMS | Sanity |
| i18n | next-intl (EN + native language) |
| Deploy | Vercel / Fly.io |
| Analytics | GA4 + Facebook Pixel |

## Feature Roadmap

### Sprint 1: Foundation
- Project setup (Next.js + TypeScript + Tailwind v4)
- Design system tokens extraction (`@theme` block)
- Layout shell (header, footer, navigation)
- Responsive breakpoints
- Dark/light theme toggle
- Font loading (Google Fonts or local)

### Sprint 2: Core Pages
- Home / Landing page (hero, featured work, about preview)
- About page (bio, skills, timeline, downloadable CV)
- Work / Portfolio page (grid/list of projects with filtering)
- Single Project page (gallery, description, tech stack, links)
- Contact page (form, social links, email)

### Sprint 3: Content System
- Sanity CMS initialization and studio setup
- Schemas: Project, BlogPost, SiteSettings, Author
- GROQ queries for each content type
- PortableText renderer for rich content
- Image pipeline (Sanity CDN + Next.js Image)
- Preview mode for draft content
- Webhook for on-demand revalidation (ISR)

### Sprint 4: Internationalization
- next-intl setup with locale routing
- Translation files (messages/en.json, messages/ka.json)
- Language switcher component
- Bilingual Sanity fields (title_en, title_ka)
- SEO meta tags per locale
- Alternate hreflang tags

### Sprint 5: Polish
- Page transitions and micro-animations (Framer Motion)
- Loading states and skeleton screens
- Error boundaries and 404/500 pages
- Accessibility audit (WCAG 2.1 AA)
- Performance optimization (Core Web Vitals)
- SEO metadata (OpenGraph, Twitter Cards, JSON-LD)

### Sprint 6: Launch
- Production deployment
- Analytics setup (GA4 + Facebook Pixel)
- Sitemap and robots.txt
- Social sharing images (OG images)
- Lighthouse audit (target: 90+ all categories)
- DNS and domain configuration

## Key Patterns

- **Content-first** — all pages driven by CMS data
- **Image-heavy** — optimize aggressively (WebP/AVIF, lazy loading, blur placeholders)
- **Bilingual** — every user-facing string must support both languages
- **Minimal JavaScript** — leverage SSR/SSG, minimize client-side JS
- **SEO-critical** — every page needs proper metadata

## Recommended Primitives
- TAILWIND_FIRST
- TYPESCRIPT_STRICT
- DESIGN_TOKENS
- GIT_RULES
- BIOME_LINTING
- SEMICOLONS

## Recommended Agents
- ui-developer
- code-reviewer
- design-evaluator
- docs-explorer

## Recommended Skills
- tailwind-v4
- sanity-cms
- optimize-image
- explain-code
- ga4-analytics
- facebook-pixel
