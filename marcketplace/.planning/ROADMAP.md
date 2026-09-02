# Roadmap: TicketTrade

> Campus-only peer-to-peer marketplace for NSBM Green University students. Verified student identity + 6-tier rank ladder + simulated ticket confirmation + seller ratings. Built by a 6-person team on PHP 8 + MySQL 8 + Bootstrap 5 for Batch 26.1 WAD coursework (deadline 2026-09-02).

## Overview

The journey begins with the design system that Epic 1 already has in flight, then layers on the public surface (landing + auth), the seller toolset (profile + listings + categories), the buyer discovery surface (corkboard browse), the purchase/ticket engine, the trust loop (redemption + reviews + points), the admin moderation suite, and finally the cron + operations polish that wires it all together. Each phase ships a vertical slice so the team always has a working demonstrable build. The non-negotiable core loop (list → approve → ticket → redeem → expire → dispute) is complete by the end of Phase 7.

## Phases

**Phase Numbering:**

- Integer phases (0, 1, 2, …): Planned milestone work.
- Decimal phases (e.g. 1.1): Reserved for urgent insertions.

Phase 0 is an absorption phase — it captures the Epic 1 design-system work already in flight on branch `1-3-core-component-library` (design tokens, theme, component library, modal, a11y, toasts, bottom nav, corkboard). It carries no new v1 requirements; downstream phases build on its output.

- [ ] **Phase 0: Foundation** - Design system, components, a11y, toasts, bottom nav, corkboard (Epic 1 absorption; in-flight)
- [ ] **Phase 1: Landing + Auth** - Public landing, registration (NSBM email + student-ID allowlist), login/logout, route guards, CSRF, hardened sessions
- [ ] **Phase 2: Seller Setup** - Profile (avatar, WhatsApp), categories CRUD, listing create/edit/draft/relist with multi-image upload and 4-layer validation
- [ ] **Phase 3: Browse + Board** - Corkboard board with list-view toggle and `<768px` fallback, FULLTEXT search, category filter tabs, guest browse, flyer modal
- [ ] **Phase 4: Purchase + Tickets** - Buy Now → confirmation modal → atomic ticket creation, My Tickets display (mask/reveal/copy/WhatsApp), user-side dispute file
- [ ] **Phase 5: Redemption + Reviews + Points** - Seller atomic redemption, per-session service handover, 1–5 star reviews, points engine + 6-tier ladder + badges + progress bar
- [ ] **Phase 6: Admin + Moderation** - Admin dashboard, listing approval queue (FIFO), users list, reports queue, audit log, admin re-auth modal
- [ ] **Phase 7: Cron + Operations** - Hourly ticket expiry + 24h listing auto-approve + 3-day dispute auto-dismiss, daily leaderboard refresh, velocity flag, retention

## Phase Details

### Phase 0: Foundation
**Goal**: Provide the design tokens, component library, theme system, modal/a11y/toast infrastructure, mobile bottom nav, and corkboard primitives that every later phase builds on. This phase absorbs the Epic 1 work already in flight on branch `1-3-core-component-library` rather than re-planning it.
**Depends on**: Nothing (already in flight)
**Requirements**: none new — the design system components map to cross-cutting UX-* requirements that ship as those screens land (UX-04 color tokens, UX-05 typography, UX-06 Bootstrap grid + shape tokens, UX-01 toast, UX-02 modal, UX-07 buttons, UX-08 status badge, UX-09 filter tabs, UX-11 bulk action bar, UX-12 velocity flag, UX-13 star rating, UX-14 avatar picker, UX-15 tier privilege tooltip, UX-16 dispute modal, UX-17 tier progress bar).
**Success Criteria** (what must be TRUE):
  1. A dark-mode student surface renders correctly on a phone in mobile Safari/Chrome with NSBM green primary and trust amber secondary tokens applied
  2. A light-mode admin surface renders with the same component library on a desktop browser
  3. The bottom nav (5 items: Board, My Listings, My Tickets, Sales, Profile) appears on `<768px` and hides itself on `≥768px`
  4. The toast component announces new toasts via ARIA live region and auto-dismisses after 4 seconds
  5. The modal dialog component traps focus, closes on ESC + scrim + X, and returns focus to the trigger on close
**Plans**: TBD (Epic 1 in-flight; merge from `1-3-core-component-library` branch)

Plans:
- [ ] 00-01: Design tokens, theme persistence, component primitives (merge from Epic 1 branch)
- [ ] 00-02: Modal, toast, bottom nav, status badge, accessibility floor (merge from Epic 1 branch)

### Phase 1: Landing + Auth
**Goal**: A verified NSBM student can land on the public homepage, register, log in, log out, and have their session protected by CSRF and route guards — without the rest of the app existing yet.
**Depends on**: Phase 0
**Requirements**: AUTH-01, AUTH-02, AUTH-03, AUTH-04, AUTH-05, AUTH-06, AUTH-07, AUTH-08, LND-01, LND-02, LND-03, LND-04, UX-03, UX-04, UX-05, UX-06, UX-07, NFR-01, NFR-07, NFR-08, NFR-12, NFR-13, NFR-14, NFR-17
**Success Criteria** (what must be TRUE):
  1. A visitor lands on `/` and sees the TicketTrade hero, vision/mission cards, How It Works (5 steps), team section (6 cards), and footer without authentication
  2. A new student registers with `@students.nsbm.ac.lk` email + a student ID that is in the seeded allowlist; an email outside the NSBM domain or an ID not in the allowlist is rejected inline
  3. The same email or student ID cannot register twice; registration auto-verifies and lands the user on the dashboard with `role=student` and `is_verified=TRUE`
  4. A registered student logs in with email + password; sessions are issued with hardened cookies (HttpOnly, SameSite=Strict, sid_length=48) and CSRF tokens are validated on every state-changing POST
  5. Visiting any protected student page while unauthenticated redirects to login; visiting `/admin/*` while non-admin redirects with an error toast
**Plans**: 3 plans

Plans:
- [ ] 01-01: Public landing page (hero, vision, how-it-works, team, footer) + routes/bootstrap
- [ ] 01-02: Register + login + logout flow with student-ID allowlist, bcrypt (cost ≥12), rate-limited login
- [ ] 01-03: CSRF token + hardened session cookies + route guards + security headers

### Phase 2: Seller Setup
**Goal**: A verified student can complete their profile (avatar, WhatsApp, bio), the admin can curate categories, and any student can create, edit, save as draft, submit, and relist a listing with multiple images — all from their own dashboard.
**Depends on**: Phase 1
**Requirements**: LIST-01, LIST-02, LIST-03, LIST-04, LIST-05, LIST-06, LIST-07, LIST-08, LIST-09, LIST-10, LIST-11, LIST-12, LIST-13, PROF-01, PROF-02, PROF-03, PROF-04, PROF-05, ADM-03, ADM-09, UX-14, NFR-09
**Success Criteria** (what must be TRUE):
  1. A student edits their profile: picks 1 of 12 predefined avatar illustrations, enters a Sri Lankan WhatsApp number validated by server regex, sets bio and nickname, and the changes persist
  2. The admin can create, edit, delete, and drag-reorder categories with `sort_order` updated live
  3. A student creates a product or service listing: fills title/description/price-in-cents/quantity/condition-or-service-details/category, uploads up to 8 images (validated by 4-layer pipeline: finfo MIME → getimagesize ≤4000px → magic bytes → GD re-encode to WebP) with WebP thumbnails (200/600/1200) generated and stored outside webroot
  4. A student saves a listing as draft (images supported), edits it later, submits → listing enters `pending`; rejected listings can be edited and resubmitted (return to `pending`); relisting a previously-approved sold listing skips `pending` and goes straight to `active`
  5. The seller's `/my-listings` shows Active / Pending / Sold / Draft tabs with status badges and a "Create Listing" FAB; the mobile bottom nav (5 items) is visible on `<768px`
**Plans**: 4 plans

Plans:
- [ ] 02-01: Profile (avatar picker, WhatsApp validation, editable fields) + Profile view (rank, stars, stats, transaction counts)
- [ ] 02-02: Categories CRUD + `sort_order` (admin-side) + listing draft/pending/active state machine
- [ ] 02-03: Image upload pipeline (4-layer validation, WebP re-encode, 3 thumbnail sizes, outside-webroot storage) + image proxy
- [ ] 02-04: Listing create/edit/draft/relist forms + My Listings dashboard with tabs + bulk actions (delete, relist)

### Phase 3: Browse + Board
**Goal**: A student — or a guest — can land on the board, browse listings as paper flyer cards on a corkboard (with a list-view toggle and a `<768px` plain-grid fallback), search and filter by category, open a listing in a flyer modal, and see a guest who clicks "Buy Now" routed to login.
**Depends on**: Phase 2
**Requirements**: BRWS-01, BRWS-02, BRWS-03, BRWS-04, BRWS-05, BRWS-06, LND-05, UX-09, UX-10
**Success Criteria** (what must be TRUE):
  1. The board at `/board` renders a corkboard view above the md breakpoint (paper cards with ±2° deterministic rotation, pushpin graphics, all aria-hidden, AA-contrast text against the paper surface) and auto-degrades to a plain grid on `<768px`
  2. The list-view toggle in the header exposes state via `aria-pressed`, persists per session, and is hidden below the md breakpoint; the corkboard honors `prefers-reduced-motion` and suppresses hover-lift on touch devices
  3. The category tabs filter the board; pressing `/` from any surface focuses the search input; MySQL FULLTEXT search returns matches in ≤50 listings per page
  4. Tapping a card opens the flyer modal full-screen on mobile and centered at 600px on desktop — with image carousel, seller info (rank badge, verified, rating), description, price, and "Buy Now"
  5. An unauthenticated visitor can browse the board but clicking "Buy Now" redirects to login (guest browse preview, FR-LND-007); the "Browse as Guest" CTA on `/` reaches the same board
**Plans**: 3 plans

Plans:
- [ ] 03-01: Board view (corkboard + plain grid fallback + responsive breakpoints) with paper card component
- [ ] 03-02: List-view toggle, category filter tabs, FULLTEXT search, pagination (≤50/page), `/` keyboard shortcut
- [ ] 03-03: Flyer modal (image carousel, seller info, "Buy Now" CTA, keyboard nav, full-screen mobile)

### Phase 4: Purchase + Tickets
**Goal**: A verified student can confirm a purchase and walk away with a `TK-` + 22-char base62 ticket code (masked by default, reveal/copy/WhatsApp-share enabled), see the ticket on My Tickets, and — if something goes wrong — file a dispute that creates a `pending` report for admin review.
**Depends on**: Phase 3
**Requirements**: TKT-01, TKT-02, TKT-03, TKT-04, TKT-05, TKT-06, TKT-07, TKT-08, TKT-09, TKT-10, TKT-11, TKT-12, UX-01, UX-02, UX-08, UX-16
**Success Criteria** (what must be TRUE):
  1. Clicking "Buy Now" on a flyer modal opens a confirmation modal ("Confirm purchase? This reserves the item with a digital ticket (a reservation, not payment).") with Cancel/Confirm; scrim-click is suppressed for 2 seconds to prevent accidental cancel
  2. Confirming creates a unique ticket with `TK-` + 22 base62 chars from `random_bytes(16)` (≥125 bits entropy), inventory is consumed at creation (not at redemption), and the buyer is redirected to `/my-tickets` with a toast showing the new code
  3. My Tickets shows ticket cards grouped by status (active / redeemed / expired / disputed) with the ticket-code block (monospace amber, mask by default), reveal toggle, copy button, and WhatsApp share (only enabled if the seller set a WhatsApp number)
  4. On an `active` ticket the buyer or seller can open the Dispute modal, pick a reason from the dropdown (4 values), enter required text (200-char max), optionally attach one evidence image, and submit — which sets `status='disputed'` and `dispute_status='pending'` and creates a `reports` row (`target_type='ticket'`)
  5. The Sales page groups tickets by listing with `#N/Q` quantity context and exposes the redemption input
**Plans**: 4 plans

Plans:
- [ ] 04-01: Buy Now → confirmation modal → atomic ticket creation (TK- code gen + retry loop + inventory increment)
- [ ] 04-02: My Tickets view (status tabs, ticket-code block, mask/reveal/copy/WhatsApp-share, session progress for services)
- [ ] 04-03: Sales view (per-listing grouping, `#N/Q` context, redemption input, per-session handover for services)
- [ ] 04-04: Dispute modal + user-facing dispute submission (sets ticket+report state per AD-9)

### Phase 5: Redemption + Reviews + Points
**Goal**: A seller can redeem a buyer's ticket atomically (correct-code resubmissions are idempotent and don't consume a rate-limit attempt), both parties can leave a 1–5 star review within 14 days of redemption, and every action funnels into a 6-tier anime-style rank ladder (E Recruit → S Legend) with append-only points log and tier badges everywhere a student appears.
**Depends on**: Phase 4
**Requirements**: TKT-13, RAT-01, RAT-02, RAT-03, RAT-04, RAT-05, RAT-06, PTS-01, PTS-02, PTS-03, PTS-04, PTS-05, PTS-06, PTS-07, PTS-08, PTS-09, UX-13, UX-15, UX-17
**Success Criteria** (what must be TRUE):
  1. The seller enters the buyer's code on the Sales page; an atomic `UPDATE tickets SET status='redeemed', redeemed_at=NOW() WHERE ticket_code=? AND status='active' AND dispute_status!='pending' AND seller_id=CURRENT_USER` succeeds for a matching active ticket; mismatches burn rate-limit attempts (5/hr/ticket) but a correct resubmission is idempotent and does NOT consume an attempt
  2. On successful redemption, both buyer (+10) and seller (+30) receive points in the same transaction as the `points_log` insert; tier is recomputed via the MySQL CASE expression (E/D/C/B/A/S at 0/50/150/400/800/1500); `event_uuid` UUID v7 prevents duplicate point events
  3. Both parties can leave a 1–5 star review with optional comment within 14 days of redemption; a comment of ≥50 characters qualifies as a detailed review and awards +10 points; reviews display only the reviewer's nickname (never full name or student-ID digits); `reviews` table enforces `UNIQUE (ticket_id, reviewer_role)` and the AD-15 state guard (`status IN ('redeemed','expired') AND dispute_status='none'`)
  4. Tier badges (inline SVG, 6 variants E→S with `legend-glow` only on S) render on profiles, tickets, listing cards, and the seller row of the flyer modal; tier-S glow is disabled under `prefers-reduced-motion`; the On-Break pill replaces the badge when the user is inactive 14+ days
  5. The tier progress bar on Profile displays `X of Y toward {next tier name}` on hover/focus; the tier privilege tooltip lists unlocks per tier; the new-account 50% multiplier applies ONLY to transaction-derived points until 5 confirmed redemptions; pair-cap of 2 counted transactions/day per buyer-seller pair is enforced
**Plans**: 4 plans

Plans:
- [ ] 05-01: Atomic ticket redemption (AD-9 guarded UPDATE, rate-limited, idempotent resubmission)
- [ ] 05-02: Reviews + ratings (AD-15 gated inserts, detailed-review detection, public seller profile aggregation)
- [ ] 05-03: Points engine (append-only log, event_uuid UUID v7, velocity check, pair-cap, new-account multiplier, tier recompute)
- [ ] 05-04: Tier badges + tier progress bar + tier privilege tooltip + On-Break pill

### Phase 6: Admin + Moderation
**Goal**: An admin can land on the admin dashboard, work the listing approval queue (FIFO with 24h auto-approve visible as well), manage users (promote/ban/suspend/CSV-export), resolve reports (with the destructive actions gated by a 300s sliding-window re-auth modal), and browse an immutable hash-chained audit log.
**Depends on**: Phase 5
**Requirements**: ADM-01, ADM-02, ADM-04, ADM-05, ADM-06, ADM-07, ADM-08, RPT-01, RPT-02, RPT-03, RPT-04, UX-11, UX-12
**Success Criteria** (what must be TRUE):
  1. The admin dashboard at `/admin` shows 4 analytics cards (total users, active listings, tickets redeemed this week, total points awarded) and quick links to queues
  2. The Listings Queue surfaces `pending` listings FIFO (`ORDER BY created_at ASC`) alongside `review_flag` fast-track edits; approve/reject (rejection requires reason) actions write an `audit_log` row
  3. The Users admin page lists all users with search + filter (role/status), supports promote/demote/ban/unban/suspend, CSV export, and bulk actions; users with the velocity flag (or `points_frozen=TRUE`) display the velocity-flag badge
  4. The Reports queue shows each report with target preview, reporter info, reason, age; admin can Dismiss, Remove Listing, Warn User, Ban User, Force Expire Ticket, or Force Redeem Ticket — destructive actions trigger the re-auth modal (300s sliding window, server-side `admin_reauth` cache keyed by `(user_id, session_id)`, rate-limited 5/min/IP)
  5. The Audit Log page renders rows with `mono-code` hash cells; every page load re-walks the last 1000 rows of the hash chain; a mismatch shows a red banner; inserts serialize via `GET_LOCK('audit_log_chain', 5)`
**Plans**: 4 plans

Plans:
- [ ] 06-01: Admin bootstrap (separate `public/admin/index.php`, role guard, re-auth mechanism, audit-log hash chain writer)
- [ ] 06-02: Admin Dashboard (4 analytics cards) + Listings approval queue (FIFO, bulk approve/reject/remove)
- [ ] 06-03: Admin Users (list/search/filter, promote/ban/suspend, CSV export, bulk actions, velocity-flag badge)
- [ ] 06-04: Reports queue (preview, evidence detail, dispute resolution actions Force Expire / Force Redeem / Dismiss) + Audit Log viewer

### Phase 7: Cron + Operations
**Goal**: The hourly `jobs/ticket_expiry.php` sweep auto-expires stale tickets (decrementing `quantity_sold` and restoring `sold→active` when applicable), auto-approves listings older than 24h, and auto-dismisses disputes older than 3 days — all file-locked and idempotent within a wall-clock day. The daily `jobs/daily_cron.php` refreshes leaderboard summary tables, daily/weekly reports, streak recompute, and retention marking. Velocity flags surface users earning above the legitimate ceiling; data retention sweeps honor NFR-CMP-005.
**Depends on**: Phase 6
**Requirements**: CRON-01, CRON-02, CRON-03, CRON-04, CRON-05, PTS-10, PTS-11, PTS-12, NFR-02, NFR-03, NFR-04, NFR-05, NFR-06, NFR-10, NFR-11, NFR-15, NFR-16
**Success Criteria** (what must be TRUE):
  1. `php jobs/ticket_expiry.php` runs hourly under `flock()` in Asia/Colombo; tickets past `expires_at` (and not pending dispute) flip to `expired`, `quantity_sold` decrements per AD-7, and a `sold` listing with stock restores to `active`; the sweep logs to `cron_log` (job, run_at, affected_rows, duration_ms, status)
  2. The same hourly job auto-approves `pending` listings older than 24 hours (sets `approved_at=NOW()`, `approved_by=NULL`) and auto-dismisses disputes older than 3 days (`dispute_status='rejected'`, ticket restored to `active` with original `created_at` preserved per FR-TKT-013)
  3. `php jobs/daily_cron.php` at 02:00 Asia/Colombo refreshes the four leaderboard summary tables (Campus Legends, Weekly Risers, Category Leaders, Streak Kings), recomputes login streaks, generates daily/weekly sales reports, and marks retention
  4. Manual trigger endpoints `POST /admin/cron/ticket-expiry` and `POST /admin/cron/daily-cron` exist behind admin re-auth; both cron jobs are idempotent within a wall-clock day (the 24h auto-approve is the documented cross-day non-idempotency exception)
  5. Every Action returns `['ok'=>bool,'data'=>mixed,'error'=>['code','message','fields?']]` with stable codes (`E_AUTH_INVALID`, `E_LISTING_NOT_FOUND`, `E_RATE_LIMIT`, `E_CSRF`, `E_VALIDATION`, `E_TICKET_CODE_EXHAUSTED`); UI switches on code, not on message text; velocity check (>150 pts/hr) freezes points (`users.points_frozen=TRUE`) and surfaces the user on the admin queue with the velocity-flag badge; admin can approve (resume earning) or void (insert negative `points_log` row, floored at zero); retention sweeps delete `tickets` past 1 year post-expiry/redeemed and `reports` past 2 years
**Plans**: 3 plans

Plans:
- [ ] 07-01: Hourly `jobs/ticket_expiry.php` (ticket expiry + 24h listing auto-approve + 3-day dispute auto-dismiss + cron_log + flock)
- [ ] 07-02: Daily `jobs/daily_cron.php` (leaderboard refresh, daily/weekly reports, streak recompute, retention marking)
- [ ] 07-03: Velocity flag enforcement (AD-10 velocity check, points_frozen flag, admin approve/void), manual cron trigger endpoints, error-envelope polish, phpcs PSR-12 sweep

## Progress

**Execution Order:** Phases execute in numeric order: 0 → 1 → 2 → 3 → 4 → 5 → 6 → 7.

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 0. Foundation | 0/2 | In progress (Epic 1 branch in flight) | - |
| 1. Landing + Auth | 0/3 | Not started | - |
| 2. Seller Setup | 0/4 | Not started | - |
| 3. Browse + Board | 0/3 | Not started | - |
| 4. Purchase + Tickets | 0/4 | Not started | - |
| 5. Redemption + Reviews + Points | 0/4 | Not started | - |
| 6. Admin + Moderation | 0/4 | Not started | - |
| 7. Cron + Operations | 0/3 | Not started | - |

**Coverage:** 120/120 v1 requirements mapped (100%). 0 orphaned. v2 deferred items (NOTF-*, REP-*, BUY-04..06, OPS-01..04, REFE-01) and Out of Scope items are intentionally not in any phase.

**Source-document conflicts surfaced (handled, not silently re-derived):**
1. **Rank ladder size**: `brief.md` says **4-tier** (Green Knight/Striker/Captain/Campus Legend, 0/100/400/1000 thresholds); `prd.md` says **6-tier anime-style** (E Recruit → S Legend, 0/50/150/400/800/1500). PRD wins (it's the authoritative source per PROJECT.md and REQUIREMENTS.md PTS-02 reflects the 6-tier ladder).
2. **Verification points**: `brief.md` says **+100**; `prd.md` and REQUIREMENTS.md PTS-01 say **+50**. PRD + REQUIREMENTS.md win.
3. **Velocity thresholds**: `prd.md` FR-ADM-009 mentions both `>300 pts/day` (force-flag) and `>150 pts/hr` (also surfaced); `prd.md` FR-PTS-010 says `>150 pts/day` is the velocity cap. Both numbers are encoded: 150/day is the cap (PTS-02), 300/day and 150/hr trigger force-flagging (PTS-11, ADM-01). REQUIREMENTS.md is treated as canonical.
4. **PRD vs REQUIREMENTS.md BUY-***: The prompt mentions "BUY-01..03" but REQUIREMENTS.md defers all BUY-* to v2. The Buy UX behaviors are already captured in TKT-* (TKT-01 ticket creation, TKT-02 confirmation modal copy, TKT-12 purchase history tab). No orphan.

**Cut-order honored (brief.md §9):** Core loop (list → approve → ticket → redeem → expire → dispute) is end-to-end by end of Phase 7; cut candidates land in later/cuttable positions: leaderboards (PTS-10) → Phase 7 last; bulk admin actions (ADM-01 bulk) → Phase 6; login streaks (PTS-01 7d/30d) → Phase 7 daily cron; draft/relist flow (LIST-02, LIST-07) → Phase 2 but minimal (no fancy draft auto-save).

---
*Roadmap created: 2026-09-02 (TicketTrade — Vertical MVP, YOLO mode, research skipped)*