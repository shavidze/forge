# Marketplace Archetype

Two-sided platforms connecting buyers and sellers — freelancer marketplaces, rental platforms, service booking, auction sites.

## Typical Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js (App Router) |
| Styling | Tailwind CSS v4 |
| Backend | ASP.NET Core (.NET 10) |
| Database | MSSQL (EF Core + Dapper) |
| Auth | JWT (Bearer tokens) |
| Search | Full-text search or Elasticsearch |
| Payments | Stripe Connect |
| Deploy | Docker + Fly.io |

## User Types

1. **Buyer** — searches, browses, purchases, reviews
2. **Seller** — lists items/services, manages orders, receives payments
3. **Admin** — moderates content, manages users, views analytics

## Feature Roadmap

### Sprint 1: Foundation
- Project setup (Next.js + .NET API)
- Authentication system (JWT, registration, login, refresh tokens)
- User roles and authorization (Buyer, Seller, Admin)
- Database schema design and initial migration
- API response envelope (`{ success, data, error }`)
- Error taxonomy (validation, auth, not-found, conflict, internal)
- Base layout with role-aware navigation

### Sprint 2: Catalog
- Listing CRUD (create, read, update, delete, soft-delete)
- Category and subcategory system
- Image upload and processing (thumbnails, gallery)
- Search with filters (category, price range, location, rating)
- Sorting (newest, price, rating, relevance)
- Pagination (cursor-based for performance)
- Listing detail page

### Sprint 3: User Profiles
- Seller profile (bio, portfolio, ratings, response time)
- Buyer profile (order history, favorites, reviews given)
- Profile editing and avatar upload
- Public profile pages
- Follow/favorite system
- Seller verification flow

### Sprint 4: Transactions
- Shopping cart / booking flow
- Stripe Connect integration (seller onboarding)
- Payment processing (checkout, hold, release)
- Order management (status tracking, notifications)
- Invoice generation
- Refund and dispute handling
- Transaction history

### Sprint 5: Reviews & Trust
- Review system (rating, text, photos)
- Review moderation (flag, approve, reject)
- Seller rating aggregation
- Trust score calculation
- Report system (listings, users, reviews)
- Admin moderation dashboard

### Sprint 6: Polish & Launch
- Email notifications (order updates, messages, reviews)
- Real-time messaging between buyer/seller
- SEO (listing pages, category pages)
- Performance optimization (caching, CDN)
- Mobile responsive refinement
- Admin analytics dashboard
- Production deployment and monitoring

## Key Patterns

- **Two-sided trust** — both parties need verification and reviews
- **Transaction safety** — escrow-like patterns, dispute resolution
- **Search-driven** — users find things through search, not navigation
- **Commission model** — platform takes a percentage of transactions
- **Moderation** — user-generated content needs moderation workflows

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
- firebase-auth (or JWT patterns)
- ga4-analytics
