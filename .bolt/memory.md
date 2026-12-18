# Project memory

## Product intent & audience

- Invoice Generator app built with Vite + React (Node.js starter base). Primary deliverable so far: a comprehensive `FEATURES.md` document in the project root inventorying every feature.
- Users appear to be Indian small businesses: GSTIN fields, CGST/SGST tax splitting (e.g. 5% → 2.5% + 2.5%), HSN codes, e-invoice settings, Razorpay payments, WhatsApp sharing.
- Audience includes both end users (invoice creators) and administrators (user/plan management).

## Brand personality & voice

- No explicit brand voice defined yet; assistant output uses clear, structured documentation tone.

## Visual design & UX direction

- App structure inferred from the inventory: dashboard with stat cards, customer cards, upgrade banners, and quota display; multi-tab settings screen (five tabs); invoice creation form spanning transport, vehicle, reverse charge, ship-to, and HSN line items.
- Invoice preview includes QR code, amount in words, bank details; supports printing, PDF download, WhatsApp/email sharing, and a public invoice page for customers.
- Onboarding includes company profile with logo upload and GSTIN/mobile validation; protected pages require authentication (no credentials stored in code/memory).

## Decisions, constraints & rationale

- User wanted exhaustive feature documentation — even minor features included. A full codebase inventory was run before writing to avoid omissions.
- `FEATURES.md` placed at project root so it lives with the app.
- Document includes a "Known Gaps" section honestly distinguishing working features from stubs (email sending is a stub, reminders not delivered, recurring invoices unreachable from UI, customer state dropped on save).
- Backend context: cloud functions, database security rules, and admin-activated subscription plans (monthly invoice limits, expiry warnings).

## Open questions & assumptions

- "Known Gaps" items presumably need wiring: email delivery, reminders, recurring invoice entry point, customer state persistence — no decision yet on whether to fix these.
- Whether the feature document should be kept in sync as features evolve is unconfirmed.