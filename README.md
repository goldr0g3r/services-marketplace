# services-marketplace

Hyperlocal services marketplace (plumbers, electricians, beauty, tutors) with vetted-provider supply, fixed-price catalog, and in-job tracking. India-first, free-tier-first, mobile-and-web.

> **Status**: Phase 0 - scaffolding + parent plan stub authored. Phases 1+ pending implementation. See [`.cursor/plans/`](.cursor/plans/) for the roadmap.

## What this is

A reference-implementation freelance project: Local Services Marketplace. Architectural template = [LotusGift v2](https://github.com/goldr0g3r/lotusgift) (corporate gifting reference build) and [restaurant-ordering](https://github.com/goldr0g3r/restaurant-ordering) (greenfield reference build): modular-monolith NestJS + Next.js + Expo, Zod-first APIs, Better-Auth, transport-agnostic Outbox event bus, tier-gated test coverage, WCAG 2.2 AA, free-tier-first hosting.

## Who it's for

Customers booking home services; vetted providers (plumbers, electricians, beauty, tutors) taking jobs and getting paid same-day; city operators managing supply quality.

## Domain

city-by-city local services; supply-side KYC and vetting are 90% of the operational work

## Tech stack baseline (verified 2026-05-13 in restaurant-ordering/docs/research/phase-0-rules.md)

- **Backend**: NestJS 11 (modular monolith) + nestjs-zod 5.3 + Mongoose 9.6 + Better-Auth >=1.5 + Kubb 3.
- **Web**: Next.js 16.2 + React + CSS Modules + Sass + Radix Primitives + TanStack Query v5.
- **Mobile**: Expo for both customer and provider apps; provider app needs background-location for in-job tracking + camera for before/after photos.
- **Data**: MongoDB Atlas M0 (Mumbai, 3 Atlas Search indexes) + Upstash Redis Free (256MB / 500K cmds/mo) + Cloudflare R2 (10 GB-mo + free egress).
- **Payments**: Razorpay (UPI / cards / Route) - for monetary flows.
- **Notifications**: Resend + MSG91 + WhatsApp Cloud (Meta).
- **Observability**: Sentry + Grafana Cloud + PostHog Cloud EU.
- **Hosting**: Oracle Always Free A1.Flex (Mumbai) + Vercel Hobby + Expo EAS.

### Project-specific deltas

- **Fixed-price catalog** (NOT bidding - kills race-to-bottom and trust).
- **Supply-side KYC + vetting** is the moat (90% of UrbanCompany's value).
- **In-job live-tracking** via WebSocket + Mapbox.
- **Same-day payout to provider** via Razorpay Payouts.
- **In-app chat + SOS** (customer + provider safety).

Full per-phase detail in the parent plan.

## Quick start (after Phase 0 scaffolding lands)

```bash
pnpm install
docker compose -f infrastructure/docker/docker-compose.yml up -d
pnpm dev
pnpm test
pnpm e2e
```

## Plan + research

- Parent plan: [`.cursor/plans/services_marketplace_architecture_b9c5a7e3.plan.md`](.cursor/plans/)
- Research notes: [`docs/research/`](docs/research/) (Phase 0 stub - inherits from restaurant-ordering's deep research)
- Sibling templates: [LotusGift v2](https://github.com/goldr0g3r/lotusgift) + [restaurant-ordering](https://github.com/goldr0g3r/restaurant-ordering) (full deep research)

## Contributing

Workflow follows the LotusGift v2 sub-plan + status-sync convention:
1. Draft sub-plan in `.cursor/plans/<todo-id>_*.plan.md`.
2. Deep research -> `docs/research/phase-<N>-*.md` with retrieval-dated citations.
3. Implementation PR following the parent plan's phase order.
4. Phase-acceptance PR closes the phase.

## License

MIT (pending - to be added in Phase 0 PR-3).