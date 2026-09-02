# TicketTrade

> Renamed from "NSBM Marketplace" (PRFAQ Stage 2 decision). Internal artifact paths keep the working title. Authoritative sources: `brief.md`, `prd.md`, `epics.md`, `ARCHITECTURE-SPINE.md`, `DESIGN.md`, `EXPERIENCE.md`, `WAD_Batch26.md`. This PROJECT.md distills those — every decision carries the FR/NFR ID and rationale at the source.

## What This Is

TicketTrade is a campus-only peer-to-peer marketplace for NSBM Green University students to buy and sell products and services. Every purchase produces a confirmable digital ticket (`TK-…`), a 6-tier reputation ladder rewards repeat trading, and seller ratings make trust visible — so nobody trades blind. Built as a Batch 26.1 WAD coursework MVP (6-person team, PHP 8 + MySQL 8 + Bootstrap 5, no other dependencies beyond `ramsey/uuid`).

## Core Value

A verified NSBM student can list an item, another verified student can buy it, both walk away with a provable ticket code and earned trust points — without escrow, real payments, or algorithmic reputation.

## Business Context

- **Customer**: NSBM Green University students (only); ~founding cohort of ~50 demo accounts, scale to one batch at a time
- **Revenue model**: None — academic project; no monetization path in scope
- **Success metric**: ≥50 registrations · ≥30 active listings · ≥60% ticket redemption rate · <10% dispute rate · ≥5 students reach Operative tier · zero critical security findings
- **Strategy notes**: Coursework is the success condition; demo needs seeded data for week-of-presentation. Detailed scope rationale in `brief.md` §9 (Risks & Sacrifice Order).

## Requirements

### Validated

(None yet — ship to validate. The PRD/architecture are decided; code has not yet shipped a working slice.)

### Active

Building the v1 MVP. Full inventory in `.planning/REQUIREMENTS.md` (synthesized from PRD §3.1). Top-level capability buckets:

- [ ] **AUTH** — Registration/login (`@students.nsbm.ac.lk` + student ID allowlist), bcrypt sessions, route guards
- [ ] **LIST** — Listing CRUD with draft/pending/active state machine, multiple images (WebP, outside webroot, SHA256 rename), services vs products, quantity, relist fast-track
- [ ] **TKT** — Ticket creation on Buy Now (`TK-` + 22 base62 chars from `random_bytes(16)`), 7-day expiry, atomic redemption, mask/reveal + copy + WhatsApp share, dispute flow
- [ ] **PTS** — 6-tier ladder (E Recruit → S Legend), per-action points with daily caps, pair-cap, new-account 50% multiplier, suspicious-activity flagging, leaderboards, streaks
- [ ] **RAT** — Post-redemption 1–5 star ratings + ≥50-char detailed reviews, public seller profile, dispute count
- [ ] **ADM** — Approval queue (FIFO + 24h auto-approve), user CRUD with ban/suspend/promote + CSV export + bulk actions, categories, reports queue with dispute resolution, hash-chained immutable audit log, daily/weekly reports, admin re-auth
- [ ] **LND** — Public landing (hero, vision, how-it-works, team, footer), guest browse preview, corkboard board presentation with plain-grid fallback
- [ ] **CRON** — Hourly `jobs/ticket_expiry.php` (ticket expiry + 24h listing auto-approve + 3-day dispute auto-dismiss, file-locked, Asia/Colombo TZ); daily 02:00 `jobs/daily_cron.php` (leaderboards, reports, streaks, retention); both idempotent within wall-clock day, both exposed at admin endpoints
- [ ] **NFR** — Security (bcrypt cost ≥12, CSRF, prepared statements, rate limits, security headers, 4-layer image validation, WebP re-encode, hardened sessions), Performance (<2s pages, 50 listings/page, WebP thumbs 200/600/1200), Reliability (atomic UPDATE pattern, idempotent cron, replay-safe `cron_log`), Compliance (Computer Crimes Act intermediary exemption via reactive moderation, PDPA minimal-data, clear "simulation only" labeling)

### Out of Scope

- **Real payments / payment gateway** — assignment requirement, all purchases are simulated
- **Chat / messaging** — WhatsApp share replaces; ticket code is the trust signal
- **Real email** — verification simulated; WhatsApp is the de-facto notification channel
- **Multi-language / i18n** — English only
- **PWA / offline mode / push notifications** — out of MVP scope
- **Formal return/cancellation flow** — 7-day ticket expiry + dispute system cover it
- **Real SSO / LMS integration** — `@students.nsbm.ac.lk` domain check is simulated
- **Algorithmic reputation scores** — explicit rejection per PRFAQ; simple tier ladder only
- **Cohort isolation beyond MVP** — single-cohort assumption; `cohort_id` column deferred to migration 013 pending S2 retro decision (AD-20)

## Context

- **Source documents (authoritative)**: `brief.md` (final 2026-08-23), `prd.md` (draft 2026-08-26), `epics.md` (stepsCompleted 1-4), `ARCHITECTURE-SPINE.md` (final 2026-08-27), `DESIGN.md`, `EXPERIENCE.md`, `WAD_Batch26.md`
- **Coursework framing**: WAD Topic 4 rubric (full-stack PHP/MySQL CRUD application) — see `WAD_Batch26.md` §2
- **Repository state**: Branch `1-3-core-component-library` is in progress; commits visible in `git log` show Epic 1 design-token foundation work in flight. The current init re-establishes planning state for the full MVP; Epic 1 work in progress is preserved and continues under this roadmap.
- **Build substrate** (from ARCHITECTURE-SPINE.md): Layered Modular Monolith — Bootstrap → FrontController → Action → Service → Model → PDO. Webroot at `public/`, `src/` outside webroot, hand-rolled route list, no ORM, no framework, single Composer dep `ramsey/uuid ^4.7`
- **Bounded contexts**: `Auth`, `Listing`, `Ticket`, `Points`, `User`, `Category`, `Report`, `Admin`, `Cron`, plus `src/Support/` cross-cutting. Contexts never import another Context's Model — inter-context work goes through a Service (AD-2)
- **Inventory invariant** (AD-7): `quantity_sold` increments ONLY at ticket creation; redemption is a no-op for stock; expiry and Force Expire decrement
- **Atomic UPDATE pattern** (AD-9): every state-changing ticket operation is a single `UPDATE tickets SET ... WHERE ticket_code = ? AND status = ? AND dispute_status != 'pending' AND seller_id = ?`; `rowCount() === 0` is the invalid branch; no `SELECT FOR UPDATE`, no explicit transaction
- **Cron owns three sweeps** (AD-11): `jobs/ticket_expiry.php` (hourly) = (a) ticket expiry + (b) 24h listing auto-approve + (c) 3-day dispute auto-dismiss; `jobs/daily_cron.php` (02:00 Asia/Colombo) = leaderboards + reports + streaks + retention
- **Open items** (OQ-001 NSBM IT hosting, OQ-006 real SSO fields, OQ-007 demo transaction volume, OQ-010 dispute-queue duty roster, OQ-011 cut-decision owner, team member names/IDs) — see brief.md §11
- **Cut order if crunch hits** (brief.md §9): leaderboards → bulk admin actions → login streaks → draft/relist. Core loop (list, approve, ticket, redeem, expire, dispute) is NEVER cut

## Constraints

- **Tech stack**: PHP 8.4 + MySQL 8.4 + Bootstrap 5 + vanilla JS — no other languages, no ORM, no framework; sole Composer dep `ramsey/uuid ^4.7`
- **No build tools**: Plain PHP files; `php -S localhost:8000 -t public` for dev; `php migrate.php` for schema
- **Mock checkout**: No real payment integration — assignment requirement; clear "simulation only" labeling
- **Timeline**: MVP due **2026-09-02** (~3 weeks, 6-person team, Batch 26.1 WAD coursework)
- **Access**: NSBM community only — `@students.nsbm.ac.lk` email + student ID required; no public registration
- **Code style**: PSR-12 (`vendor/bin/phpcs --standard=PSR12 src/`)
- **Git workflow**: never push to main; PRs only, one approval required
- **Local development**: Must run on a standard LAMP/XAMPP/WAMP setup without external services (no cloud storage, no real email)
- **Failure envelope** (AD-16): every Action returns `['ok'=>bool,'data'=>mixed,'error'=>['code','message','fields?']]`; stable error codes (`E_AUTH_INVALID`, `E_LISTING_NOT_FOUND`, `E_RATE_LIMIT`, `E_CSRF`, `E_VALIDATION`, `E_TICKET_CODE_EXHAUSTED`) — UI switches on code, not on message text

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|--------|
| Mock checkout (cash on delivery / simulation) | Assignment requirement + scope discipline | — Pending |
| 6-tier anime-style rank ladder (E→S, threshold 0/50/150/400/800/1500) | PRFAQ Stage 2 user decision over 4-tier (see brief.md) | — Pending |
| 7-day ticket expiry with idempotent cron | Trust layer differentiator; cancels reservation + restocks quantity; no points deducted at purchase | — Pending |
| `quantity_sold` increments ONLY at ticket creation | Single inventory mutation point; redemption is a no-op for stock (AD-7) | — Pending |
| 24h listing auto-approve in cron (not separate worker) | Same hourly job owns ticket expiry + 24h sweep + 3-day dispute auto-dismiss (AD-11) | — Pending |
| Per-session service handover (separate `session_number` for services) | UJ-3 edge: service = N sessions, points on final session only (FR-TKT-014) | — Pending |
| 50% points multiplier on first 5 confirmed redemptions (new accounts, transaction-derived only) | Anti-farming guard for new users (FR-PTS-007); verification/streaks/reports/approvals never halved | — Pending |
| 14-day inactivity = "On Break" label, no point penalty | Re-activation on next action restores full badge instantly | — Pending |
| Hash-chained audit log with `GET_LOCK` | Tamper-evident + concurrency-safe; AD-12 | — Pending |
| Student-ID allowlist seeded with ~50 demo accounts | Because verification is simulated, allowlist prevents impersonation (FR-AUTH-001 risk note) | — Pending |
| Cut order: leaderboards → bulk admin actions → login streaks → draft/relist | Crunch fallback; core loop never cut (brief.md §9) | — Pending |
| PHP sessions with hardened cookies (`HttpOnly`, `Secure`, `SameSite=Strict`, `use_strict_mode=1`, `sid_length=48`) | NFR-SEC-006 | — Pending |
| Tickets use `TK-` + 22 base62 chars from `random_bytes(16)` (≥125 bits entropy) | Collision-resistant + human-shareable; UUID v7 only for `points_log.event_uuid` (AD-8) | — Pending |
| Skip gsd-research (stack/features/architecture/pitfalls) | brief.md + prd.md + epics.md + ARCHITECTURE-SPINE.md are already deep; deadline pressure | ✓ Good (this init) |
| Skip gsd-new-project YOLO mode | Team on tight deadline; auto-approve gates | ✓ Good (this init) |
| Vertical MVP roadmap (each phase = end-to-end slice) | Get a working app early; add features slice by slice (per user choice) | ✓ Good (this init) |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-09-02 after initialization (TicketTrade — Vertical MVP, YOLO mode, research skipped)*
