# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

One user: Karin, the owner of a photography business, who runs the business alone. No assistant, partner or client ever opens the app. She uses it equally on a computer at her desk and on her phone (installed to the home screen) on shoots and on the go.

## Product Purpose

Karin Manager is the private back office for the business: projects, clients, billing, and the daily editing plan in one place. It succeeds when two things are true at the same time, with equal weight:

- **The day is clear:** she opens it in the morning and knows at once what to edit today, how far along each project is, and what is urgent.
- **The money is under control:** she always knows who has paid, who still owes, and how each month adds up, including VAT and supplier costs.

## Positioning

Built around one photographer's real workflow, not a generic CRM: the editing plan counts photos per project per day against her own editing capacity, and project progress, client cards and billing records all link to each other.

## Operating Context

- Morning routine: the morning screen (daily focus) shows today's editing allocation per project, with quick +1/+5 counters and a timer per project.
- Work board (לוח עבודה): daily metrics and goals, a month-ahead work plan grid (projects × days, photos per day), and the edit-day / shoot-day calendar.
- Projects move through stages; each opens in a side panel with tabs for editing, money, notes and client.
- Clients page: one card per client, with spelling variants of the same name merged.
- Money (כספים): overview, records, credits; client payments, VAT (or cash / no VAT), supplier costs and payouts, duplicate-record warnings, monthly summaries and charts.
- Exports go through the browser's print-to-PDF.
- Shoot dates are pulled one-way from her separate scheduler app.
- Settings: editing capacity and rates, work days, colour theme, backup/restore, PIN.

## Capabilities and Constraints

- Hebrew interface, right-to-left throughout.
- A single static `index.html` with no build step, served by GitHub Pages; data syncs through Firebase and is cached locally.
- Must work as well on a phone as on a desktop; wide tables (the work plan grid) scroll inside their own area.
- Money figures must stay exact and traceable: never recompute or hide a billing record without making it obvious.
- PIN screen on entry (a deterrent, not real security).

## Brand Commitments

- Name in the UI: קרין מנג׳ר (Karin Manager).
- Existing user-selectable colour themes in Settings; the current default accent is a warm terracotta.

## Evidence on Hand

- Real project, client and billing data live in Firebase and must never be replaced with sample content.
- Icons: `icon.svg`, `favicon.svg`, `favicon.png`; quote logo: `quote-logo.png`.
- `karin-manager-template.html` is an old, unrelated draft, not a design reference.

## Product Principles

1. Today first: the most-used screen answers "what do I do now?" in one glance.
2. Money is never ambiguous: every total can be traced to the records behind it.
3. One tap to act: common updates (photos edited, timer, paid) happen in place, not in a form.
4. Same app on phone and desktop: nothing important is desktop-only.
5. A private tool: speed and clarity for one expert user beat onboarding and explanation.
