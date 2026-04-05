# E-Commerce Archetype

Online stores selling digital or physical products — product catalogs, shopping carts, checkout flows, order management.

## Typical Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Remix (or Next.js) |
| Styling | Tailwind CSS v4 |
| Backend | ASP.NET Core (.NET 10) |
| Database | MSSQL (EF Core + Dapper) |
| Auth | JWT (Bearer tokens) |
| Payments | Stripe |
| Search | Full-text or Algolia |
| Deploy | Docker + Fly.io |

## Feature Roadmap

### Sprint 1: Foundation
- Project setup (Remix/Next.js + .NET API)
- Authentication (JWT, registration, login, social auth)
- Database schema (Users, Products, Categories, Orders)
- API response envelope and error taxonomy
- Base layout (header with cart icon, footer, navigation)
- Category navigation structure

### Sprint 2: Product Catalog
- Product CRUD (admin)
- Product listing pages with grid/list view
- Category and subcategory filtering
- Search with autocomplete
- Product detail page (images, description, variants, pricing)
- Product image gallery with zoom
- Related products / recommendations
- Pagination and sorting

### Sprint 3: Shopping Cart
- Cart management (add, remove, update quantity)
- Cart persistence (localStorage + server sync for logged-in users)
- Cart drawer / page
- Shipping cost calculation
- Discount codes / coupons
- Cart summary with totals
- Save for later / wishlist

### Sprint 4: Checkout & Payments
- Multi-step checkout (shipping → payment → review → confirm)
- Address management (saved addresses)
- Stripe payment integration
- Order creation and confirmation
- Order confirmation email
- Invoice PDF generation
- Payment error handling and retry

### Sprint 5: Order Management
- Order history (customer view)
- Order detail page with status tracking
- Admin order management dashboard
- Order status workflow (pending → processing → shipped → delivered)
- Shipping tracking integration
- Refund and return flow
- Customer support ticket from order

### Sprint 6: Polish & Launch
- SEO optimization (product pages, category pages, JSON-LD)
- Performance (image optimization, caching, CDN)
- Email templates (order confirmation, shipping, review request)
- Analytics (GA4 e-commerce events, Facebook Pixel)
- Mobile responsive refinement
- Accessibility audit
- Production deployment
- Inventory management basics

## Key Patterns

- **Conversion-focused** — every design decision optimizes for purchase
- **SEO-critical** — product and category pages must rank
- **Image-heavy** — product photography needs fast loading
- **Trust signals** — reviews, secure badges, return policy
- **Cart abandonment** — recovery emails, persistent cart
- **Analytics-rich** — track every funnel step

## Recommended Primitives
- TAILWIND_FIRST
- TYPESCRIPT_STRICT
- API_RESPONSE
- ERROR_TAXONOMY
- MINIMAL_CONTROLLER
- HYBRID_REPOSITORY
- GIT_RULES
- BIOME_LINTING

## Recommended Agents
- ui-developer
- code-reviewer
- api-developer
- sql-agent
- backend code-reviewer

## Recommended Skills
- tailwind-v4
- explain-code
- optimize-image
- ga4-analytics
- facebook-pixel
