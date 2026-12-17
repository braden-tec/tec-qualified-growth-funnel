# TEC Qualified Customer-Acquisition Funnel

A self-contained, mobile-first static review funnel for established home-service businesses. It is designed around qualified sales opportunities, not raw lead volume.

## Routes
- `index.html` — long-form sales letter and qualification CTA.
- `apply.html` — multi-step qualification application, one question at a time, progress, Back, retained answers, contact last, local-only review.
- `booking.html` — qualified booking explanation. Calendar is deliberately a placeholder; no URL was supplied or verified.
- `confirmation.html` — booking preparation prototype; clearly states there is no live booking.
- `blueprint.html` — customized acquisition blueprint page; planned $497–$997 range, no checkout or fixed price.
- `not-ready.html` — readiness/nurture route.
- `not-fit.html` — respectful fit route.
- `onboarding.html` — post-acceptance onboarding demo, not a contract or live intake.

## Live vs placeholder
All routes are static and public after GitHub Pages deployment. The application only saves answers in the visitor's local browser storage; there is no network submission. No CRM, calendar, payment, checkout, ads, live automation, client system, or onboarding integration is connected. The static prototype does not currently automate routing from the application to the booking, not-ready, not-fit, or blueprint pages. The booking, confirmation, blueprint purchase, and onboarding surfaces are labeled as review/demo placeholders. No testimonials, customer results, guarantees, or urgency claims are included.

## Preview locally
Open `index.html` directly, or run `python3 -m http.server 8000` from this directory and visit `http://localhost:8000`. All page links are relative.

## Adapt for a vertical
Duplicate the copy and page family into a vertical-specific version (for example roofing, HVAC, remodeling, fencing, landscaping, plumbing, or electrical). Change the buyer language, service-area examples, typical lead qualification, economics questions, objections, and approved proof together. Keep the message focused on qualified opportunities and the full path from first inquiry to sales conversation. Do not invent results or claims. Keep routing links relative, and update survey questions/options without changing the explicit local-only behavior unless a verified endpoint is separately approved.

## Design and build
TEC monochrome logo and black/white brand palette, restrained red conversion accent, direct-response hierarchy, inline CSS/JS, no external runtime assets. Built from the V4 no-overlap funnel map and strategy review. Static HTML only.
