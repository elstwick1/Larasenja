# Platform & Deployment Operations
## Current hosting state
Repository: elstwick1/Larasenja, branch main. Static site is committed. Cloudflare Pages deployment is not yet verified or live.

## Intended first deployment
Cloudflare Pages static project: framework preset None; build command empty; output directory repository root; no environment variables required for current static page. Use generated pages.dev URL for preview; custom domain is optional and not assumed.

## Deployment checklist
1. Confirm repository connection and correct branch.
2. Check build settings.
3. Deploy preview.
4. Verify homepage, mobile navigation, anchors and assets.
5. Inspect build logs and browser console.
6. Confirm no secrets or private files are published.
7. Obtain owner approval before promoting public production or attaching a domain.

## Environment separation
Development preview and production must be distinct. Never point test deployment at production data. If backend is added, keep dev/prod D1 and R2 resources separate.

## Reliability
Keep a known-good commit; document deployment timestamp and commit; check availability; roll back to last known-good deployment if a critical defect appears. GitHub Actions CI/CD is not required for initial static deployment.

## Cost controls
Check quotas before enabling Workers, D1, R2, analytics or external APIs. Alert before limits; never silently upgrade to a paid plan.
