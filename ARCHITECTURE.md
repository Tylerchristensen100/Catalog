# Catalog Architecture

University program and course catalog. Students browse programs and courses. Faculty manage the data through a separate dashboard.

```
Browser ──► nginx (:3100)
              ├─ /          ──► Go app (:3000)   server-rendered pages (templ + html/template)
              ├─ /admin/*   ──► React SPA (static build)
              ├─ /core/*    ──► shared CSS variables (branding)
              └─ /api/*     ──► Go app (JSON API, Swagger at /api/docs)
Go app ──► MySQL (GORM)      Go app ◄──► Zitadel (OAuth2 / token introspection)
```

- **Backend** (`app/`): Go 1.24.
  - `internal/router` holds public handlers and `admin/` handlers.
  - `internal/database` has one repository per entity, each with unit tests and a `mock_db` package.
  - `internal/auth` is the SSO token interceptor. `internal/models` are generated GORM models.
  - `templ` components render the public catalog, which keeps it fast and SEO-friendly.
- **Admin dashboard** (`admin/`): React 18, Vite, Mantine UI, React Router, Axios.
  - OAuth callback flow with a protected-route wrapper.
  - A repository layer per entity, with context-based data state.
  - CSV bulk upload for programs and courses.
  - Cypress end-to-end tests.
- **Data model**: schools, programs, majors, courses, grad levels, CIP codes and users, with role-based access.
- **Ops**: `docker-compose` with DB, app and nginx services, watch-mode rebuilds, and a single `core/vars.css` that re-brands both frontends.

**Skills shown:** full-stack ownership, OAuth2/OIDC SSO, SSR plus SPA hybrid, repository pattern, mocked-DB unit tests, E2E tests, containerized deployment.
