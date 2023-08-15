# MenuFlow architecture and trust boundaries

## Request flow

Browser Next.js export → same-origin NestJS controllers → strict Zod validation → authenticated role check → database transaction / row locks → audit entry → post-commit notification where applicable. SQL uses bound parameters. Authentication/audit and database adapters live in src/server/runtime.ts and database.ts; domain operations live in service.ts; constraints and stored procedures live in db/schema.sql.

## Domain invariants

- Table identity comes from the authenticated session; order bodies cannot override table or price.
- Atomic server-priced orders use deterministic row locking, immutable line-price snapshots, payload-bound idempotency keys and availability/revision validation.
- Kitchen workflow RECEIVED → PREPARING → READY is enforced at API and SQL layers. Compare-and-swap rejects stale transitions.
- Socket.IO pushes availability changes to every authenticated table. Order updates use table/kitchen rooms. Reconnect fetches fresh snapshots; 10-second polling is a degraded fallback, not the primary transport.
- Existing carts disable when sold-out updates arrive. Checkout rechecks stock even if the client misses an event. In-flight order/availability changes linearize at menu-row locks; an already committed order is not retroactively cancelled.
- Small self-contained frontend, no CDN/font dependency. Real older Android browser hardware is not tested; minimum supported browser versions and device profiling remain deployment work.

## Operational limits

- Single-node demonstration. Socket.IO in-memory rooms need a shared adapter and sticky/compatible transport routing before multi-instance deployment. No distributed outbox currently guarantees event delivery after a DB commit/process crash; periodic snapshot reload and reconnect recover the UI.
