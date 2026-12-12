# QA, Security & Analytics Plan
## QA release gate
Content/spelling review; mobile/desktop visual review; keyboard and screen-reader checks; link and asset integrity; browser console/network inspection; performance on typical mobile connection; rights ledger complete; AI disclosure assessed; owner approval recorded.

## Security baseline
No secrets in Git; server-side secrets only; least-privilege admin access; validate user input and uploads; rate-limit inquiry endpoints; restrict private files and use expiring links; review dependencies; back up production data before schema changes.

## Privacy baseline
No account collection for passive listeners. Inquiry forms collect only necessary project/contact details. Explain purpose, retention and contact route before collection. Avoid sensitive personal data. Provide a deletion/request path when personal data is stored.

## Analytics
Discovery: impressions, reach, traffic source, search queries.
Engagement: CTR, average view duration, completion, playlist starts, saves, returning viewers.
Commercial: qualified inquiries, response time, proposal conversion, project completion, repeat client rate.
Quality: release defects, takedown/claim events, rights exceptions, delivery rework.

## Event names if first-party analytics is added
mood_series_open, release_open, external_listen_click, custom_music_cta_click, inquiry_submit. Do not capture raw brief text or contact details in analytics events.

## Incident response
For rights complaint or privacy/security incident: pause affected content or endpoint, preserve evidence, notify owner, investigate scope, correct and document. Restore only after review.
