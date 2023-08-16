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
- Demo sessions are one hour, no refresh-token service. Expired native sessions keep outbox rows pending; reauthenticate the same origin/account to resume. Native credentials live in platform secure storage, but SQLite inspection data is not encrypted in this build. Device compromise, platform backups and data-at-rest policy require separate review.
- Upload sizes are bounded per inspection but aggregate account storage/rate quotas, abandoned-upload garbage collection, virus scanning and retention controls remain deployment work.
- The illustrative field grid is not a downloaded map, navigation product or precise basemap. Marker coordinates derive from records but the view clamps off-region positions.
- Synthetic JPEG fixtures and seeded restaurant/member identities are test/demo data. Decorative spark motifs are not historical telemetry.
- No certificate signature PKI, statutory membership policy certification, payment collection, external message delivery or production identity is claimed.
- Android/iOS camera, GPS permissions, secure storage and background execution are wired where described, but no physical device, airplane-mode toggle, keystore roundtrip, signed APK or iOS archive was exercised. Restart/offline invariants are verified using real Dart and a file-backed SQLite database plus actual Nest/PostGIS HTTP integration.
