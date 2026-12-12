# Backend Developer Handoff
**Current status:** No backend exists. This document describes a future minimum backend, not a deployed service.

## When to build
Only when a real requirement exists for catalogue administration, inquiries, private client assets or licensed delivery. Do not build login, checkout or dashboards for completeness alone.

## Proposed stack
Cloudflare Workers for API logic; D1 for structured records; R2 for private assets. Confirm current free-tier quotas and terms before implementation. No paid service without explicit approval.

## Initial entities
- tracks: id, slug, title, series, description, status, release_date, public_url, artwork_key.
- contributors: id, display_name, role, credit_text, permission_reference.
- rights_records: id, track_id, right_type, evidence_uri, owner, territory, start_date, end_date, allowed_use, restrictions, review_status.
- inquiries: id, created_at, contact_channel, project_type, use_case, deadline, status, consent_version.
- deliverables: id, inquiry_id, object_key, file_type, checksum, license_record_id, created_at.

## API outline — future only
GET /api/releases: public released catalogue only.
GET /api/releases/:slug: public release details.
POST /api/inquiries: validated inquiry intake with abuse controls.
Admin endpoints: authenticated and role-gated; never public.
No endpoint is live today.

## Data protection
Collect minimum fields; validate and normalize input; rate-limit public submissions; define retention/deletion; never log credentials or full private briefs; restrict R2 access; use short-lived signed download links.

## Migrations
Version every migration. Back up D1 before production changes. Test on non-production first. Require owner approval before production schema changes. Provide rollback or restore steps.
