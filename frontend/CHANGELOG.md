# Changelog

## [Unreleased]

## [0.16.0] — 2026-12-09 — Rename board formats, alternate-format hint & wider arrows

### Added

- **Rename a format on the Sign Up board.** Click a format's name (or its ✎) to edit it inline;
  Enter saves, Escape cancels. Works for the default format too, whose name now shows above the
  sign-up list even with a single format. Renaming keeps the format's season, so seeding is
  unchanged. Needs backend v0.19.0.
- **Alternate-format hint.** When a second format is on the board, the intro adds "If you want to
  play an alternate format, select from the list. Move between formats using the arrows next to
  your name."

### Changed

- **Wider ▲/▼ format-switch arrows** on each sign-up, so they're easier to hit on a phone.

## [0.15.0] — 2026-11-24 — Sign Up page wording, dated heading & pod-maker retired

### Changed

- **"Board" is now "Sign Up".** The nav label and the address both changed: the page lives at
  `/sign-up`, and `/board` redirects there so links already posted to Discord still work.
- **The sign-up page heading reads "Monday Draft – (date)".** The date is today if it's Monday,
  otherwise the coming Monday (Sydney time), so it rolls to next week's date on Tuesday.
- **Bigger, clearer instructions** at the top of the sign-up page: "Playing Monday?" — select your
  name from the Roster; **"First time with us?"** (called out in gold) — add yourself as an Extra;
  pay in store and the organiser ticks you off.

### Added

- **Share sign-up QR code.** A **Share sign-up** button sits beside the welcome text (70/30,
  stacking on mobile) and pops up a QR code for `https://mtg-magic-mates.com/sign-up`, with a
  **Copy link** button, so the organiser can put it on screen in store. Rendered locally with
  `qrcode.react` (no external QR service), with the MM logo in the centre.

### Removed

- **The standalone pod-maker (`/pods`) is gone.** The Sign Up board does the same job and stays
  live across devices. The **Pod** nav link is removed and `/pods` redirects to `/sign-up`.

### Fixed

- **"Top 0 qualify for the cup" no longer shows** on seasons with no qualifying spots.

## [0.14.3] — 2026-10-08 — New venue: 88 Games Arena (Canterbury)

### Changed

- **Weekly drafts moved from Chromatic Games (Ashfield) to 88 Games Arena (Canterbury).** The
  promo line and footer now read "Monday 6:30pm @ 88 Games Arena (Canterbury)". The footer's
  "Magic Mates Monday @ …" tag was hardcoded separately; it now reads the venue from
  `lib/site.ts` too, so the next move is a one-line change.

## [0.14.2] — 2026-10-07 — Attendance per Monday & podium ranking label

### Fixed

- **"Avg attendance" was per pod, not per Monday.** The stats strip divided total attendances by
  the number of pods, so a night with two pods of 8 read as 8 players instead of 16. It now
  averages over events (one per Monday) and counts each player once per night, even if they
  played two pods. "Matches played — avg / event" had the same per-pod divisor and is fixed too.
- **All-time attendance timeline double-counted multi-pod players.** Weekly attendance summed
  participant rows across that night's pods; it now counts distinct players.
- **Podium showed "Best" on points-ranked seasons.** The plinth headline used the best-N total
  whenever it existed, which the API returns for every season. It now shows Points unless the
  season is ranked by BEST, and the caption names the ranking rule in use.

## [0.14.1] — 2026-08-15 — Ladder opens on the season being drafted

### Fixed

- **The ladder landed on Cube 2027 instead of The Hobbit.** Seasons overlap — the Cube season runs
  a full year underneath the set seasons — and the default scope took the *first* season covering
  today, i.e. whichever the API happened to list first. It now uses `pickActiveSeason`: among the
  seasons covering today, a qualifying one (`qualifier_count > 0`) wins, otherwise the one that
  started most recently, so a new set takes over the landing page the day it starts. Unchanged
  between seasons: the most recently ended season. Matches `SeasonService.current_season` on the
  backend.

## [0.14.0] — 2026-07-25 — Event-attendance visualisations & all-time records

### Fixed

- **Per-event attendance mis-highlighting** — a player who attended a draft on a date that had two
  pods was shown as having *missed* it, with every later event shifted. Attendance and points now key
  off a structured per-event model (aligned per event date, not per pod), so multi-pod dates render
  correctly.

### Added

- **All-time attendance heatmap** — the flat cell strip is replaced, in all-time scope, by a
  GitHub-style year × week heatmap: cells shaded by points earned (0→9), a trophy on 9-point nights,
  years the player never attended hidden, and season boundaries marked by a divider + horizontal
  set-code label (flips left when the next season starts within two weeks).
- **All-time records card** — replaces the (season-only) "current leader" in the all-time hero:
  most 3-0 nights, most events, best win rate (min. 52 events), and most points.

### Changed

- **Points-by-event chart** — season/cup hover now shows `#pod · date · pts`. In all-time the chart
  is dropped in favour of the points-shaded heatmap.
- **Cup attendance** — shown as one compact strip per season with attended/total counts.
- **Set codes are capitalised** across the app (heatmap, cup strips, timeline tooltip, admin,
  Pod-maker and sign-up board selectors).
- **Browser tab title** — "MM Ladder" → "Magic Mates".

## [0.13.0] — 2026-07-21 — EventLink PDF upload, medallion podium & admin polish

### Added

- **Admin "Upload" section** — drop an EventLink "Standings by Rank" PDF, review the parsed result
  (a set/season selector defaulting to the season covering the event date, editable date / venue /
  event name, and a per-row player picker with W-L-D inferred from points), then commit it to the
  ladder. Re-importing the same pod is blocked with a link to the existing event, and a collapsible
  **Upload activity** log lists past imports as `date · #eventlink_id · event name · edit`. Ships
  with an admin how-to (`public/docs/upload-results.md`).

### Changed

- **Podium redesigned as stacked medallions** — each of the top three is now a struck metal coin
  (gold / silver / bronze rim, veteran gilt halo) above a stat plate, sized by rank so the champion
  always reads largest no matter how many awards a runner-up carries.
- **Generated pods render at the top** of the Pod-maker (`/pods`) and the sign-up board (`/board`),
  above the roster and controls (were at the bottom).
- **Admin → Tournaments** — the list is now searchable and season-filterable, imported events show a
  📄 marker (with a read-only EventLink id field on the editor), and a new tournament defaults to the
  season covering today instead of an arbitrary one.

## [0.12.0] — 2026-07-16 — Discord promo, multi-format Pod-maker & UX fixes

### Added

- **Attendance-over-time timeline** on the all-time ladder (desktop only, under the podium) — an
  area chart of weekly attendance (distinct players per event) drawn as a faint gold weekly line
  under a prominent purple 4-week rolling average, with alternating cup-year background bands and a
  start-of-season set-icon callout at each season's first week (hover shows the set code). Backed by
  the pure, unit-tested `lib/attendance.ts` (`buildAttendanceSeries` + `rollingAverage`); reuses data
  already fetched for the all-time scope, so no extra API calls.
- **Discord + weekly-draft promotion** — a masthead subtitle on the Ladder
  (`Weekly Drafts — Monday 6:30pm @ Chromatic Games (Ashfield)` + a **Join our Discord** button),
  plus a shared `SiteFooter` with a Discord link on every page. Community links live in `lib/site.ts`.
- **Multi-format groups in the Pod-maker** (`/pods`) — reworked to support up to two format groups
  like the sign-up board. Add a second format (any season or a free-text "Other"), each group seeds
  from its own season's stats, players move between groups with up/down arrows, and results render
  grouped by format. A single format looks and behaves as before.

### Changed

- **Veteran avatar halo** redesigned — the alternating purple/gold leaf pips are replaced by a
  "gilt" ring: gold gilding over deep byzantine purple and black, scaled proportionally so it reads
  on both 36 px ladder rows and larger podium avatars.
- **MM crown favicon** — `app/icon.svg` renders the Magic Mates crown on a parchment tile (was the
  framework default `favicon.ico`, which surfaced as a non-MM icon in the browser tab).
- **Format pickers list seasons newest-first** — the board's "Add format" dropdown (and the new
  Pod-maker one) order seasons by start date descending.

### Fixed

- **Ladder sort now respects the season's default on mobile** — the sort seeded from
  `defaultSortKey` before the season's `qualifying_type` had loaded, so a cold mobile load of a
  BEST-qualifying season wrongly stayed on points. The active sort is now derived from the resolved
  default (scoped per selection) until the user picks a column.

## [0.11.1] — 2026-07-16 — Gated production deploys

### Added

- **`vercel.json`** — pins the framework to `nextjs` (the Vercel project's dashboard preset was
  left as "Other" by the experimental Services-preset detour, which served the build as a static
  folder — every route 404'd) and disables Vercel auto-deploy on `main`; production now ships only
  through the repo's gated `Deploy` GitHub Actions workflow (manual approval on the `production`
  environment), which migrates the Neon database, deploys backend + frontend, and smoke-tests both.
  PR branches keep their preview deploys.

## [0.11.0] — 2026-07-14 — Admin: add player, event-count suggestion, new-cup fix

### Added

- **Add a player** directly in the admin Players section — an inline name + **Add** field above
  the search box creates the player (`POST /players/`), selects it for editing, and clears the
  input. Empty names are a no-op.
- **Event-count suggestion** in the season editor — a non-destructive `Suggested: N · apply` hint
  under the Event count field, derived from the Starts/Ends dates (`floor((end − start) / 7) + 1`
  weekly events, matching the importer). Click to fill; it never overwrites a typed value.
- `lib/seasonDates.ts` — unit-tested `weeklyEventCount()` helper.

### Fixed

- **"+ New" cup no longer errors with a unique-constraint conflict** — it now picks the next free
  year (highest existing cup year + 1) instead of hard-coding the current year.
- **"+ New" season** picks a free `set_code` placeholder (`NEW`, `NEW2`, …) so repeated clicks
  can't collide on the unique set-code constraint before the admin renames it.
- **Masthead logo** no longer renders oversized/edge-to-edge — the `<Image>` uses
  `maxWidth/maxHeight: 100%` (was `width/height: 100%`), restoring the inset desktop size while
  still shrinking on mobile; `priority` is set to clear the LCP warning for the above-the-fold logo.

## [0.10.0] — 2026-07-13 — Mobile-friendly public pages

### Added

- **Phone layout (< 640px) for the public pages** (ladder, board, pod-maker) — one media-query
  block in `globals.css`, CSS classes only (no JS width checks); desktop rendering unchanged.
  - **Ladder** collapses to the ordering-relevant columns per scope: # · Player · Trophies ·
    Pts · Evts · Best in season/cup/all-time, # · Player · Pts · W–L–D in event/pod. W–L–D,
    Win %, Avg and the expand arrow are hidden; rows are display-only on phones (no
    tap-to-expand). Sort headers stay tappable; the Trophies header becomes 🏆; inactive sort
    glyphs and the showing/total counters are hidden.
  - **Masthead** condenses: 44px logo, smaller title, nav + mana roundel (scaled to 65%) wrap
    to a second row.
  - **Scope bar** becomes a horizontally scrollable tab strip; its dropdowns are clamped to
    the viewport so they can't overflow the right edge.
  - **Season hero** stacks to one column with a 2×2 stats strip; **podium is hidden**;
    qualified cards already collapsed naturally.
  - **Awards** icons shrink (20 → 15px) on phones.
  - Board and pod-maker inherit the 16px mobile gutters (their panels already stacked).
- `lib/leaderboardGrid.ts` — leaderboard column templates (desktop + mobile) extracted from
  `Leaderboard.tsx` into a unit-tested helper; the desktop template is byte-identical to the
  previous inline builder.

## [0.9.1] — 2026-07-10 — Audit quick wins

### Fixed

- **Vitest suite now runs in CI** — the frontend CI workflow gained a `test` job (`npm test`), so the
  `pods` / `boardGenerate` / `awardsLayout` / `trophyLine` / `docsRegistry` suites can no longer break silently.
- **Unified React Query keys** so admin edits invalidate the public caches: cups use `["yearly-cups"]`
  everywhere (was `["yearlyCups"]` in the admin sections) and players use `["players"]` everywhere (the
  player picker/section used `["admin","players"]`, so a rename didn't refresh the leaderboard).

### Removed

- Dead `src/lib/mockData.ts` (nothing imported it).

### Docs

- Corrected the README architecture map (`ScopeBar` replaces the removed `NavSidebar`; dropped `mockData`;
  added the admin portal, board/pod clients and components) and fixed the backend run command
  (`uvicorn mm_ladder.app:app`).

## [0.9.0] — 2026-06-20 — Frontend rework + banner

### Added

- **Admin Docs** — a new **📚 Docs** section in the admin portal with task-oriented how-tos
  (run a Monday night, fix participants/results, merge vs. rename players, set champions /
  POTY / cup winners & qualified players, start a season + link a cup, pod-maker & sign-up
  board, read the audit log). Content is authored as plain markdown in `public/docs/*.md`,
  fetched at runtime and rendered with `react-markdown` + `remark-gfm`; a Vitest guard test
  keeps the registry and files in sync.
- **Mana pentagon roundel** — the theme picker is now the five official **Mana font** pips
  arranged as the canonical WUBRG wheel (W top, U/B right, R/G left); the active pip glows gold.
- **Event-scope trophy line** — in a single tournament's view, sorted by points, a centred
  `🏆 3-0` divider marks the cut below the last player on 9 points.
- **Points-by-event hover** — hovering a point on the per-event sparkline shows that event's
  total, so totals are readable even when per-point labels are hidden (many events).

### Changed

- **Merged scope selector** — the duplicated header breadcrumb is gone; the scope bar is now
  the single, subtler selector (click a level to navigate, ▾ to change it, ✕ to remove it).
- **Bigger banner** — the logo is ~2× larger and the ladder is titled **"Magic Mates Draft
  Ladder"**; the masthead (logo + title + nav) is now a shared `<Masthead>` component used by
  the ladder, board and pod-maker.
- **Podium awards** moved below the player's name and wrap to the card width, matching the
  qualified-player cards.
- **Qualified cards** are equal height regardless of award count (stats pinned to the card
  bottom), and **ladder name + awards wrap** gracefully as the window narrows.
- **Event scope decluttered** — single-event rows no longer expand and drop the winner
  highlight (a single event has no per-event series).
- **Admin participants** are sortable by player name or points (view-only — never changes the
  saved order).
- **Admin → "← Ladder"** link added to the admin sidebar.

## [0.8.0] — 2026-06-19 — Pod-registration board

### Added

- **Pod-registration board (`/board`)** — a shared, always-on, public sign-up board the store can post to
  Discord each week. Players claim themselves from the roster (active live-season players first, then the
  rest, with live search) or add themselves as a free-text **extra**; the organiser marks who's **present**
  (per-player or **Mark all present**); anyone can then **Generate** pods (same client-side `lib/pods.ts`
  seeding as the pod-maker — Random / Average / Best / Total, extras seeded last) and set the **Wizards pod
  code** on each pod card (with **Copy**). The board polls every ~4s so sign-ups and pods appear live across
  devices, shows a collapsible **activity feed**, warns when sign-ups changed since the last generate, and
  has a confirm-guarded **Clear board**. Nothing here touches the official tournament / standings data.
- **Up to two formats** — add a **second format** beside the active season: either pick one of the existing
  seasons (seeded from its standings) or choose **"Other…"** and type a name (seeded Random). Once a second
  format exists the signed-up list **splits into per-format sections** (each with its own present count,
  **Mark all present**, and pod-size preview), every sign-up gets **▲/▼ arrows** to move between formats,
  and **Generate** runs the pod algorithm **within each format** — pods are labelled **"{format} pod N"**
  and grouped by format. Removing the second format folds its players back into the first. With one format
  the board is unchanged.
- **Header navigation** — a new **Board** link sits beside **Pod** (the existing `/pods` quick tool is
  unchanged and still linked).

### Changed

- **Refactor for reuse** — `fmtMetric` moved into `lib/pods.ts` (with Vitest coverage) and the seeding
  selector extracted to a shared `SeedingSelector` component, both now used by `/pods` and `/board`.

### Developer

- New pure helper `lib/boardGenerate.ts` (`buildGenerateGroups`) with Vitest coverage for the per-format
  seeding / payload logic.

## [0.7.0] — 2026-06-14 — Pod-maker

### Added

- **Pod-maker (`/pods`)** — an organiser tool that splits a chosen set of players into draft pods
  of 6–11 (8 ideal, even sizes favoured). Pick players from the roster (active live-season players
  first, then the rest, both alphabetical, with live search), add ad-hoc **Extras** as editable
  rows, choose a **seeding method** (Random / Average / Best / Total), and **Generate** to slice the
  seeded list into pods. Strongest players seed into pod 1; Extras always land in the last pod.
  Results render inline as per-pod cards with **Copy** / **Copy all** plain-text export. Purely
  client-side — nothing is persisted. A live pod-size preview (e.g. `19 → 6 · 6 · 7`) updates as you
  select.
- **Pod-split algorithm** (`lib/pods.ts`) — ported from the LimitedSpoiler `calculatePodStructure`
  (balanced fill-of-8 with steal-2 rebalancing), with a Vitest suite covering the known sizing table
  and the seeding/sort rules.
- **Header navigation** — a shared `HeaderNav` cluster (Ladder / Pod / Admin links beside the mana
  switch) now appears on the leaderboard and the pod-maker headers.

### Developer

- Added **Vitest** and a `test` script (`npm test`) for fast pure-logic unit tests.

## [0.6.0] — 2026-06-14 — Admin portal, champion awards & cup view

### Added

- **Admin portal (`/admin`)** — password-gated dashboard (Cups / Seasons / Tournaments / Players)
  to create, edit, and delete every scope; edit participant W/L/D (points stays DB-computed);
  assign season champion / Player of the Year / cup winner and cup qualification; edit player names
  and aliases; reassign or **merge** duplicate players; and delete duplicate tournaments. Typed-word
  confirmation on every destructive action, Save/Reset dirty-form editors, and a searchable
  `PlayerPicker`. Authenticates with a shared `ADMIN_TOKEN` sent as the `X-Admin-Token` header.
- **Champion award icons** — `AwardsCluster` renders each player's awards beside their name: a
  mythic (amber/red) set symbol for a season championship, a foil trophy for Player of the Year, and
  the foil MM logo for a cup win — with count badges, hover tooltips, and wrapping.
  Award data is derived client-side from cups + seasons (`lib/awards.ts`), so badges appear on the
  season, cup, and all-time scopes.
- **Qualified-for-cup checkmark** — on the season scope, a gold checkmark appears after the name
  (before any awards) for players in that season's cup's qualified list, with a tooltip
  "Qualified for MM Cup &lt;year&gt;".
- **Cup view qualified-player cards** — on the cup scope the podium is replaced by `QualifiedCards`
  (the players an admin marked qualified, each with their awards); hidden entirely when no
  qualifiers are set. The hero leader card becomes the cup's **Player of the Year**.
- **Admin History tab** — an append-only audit log of every admin change, with entity/action
  filters, expandable `field | old | new` diffs, and pagination.

### Changed

- **Header logo** now uses the transparent `mm-logo-svg.svg` silhouette (crisp on the parchment
  chip); the cup **and all-time** heroes show a faint MM-logo watermark behind the title.
- **Award icons** — Player of the Year is now a foil **trophy** (was a star); the cup-winner foil
  **MM logo** renders reliably (the logo SVG gained explicit dimensions for CSS masking).
- **Admin child lists** — "Seasons in this cup" and "Tournaments in this season" are now clickable
  and jump to that child's editor (in-app navigation via a small admin nav context).
- **Admin season selector** lists each season as `SET — Name` over its `start – end` date range.

## [0.5.1] — 2026-06-08

### Fixed

- **All-time and cup attendance grid** — `AttendanceGrid` now filters to only the events a player attended when shown at all-time or cup scope (`onlyAttended`), instead of showing the last 18 chronological events including ones the player missed.

## [0.5.0] — 2026-06-07 — Qualifying Types, Veteran Badges & Polish

### Added

- **Veteran laurel wreath** — `VeteranLaurel` in `bits.tsx` renders a Byzantine purple/gold leaf ring around `PlayerAvatar` when `is_veteran` is true (>52 all-time events played). Wired through `Leaderboard`, `Podium`, and `SeasonHero`.
- **`qualifying_type`** (`"POINTS" | "BEST"`) on `Season` — drives the season's default sort and qualification ranking. Displayed in the cup-qualification line and as a "Best = total of your top N event scores" note in `SeasonHero` whenever the Best column is shown.
- **Sparkline value labels** — `Sparkline` now accepts `showLabels`; `ExpandedDetail` shows per-event point labels above the line when a player has fewer than 15 events.
- **Local Keyrune assets** — MTG set-symbol font/CSS copied to `public/fonts` / `public/css` (replacing the CDN link in `layout.tsx`); README documents how to update them.

### Changed

- **Cup standings** now always sort by trophies (tiebreak: points, then win rate); **season standings** sort by `qualifying_type` (`POINTS` → points, `BEST` → comp-avg total), both tiebreaking on trophies then win rate. All-time standings remain points-only.
- **"Best" / Comp Avg column** now displays the *total* of a player's top-N event scores (`comp_avg * comp_avg_n`, rounded) instead of the average, across the table, podium, and leader card.
- **Podium** bottom strip shows Best-or-Points / Win % / Trophies.
- **Cup qualifier separator** repositioned to sit below the player row (and its expanded detail) instead of above it.
- **`SeasonHero`** — replaced the cup-progress bar with a single qualification summary line; uppercased the set code in the subtitle; muted the keyrune watermark (8% → 5% opacity); added clickable cup-season set-icon chips for navigating between a cup's seasons.
- Reverted the per-event sub-label back to the simple `"N events"` form.
- Increased leaderboard table header padding for breathing room; header cells no longer wrap.

## [0.4.0] — 2026-05-31 — Frontend: Leaderboard UX Improvements

### Added

- **`ScopeBar`** (`ScopeBar.tsx`) — horizontal cascading chip dropdown scope selector replacing the left sidebar. Layout: `All-time › [Cup ▾ ×] › [Season ▾ ×] › [MMM #N ▾ ×]`. Chips open a dropdown (outside-click or Escape to close), `×` dismisses back to parent scope. Full-width, horizontal scroll on overflow.
- **Trophies column** — visible at all-time, cup, and season scope. Shows count of tournaments where a player scored 9 points; zero displayed as `—`. For season scope, backend-computed; for other scopes, client-side from fetched participants.
- **Comp Avg column** — visible at season scope only. Shows average of a player's top `comp_avg_n` scores to 1 decimal place (`—` if none). Column header tooltip shows the formula. Sortable.
- **`fetchSeasonStandings(seasonId)`** — new API function calling `GET /seasons/{id}/standings`.
- **`ApiSeasonStanding`** interface in `api.ts` mirroring the backend response.
- **`comp_avg_n` subtitle** in `SeasonHero` — shows *"Comp Avg = avg of your best N events"* at season scope.

### Changed

- **`LeaderboardPage`** — `NavSidebar` and mobile drawer/top bar removed. `ScopeBar` added below the sticky header. Season scope now fetches standings from `GET /seasons/{id}/standings` instead of aggregating client-side. Participant fetching skipped at season scope.
- **`SeasonHero`** — cup-qualifying progress bar now uses `season.event_count` instead of the hardcoded `~12`.
- **`Season` type** — added `event_count: number` and `comp_avg_n: number` fields.
- **`StandingEntry` type** — added optional `comp_avg?: number | null` and `comp_avg_n?: number` for season scope data.
- **`ApiSeason`** — added `event_count` and `comp_avg_n` fields.

### Removed

- **`NavSidebar.tsx`** — replaced by `ScopeBar`.
- Duplicate `<ManaSwitcher size="sm" />` from the (now-removed) mobile top bar.

## [0.3.0] — 2026-05-30 — Frontend: Live API Data

### Added

- **TanStack Query** (`@tanstack/react-query` + devtools) — data fetching, caching, and cache-inspection devtools (floating button, bottom-right).
- **`api.ts`** — typed fetch functions for all backend endpoints: `fetchYearlyCups`, `fetchSeasons`, `fetchTournaments`, `fetchPlayers`, `fetchTournamentParticipants`.
- **`QueryProvider`** (`src/providers/QueryProvider.tsx`) — wraps the app with `QueryClientProvider`; 1-minute stale time, no window-focus refetch.

### Changed

- **`LeaderboardPage`** — all mock data replaced with live API calls. Navigation data (cups, seasons, tournaments) fetched on mount. Participants fetched in parallel for every tournament in the current scope; standings aggregated client-side from real data. Current season auto-detected from `starts_on`/`ends_on` date ranges (reactive derivation, no `useEffect` setState).
- **`ManaThemeContext`** — fixed SSR hydration mismatch: initialise with default theme, read `localStorage` after mount.
- **`Season.yearly_cup_id`** type widened to `number | null` to match the backend schema.
- **`layout.tsx`** — wrapped with `QueryProvider`.
- **README** — added curl smoke-test commands, DevTools verification steps, correct uvicorn command (`mm_ladder.app:app`).

## [0.2.0] — 2026-05-03 — Frontend: Design System Implementation

### Added (frontend)

- **Hierarchical scope navigation** in the sidebar: All-time → Yearly Cup → Season → Event (one per Monday) → Pod. Each level scopes the leaderboard independently.
- **Keyrune MTG set symbols** — CDN stylesheet loaded globally; each season shows its set symbol icon (BLB, DSK, STX, EOE, LCI).
- **Magic Mates logo** in the sidebar brand block.
- **SeasonHero** component: title card with set-symbol watermark, Live badge, and cup progress bar for qualifying seasons; adjacent leader card showing name, points, and a per-event sparkline.
- **StatsStrip**: four summary stat blocks (events held, active players, matches played, avg attendance).
- **Podium** component: top-3 cards in gold/silver/bronze sheen, with W–L–D records and win rates.
- **Scope breadcrumb** in the sticky header — clickable chain showing current drill-down path.
- **Inter** Google Font replacing Open Sans as the primary body font.
- **`eyebrow`, `pulse-soft`, `set-placard`** CSS utility classes added to `globals.css`.
- **`bits.tsx`**: shared utility components — `PlayerAvatar` (gold/silver/bronze medal treatment), `RankDelta` (▲▼), `StreakChips` (W/L/D chips), `Sparkline` (SVG line chart), `PointsByEventChart`.
- **`types.ts`**: full TypeScript type definitions — `Scope`, `YearlyCup`, `Season`, `MMLEvent`, `Pod`, `StandingEntry`, `SeasonStats`.
- **`mockData.ts`**: typed mock dataset — 30 players, 5 seasons across 2 yearly cups, 6 events with full standings, cup and all-time aggregates.

### Changed (frontend)

- **Leaderboard** (`Leaderboard.tsx`) fully rewritten: rank-delta column, streak chips, per-event sparkline, avg pts column, expandable rows (points-by-event bar chart, attendance grid, round breakdown), cup-qualifier dashed divider, comfy/compact density support.
- **NavSidebar** (`NavSidebar.tsx`) fully rewritten: hierarchical scope tree replaces flat season dropdown + tournament list.
- **LeaderboardPage** (`LeaderboardPage.tsx`) rewritten around a `scope: Scope` state; wires all new components; mobile drawer preserved.
- `layout.tsx`: Inter font added, Keyrune CDN `<link>` injected.
- `frontend/package.json`: bumped to `0.2.0`.


## [0.1.0] - 2026-05-03

### Added

- Next.js 16 App Router scaffold (TypeScript, Tailwind v4, ESLint, React Compiler)
- Mana theme system: 5 CSS variable palettes (W/U/B/R/G) swapped via `[data-mana]` on `<html>`, persisted in `localStorage` under `mm-ladder:mana-theme`
- `ManaThemeContext` — React Context providing `theme` / `setTheme`, SSR-safe hydration (default `U` on server, corrected on client mount)
- `ManaSwitcher` — 5-button mana symbol radio group wired to `ManaThemeContext`
- `NavSidebar` — season selector + tournament list with loading skeleton and mobile close button
- `Leaderboard` — sortable ranked table with gold/silver/bronze medal treatment, search, and collapsed mobile layout
- `LeaderboardPage` — top-level page composing all components; `useLeaderboardData` stub returns empty arrays pending TanStack Query wiring (Step 5)
- Tailwind v4 design tokens in `src/app/globals.css` via `@theme`: ink/primary (runtime-themed via CSS vars), accent/silver/bronze/win/loss/draw (static), sheen gradients via `@utility`, custom shadows and border radius
- `src/styles/themes.css` — CSS variable palettes for all 5 mana themes + body background gradient and grain overlay
- Google Fonts: Cinzel (display) and Open Sans (body) via `next/font/google`
