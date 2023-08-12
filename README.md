# MenuFlow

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
