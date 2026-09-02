# TicketTrade — PHP 8.4 + MySQL 8.4 + Bootstrap 5

Campus-only peer-to-peer marketplace for NSBM Green University students.

## Source docs (authoritative)
- `brief.md`, `prd.md`, `epics.md` — product
- `ARCHITECTURE-SPINE.md`, `DESIGN.md`, `EXPERIENCE.md`, `WAD_Batch26.md` — architecture/design/coursework

## Planning artifacts
- `.planning/PROJECT.md` — distilled project brief
- `.planning/REQUIREMENTS.md` — 120 v1 requirements
- `.planning/ROADMAP.md` — 8 phases (Phase 0 = Epic 1 absorption)
- `.planning/STATE.md` — current position

## Stack
PHP 8.4 + MySQL 8.4 + Bootstrap 5. Sole Composer dep: `ramsey/uuid ^4.7`. No build tools.

## Local dev (planned)
```
php -S localhost:8000 -t public
php migrate.php
```

See `.planning/PROJECT.md` for full context.