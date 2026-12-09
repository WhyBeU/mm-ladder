# Changelog

## [0.19.0] - 2026-12-09 — Rename board formats

### Added

- **`PATCH /board/formats/{id}`** with `{"name": ...}` renames a board format, the default one
  included. The name is trimmed; blank → 400, over 64 characters → 422, unknown id → 404. The
  season link (and so seeding) is untouched. Logs a `format_renamed` event, unless the name is
  unchanged.

## [0.18.2] - 2026-10-07 — Production API down: SQLAlchemy 2.1 dropped greenlet

### Fixed

- **Every API route returned 500 `FUNCTION_INVOCATION_FAILED` after the frontend v0.14.2 deploy.**
  Vercel ignores `poetry.lock` and resolves dependencies fresh from `pyproject.toml`; the range
  `sqlalchemy>=2.0,<3.0` picked up the newly released SQLAlchemy 2.1, which no longer installs
  `greenlet` by default. `sqlalchemy.ext.asyncio` then failed at import, so the function crashed
  before serving any request — `/health` included. Now `sqlalchemy[asyncio]>=2.0,<2.1`: the
  `asyncio` extra guarantees `greenlet`, and the `<2.1` cap keeps production on the 2.0 line that
  CI tests against.

## [0.18.1] - 2026-09-01 — EventLink reports printed without browser headers/footers

### Fixed

- **The round count is now read from the PDF's `/Title` metadata**, with the printed page footer
  as the fallback. The count only ever appears in the page title, and Chrome renders that title
  into the page footer only when "Headers and footers" is ticked — a report exported with that
  option off ends at the copyright line, so a perfectly good 3-round standings report was rejected
  with *"Could not determine the round count"*. Chrome stamps `/Title` unconditionally, so the
  metadata is the reliable source. `parse_standings_text` takes an optional `doc_title` so the
  text-level parser stays testable without a PDF.

### Added

- **`tests/fixtures/eventlink_pod4.pdf`** — a real footer-less printout (8-player pod, US-locale
  `8/31/2026` dates) covering the above end to end.

## [0.18.0] - 2026-08-15 — Active season with overlapping seasons, EventLink date locales & prod snapshot script

### Fixed

- **The active season is now the latest-started season covering today, preferring a qualifying
  one** (`SeasonService.current_season`). It ranked by `ends_on`, so the year-long Cube season —
  which runs underneath every set season — won every day it covered: the ladder opened on Cube 2027
  instead of The Hobbit, the board's default format followed it, and PDF imports were filed under
  Cube. A season that sends players to the yearly cup (`qualifier_count > 0`) still wins over a
  later-started one, so a cup race in its final weeks keeps the spotlight.

### Added

- **Locale-aware EventLink event dates** — the report is printed from a browser, so its dates carry
  whoever printed it's locale (`20/07/2026, 22:01` from one laptop, `8/13/2026, 4:08 PM` from
  another). `parse_standings_text` now reads D/M/Y or M/D/Y: a component over 12 pins the ordering
  (event date first, then the print timestamps), then a 12-hour clock as a US-locale tell, and when
  a date is genuinely ambiguous (`01/02/2026`) it takes whichever reading lands closest to today —
  standings are imported within days of the pod they report. Exact ties stay day-first.
- **`tests/fixtures/eventlink_pod3.pdf`** — a real US-locale printout (11-player pod, unpadded
  `8/10/2026` dates, 12-hour clock) covering the above end to end.
- **`scripts/pull_prod_db.py`** — copies the live Neon database into a local SQLite file
  (`backend/mm_ladder_prod.db` by default; `--dest` for another path, `--dest-url` for another
  database). The destination is built with `alembic upgrade head` so `alembic_version` is stamped
  and the API's start-up auto-migrate stays a no-op, then every table is copied in FK-safe order via
  the existing `migration.copy_to_pg.copy_database`, leaving computed columns for the destination to
  recompute. The source is only ever read from; an existing snapshot needs `--force`, and copying a
  database onto itself is refused (SQLite URLs compared as resolved paths). `alembic/env.py` prefers
  `$DATABASE_URL`, so the variable is pinned to the destination during the upgrade — a shell already
  aimed at Neon cannot migrate prod by accident.
- **`scripts/attendance_report.py`** — attendance & revenue report: unique players per ISO week,
  rolled up per month, priced at a per-person rate that steps up on a cut-off date. Totals per
  calendar year (`--years`) or per yearly cup (`--cup-years`); `--weekly` also writes a CSV.
  Read-only.
- **`scripts/_db_url.py`** — the URL plumbing both scripts share: `NEON_DIRECT_URL` resolution
  (environment, falling back to `backend/.env`) and password masking before any URL is printed.

### Changed

- **`README.md`** — new "Local scripts" section documenting both scripts.

## [0.17.0] - 2026-07-25 — Structured per-event season standings

### Changed

- **Season standings now return a structured `per_event` array** in place of the flat
  `per_event_scores` list. Each entry is `{ held_on, points, tournament_id }` — the event date, the
  player's points that night (`null` if they missed it), and the pod (`Tournament`) they played.
  Pods sharing a date (multiple tournaments on one Monday) are **grouped into a single event**, so
  per-event attendance and points align 1:1 with how the front-end groups events — fixing attendance
  that shifted once a date had two pods.
- **All real events are returned** (no truncation to `event_count`); a season that runs more dates
  than its planned `event_count` now surfaces them all. `comp_avg` is **unchanged** — still the best
  `comp_avg_n` scores among the first `event_count` events.

### API

- `SeasonStandingRead.per_event_scores: list[int | None]` → `per_event: list[PerEventRead]`
  (`PerEventRead = { held_on: date, points: int | None, tournament_id: int | None }`).

## [0.16.0] - 2026-07-21 — EventLink PDF results import

### Added

- **PDF results import** — `POST /upload/tournament-results-from-pdf/preview` (multipart dry-run) and
  `POST /upload/tournament-results-from-pdf` (JSON commit), both admin-only (`X-Admin-Token`). Parses
  an EventLink "Standings by Rank" PDF (`services/pdf_import.py`, via `pypdf`), validates it is a
  3-round pod, infers each player's W-L-D from points, resolves names against existing players and
  aliases (unmatched rows flagged to create on the preview), then writes the tournament +
  participants and an `IMPORT` audit-log entry. Re-importing the same pod is blocked (409; the
  preview surfaces `already_imported_tournament_id`).
- **`tournament.eventlink_id`** column — nullable, unique (`uq_tournament_eventlink_id`), Alembic
  migration `0012`; the dedupe key, exposed on `TournamentRead`.
- **`mm_ladder/scoring.py`** — canonical `POINTS_TO_WLD` / `wld_for_points()`, promoted out of the
  `migration/` package so the running app no longer depends on migration tooling (migration now
  imports it from here).

### Dependencies

- Added `pypdf` (PDF text extraction) and `python-multipart` (FastAPI file uploads).

## [0.15.2] - 2026-07-16 — Root redirect to Swagger UI

### Added

- **`GET /` now redirects (307) to `/docs`** so opening the bare API URL
  (e.g. `https://mm-ladder-api.vercel.app`) lands on the Swagger UI instead of a 404. Hidden from
  the OpenAPI schema.

## [0.15.1] - 2026-07-15 — Vercel deploy config + seed sequence fix

### Added

- **Vercel deployment config**: `vercel.json` (framework pinned to `fastapi` — required because the
  dashboard preset is "Other", which skips FastAPI detection and fails the build looking for an
  `api/` directory; Sydney region `syd1`; `maxDuration` 30 s; auto-deploy on `main` disabled —
  production ships through the gated Actions workflow) and `[tool.vercel].entrypoint` in
  `pyproject.toml` pointing at the src-layout app.

### Changed

- **`pyproject.toml` migrated to PEP 621** — runtime dependencies now live in the standard
  `[project]` table (Vercel's uv-based builder reads it natively, so no `requirements.txt` export
  is needed); dev/migration tooling remains in Poetry groups. Same pinned versions, relocked.

### Fixed

- **`migrate copy-to-pg` never reset Postgres sequences** — the guard checked
  `col.autoincrement is True`, but mapped PKs report `"auto"`, so the setval loop was skipped for
  every table and the first post-seed insert would have collided on id 1. Sequences are now
  discovered by asking Postgres (`pg_get_serial_sequence`) and each reset is logged.

## [0.15.0] - 2026-07-15 — PostgreSQL support

### Added

- **PostgreSQL support** alongside SQLite (which stays the local-dev and fast-test default):
  - Drivers: `asyncpg` (async app engine) + `psycopg[binary]` (sync — Alembic, CLI tools).
  - `_sync_url` maps `+asyncpg` → `+psycopg` and `?ssl=require` → `?sslmode=require` so one
    `DATABASE_URL` drives both the app and Alembic.
  - **Pooler-aware engine factory**: a Postgres URL with a `-pooler` host (Neon/PgBouncer) gets
    `NullPool` + `statement_cache_size=0` automatically; direct URLs keep normal pooling.
  - `alembic/env.py` now prefers the `DATABASE_URL` env var over `alembic.ini`, so
    `alembic upgrade head` targets the same database as the app (CI, deploy pipeline).
  - **Test suite parametrization**: `TEST_DATABASE_URL` switches the fixtures to any database;
    new tox env `test-pg`; new CI job `test-postgres` (Postgres 18 service) replays the full
    Alembic chain and runs the suite against Postgres on every backend PR.
  - **`migrate copy-to-pg`** — one-time seed command copying the local SQLite database into
    Postgres (FK-safe table order, skips generated columns, resets sequences); `--force` drops
    and recreates the destination tables for a from-scratch re-run.
- **`backend/README.md`** — "Production database (Neon Postgres)" section: connection-string
  adaptations, `.env` conventions, direct-vs-pooled usage rules.

## [0.14.2] - 2026-07-14 — Season 45 data + deployment doc

### Added

- **Season 45 (SOS) scrape data** — weekly results for `2026-06-30`, `2026-07-07`, `2026-07-14`
  under `migration/data/season_45_sos_26-04-20_26-07-31/`, plus their `tournament_hashes.json`
  entries. Data only — no code change.

### Changed

- **`README.md`** — anonymized the player names in the trophy-leaderboard command example.

## [0.14.1] - 2026-07-10 — Audit quick wins

### Fixed

- **SQLite foreign keys are now enforced** on the application engine (`db.enable_sqlite_foreign_keys`, wired into `make_engine` and the async test fixtures). SQLite defaults foreign-key enforcement OFF per connection, so deleting a parent row previously orphaned its children silently; it now raises. No-op on Postgres.
- **Player delete is blocked (409) when the player has match history**, not only tournament participations — previously a player referenced solely by `match` rows could be deleted, orphaning those rows.

### Changed

- **Request validation bounds** added across `interface/*Request` models: non-negative match/game counts, positive foreign-key ids, `event_count ≥ 1`, `display_name`/`name`/`set_code` length caps, and `qualifying_type` restricted to `Literal["POINTS", "BEST"]`.
- **`GET /admin/audit`** now bounds `limit` to `1..200` (default 50) and requires `offset ≥ 0`.
- **CORS** no longer sets `allow_credentials` — the API uses no cookies (auth is the `X-Admin-Token` header), which also avoids the unsafe wildcard-with-credentials case.
- **Migrate CLI log files** are named after the invoked subcommand (e.g. `migrate_*.log`, `verify_*.log`) instead of always `scraper_*.log`.
- **`VETERAN_THRESHOLD`** is defined once on the `Player` model and imported by both services (was duplicated).

### Removed

- Unused `schemas/*Create` Pydantic classes (`PlayerCreate`, `SeasonCreate`, `TournamentCreate`, `TournamentParticipantCreate`, `MatchCreate`, `YearlyCupCreate`) — routes use the `interface/*Request` models; only tests referenced them.

## [0.14.0] - 2026-06-23 — Season trophy leaderboard

### Added

- **`migrate trophies --set-code <set>`** — read-only report ranking players by the draft awards they hold during a season, combining every scraped JSON snapshot directly (no database needed). Tracks the css classes listed in `TROPHY_CSS` (`migration/trophies.py`): `fa fa-trophy ss-uncommon` (draft trophies) and `fa fa-star ss-uncommon` (e.g. Cube). Each award is counted once per player (max per name across snapshots, not summed across files), players are keyed by normalised name to merge spelling variants, and a player's total is the sum of their distinct award counts. Prints a ranked table (total desc, then name) with a one-award-per-line breakdown; output is downgraded to the console encoding so emoji in player names can't crash it.

### Docs

- Documented the `trophies` command and back-filled the `migrate migrate` flag reference (`--force-re-upload` / `--recreate-db`) in `backend/README.md`.

## [0.13.0] - 2026-06-19 — Pod-registration board

### Added

- **Public pod-registration board** — a new always-on, no-auth slice (migrations `0010_add_pod_registration_board` + `0011_add_pod_formats`, models `PodRegistration` / `PodSignup` / `PodPod` / `PodEvent` / `PodFormat`) serving a single shared sign-up board at `/board`, fully detached from the official Tournament / standings flow. Endpoints (all public): `GET /board` (state + formats + signups + pods + events), `POST /board/signups` (roster claim by `player_id` — 409 if already claimed, 404 if unknown — or an extra by `display_name`), `DELETE /board/signups/{id}`, `PATCH /board/signups/{id}` (toggle `present` and/or move `format_id`), `POST /board/present-all`, `POST /board/generate`, `PATCH /board/pods/{pod_id}` (set the Wizards pod code), and `POST /board/reset`. Every mutation appends a denormalised `pod_event` to the activity feed and bumps `last_activity_at`.
- **Up to two formats** — format 1 is auto-created from the **active season** (derived server-side by date, `SeasonService.current_season()`), and a second can be added via `POST /board/formats` (`{season_id?, name?}` — 409 if one already exists, 404 on unknown season): either **season-backed** (seeds from that season's standings) or **"Other"** (no `season_id` ⇒ Random seeding client-side). `DELETE /board/formats/{id}` folds its sign-ups back into format 1 and deletes its pods (400 on the default). `generate`'s body is per-format (`{ formats: [{ format_id, seeding_label?, pods }] }`); each `signup_id` must exist, be present, **and belong to its format** (else 400). Pod ordinals restart per format (`pod_pod` unique on `(format_id, ordinal)`); pod codes are addressed by pod id.
- **Lazy auto-clear** — `GET /board` wipes a *generated* board that has been idle for more than 3 days (`AUTO_CLEAR_AFTER`) and recreates the default format from the then-current season, so the next visitor sees an empty board; the clock is injectable for tests. Open (never-generated) boards persist until a manual reset.
- **`BadRequestError` (400)** handler, used by the generate / format validation paths.
- `pod_event` kinds: `signup_added` / `signup_removed` / `present_toggled` / `present_all` / `signup_moved` / `pods_generated` / `pod_code_set` / `format_added` / `format_removed`.

## [0.12.0] - 2026-06-19 — Non-destructive, idempotent migrate

### Changed

- **`migrate migrate` is now non-destructive by default.** It no longer wipes and rebuilds all migrated data on every run. Players are never deleted (so their ids stay stable for champion / POTY / cup-winner / qualification / match FK references), and tournaments already in the database (matched by season + date) are skipped — only missing events are imported. Re-running is a safe no-op.

### Added

- **`migrate migrate --force-re-upload`** — opt-in rebuild of the migrated tournaments in scope (the `-s` set(s), or all if no `-s`): deletes those tournaments and their participants and re-imports them from JSON, recomputing results, while preserving all player rows/ids. Use it to apply corrected source data; pairs with `migrate scrape --force`, which re-fetches and overwrites the JSON on disk.

## [0.11.0] - 2026-06-14 — Admin auth, player merge & audit log

### Added

- **Admin authentication** — `mm_ladder.auth.require_admin` checks an `X-Admin-Token` header against the `ADMIN_TOKEN` env var (constant-time compare) and is applied to **every** mutating route (players, seasons, yearly-cups, tournaments, participants, matches). Fails closed: if `ADMIN_TOKEN` is unset/empty, all writes are rejected with 401. GET endpoints stay public. New `GET /admin/check` validates a token.
- **`POST /players/merge`** (`{keep_id, duplicate_ids}`) — folds duplicate players into a keeper: repoints `tournament_participant` and `match` references, repoints the champion / POTY / cup-winner FKs and `yearly_cup_qualification` rows, folds the duplicates' names/aliases into the keeper, and deletes the duplicates. Rejects (409) a self-merge or a merge that would violate `uq_tp_tournament_player` / `ck_match_different_players`.
- **Audit log** — new `audit_log` table (migration `0009_add_audit_log`) + `AuditLog` model. An `AuditRecorder` writes an append-only entry (action, entity, human label/summary, and a `{field, old, new}` diff) into the same transaction as each admin mutation across all six entities — so the log is atomic with the change and excludes the (sync) migrate pipeline. Served by `GET /admin/audit` (filter by `entity_type`/`action`, `limit`/`offset` pagination, newest first).
- **Champion-award data on standings** — `SeasonStandingRead` now carries `season_championships` (`{set_code, season_name}[]`), `player_of_the_year_years`, and `cup_champion_years` for the leaderboard award icons.
- **Auto-migrate on startup** — `run_db_migrations()` runs `alembic upgrade head` in the app lifespan (derives a sync URL from `DATABASE_URL`); disable with `AUTO_MIGRATE=0`.

### Changed

- **Player aliases over the API** — `PlayerUpdateRequest`/`PlayerPatchRequest` accept `aliases`, and `PlayerRead` exposes it (previously model-only).
- **Participant reassignment** — `TournamentParticipantPatchRequest` accepts `player_id` to move a result to a different player without recreating the row.
- **Season patch** — `SeasonPatchRequest` now also accepts `yearly_cup_id` and `qualifying_type`.
- **Safe deletes** — deleting a player with tournament participations is rejected (409) — merge instead; deleting a tournament cascades its participants and matches.

## [0.10.0] - 2026-06-11

### Added

- `Season.champion_player_id` (nullable FK to `player.id`) — the season champion. Exposed on `SeasonRead` as `champion_player_id` and `champion_name` (the player's display name, or `null`).
- `YearlyCup.player_of_the_year_id` / `YearlyCup.cup_winner_id` (nullable FKs to `player.id`) — the cup's Player of the Year and cup champion. Exposed on `YearlyCupRead` as `player_of_the_year_id`/`player_of_the_year_name` and `cup_winner_id`/`cup_winner_name`.
- `YearlyCup.qualified_players` — many-to-many relationship (new `yearly_cup_qualification` table) tracking players qualified for a cup's playoff. Exposed on `YearlyCupRead` as `qualified_player_ids`.
- `Player.season_champion_set_codes`, `Player.player_of_the_year_cup_names`, `Player.cup_champion_cup_names` — reverse-lookup properties assembling a player's "trophy case" from the relationships above. Exposed on `PlayerRead` (only populated by `GET /players/{id}`, default `[]` on the leaderboard list).
- `SeasonCreateRequest`/`SeasonUpdateRequest`/`SeasonPatchRequest` accept `champion_player_id`. `YearlyCupCreateRequest`/`YearlyCupUpdateRequest`/`YearlyCupPatchRequest` accept `player_of_the_year_id`, `cup_winner_id`, and `qualified_player_ids`.
- Migration `0008_add_champions_and_cup_qualification` — adds the new FK columns and the `yearly_cup_qualification` association table.

## [0.9.0] - 2026-06-08

### Added

- `Player.aliases` (`list[str]`, default `[]`) — records alternate spellings of a player's name (accents, initials, punctuation variants) discovered during import or consolidation.
- Migration `0007_add_aliases_to_player` — adds the `aliases` JSON column (`server_default='[]'`).
- `mm_ladder.services.player_matching` — shared `name_tokens` / `normalize_player_name` / `find_matching_player` / `register_alias_if_new` helpers for accent/punctuation-insensitive name comparison and alias bookkeeping, used by both the importer and the player-creation API.
- `migrate consolidate-players` command — interactive one-off tool for merging duplicate player records: auto-detects likely duplicate groups (or lets the operator browse-and-pick via `--select`/`--select-filter`), screens out groups that would violate database constraints (shared tournament participation or head-to-head matches), previews the merge plan, and on confirmation repoints `tournament_participant`/`match` references to the survivor, records merged-away names as aliases, and deletes the duplicate rows. Supports `--dry-run`.

### Changed

- `migration.importer.ensure_player` and `PlayerService.create` now reuse an existing player when the requested name normalizes to an existing `display_name` or known `alias` (instead of creating a new duplicate record), and record the new spelling as an alias.

## [0.8.0] - 2026-06-07

### Added

- `Season.qualifying_type` (`"POINTS" | "BEST"`, default `"POINTS"`) — drives how cup-qualification standings are ranked: `POINTS` sorts by total points, `BEST` sorts by the total of a player's top `comp_avg_n` event scores. Both tiebreak on trophies, then win rate.
- `Player.is_veteran` / `SeasonStandingRead.is_veteran` — `true` once a player has played more than 52 events all-time, computed via a correlated subquery in `PlayerService.list` / `StandingsService`.
- Migration `0005_add_qualifying_type_to_season` — adds the `qualifying_type` column (`server_default='POINTS'`).
- Migration `0006_backfill_qualifying_type_war` — backfills existing qualifying seasons starting on/after War of the Spark (2019-04-27, `migration.seasons.BEST_QUALIFYING_FROM`) to `qualifying_type = 'BEST'`.

### Changed

- `migration.importer.ensure_season` now derives and persists `qualifying_type` from each season's start date (`BEST` from War of the Spark onward, `POINTS` before, `POINTS` for non-qualifying seasons).
- `StandingsService` standings sort branches on `qualifying_type`: `BEST` ranks by `comp_avg` (then trophies, then win rate); `POINTS` ranks by `points` (then trophies, then win rate).

## [0.7.0] - 2026-06-06

### Added

- `migrate seed-cups` command — creates one `YearlyCup` row per cup year (derived from `SEASONS` config) and links all existing `Season` rows to their cup via `yearly_cup_id`. Idempotent: safe to run multiple times.

## [0.6.0] - 2026-06-04

### Added

**Data**

- 506 tournament JSON files across all 45 seasons (soi 2016 → sos 2026) committed to the repository
- Season data directories renamed: `season_{id}_{set_code}_{YY-MM-DD}_{YY-MM-DD}`
- `migration/data/tournament_hashes.json` — SHA-256 registry preventing duplicate tournaments saved under different probe dates
- Cup year mapping for all seasons; `qualifying` flag and `qualifier_count` overrides in `SEASONS` config

**Scraper (`migrate scrape`)**

- Fixed critical date format bug: server expects `DD/MM/YYYY`, scraper was sending `MM/DD/YYYY` — all historical queries were silently returning "last 30 days" defaults
- Day-by-day querying with strict `[day, day]` window, automatic `[day, day+1]` fallback when empty
- `NbTournaments == 2` players included at `TotalMatchPoints // 2` (double-entry split); `NbT > 2` excluded and flagged
- Future dates skipped automatically
- `-s / --set-code` option now repeatable on all three CLI commands (`scrape`, `migrate`, `verify`)
- `--recreate-db` flag on `migrate` — drops and recreates all tables before importing
- `migrate` now auto-creates tables on a fresh database (no Alembic required for clean runs)
- All CLI output tee'd to `logs/scraper_<timestamp>.log`
- Scrape summary table: per-season event count, missing Mondays, consecutive gaps, multi-event weeks, low-attendance warnings

**Importer (`migrate migrate`)**

- Player name normalisation: title-case + whitespace collapse (collapses e.g. `alexander colbert` / `Alexander Colbert`)
- `event_count` set automatically from scraped file count
- `qualifier_count` read from SEASONS config; `qualifying: False` → `qualifier_count = 0`
- `_find_cup` uses explicit `cup_year` from SEASONS config instead of guessing from `starts_on.year`

**Verifier (`migrate verify`)**

- Per-season check now uses a single full-season range query (was: re-running the same broken per-Monday queries against itself)
- Duplicate player names (same person, two accounts) merged before comparison: points summed, events take `max`
- Verification summary tables: per-season and all-time player totals (points + event counts, DB vs site)
- `-s` restricts the all-time player table to players from the specified seasons only

### Fixed

- `backend/.gitignore` no longer excludes `migration/data/`
- `logs/` added to root `.gitignore`

## [0.5.0] - 2026-05-31

### Added

- `event_count: int` column on `Season` (default `12`) — number of scheduled events in a season.
- `comp_avg_n: int` Python property on `Season` model — `ceil(event_count * 0.66)`, exposed in `SeasonRead`.
- Alembic migration `0004` — adds `event_count` column and backfills from actual tournament count per season.
- `GET /seasons/{id}/standings` endpoint — returns `SeasonStandingRead[]` sorted by `comp_avg` desc, `points` desc.
  - Fields: `rank`, `player_id`, `display_name`, `tournaments_played`, `points`, `match_wins`, `match_losses`, `match_draws`, `win_pct`, `avg_pts`, `comp_avg` (avg of top `comp_avg_n` scores; `None` if none played), `comp_avg_n`, `trophies` (count of 9-point events), `per_event_scores` (list of length `event_count`, `None` for missed events).
- `StandingsService` (`services/standings.py`) — encapsulates standings computation logic.
- `StandingsServiceDep` in `deps.py`.
- `SeasonStandingRead` schema (`schemas/standings.py`).

### Changed

- `SeasonCreateRequest` / `SeasonUpdateRequest` / `SeasonPatchRequest` — all include `event_count` field.
- `SeasonRead` — includes `event_count` and `comp_avg_n`.
- `SeasonService` — `create`, `update`, `patch` propagate `event_count`.

## [0.4.0] - 2026-05-19

### Added

- `migration/` package — one-shot data pipeline to backfill historical tournament results from limitedspoiler.com
  - `seasons.py` — metadata for 39 seasons (Shadows over Innistrad 2016 → Secrets of Strixhaven 2026) with W/L/D lookup table
  - `scraper.py` — per-Monday HTTP scraping with ±2-day windows; saves raw JSON under `migration/data/season_{id}/`
  - `importer.py` — idempotent importer: resets migrated data then re-imports; resolves W/L/D from match points; handles UTF-8/cp1252 encoding and skips corrupted files
  - `verifier.py` — cross-checks DB totals against limitedspoiler.com per-season (re-fetching each Monday with the same windows as the scraper) and all-time; logs per-player point mismatches and player-count mismatches
  - `cli.py` — `migrate` entry point with three commands: `scrape`, `migrate`, `verify`; all support `--set-code` to target a single season
- `is_migrated` column on `Tournament` (Alembic migration `0003`, default `False`)

## [0.3.1] - 2026-05-03

### Added

- `CORSMiddleware` configured to allow the frontend dev server (`http://localhost:3000` by default, overridable via `CORS_ORIGINS` env var) — unblocks browser fetch from the Next.js frontend

## [0.3.0] - 2026-04-27

### Added

- FastAPI async HTTP layer: `app.py` with `create_app()` factory and lifespan (engine setup/teardown)
- `logger.py` — structlog with `ConsoleRenderer` (dev/colours) and `JSONRenderer` (prod), controlled by `ENV` env var
- `errors.py` — `NotFoundError` (404) and `ConflictError` (409) with FastAPI exception handlers; `IntegrityError` mapped to 409
- `deps.py` — `SessionDep` + per-service dependency aliases (`PlayerServiceDep`, `MatchServiceDep`, etc.)
- `interface/` package — request-only schemas (`*CreateRequest`, `*UpdateRequest`, `*PatchRequest`) for all 6 resources
- `services/` package — class-based services (`PlayerService`, `YearlyCupService`, `SeasonService`, `TournamentService`, `TournamentParticipantService`, `MatchService`) injected with `AsyncSession`
- `MatchService` auto-toggles `Tournament.has_match_detail` on first/last match create/delete
- `routes/` package — 4 router files covering 37 endpoints; `routes/tournament.py` bundles participants and matches under `/tournaments/{id}/`
- `GET /health` endpoint returning `{"status": "ok"}`
- `main.py` — uvicorn entry point for `python -m mm_ladder.main`
- `db.py` rewritten to async (`AsyncEngine` / `async_sessionmaker` / `aiosqlite`)
- 74 API smoke tests with per-function in-memory SQLite isolation via `ASGITransport`
- `docs/API.md` — full endpoint reference

### Changed

- `db.py` engine and session factory switched from sync SQLAlchemy to async (`aiosqlite` driver)

## [0.2.0] - 2026-04-26

### Added

- SQLAlchemy 2.0 ORM models for all six tables: `Player`, `YearlyCup`, `Season`, `Tournament`, `TournamentParticipant`, `Match`
- `TimestampMixin` with Python-side `created_at`/`updated_at` defaults; `Match` is insert-only and carries only `created_at`
- `TournamentParticipant.points` as a DB-persisted `Computed` column (`match_wins * 3 + match_draws`)
- Alembic configured with `render_as_batch=True` for SQLite ALTER TABLE compatibility
- Migration `0001_initial` — full schema including CHECK constraint on `Match` and all FK/unique constraints
- Pydantic v2 `Create`/`Read` schema pairs for all six models; `MatchRead.outcome` derived via `@computed_field`
- `db.py` with `make_engine` / `make_session_factory` helpers
- In-memory SQLite test fixtures with `PRAGMA foreign_keys=ON`

## [0.1.0] - 2026-04-25

- Initial project scaffold: asdf, Poetry, tox, ruff, pyright, pytest
