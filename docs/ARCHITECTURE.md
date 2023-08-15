# MenuFlow architecture and trust boundaries

## Request flow

Browser Next.js export → same-origin NestJS controllers → strict Zod validation → authenticated role check → database transaction / row locks → audit entry → post-commit notification where applicable. SQL uses bound parameters. Authentication/audit and database adapters live in src/server/runtime.ts and database.ts; domain operations live in service.ts; constraints and stored procedures live in db/schema.sql.

## Domain invariants

- Table identity comes from the authenticated session; order bodies cannot override table or price.
- Atomic server-priced orders use deterministic row locking, immutable line-price snapshots, payload-bound idempotency keys and availability/revision validation.
- Kitchen workflow RECEIVED → PREPARING → READY is enforced at API and SQL layers. Compare-and-swap rejects stale transitions.
- Socket.IO pushes availability changes to every authenticated table. Order updates use table/kitchen rooms. Reconnect fetches fresh snapshots; 10-second polling is a degraded fallback, not the primary transport.
