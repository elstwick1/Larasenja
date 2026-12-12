# UI/UX Design System
## Design intent
A quiet editorial music label, not a generic SaaS dashboard. The interface should feel warm, tactile and calm while keeping information architecture obvious.

## Principles
1. Listening context first: explain what each series is for.
2. One primary action per section.
3. Calm hierarchy: editorial headlines, short body copy, restrained labels.
4. Real state over decoration: “coming soon” is explicit, not a fake feature.
5. Mobile-first and accessible.

## Tokens
| Token | Value | Role |
|---|---|---|
| paper | #f4f0e8 | page background |
| ink | #252b27 | primary text |
| muted | #68716a | secondary text |
| forest | #354b3e | primary action/footer |
| sage | #dce2d6 | calm section surface |
| clay | #bd795d | accent |

Typography: Playfair Display for display headings; DM Sans for interface/body. Verify font loading and fallback.

## Components
Header/navigation; two-column desktop hero that stacks on mobile; numbered mood card; editorial section header; three-column service list that stacks on mobile; contact notice without input until a real endpoint exists; concise footer.

## Responsive baseline
Current CSS breakpoint is 760px. Verify 1440, 1024, 768, 390 and 320 widths. Avoid fixed-height text containers.

## Accessibility
Semantic landmarks and headings; keyboard-visible focus; WCAG AA contrast target (4.5:1 normal text, 3:1 large text); touch targets ideally 44×44 CSS px; accurate accessible names and expanded state; reduced-motion support; meaningful alt text.

## Usability tests
Ask a first-time visitor to identify the brand, select a mood, understand catalogue status and find the collaboration path. Record task success, confusion and time-to-understanding.

## Design evidence status
This is the authored starter direction in the current repository. No Taste Engine reference search has been run because the available curated search consumes account credits. Treat benchmarked visual direction as pending.
