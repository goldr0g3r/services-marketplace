---
name: Local Services Marketplace - Architecture & Phase Plan (STUB)
overview: Hyperlocal services marketplace (plumbers, electricians, beauty, tutors) with vetted-provider supply, fixed-price catalog, and in-job tracking. India-first, free-tier-first, mobile-and-web. Stub plan authored 2026-05-13 alongside scaffolding. Architectural template = LotusGift v2 + restaurant-ordering (modular monolith NestJS + Next.js + Expo + Atlas M0 + Oracle Free + Vercel Hobby + Razorpay + WhatsApp). Project-specific deep research DEFERRED to next session.
todos:
  - id: p0-scaffold
    content: "PR-1 chore(scaffold): pnpm dlx create-turbo@latest with-nestjs + Next.js apps + Expo apps + Nest libraries via CLI. CLI captures latest stable versions. NO hand-rolled package.json / tsconfig - CLI only. Acceptance: pnpm build + pnpm lint pass; api-gateway + web smoke 200."
    status: pending
  - id: p0-rules
    content: "PR-2 chore(rules): 14 base rules + project-specific services-marketplace-domain.mdc + Copilot mirrors + 3 base subagents + project-specific domain-auditor subagent. COMPLETED at scaffold time - this PR is the codified commit."
    status: completed
  - id: p0-docs
    content: "PR-3 docs(architecture): README rewrite + docs/architecture/dep-graph.svg + ADR-001..ADR-N (India launch + Razorpay + key vertical-specific decisions)."
    status: pending
  - id: p0-ci
    content: "PR-4 ci: .github/workflows (ci.yml + pr-title.yml + secret-scan.yml + dependency-review.yml + dep-cruiser.yml + openapi-drift.yml skeleton + atlas-search-mapping-drift.yml skeleton + services-marketplace-domain.yml + free-tier-burn.yml weekly cron + release.yml) + issue templates + PR template + CODEOWNERS + branch-protection JSON."
    status: pending
  - id: p0-dev-stack
    content: "PR-5 feat(infra): infrastructure/docker/docker-compose.yml for local dev (Mongo + Redis + Mailpit + OTEL collector + domain-specific dev tools)."
    status: pending
  - id: p0-design
    content: "PR-6 docs(design)+feat(design-tokens)+feat(ui)+feat(ui-native): docs/design/DESIGN.md + @repo/design-tokens (Style Dictionary v5) + @repo/ui (Radix + CSS Modules) + @repo/ui-native (React Native primitives) + axe-core a11y CI job."
    status: pending
  - id: p0-oracle-runbook
    content: "PR-7 docs(runbook)+infra(oracle): docs/runbooks/oracle-deploy.md + infrastructure/oracle/ + heartbeat-ping cron every 6h + GHCR pull credentials + deploy-oracle.yml workflow."
    status: pending
  - id: p0-future-docs
    content: "PR-8 docs(runbook): going-to-production.md + scaling-up.md + free-tier-burn.md + incident-response.md + backup-restore.md + oracle-quarterly-review.md + domain-specific runbooks."
    status: pending
  - id: p1
    content: "Phase 1: @repo/typescript-config + @repo/eslint-config + @repo/jest-config + @repo/prettier-config + @repo/vitest-config + @repo/expo-config."
    status: pending
  - id: p2
    content: "Phase 2: @repo/types + @repo/validators (Zod) + @repo/events (transport-agnostic + __schemaVersion) + @repo/openapi-spec (RFC 9457 error envelope)."
    status: pending
  - id: p3
    content: "Phase 3: @repo/database (Mongoose 9 + collection-namespace helper) + @repo/config (env Zod schema) + @repo/utils (OutboxPort + redactor + ulid trace-id + pino logger + retry) + @repo/observability (OTEL bootstrap + RUM SDK)."
    status: pending
  - id: p3b
    content: "Phase 3b: @repo/analytics-sdk (PostHog browser+server+native) + @repo/feature-flags + event taxonomy doc."
    status: pending
  - id: p4
    content: "Phase 4: apps/api-gateway modular-monolith shell - trace-id middleware + Upstash rate-limit + helmet + CSP + Better-Auth mount + RFC 9457 + Swagger + Kubb codegen wired in CI."
    status: pending
  - id: p5-p15-services
    content: "Phases 5-15: One service module per phase (auth-service, then domain-specific services - see §3 below). Every phase: research-note -> epic -> PRs -> tests -> phase-acceptance."
    status: pending
  - id: p16-p19-apps
    content: "Phases 16-19: Web + mobile apps (Design Discovery FIRST per page family). See §5 below."
    status: pending
  - id: p20
    content: "Phase 20: Supporting services (review-service, support-service, integration-service, insights-service)."
    status: pending
  - id: p21
    content: "Phase 21: Observability hardening - Grafana dashboards + alert rules + Loki queries + Tempo trace correlation + RUM via PostHog + runbooks."
    status: pending
  - id: p22
    content: "Phase 22: Launch - execute docs/runbooks/going-to-production.md checklist + Vercel Hobby -> Pro + Razorpay live + smoke load test + OWASP ASVS L2 self-audit + SBOM + DR drill + first pilot customer onboarding."
    status: pending
isProject: false
---

# Local Services Marketplace - Architecture & Phase Plan (STUB)

> **STATUS**: Stub plan. Project-specific deep research DEFERRED to next session. Foundational stack + governance ARE locked (see [restaurant-ordering's phase-0-rules.md](https://github.com/goldr0g3r/restaurant-ordering/blob/main/docs/research/phase-0-rules.md) - verified 2026-05-13, within 14-day freshness window).

## 1. Recommendation (TL;DR)

A greenfield production-grade local services marketplace on the **same modular-monolith template as LotusGift v2** and **restaurant-ordering**, adapted for the city-by-city local services; supply-side KYC and vetting are 90% of the operational work domain. Domain-specific invariants: provider KYC-verified before listing; in-job location streamed to customer; payment escrow until job complete; SOS triggers within 5s.

**Why this template wins for this domain**: same L0-L6 layer model + transport-agnostic outbox + Zod-first APIs + tier-gated tests + free-tier-first hosting (Oracle Always Free + Vercel Hobby + Atlas M0 + Upstash Redis Free + Cloudflare R2 + Razorpay + WhatsApp Cloud). Domain-specific deltas listed in §4.

**Stack verified 2026-05-13** (inherited from restaurant-ordering's phase-0-rules.md): Next.js 16.2.6 + NestJS 11 + nestjs-zod 5.3 + Mongoose 9.6.1 + Better-Auth >=1.5 + Kubb 3 + Atlas M0 (Mumbai, 3 search indexes) + Oracle Always Free A1.Flex (Mumbai) + Vercel Hobby (1M invocations + 4 active-CPU-hrs included) + Cloudflare R2 (10 GB-mo + free egress) + Upstash Redis Free (256MB + 500K cmds/mo) + Razorpay + WhatsApp Cloud + Expo (latest SDK).

## 2. Domain summary

UrbanCompany dominates but takes 25-35% commission and pushes providers to subscription. Independent operators in tier-2 cities need a SaaS to launch their own equivalent. This project gives them: fixed-price catalog (no bidding), KYC + vetting workflow for providers, in-job tracking, escrow payment, same-day Razorpay Payouts, and SOS. Operating model is city-by-city; supply-side ops are 90% of the work and the project recommends starting with 50 vetted providers before marketing to customers.

## 3. Services (proposed)

- **auth-service** - Phone OTP for customer + Aadhaar/PAN verification for provider + Better-Auth Org (operator-org).
- **customer-service** - customer profile + address book + saved-payment.
- **provider-service** - provider onboarding + KYC + vehicle/tools + skill self-assessment.
- **kyc-service** - integration with Razorpay X KYC / Cashfree Verification / Karza for ID + bank.
- **service-catalog-service** - fixed-price service catalog (per-city; localised pricing).
- **booking-service** - booking flow (date + time + address + service); slot generation per provider.
- **dispatch-service** - provider matching (proximity + rating + availability).
- **payment-route-service** - Razorpay + Razorpay Route for split (platform vs provider).
- **rating-service** - post-job rating + review with photo + retake-job button.
- **support-ticket-service** - in-app + WhatsApp support; escalation to operator.
- **payout-service** - daily Razorpay Payouts to provider bank.
- **notification-service** - WhatsApp + SMS + push for booking lifecycle.
- **insights-service** - city KPIs (provider density, top categories, NPS by category).

(Final service list + per-service spec written in each service's per-phase research note + sub-plan.)

## 4. Architecture key deltas from the baseline template

- **Fixed-price catalog** (no bidding) - simpler UX, trust win, removes seller-vs-seller race.
- **Razorpay Route commission split** - platform's cut deducted at settlement.
- **Same-day Razorpay Payouts** - kills provider grievance vs UrbanCompany's 7-14 day cycle.
- **In-job WebSocket tracking** + before/after photos (proof of service).
- **SOS button** wired to local emergency + operator (mandatory for women's safety in beauty/home-tutor categories).

## 5. App stack

- **Backend**: `apps/api-gateway` (single NestJS modular-monolith process on Oracle Always Free A1.Flex Mumbai).
- **Web**: `apps/web-customer` (Next.js - browse + book + reviews); `apps/web-admin` (Next.js - operator dashboard, KYC queue, dispute resolution, city KPIs).
- **Mobile**: `apps/mobile-customer` (Expo - book + track + chat + SOS); `apps/mobile-provider` (Expo - accept jobs + navigate + check-in/out + earn).

## 6. Phased plan (22 phases - same template as LotusGift v2)

Phase 0 lays foundation (scaffold + rules + CI + design + Oracle deploy runbook + future docs). Phases 1-3b are leaf packages (`@repo/typescript-config`, `@repo/types`, `@repo/database`, `@repo/utils`, etc.). Phase 4 is `apps/api-gateway` shell. Phases 5-15 are services (one per phase). Phases 16-19 are the web + mobile apps (Design Discovery FIRST per page family). Phases 20-22 close out. Every phase: research-note -> epic -> PRs -> tests -> phase-acceptance.

Full per-phase todo list in the frontmatter above.

## 7. Open questions (top 5 - deeper research session will expand)

- **P5**: Provider KYC vendor - Razorpay X (good for bank verify) vs Cashfree Verification vs Karza?
- **P7**: Pricing model - flat fixed per service or city-specific tiering?
- **P9**: Matching algorithm tiebreaker - proximity, rating, or longest-idle-provider?
- **P11**: Escrow release - on customer mark-complete or auto-release T+24h?
- **P12**: SOS escalation - call operator first or 112 directly?

## 8. Hosting + free-tier strategy

Identical to restaurant-ordering's plan §9 (Oracle Always Free + Vercel Hobby + Atlas M0 + Upstash Redis Free + Cloudflare R2 + Razorpay + WhatsApp Cloud + Sentry + Grafana Cloud + PostHog Cloud EU). Atlas Search 3-index budget allocated per project's domain in PR-3.

## 9. Status + next steps

**Status**: STUB authored 2026-05-13.

**Next steps before any code lands**:
1. Deep-research session: `WebFetch` retrieval-dated citations for every project-specific dependency listed in `docs/research/phase-0-rules.md` §3 (DEFERRED block).
2. Refine §3-§5 with research-informed service list + architecture diagram (mermaid).
3. Open Phase-0 GitHub issues (23 milestones + label set + Research-Note + Epic + Phase-Acceptance) once architecture lock is approved.
4. Execute PR-1 (`pnpm dlx create-turbo@latest`).

---

**Last validated**: 2026-05-13. Next dependency re-verification deadline: 2026-05-27 (per `always-latest-docs.mdc` 14-day rule on inherited foundational citations).