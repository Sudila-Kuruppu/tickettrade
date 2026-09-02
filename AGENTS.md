# AGENTS.md — TicketTrade

## Git repo
- **Repo root:** `/home/user/archontesting/Work6` (this folder)
- **Remote:** `https://github.com/Sudila-Kuruppu/TicketTrade.git`
- **Branch:** `main` (default)
- **Project root:** `marcketplace/` (all TicketTrade code lives under here)
- **Planning artifacts:** `marcketplace/.planning/{PROJECT,REQUIREMENTS,ROADMAP,STATE}.md` + `config.json`

## Project: TicketTrade
Campus-only peer-to-peer marketplace for NSBM Green University students. PHP 8.4 + MySQL 8.4 + Bootstrap 5. Source docs in `marcketplace/`: `brief.md`, `prd.md`, `epics.md`, `ARCHITECTURE-SPINE.md`, `DESIGN.md`, `EXPERIENCE.md`, `WAD_Batch26.md`.

## GSD workflow
- Skills and agents live in `.opencode/` and `.pi/` (gitignored, local-only — install GSD separately per machine).
- When opening opencode, **launch from `/home/user/archontesting/Work6`** (this directory) so GSD paths resolve. Opening at `marcketplace/` works too if the `.opencode/` symlink resolves upward, but `Work6/` is the canonical launch point.
- First plan-able phase: **Phase 1 (Landing + Auth)** — run `/gsd-discuss-phase 1` first, then `/gsd-plan-phase 1`.
- Phase 0 is the Epic 1 absorption phase (sentinel — not plan-able). Merge `1-3-core-component-library` into `main` to close it.

## Local dev
- Stack: `php82`, `composer`, `mariadb` (defined in `~/.idx/dev.nix`); `nodejs_22` + `gh` CLI also present.
- Dev server (planned): `php -S localhost:8000 -t marcketplace/public`
- DB: MariaDB (Nix-managed)

## Auth
- GitHub CLI (`gh`) is authenticated as `Sudila-Kuruppu` for HTTPS git operations.
