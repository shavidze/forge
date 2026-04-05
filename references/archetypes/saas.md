# SaaS Archetype

Software-as-a-Service applications — booking systems, dashboards, management tools, CRM, project management.

## Typical Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite (or Next.js) |
| Styling | Tailwind CSS v4 |
| Backend | ASP.NET Core (.NET 10) |
| Database | MSSQL (EF Core + Dapper) |
| Auth | JWT (Bearer tokens) |
| Real-time | SignalR |
| Deploy | Docker + Fly.io |

## Feature Roadmap

### Sprint 1: Foundation
- Project setup (React/Vite + .NET API)
- Authentication (JWT, registration, login, forgot password)
- User roles (Admin, Manager, User)
- Database schema and initial migration
- API response envelope and error taxonomy
- Base dashboard layout (sidebar, header, content area)
- Route protection (auth guards)

### Sprint 2: Core CRUD
- Primary entity CRUD (the main "thing" the app manages)
- Data tables with sorting, filtering, pagination
- Form validation (client + server)
- Bulk actions (select all, delete, export)
- Detail views with tabbed sections
- Audit trail (who changed what, when)

### Sprint 3: Dashboard & Analytics
- Dashboard home with KPI cards
- Charts and graphs (trends, comparisons, distributions)
- Date range picker and filtering
- Export to CSV/Excel
- Saved views / custom filters
- Widget customization

### Sprint 4: Notifications & Calendar
- In-app notification system
- Email notifications (transactional emails)
- Notification preferences (per user)
- Calendar view (if applicable — bookings, deadlines, events)
- Reminders and scheduled actions
- Push notifications (optional)

### Sprint 5: Team & Permissions
- Team/organization management
- Invite system (email invitations)
- Role-based access control (RBAC)
- Permission matrix (view, create, edit, delete per entity)
- Activity feed (team-wide)
- User management admin panel

### Sprint 6: Polish & Launch
- Onboarding flow (first-time user experience)
- Help system (tooltips, documentation links)
- Keyboard shortcuts
- Performance optimization (lazy loading, caching)
- Error boundaries and fallback UI
- Production deployment and monitoring
- Subscription/billing integration (Stripe)

## Key Patterns

- **Dashboard-centric** — users live in the dashboard, not landing pages
- **Data-dense** — tables, charts, forms are the primary UI
- **Role-based** — different users see different things
- **Real-time** — notifications, live updates via SignalR
- **Multi-tenant** — data isolation between organizations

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
- ga4-analytics
