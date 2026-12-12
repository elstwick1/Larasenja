# System Architecture — Target State
**Status:** Proposed architecture; no backend is implemented.

## Principles
Start static and serverless; separate catalogue metadata from audio binaries; keep public content public and private client material private; store secrets server-side; gate production migrations and public release with owner approval; use provider adapters.

## Phase 0 — current
Static HTML/CSS/JS website in GitHub. No API, database, authentication, checkout or audio hosting is connected.

## Phase 1 — catalogue site
Cloudflare Pages for static website. Add Workers API only when dynamic catalogue or inquiry requirements justify it. Audio can remain on an established distribution platform; do not stream large audio through Worker responses.

## Phase 2 — studio operations
Workers API + D1 for structured metadata and inquiry status; R2 for private project files and approved deliverables. Define access rules and retention before client uploads.

## Logical components
Web UI; catalogue service; rights registry; inquiry service; private asset storage; aggregate analytics; provider adapters for audio generation, storage, email and distribution.

## Data flow
Visitor → static site → public catalogue data → external listening platform.
Buyer → inquiry form → Worker validation → D1 inquiry record → owner notification.
Studio workflow → rights check → private R2 assets → approved final delivery.

## Security boundaries
Public site cannot read private R2 objects or internal inquiry records. Admin routes require authentication and role checks. Signed URLs are short-lived and scoped. Validate MIME type, size and filenames; rate-limit uploads; audit administrative changes.

## Open decisions
Authentication provider, Cloudflare quotas, email provider, payment method, audio distributor, analytics approach and retention periods. No production service is assumed configured.
