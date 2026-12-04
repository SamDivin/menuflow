# MenuFlow

> **Current repository status:** Public personal repository [SamDivin/menuflow](https://github.com/SamDivin/menuflow). [Publication and timeline provenance](docs/PUBLICATION.md). Earlier pending-publication notes below are retained local-handover snapshots, superseded by this record.

**Month 20 · Aug 2023 curriculum · verified retrospective implementation**

Next.js 16 App Router static frontend + real NestJS 11 controllers + PostgreSQL. Socket.IO realtime kitchen and table updates.

## What works

- Table identity comes from the authenticated session; order bodies cannot override table or price.
- Atomic server-priced orders use deterministic row locking, immutable line-price snapshots, payload-bound idempotency keys and availability/revision validation.
- Kitchen workflow RECEIVED → PREPARING → READY is enforced at API and SQL layers. Compare-and-swap rejects stale transitions.
- Socket.IO pushes availability changes to every authenticated table. Order updates use table/kitchen rooms. Reconnect fetches fresh snapshots; 10-second polling is a degraded fallback, not the primary transport.
- Existing carts disable when sold-out updates arrive. Checkout rechecks stock even if the client misses an event. In-flight order/availability changes linearize at menu-row locks; an already committed order is not retroactively cancelled.
- Small self-contained frontend, no CDN/font dependency. Real older Android browser hardware is not tested; minimum supported browser versions and device profiling remain deployment work.

## Run locally

Node 20.19+ (Node 22 recommended). From this repository:

```sh
npm ci
npm run build
npm start
# Open http://localhost:4020/apps/menuflow/
```

Without DATABASE_URL the app runs an in-memory PGlite PostgreSQL demo. Set DATABASE_PATH to a writable local directory for a persistent portable demo. In the aggregate Workbench only two heavy databases stay resident; LRU eviction resets in-memory demo data and disconnects its sockets. This is not a production persistence strategy.

```sh
export DATABASE_URL='postgresql://app:password@localhost:5432/menuflow'
npm start
```

The service listens on `0.0.0.0`, port `4020` or PORT. Browser API URLs are same-origin relative paths; never replace them with localhost in a deployed browser. All visual assets are local CSS or SVG. Bootstrap script hashes are computed from the static export for strict CSP; rebuilding the export requires a service restart.

## Demo accounts

Password: `demo-progress2023` (or DEMO_PASSWORD before the initial seed). Accounts appear in the sign-in selector. They are seeded demonstration identities, not an invitation/registration system. Changing DEMO_PASSWORD does not rotate existing hashes; rotate persisted identities deliberately. Production mode refuses startup unless DEMO_AUTH_ENABLED=true; that flag explicitly opts into demo identity, not production readiness.

Browser sessions are opaque, one-hour, HttpOnly, SameSite=Strict cookies. Native login with `channel: mobile` returns a bearer token. Passwords use scrypt. Mutations without bearer authentication require `X-Requested-With: progression`; cross-origin requests are rejected. Socket identity is rechecked periodically. No external OAuth/SSO provider is wired.

## Reproduce verification

```sh
npm run typecheck
npm test                         # 6 integration cases, portable PostgreSQL
ADMIN_DATABASE_URL=postgresql://admin:password@localhost:5432/postgres npm run test:postgres
npm audit --audit-level=moderate
```

The PostgreSQL runner creates a random isolated database and drops it in finally; never point an integration suite directly at production. GeoDrop's runner requires extension-creation privilege, or pre-provision PostGIS with an administrator and use an adjusted migration role. Tests were executed on PostgreSQL 17.12, not merely mocked.

## Deployment

`DB_PASSWORD` and `DEMO_PASSWORD` are required for Compose:

```sh
DB_PASSWORD='replace-me' DEMO_PASSWORD='replace-this-too' docker compose up --build
```

The image uses the checked-in verified static frontend; use `npm run build` before packaging frontend changes. Compose is provided but was not executed here. Terminate TLS at a trusted proxy, restrict proxy headers, add production identity, least-privilege roles and reviewed migrations, quotas, backup/restore drills, retention/deletion policy, metrics and load/security testing before real data. Runtime schema initialization is idempotent demo bootstrapping, not a reviewed migration system. Database owner privileges can drop protective triggers; append-only guarantees apply to ordinary application mutations, not hostile superusers.

See [architecture](docs/ARCHITECTURE.md), [test evidence](docs/TEST_EVIDENCE.md), [history provenance](docs/HISTORY_PROVENANCE.md).

## Current publication state

Implemented and verified locally. Q3 remote publication is pending fresh authentication; no remote, Public PR or closed Issue is claimed until its API result is recorded. Planned personal visibility: **Public**, owner `SamDivin`, no organization.
