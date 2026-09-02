# Requirements: TicketTrade

**Defined:** 2026-09-02
**Core Value:** A verified NSBM student can list an item, another verified student can buy it, both walk away with a provable ticket code and earned trust points — without escrow, real payments, or algorithmic reputation.
**Source of truth:** `prd.md` (FR-IDs in `Source` field), `epics.md`, `brief.md`, `ARCHITECTURE-SPINE.md`, `DESIGN.md`, `EXPERIENCE.md`, `WAD_Batch26.md`. Each v1 requirement maps 1:1 to a PRD FR/NFR.

## v1 Requirements

Requirements for MVP. Each maps to exactly one roadmap phase (see Traceability).

### Authentication & Access Control (AUTH)

- [ ] **AUTH-01**: User can register with `@students.nsbm.ac.lk` email + student ID; duplicate email/student-ID rejected; **student ID must be in the seeded allowlist** (impersonation guard, ~50 demo accounts seeded by DB designer; admin can extend) — *Source: FR-AUTH-001*
- [ ] **AUTH-02**: Email verification is simulated; successful registration sets `is_verified=TRUE` immediately — *Source: FR-AUTH-001*
- [ ] **AUTH-03**: New user is created with role `student` by default; `admin` role is granted only via manual DB promotion — *Source: FR-AUTH-002*
- [ ] **AUTH-04**: User can log in with email + password; bcrypt cost ≥ 12; session via hardened PHP cookies (HttpOnly, Secure in prod, SameSite=Strict, sid_length=48, use_strict_mode=1); login rate-limited 5/5min/IP — *Source: FR-AUTH-003, NFR-SEC-001, NFR-SEC-006, NFR-SEC-007*
- [ ] **AUTH-05**: User can log out; session destroyed and redirected to landing — *Source: FR-AUTH-004*
- [ ] **AUTH-06**: Passwords ≥ 8 chars, never stored/logged in plaintext; **only `Auth/Service/auth_service.php` may call `password_hash()`/`password_verify()`** (phpcs sniff enforced, AD-18) — *Source: FR-AUTH-005, AD-18*
- [ ] **AUTH-07**: Unauthenticated access to protected pages redirects to login; non-admin access to `admin/*` redirects with error — *Source: FR-AUTH-006*
- [ ] **AUTH-08**: CSRF token issued per session, validated via `hash_equals()` on every state-changing POST — *Source: NFR-SEC-003, AD-13*

### Listings (LIST)

- [ ] **LIST-01**: Seller can create listing with title, description, price (integer cents `price_cents`), category, type (`product`|`service`), quantity (default 1), multiple images, condition (product: new/like_new/good/fair) or service details (duration_minutes, delivery_method, availability JSON) — *Source: FR-LST-001, FR-LST-002, FR-LST-008, FR-LST-009*
- [ ] **LIST-02**: Listing can be saved as `draft` (images supported), edited later, then submitted — *Source: FR-LST-014, FR-LST-014a*
- [ ] **LIST-03**: Submitted listing enters `pending`; admin can approve or reject; **hourly cron auto-approves after 24h (sets `approved_at=NOW()`, `approved_by=NULL`)** — *Source: FR-LST-007, FR-ADM-002, NFR-OPS-003*
- [ ] **LIST-04**: Listing status ENUM `draft|pending|active|rejected|sold|removed`; `sold` auto-set when `quantity_sold == quantity`; `removed` only by admin moderation — *Source: FR-LST-007, prd.md §4.1*
- [ ] **LIST-05**: Edit to `active` listing keeps it live; sets `review_flag=TRUE`; admin re-check queue surfaces flagged listings; rejection can remove the listing — *Source: FR-LST-010*
- [ ] **LIST-06**: Rejected listing can be edited and resubmitted; returns to `pending` — *Source: FR-LST-010*
- [ ] **LIST-07**: Relist of previously-approved listing (sold or draft from sold) skips `pending` on submit (fast-track); relist without prior approval follows normal `pending` path — *Source: FR-LST-015*
- [ ] **LIST-08**: Multiple images per listing stored outside webroot (`/var/www/uploads/listings/<sha256>.webp`) with SHA256 rename; thumbnails 200/600/1200px WebP 80% generated at upload; **thumbnails served without auth (guest browse), full-size images require auth** — *Source: FR-LST-011, NFR-PER-003, NFR-SEC-004, AD-14*
- [ ] **LIST-09**: Image upload 4-layer validation: finfo MIME → getimagesize (≤4000px) → magic bytes → GD re-encode to WebP; max 5MB/file, 2MB/chunk, 8 images/listing; Uppy.js `chunkSize: 2 MiB` — *Source: NFR-SEC-004, AD-14*
- [ ] **LIST-10**: Image delete/reorder on edit (drag updates `sort_order`) — *Source: FR-LST-017*
- [ ] **LIST-11**: `quantity_sold` increments ONLY at ticket creation (1 for product, `total_sessions` for service); redemption is a no-op for stock; expiry and Force Expire decrement (for partial service tickets, decrement by `total_sessions - (session_number - 1)`, undelivered only) — *Source: FR-LST-012, FR-LST-013, AD-7*
- [ ] **LIST-12**: Seller can edit/delete only their own listings and only when status ∈ {draft, pending, active, rejected} — *Source: FR-LST-010*
- [ ] **LIST-13**: Seller dashboard tabs: Active / Pending / Sold / Draft with bulk actions (delete, relist) — *Source: FR-LST-016*

### Browse & Search (BRWS)

- [ ] **BRWS-01**: Board view: responsive grid (corkboard presentation above md breakpoint with paper-flyer cards ±2° rotation + pushpin graphics aria-hidden; auto-degrades to plain grid below 768px), category tabs/filter, MySQL FULLTEXT keyword search, pagination ≤ 50/page, available-quantity display — *Source: FR-LST-003, FR-LND-008, NFR-PER-002, UX-DR-12, UX-DR-22*
- [ ] **BRWS-02**: List view toggle in board header (Cork ⇄ List), persists per session, `aria-pressed` exposes state, hidden below md — *Source: FR-LND-008, UX-DR-22*
- [ ] **BRWS-03**: Card hover lift `translateY(-4px)` + shadow; suppressed on touch + `prefers-reduced-motion`; tapping opens listing modal directly on touch — *Source: FR-LST-004, FR-LND-008, UX-DR-11*
- [ ] **BRWS-04**: Guest browse preview allowed; "Buy Now" gates to login — *Source: FR-LND-007*
- [ ] **BRWS-05**: Flyer modal: full-screen on mobile (slide up), all details, image carousel with thumbnails/keyboard/swipe, seller info with rank badge, "Buy Now" → confirmation modal — *Source: FR-LST-005, FR-LST-006, UX-DR-6*
- [ ] **BRWS-06**: Pressing `/` from any surface focuses the board search input — *Source: UX-DR-21*

### Tickets (TKT)

- [ ] **TKT-01**: On confirmed "Buy Now", generate unique ticket code `TK-` + 22 base62 chars from `random_bytes(16)` (≥125 bits entropy), retry loop on `UNIQUE` violation (max 10 attempts); inventory consumed at creation — *Source: FR-TKT-001, FR-TKT-011, AD-8*
- [ ] **TKT-02**: Confirmation modal copy: "Confirm purchase? This reserves the item with a digital ticket (a reservation, not payment)." with Cancel/Confirm; clear "simulation only" labeling — *Source: FR-BUY-001, FR-TKT-006, NFR-CMP-003*
- [ ] **TKT-03**: Buyer view "My Tickets": status `active|redeemed|expired|disputed`, mask/reveal toggle, copy-to-clipboard, WhatsApp share to seller (if seller WhatsApp set) — *Source: FR-TKT-002, FR-TKT-007, UX-DR-9*
- [ ] **TKT-04**: Seller view "Sales": tickets grouped by listing with `#N/Q` quantity context; redemption by entering buyer code — *Source: FR-TKT-003, FR-TKT-012*
- [ ] **TKT-05**: Redemption is an atomic UPDATE: `WHERE ticket_code=? AND status='active' AND dispute_status!='pending' AND seller_id=CURRENT_USER`; on success sets `status='redeemed'`, `redeemed_at=NOW()`, awards points to both parties; `rowCount()===0` is invalid branch; **correct-code resubmission is idempotent and does NOT consume a rate-limit attempt** — *Source: FR-TKT-004, AD-9, NFR-REL-001*
- [ ] **TKT-06**: Redemption rate-limited 5 attempts/hr/ticket, then 1-hour lockout — *Source: FR-TKT-010, NFR-SEC-007*
- [ ] **TKT-07**: Ticket expires after 7 days (Asia/Colombo); cron reads stored `expires_at` value; on expiry → decrement `quantity_sold` (per LIST-11 rule) → if listing was `sold` and now has stock, restore to `active`; **skipped if `dispute_status='pending'`**; **buyer loses no points (no points awarded at purchase)** — *Source: FR-TKT-005, UJ-4, NFR-OPS-003*
- [ ] **TKT-08**: Buyer or seller can dispute an `active` ticket; dispute modal: reason dropdown (`seller_unresponsive|item_not_as_described|buyer_unresponsive|other`) + text (200-char max) + optional evidence image; on submit, ticket `status='disputed'` AND `dispute_status='pending'` and a `reports` row created (`target_type='ticket'`) — *Source: FR-TKT-008, UX-DR-31*
- [ ] **TKT-09**: Admin dispute resolution: Force Expire (`dispute_status='upheld'`, ticket → `expired`), Force Redeem (`dispute_status='upheld'`, ticket → `redeemed`), Dismiss (`dispute_status='rejected'`, ticket → `active`); write-back sets `reports.status` to `resolved` (upheld actions) or `dismissed` (rejection/auto-dismiss) — *Source: FR-TKT-008, FR-RPT-003*
- [ ] **TKT-10**: Dispute auto-dismissed after 3 days by the hourly cron (alongside ticket expiry); restored ticket keeps original `created_at` (no clock reset, FR-TKT-013) — *Source: FR-TKT-009, FR-TKT-013, NFR-OPS-003*
- [ ] **TKT-11**: For service tickets (`total_sessions>1`), per-session handover: seller confirms each session strictly in order (`session_number` 1..`total_sessions`); each confirmation requires `seller_id=CURRENT_USER` and an `active` ticket with no pending dispute; points award ONLY on the final session; buyer sees `#N/M` progress — *Source: FR-TKT-014*
- [ ] **TKT-12**: Purchase History tab: ticket code, status, listing title, price, date, seller name — *Source: FR-BUY-002*
- [ ] **TKT-13**: Rating eligibility — "Leave review" button appears only after `status='redeemed'`, within 14-day window; star rating required, comment optional — *Source: FR-BUY-003, FR-RAT-001*

### Ratings & Reviews (RAT)

- [ ] **RAT-01**: After `redeemed` ticket, both parties can leave 1-5 star rating with optional text comment within 14 days; comments ≥ 50 chars qualify as detailed reviews and earn +10 — *Source: FR-RAT-001*
- [ ] **RAT-02**: Seller profile shows average rating, review count, 5/4/3/2/1 breakdown — *Source: FR-RAT-002*
- [ ] **RAT-03**: Reviews display reviewer nickname only (never full name, never student_id digits); only verified transactions (redeemed tickets) can review — *Source: FR-RAT-003*
- [ ] **RAT-04**: Buyer ratings also tracked (seller rates buyer) — *Source: FR-RAT-004*
- [ ] **RAT-05**: Seller profile shows public dispute count ("2 disputes on record") — count only, no narrative; counts only `dispute_status='upheld'` outcomes attributed to that seller; recomputed on resolution — *Source: FR-RAT-005*
- [ ] **RAT-06**: Reviews insertable only when `tickets.status IN ('redeemed','expired') AND tickets.dispute_status='none'`; `UNIQUE (ticket_id, reviewer_role)` — *Source: AD-15*

### Points & Ranking (PTS)

- [ ] **PTS-01**: Award points per action (verifies FR-PTS-001 table): verification +50 (one-time), listing approval +5, sale +30, purchase +10, detailed review +10, valid report +20, 7-day streak +15, 30-day streak +50 — *Source: FR-PTS-001*
- [ ] **PTS-02**: Daily caps (sale+purchase+review transactions = 150/day/user; listing approval 15/day; purchase 50/day; detailed review 50/day; report 60/day) — *Source: FR-PTS-001, FR-PTS-005*
- [ ] **PTS-03**: Same buyer-seller pair cap: max 2 counted transactions/day — *Source: FR-PTS-006*
- [ ] **PTS-04**: New accounts: 50% multiplier on TRANSACTION-derived points only (purchase/redemption/detailed-review) until first 5 confirmed redemptions; verification/streaks/reports/approvals never halved — *Source: FR-PTS-007*
- [ ] **PTS-05**: 6-tier ladder E→S, thresholds 0/50/150/400/800/1500, computed in MySQL via CASE expression — *Source: FR-PTS-002*
- [ ] **PTS-06**: Tier badges render as inline SVG on profile, ticket pages, listing cards, and seller info in modal; S tier has `legend-glow` animation (prefers-reduced-motion disables) — *Source: FR-PTS-003, UX-DR-8*
- [ ] **PTS-07**: `points_log` table records every movement with `delta`, `reason`, `reference_type`, `reference_id`, `balance_after`, `metadata` JSON, `event_uuid` UUID v7, **UNIQUE KEY uniq_event (event_uuid)** — *Source: FR-PTS-004, AD-10, NFR-REL-005*
- [ ] **PTS-08**: `balance_after` maintained by DB trigger or app-layer enforcement; `users.points` and `users.tier` updated in same transaction as the `points_log` insert — *Source: AD-10*
- [ ] **PTS-09**: Inactivity: 14+ idle days → "On Break" label (grayed badge + tooltip); re-activation on next action restores full badge instantly, no point penalty — *Source: FR-PTS-008, UX-DR-17*
- [ ] **PTS-10**: Leaderboards (refreshed daily by cron, summary tables in MySQL): Campus Legends Wall (top 20, tier S), Weekly Risers (top 10, weekly_points ≥ 50), Category Leaders (top 3/category), Streak Kings (top 10 by current streak); privacy: nickname + program/year only — *Source: FR-PTS-009, NFR-OPS-004*
- [ ] **PTS-11**: Anti-farming: 150 pts/day from transactions; pair-cap 2/day; new-account multiplier; review ≥ 50 chars; velocity flag >150 pts/hour → admin review queue — *Source: FR-PTS-010*
- [ ] **PTS-12**: Suspicious activity flag freezes points (`users.points_frozen=TRUE`, blocks new awards); admin can approve (clears flag, resumes earning) or void (inserts negative `points_log` delta, floored at zero, recalculates `users.points` and `users.tier`) — *Source: FR-PTS-010, FR-ADM-009*

### User Profile (PROF)

- [ ] **PROF-01**: Editable profile: name, bio, avatar (12 predefined illustrations grid), WhatsApp number (validated `^(\+94|0)7[0-9]{8}$`); nickname moderated against reserved staff list — *Source: FR-PRO-001, NFR-SEC-009, UX-DR-19*
- [ ] **PROF-02**: Profile shows: rank badge, star row, total points, join date, transaction counts ("12 sales • 8 purchases"), average rating, tier progress bar, "On Break" pill when inactive — *Source: FR-PRO-002, UX-DR-27, UX-DR-28*
- [ ] **PROF-03**: Profile tabs: My Listings | My Tickets | Purchase History | Sales History | Reviews — *Source: FR-PRO-003*
- [ ] **PROF-04**: "Verified Student" checkmark displayed on profile and listing cards — *Source: FR-PRO-004, UX-DR-15*
- [ ] **PROF-05**: Privacy fallback everywhere: nickname or first name only, never student_id digits — *Source: FR-PRO-001*

### Reporting & Moderation (RPT)

- [ ] **RPT-01**: Report button on every listing, user profile, and ticket (dispute is one report type) — *Source: FR-RPT-001*
- [ ] **RPT-02**: Report reasons: `scam|inappropriate|spam|wrong_category|other|dispute` — *Source: FR-RPT-002*
- [ ] **RPT-03**: Admin queue: report preview, reporter info, action buttons (Dismiss, Remove Listing, Warn User, Ban User, Force Expire Ticket, Force Redeem Ticket), evidence detail view, bulk dismiss — *Source: FR-RPT-003, FR-ADM-004, UX-DR-25*
- [ ] **RPT-04**: Valid report (admin confirms) awards reporter +20 points — *Source: FR-PTS-001, FR-RPT-004*

### Admin (ADM)

- [ ] **ADM-01**: Users: list, search, filter by role/status, promote/demote, ban/unban, suspend, CSV export, bulk actions (ban, suspend, promote); suspicious-activity badge shown next to flag-trigger users — *Source: FR-ADM-001, FR-ADM-009, FR-PTS-010, UX-DR-16*
- [ ] **ADM-02**: Listings: pending approval queue FIFO (`ORDER BY created_at ASC`); admin approve/reject; rejection requires reason; bulk approve/reject/remove; flagged fast-track edits surface here — *Source: FR-ADM-002*
- [ ] **ADM-03**: Categories: CRUD with `sort_order` — *Source: FR-ADM-003*
- [ ] **ADM-04**: Analytics cards (4): total users, active listings, tickets redeemed this week, total points awarded — *Source: FR-ADM-005, UX-DR-24*
- [ ] **ADM-05**: Hash-chained immutable audit log: `prev_hash = SHA256(prev.prev_hash || json_encode(canonical_row))`; inserts serialized via MySQL named lock `GET_LOCK('audit_log_chain', 5)`; admin page re-walks last 1000 rows; full re-walk at `POST /admin/cron/audit_reverify`; no UPDATE/DELETE exists on `audit_log` — *Source: FR-ADM-006, AD-12, UX-DR-26*
- [ ] **ADM-06**: Daily/weekly reports: sales volume, top sellers, category breakdown, dispute rate; generated by `jobs/daily_cron.php` at 02:00 Asia/Colombo — *Source: FR-ADM-007, NFR-OPS-004*
- [ ] **ADM-07**: Admin re-auth: password confirmation required for ban, promote, delete, bulk actions; sliding 300s window; cached server-side in `admin_reauth` keyed by `(user_id, session_id)`; full re-login NOT the only mechanism — *Source: FR-ADM-008, NFR-SEC-010, AD-19, UX-DR-18*
- [ ] **ADM-08**: Manual cron trigger endpoints `POST /admin/cron/<job>` behind admin re-auth; both `ticket-expiry` and `daily_cron` exposed — *Source: NFR-OPS-003, NFR-OPS-004, AD-11*
- [ ] **ADM-09**: Bottom nav (5 items: Board, My Listings, My Tickets, Sales, Profile) on student surfaces, hidden ≥768px; `aria-current='page'` on active — *Source: UX-DR-7*

### Landing & Public (LND)

- [ ] **LND-01**: Public landing page accessible without login; hero "TicketTrade / Every Trade Ends With Proof", "Get Started" → register, "Explore Marketplace" → board (redirects to login) — *Source: FR-LND-001, FR-LND-002*
- [ ] **LND-02**: Vision & Mission cards; How It Works (5 steps: List it → Find it → Claim it → Confirm it → Climb) — *Source: FR-LND-003, FR-LND-004*
- [ ] **LND-03**: Team section: 6 cards with photo/avatar, name, student ID, role, one-line contribution — *Source: FR-LND-005*
- [ ] **LND-04**: Footer: NSBM branding, contact, GitHub/Drive links — *Source: FR-LND-006*
- [ ] **LND-05**: Guest browse preview: "Browse as Guest" shows board but "Buy Now" redirects to login — *Source: FR-LND-007*

### Cross-Cutting UX (UX)

- [ ] **UX-01**: Toast system for all async actions: success/error/warning/info; auto-dismiss 4s (pauses on hover/focus); max 3 queued; ARIA live region (`role='status'` success/info, `role='alert'` error/warning); bottom-right desktop, top mobile — *Source: FR-UX-001, UX-DR-14*
- [ ] **UX-02**: Modal dialogs: `surface-raised` fill, `rounded.lg`, max-width 600px, full-screen <768 (slide up), close on ESC + scrim click (2-second guard on purchase) + X; focus trap; focus returns to trigger on close; `aria-modal='true'`, `role='dialog'`, `aria-labelledby` on title — *Source: UX-DR-6, NFR-USE-002*
- [ ] **UX-03**: Theme persistence: student surfaces default dark, admin default light; toggle in `/settings`; localStorage; system preference first-visit fallback — *Source: UX-DR-4*
- [ ] **UX-04**: Color tokens: full palette in CSS custom properties (NSBM green #1B5E20, trust amber #F57F17, info blue #0277BD, six tier colors, eight status role fills, corkboard #C8A878, WhatsApp #25D366, AA-pass on-secondary + darkened status-sold/status-disputed); no raw hex outside token set — *Source: UX-DR-1*
- [ ] **UX-05**: Typography: system-ui body + Inter display/headline + monospace `mono-code` with letter-spacing 0.04em for ticket codes, redemption inputs, `points_log.event_uuid` — *Source: UX-DR-2*
- [ ] **UX-06**: Bootstrap 5 grid breakpoints 576/768/992/1200; shape tokens `rounded.sm/md/lg/full`; elevation tokens — *Source: UX-DR-3, NFR-USE-001*
- [ ] **UX-07**: Button components: primary/danger/secondary/ghost variants with disabled state and loading-state width preservation — *Source: UX-DR-5*
- [ ] **UX-08**: Status badge component: 8 variants (pending/active/rejected/redeemed/expired/sold/disputed/removed) with paired fill+text tokens; read-only; timestamp tooltip — *Source: UX-DR-10*
- [ ] **UX-09**: Filter tabs: pill-style, active = primary-container fill, keyboard arrow cycling, `aria-current='page'` — *Source: UX-DR-20*
- [ ] **UX-10**: Search input: pill-shaped, magnifier icon, debounced 250ms, used on Board (FULLTEXT) + Admin Users/Reports/Audit Log (LIKE); `/` focuses board search — *Source: UX-DR-21*
- [ ] **UX-11**: Bulk action bar: slides in on 1+ rows selected; sticky top desktop, bottom mobile; count + dropdown of bulk actions; destructive actions trigger admin re-auth dialog — *Source: UX-DR-23*
- [ ] **UX-12**: Velocity flag badge: renders on admin Users list; tooltip "Earning above legitimate ceiling — review queued"; on user profile links to static explainer — *Source: UX-DR-16*
- [ ] **UX-13**: Star rating input: fieldset of 5 named radios, visible label is 24px star icon, hover/focus preview, keyboard arrows, screen reader announces "Rating: N of 5", Clear link — *Source: UX-DR-30*
- [ ] **UX-14**: Avatar picker: grid of 12 predefined illustrations (4×3 desktop, 3×4 mobile), circular thumbnails on `surface-raised`, selected = 2px primary ring, no upload — *Source: UX-DR-19*
- [ ] **UX-15**: Tier privilege tooltip: popover on hover/focus of rank badge; lists unlocks (e.g., C+: up to 5 active listings; B+: search rank boost; A+: featured listings; S: Hall of Fame + early access); progressive disclosure, not a page — *Source: UX-DR-29*
- [ ] **UX-16**: Dispute modal: destructive-action border color, reason dropdown (4 values), required text 200-char max with counter, optional evidence image (5MB max, 4-layer validation) — *Source: UX-DR-31*
- [ ] **UX-17**: Tier progress bar: horizontal, current tier color, tooltip "X of Y toward {next tier name}" — *Source: UX-DR-27*

### Cron & Operations (CRON)

- [ ] **CRON-01**: `jobs/ticket_expiry.php` (hourly) owns three sweeps: (a) ticket expiry, (b) 24h listing auto-approve, (c) 3-day dispute auto-dismiss; file-locked via `flock()`; timezone Asia/Colombo; logs to `cron_log` (job, run_at, affected_rows, duration_ms, status) — *Source: NFR-OPS-003, AD-11*
- [ ] **CRON-02**: `jobs/daily_cron.php` (02:00 Asia/Colombo) owns: leaderboard refresh, daily/weekly report generation, streak recompute, retention marking; file-locked via `flock()`; logs to `cron_log` — *Source: NFR-OPS-004, AD-11*
- [ ] **CRON-03**: Both cron jobs idempotent within same wall-clock day; replay-safe: `TRUNCATE cron_log; php jobs/ticket_expiry.php` produces identical result for ticket expiry; documented exception: 24h auto-approval sweep is intentionally non-idempotent ACROSS days (24h cutoff advances with wall-clock) — *Source: NFR-REL-002, NFR-OPS-003*
- [ ] **CRON-04**: Manual trigger endpoints `POST /admin/cron/ticket-expiry` and `POST /admin/cron/daily-cron` behind admin re-auth — *Source: NFR-OPS-003, NFR-OPS-004*
- [ ] **CRON-05**: Migrations: `php migrate.php` runs missing files in lexical order inside single transaction per file; forward-only; `migrations/.applied` set tracks state — *Source: NFR-OPS-002, AD-6*

### Non-Functional (NFR)

- [ ] **NFR-01**: All SQL via PDO prepared statements (no concatenation); single request-scoped connection via `Support\Db::pdo()` — *Source: NFR-SEC-002, AD-5*
- [ ] **NFR-02**: Foreign keys with `ON DELETE CASCADE`/`SET NULL`/`RESTRICT` where appropriate; `tickets.listing_id ON DELETE RESTRICT` — *Source: NFR-REL-003, NFR-REL-006*
- [ ] **NFR-03**: Page load < 2s on localhost (uncached) — *Source: NFR-PER-001*
- [ ] **NFR-04**: Cron (ticket expiry) completes < 30s for 10k tickets (single guarded UPDATE) — *Source: NFR-PER-004*
- [ ] **NFR-05**: Indexes: `tickets(status, created_at)`, `points_log(user_id, created_at)`, `listings(seller_id, status)` (plus those in PRD §6 DDL) — *Source: NFR-PER-006*
- [ ] **NFR-06**: Color contrast WCAG AA minimum (4.5:1 text, 3:1 UI); verified via axe-core or manual audit — *Source: NFR-USE-003*
- [ ] **NFR-07**: Security headers: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, CSP with CDN allowances, Referrer-Policy — *Source: NFR-SEC-008, AD-13*
- [ ] **NFR-08**: XSS prevention via `htmlspecialchars` on output; server-side + client-side input validation — *Source: NFR-SEC-005*
- [ ] **NFR-09**: Rate limits: login 5/5min/IP, purchase 10/hr/user, listing_create 20/hr/user, points 150/day/user, redemption 5/hr/ticket; **per-user limits (not just IP)** — *Source: NFR-SEC-007*
- [ ] **NFR-10**: Stable error codes: `E_AUTH_INVALID`, `E_LISTING_NOT_FOUND`, `E_RATE_LIMIT`, `E_CSRF`, `E_VALIDATION`, `E_TICKET_CODE_EXHAUSTED`; every Action returns `['ok'=>bool,'data'=>mixed,'error'=>['code','message','fields?']]`; UI switches on code, not on message text; unhandled exceptions render generic 500 — *Source: AD-16*
- [ ] **NFR-11**: Code style PSR-12 (`vendor/bin/phpcs --standard=PSR12 src/`); all admin/sensitive actions write an `audit_log` row — *Source: NFR-OPS-005, AD-17*
- [ ] **NFR-12**: Dev server `php -S localhost:8000 -t public`; `public/router.php` is the entry — *Source: NFR-OPS-001, AD-17*
- [ ] **NFR-13**: Composer packages: `ramsey/uuid ^4.7` only (UUID v7) — *Source: NFR-OPS-007, AD-8*
- [ ] **NFR-14**: Git: never push to main; PRs only, one approval required — *Source: NFR-OPS-006*
- [ ] **NFR-15**: Data retention: user accounts indefinite; tickets 1 year post-expiry/redemption; points_log indefinite for audit; reports 2 years — *Source: NFR-CMP-005*
- [ ] **NFR-16**: Computer Crimes Act No. 24 of 2007 §26 compliance: pre-publication screening via 24h review window; flagged relisted content under admin re-check; tamper-evident audit log; document moderation policy in project report — *Source: NFR-CMP-001*
- [ ] **NFR-17**: Cohort isolation deferred to post-MVP per AD-20: team decides at S2 retro whether to add `cohort_id` in migration 013 with `DEFAULT 'cohort-1'` and `WHERE cohort_id = ?` belt across every Model — *Source: AD-20*

## v2 Requirements

Deferred to post-MVP. Tracked but not in current roadmap.

### Notifications

- **NOTF-01**: Real email notifications (verification, sale, redemption)
- **NOTF-02**: Real-time push (WebSockets / Server-Sent Events)

### Reputation & Trust

- **REP-01**: Algorithmic reputation scores (explicitly rejected for v1 per PRFAQ)
- **REP-02**: Multi-badge systems (single 6-tier ladder only for v1)

### Buyer Experience

- **BUY-04**: Buyer identity verification at redemption (currently code = trust signal)
- **BUY-05**: Wishlist / saved listings
- **BUY-06**: Multi-language / i18n

### Operations

- **OPS-01**: PWA / offline mode
- **OPS-02**: Formal return/cancellation flow (7-day expiry + disputes cover it for v1)
- **OPS-03**: Real SSO / LMS integration (currently simulated domain verification)
- **OPS-04**: Multi-cohort isolation (`cohort_id` column, pending AD-20 retro decision)

### Referrals

- **REFE-01**: Referral program (+100 pts when referred user completes first sale) — listed in FR-PTS-001 but explicitly deferred to post-MVP

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Real payments / payment gateway | Assignment requirement; all purchases simulated; clear "simulation only" labeling |
| Real chat / messaging | WhatsApp share replaces; ticket code is the trust signal |
| Real email | Verification simulated; WhatsApp is the de-facto notification channel |
| Multi-language / i18n | English only for v1 |
| PWA / offline mode | Out of MVP scope |
| Real-time push (WebSockets/SSE) | Replaced by localStorage sync simulation |
| Algorithmic reputation scores | Explicitly rejected in PRFAQ; simple tier ladder only |
| Buyer ID checks at redemption | Code = trust signal; simulated payments |
| Multi-badge systems | Single 6-tier ladder only |
| Multi-cohort isolation in MVP | AD-20 deferred to S2 retro |

## Traceability

Which phases cover which requirements. Populated during roadmap creation; see `.planning/ROADMAP.md`.

**Coverage (final):**
- v1 requirements: **120 total**
- Mapped to phases: **120 / 120 (100%)**
- Unmapped: **0**

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| AUTH-04 | Phase 1 | Pending |
| AUTH-05 | Phase 1 | Pending |
| AUTH-06 | Phase 1 | Pending |
| AUTH-07 | Phase 1 | Pending |
| AUTH-08 | Phase 1 | Pending |
| LIST-01 | Phase 2 | Pending |
| LIST-02 | Phase 2 | Pending |
| LIST-03 | Phase 2 | Pending |
| LIST-04 | Phase 2 | Pending |
| LIST-05 | Phase 2 | Pending |
| LIST-06 | Phase 2 | Pending |
| LIST-07 | Phase 2 | Pending |
| LIST-08 | Phase 2 | Pending |
| LIST-09 | Phase 2 | Pending |
| LIST-10 | Phase 2 | Pending |
| LIST-11 | Phase 2 | Pending |
| LIST-12 | Phase 2 | Pending |
| LIST-13 | Phase 2 | Pending |
| BRWS-01 | Phase 3 | Pending |
| BRWS-02 | Phase 3 | Pending |
| BRWS-03 | Phase 3 | Pending |
| BRWS-04 | Phase 3 | Pending |
| BRWS-05 | Phase 3 | Pending |
| BRWS-06 | Phase 3 | Pending |
| TKT-01 | Phase 4 | Pending |
| TKT-02 | Phase 4 | Pending |
| TKT-03 | Phase 4 | Pending |
| TKT-04 | Phase 4 | Pending |
| TKT-05 | Phase 4 | Pending |
| TKT-06 | Phase 4 | Pending |
| TKT-07 | Phase 4 | Pending |
| TKT-08 | Phase 4 | Pending |
| TKT-09 | Phase 4 | Pending |
| TKT-10 | Phase 4 | Pending |
| TKT-11 | Phase 4 | Pending |
| TKT-12 | Phase 4 | Pending |
| TKT-13 | Phase 5 | Pending |
| RAT-01 | Phase 5 | Pending |
| RAT-02 | Phase 5 | Pending |
| RAT-03 | Phase 5 | Pending |
| RAT-04 | Phase 5 | Pending |
| RAT-05 | Phase 5 | Pending |
| RAT-06 | Phase 5 | Pending |
| PTS-01 | Phase 5 | Pending |
| PTS-02 | Phase 5 | Pending |
| PTS-03 | Phase 5 | Pending |
| PTS-04 | Phase 5 | Pending |
| PTS-05 | Phase 5 | Pending |
| PTS-06 | Phase 5 | Pending |
| PTS-07 | Phase 5 | Pending |
| PTS-08 | Phase 5 | Pending |
| PTS-09 | Phase 5 | Pending |
| PTS-10 | Phase 7 | Pending |
| PTS-11 | Phase 7 | Pending |
| PTS-12 | Phase 7 | Pending |
| PROF-01 | Phase 2 | Pending |
| PROF-02 | Phase 2 | Pending |
| PROF-03 | Phase 2 | Pending |
| PROF-04 | Phase 2 | Pending |
| PROF-05 | Phase 2 | Pending |
| RPT-01 | Phase 6 | Pending |
| RPT-02 | Phase 6 | Pending |
| RPT-03 | Phase 6 | Pending |
| RPT-04 | Phase 6 | Pending |
| ADM-01 | Phase 6 | Pending |
| ADM-02 | Phase 6 | Pending |
| ADM-03 | Phase 2 | Pending |
| ADM-04 | Phase 6 | Pending |
| ADM-05 | Phase 6 | Pending |
| ADM-06 | Phase 6 | Pending |
| ADM-07 | Phase 6 | Pending |
| ADM-08 | Phase 6 | Pending |
| ADM-09 | Phase 2 | Pending |
| LND-01 | Phase 1 | Pending |
| LND-02 | Phase 1 | Pending |
| LND-03 | Phase 1 | Pending |
| LND-04 | Phase 1 | Pending |
| LND-05 | Phase 3 | Pending |
| UX-01 | Phase 4 | Pending |
| UX-02 | Phase 4 | Pending |
| UX-03 | Phase 1 | Pending |
| UX-04 | Phase 1 | Pending |
| UX-05 | Phase 1 | Pending |
| UX-06 | Phase 1 | Pending |
| UX-07 | Phase 1 | Pending |
| UX-08 | Phase 4 | Pending |
| UX-09 | Phase 3 | Pending |
| UX-10 | Phase 3 | Pending |
| UX-11 | Phase 6 | Pending |
| UX-12 | Phase 6 | Pending |
| UX-13 | Phase 5 | Pending |
| UX-14 | Phase 2 | Pending |
| UX-15 | Phase 5 | Pending |
| UX-16 | Phase 4 | Pending |
| UX-17 | Phase 5 | Pending |
| CRON-01 | Phase 7 | Pending |
| CRON-02 | Phase 7 | Pending |
| CRON-03 | Phase 7 | Pending |
| CRON-04 | Phase 7 | Pending |
| CRON-05 | Phase 7 | Pending |
| NFR-01 | Phase 1 | Pending |
| NFR-02 | Phase 7 | Pending |
| NFR-03 | Phase 7 | Pending |
| NFR-04 | Phase 7 | Pending |
| NFR-05 | Phase 7 | Pending |
| NFR-06 | Phase 7 | Pending |
| NFR-07 | Phase 1 | Pending |
| NFR-08 | Phase 1 | Pending |
| NFR-09 | Phase 2 | Pending |
| NFR-10 | Phase 7 | Pending |
| NFR-11 | Phase 7 | Pending |
| NFR-12 | Phase 1 | Pending |
| NFR-13 | Phase 1 | Pending |
| NFR-14 | Phase 1 | Pending |
| NFR-15 | Phase 7 | Pending |
| NFR-16 | Phase 7 | Pending |
| NFR-17 | Phase 1 | Pending |

**Phase mapping summary:**

| Phase | Goal | Requirements | Count |
|-------|------|--------------|-------|
| Phase 0: Foundation | Design system absorption (Epic 1 in flight) | (none new — cross-cutting UX shipped as later screens land) | 0 |
| Phase 1: Landing + Auth | Public landing + register/login/logout/guards/CSRF | AUTH-01..08, LND-01..04, UX-03..07, NFR-01,07,08,12,13,14,17 | 24 |
| Phase 2: Seller Setup | Profile + categories + listing CRUD + images + bottom nav | LIST-01..13, PROF-01..05, ADM-03, ADM-09, UX-14, NFR-09 | 22 |
| Phase 3: Browse + Board | Corkboard + flyer modal + guest browse + search/filter | BRWS-01..06, LND-05, UX-09, UX-10 | 9 |
| Phase 4: Purchase + Tickets | Buy Now → ticket + My Tickets + dispute (user-side) | TKT-01..12, UX-01, UX-02, UX-08, UX-16 | 16 |
| Phase 5: Redemption + Reviews + Points | Seller redemption + reviews + points engine + tier ladder | TKT-13, RAT-01..06, PTS-01..09, UX-13, UX-15, UX-17 | 19 |
| Phase 6: Admin + Moderation | Admin dashboard + queues + reports + audit + re-auth | ADM-01,02,04..08, RPT-01..04, UX-11, UX-12 | 13 |
| Phase 7: Cron + Operations | Hourly/daily cron + velocity flag + retention + error envelope | CRON-01..05, PTS-10..12, NFR-02..06,10,11,15,16 | 17 |

---
*Requirements defined: 2026-09-02 (extracted from PRD/brief/epics/architecture, treated as authoritative)*
*Last updated: 2026-09-02 after traceability assignment*
