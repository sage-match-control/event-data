# `config/events.json`

This is the live event/day/facility registry for `sage-tools-api`'s sync
feature, which `src/registry/SyncConfigStore.mjs` fetches and caches. It replaced
the old hardcoded `EVENTS` const in that repo's sync code — editing this file (and committing it, on `main`)
is now how you add an event, add a day, or fix a wrong sheet ID. **No
redeploy of `sage-tools-api` is needed** for a change here to take effect;
every running instance re-checks this file roughly once a minute (see
`SYNC_CONFIG_TTL_MS` in that repo's `.env.example`).

For the day-to-day instantiation checklist (choosing a template, filling in
tokens, etc.), see `_templates/CLAUDE.md` in `sage-match-control.github.io`.
This file documents the schema itself.

## Shape

```json
{
  "version": 1,
  "defaults": {
    "matchesSheetName": "CSV",
    "standingsSheetName": "STANDINGSCSV"
  },
  "events": {
    "<event-key>": {
      "type": "dual-meet",
      "archived": false,
      "title": "PNF × BUP Dual Meet",
      "attendance": "desks",
      "scoreEntry": "links",
      "days": {
        "<day-key>": {
          "label": "Day 1 · Aug 15",
          "date": "2026-08-15",
          "isLive": "auto",
          "facilities": [
            { "name": "Main", "sheetId": "1hbjqbH3H1..." }
          ]
        }
      },
      "display": {
        "divisions": { "LI": "Low Intermediate" },
        "events": { "MD": "Men's Doubles" },
        "clubs": { "PNF": "Pickle & Friends Community" }
      }
    }
  }
}
```

- `version` — must be `1`. `sage-tools-api` checks this and refuses the file
  (falling back to its last-known-good copy) if it doesn't match, rather than
  silently mis-parsing a future shape change.
- `livePush` — optional boolean, the operator's switch for live push (see
  `sage-tools-api`'s live push). `false` makes every sync, and Live/Hide,
  publish to GitHub alone; absent or `true` leaves live push to Cloud Run's
  environment (`LIVE_PUSH_URL`). Normally written by Control Center's
  **Sync method** switch rather than by hand, and takes effect within
  `SYNC_CONFIG_TTL_MS`. A value that isn't a boolean makes the whole file
  invalid.
- `defaults` — optional. Anything it omits falls back to an in-code default
  in `sage-tools-api` (the values shown above are those defaults). Only set
  this if most days need the same non-default tab names.
- `events.<event-key>` — one entry per event. The key must match this
  event's folder name under `events/` in `sage-match-control.github.io` **and**
  its folder name in this repo (`<event-key>/data/...`).
  - `type` — `"dual-meet"`, `"standard"` or `"team"`. Read by every page built on
    the site engine (Control Center, the Tournament Hub, the schedule board, the
    scorer page and the desk page). Picks both the standings layout and how team
    codes split (`<CLUB>_<DIV><EVT>_<REST>` vs `<DIV><EVT>_<REST>`). Not validated
    here (Control Center and the Hub show their own visible error for a
    missing/unrecognized value rather than guessing) — see
    `sage-docs/docs/specs/.../match-control-console-spec.md`. `sage-tools-api`
    reads it too: a `"team"` day publishes its roster tab (`rosterSheetName`,
    below), and attendance takes a team event's roster from `Teams` and every
    other type's from `STANDINGSCSV`.
  - A `"team"` event takes its team names from `STANDINGSCSV` and needs no
    `display` block.
  - `attendance` — optional, `"console"` or `"desks"`. Turns on staff attendance for the event:
    `"console"` lets operators mark people in Control Center, `"desks"` also
    allows desk links (a day needs a `date` for that). Anything else fails
    validation in `sage-tools-api`. Absent means no attendance.
  - `scoreEntry` — optional, `"console"` or `"links"`. Turns on entering a match's
    score from Control Center and the API: `"console"` lets signed-in operators
    do it in Match Finder, `"links"` also allows scorer links. A scorer link is for
    one day and lasts 24 hours from when it is issued; none can be issued from 06:00
    Manila the morning after the day's `date` (a day without a `date` is never
    over). Absent
    means off; anything else fails validation in `sage-tools-api`. Mission
    Control's **Scorer links** switch moves an event between `"links"` and
    `"console"` by editing this value; it never turns score entry on or off, so
    adding the setting is a commit here. Every facility workbook of the event
    must be shared with the API's service account as **Editor**, or saving a
    score fails with a message naming the account.
  - `archived` — optional. `true` hides the event from the console's event
    picker entirely, and `sage-tools-api` treats its score entry as off (a score
    save, a scorer link and the Accepting / Stopped switch are refused). Omit or
    set `false` for a live event.
    **An event stays in this file for as long as any page built on the site
    engine shows it** (its Tournament Hub, schedule board, scorer page or
    desk page, which read it too): removing a finished event's entry blanks
    those pages. `archived` is how to hide a finished event from the console.
  - `pagesArchived` — optional, console-only. `true` says the event's pages are
    in the site's `events/archives/<event-key>/` rather than `events/<event-key>/`,
    and Control Center's links and scorer-page check follow it. The event stays
    in the picker; that is `archived`'s job.
  - `title` — optional. Shown as the console's masthead label once this event
    is selected.
  - `display` — optional: `{ divisions, events, clubs }`, each a plain
    `code → label` map (e.g. `"LI": "Low Intermediate"`). Control Center and the
    event pages' Tournament Hubs read it. Without it they still work, showing
    raw codes. Order comes from each map's own key order. `clubs` has no logo
    field — a dual meet's logos are in its Hub page's `CLUB_LOGOS`.
    A **team** event adds `pairs` (team events only): the label of each
    pair in a matchup, `{ "<pair number>": { "full", "short" } }`, e.g.
    `"1": { "full": "Men's Doubles", "short": "MD" }`. The key is the pair
    number in a team code (the `3` of `A_3`); both labels are non-empty
    strings. A type that repeats is numbered ("XD 1", "XD 2"). Without `pairs`
    the labels are MD, WD, XD 1 and XD 2; a malformed `pairs` falls back to
    those too, with a console warning on the page. The Hub, board, scorer
    page and Control Center read it; `sage-tools-api` does not.
    A team event may also add `teamColors`: each team's colour,
    `{ "<team code>": "<hex colour>" }`, keyed by the group-stage team code
    (`"Red": "#D55E00"`). Only `#RGB` and `#RRGGBB` values are used; any
    other value is dropped with a console warning on the page. Each coloured
    team gets a mark, its colour on a shape of its own, before its name
    wherever the name appears (a playoff side once its team is typed into the
    slot), and its cards shade between the two teams' colours. The shapes
    follow the map's order (circle, square, triangle, diamond, star, hexagon,
    plus, upside-down triangle), so **reordering the keys changes the shapes**.
    The Hub, board and Control Center read it; `sage-tools-api` does not.
    A team event may also add `teamLogos`: each team's logo (an inter-club
    event's club logo), `{ "<team code>": "<image path>" }`, keyed by the
    group-stage team code (`"A1": "assets/teams/A1.png"`). A path is relative
    to the event's own folder (`events/<key>/`, or `events/archives/<key>/`
    once `pagesArchived` is set, so archiving needs no edit here), or starts
    with `/` for one from the site's root. Only letters, digits, `.`, `_`, `-`
    and `/`, ending `.png`, `.webp`, `.jpg`, `.jpeg` or `.svg`, are used; any
    other value is dropped with a console warning on the page. A team with a
    logo shows it where its mark would sit, before its name (a playoff side
    once its team is typed in), on the Hub, its walls, the board and Control
    Center; a team in both maps shows its logo, and its colour still tints
    its cards. `sage-tools-api` does not read it.
    A team event may also add `seedLabels`: the placeholder each playoff
    side shows until its team is typed in, `{ "<playoff side>": "<label>" }`
    (`"Br-1": "Rank 3"` reads "Rank 3 · TBD"). A side the map lacks reads
    "Seed <n> · TBD". The Hub, board and scorer page read it.
    A **standard** event may add `playoffSeats`: the label a playoff seat shows in
    the bracket chart while it is empty and the round robin is to fill it,
    `{ "<category code or shape key>": { "<slot>": "<label>" } }`. The outer key
    is a category code (`"HIMD"`, or `"MD"` in an event with no divisions) or a
    shape key `<brackets>x<advance>` (`"3x2"`: three round robin brackets, the
    top two of each advancing), which labels every category of that shape; a
    category's own entry wins over its shape's, seat by seat. The slot is the
    seat's code without its category (`SF_1`, `QF_4`, `R16_5`) and the label a
    non-empty string (`"Bracket winner"`, `"Best runner-up"`). The site shows the
    label as written and never works out who qualifies. A seat a match fills
    reads "Winner of QF-2" instead, and a seat with no label reads "Qualifier".
    A workbook made by the Standard Tournament Generator 1.4.0 (or given
    **SAGE → Add bracket links**) labels its seats itself, in `STANDINGSCSV`'s
    `seat` column, and that label wins over this one, so most events need no
    `playoffSeats`: it is the fallback for a workbook without the column.
    Anything malformed is dropped with a console warning on the page. No event
    needs it. Control Center and the Hub read it; `sage-tools-api` does not.
- `events.<event-key>.scoring` — optional: the game's own rule, for the score
  dialog's warnings in Control Center and the scorer page.
  `{ "to": 11, "winBy": 1, "podiumWinBy": 2 }`: `to` is the points a game is
  played to (default 11); `winBy` is `1` (the game ends when a side reaches
  `to`) or `2` (from `to - 1` all, play goes on until a side leads by 2, with
  no cap); `podiumWinBy` is the same for the final and the bronze match
  (default: `winBy`). Without it the dialog warns as for a game to 11, win by
  2. Anything malformed is ignored with a console warning on the page. The
  warnings never stop a save. `sage-tools-api` does not read it.
- `events.<event-key>.headToHeadQuotient` — optional, for a team event with
  `teamScoring: "games"`: `false` sends two teams level on wins and at 1–1
  head-to-head straight to **Tied**, skipping the head-to-head quotient. Any other
  value, or none, keeps the quotient. The Hub and Control Center read it;
  `sage-tools-api` does not.
- `events.<event-key>.pointMeasure` — optional, team events only:
  `"differential"` (points for minus points against) or `"quotient"` (points for
  ÷ points against, the default). It picks which of the two the public pages
  show beside PF and PA, and which a ranking uses where it compares points;
  Control Center shows both. Without it an event keeps the quotient. The
  Pampanga Inter-Club sets `"differential"`
  (`sage-docs/docs/specs/.../pampanga-interclub-year-end-2026-spec.md` §5.4).
  `sage-tools-api` does not read it.
- `events.<event-key>.teamRanking` — optional, team events only: `"inter-club"`
  ranks each bracket by the Pampanga Inter-Club's rules (the same spec §2):
  matchups won; two teams level by their head-to-head matchup, or, while they
  have not met, by matches won and then the point measure (`pointMeasure`) over
  the whole bracket; three or more by matches won and then the point measure over
  the whole bracket, two left level going to the two-team rules and three still
  level reading **Tied**. A bracket of the division `Select` (`STANDINGSCSV`'s
  `division`) ranks by matches won first: two level by head-to-head (the point
  measure while they have not met), three or more by matchups won and then the
  point measure. A bracket of the division `Prime` ranks by matchups won; two
  level by head-to-head if they met, then match points (3 for a win with the
  opponent winning no match, 2 for any other win, 1 for a loss with a match won,
  0 otherwise), then the point measure; three or more by head-to-head among them
  if every one met every other, then match points, then the point measure, three
  still level being the organiser's call. Prime's PF and PA leave out its XD
  decider. A team typed into a playoff slot takes that slot's place on every
  public table. It also turns on the Hub's Standings tabs and team summary card, and
  Control Center's two-column Live Matches and its **Wall screens**, **Schedule
  wall**, **Standings TV** and **Bracket progress** cards.
  Such an event decides a matchup on matches won, as `teamScoring: "games"`
  does, unless it sets `teamScoring` itself. Anything else is ignored with a
  console warning on the page. The Hub and Control Center read it;
  `sage-tools-api` does not.
- `events.<event-key>.round2` — optional, team events only: a second round
  robin fed by the first round's bracket winners. Keyed by the Round 2 bracket's
  number, each value the Round 1 brackets whose winners play in it:
  `{ "1": ["A", "B", "C"], "2": ["D", "E", "F", "G"] }`. A match whose side is a
  Round 2 slot (`RR2-A`, or `RR2-A3` once a team is typed in) belongs to the
  Round 2 bracket that lists its slot's letter (or its typed team's Round 1
  bracket). The schedule board colours it by that bracket (`R2-<n>` in its
  `CAT_META`). Anything malformed is ignored with a console warning on the page.
  `sage-tools-api` does not read it.
- `events.<event-key>.divisions` — optional, team events only: a colour per
  division, `{ "<division>": "<hex colour>" }`, keyed by the `division` column
  of `STANDINGSCSV` (`"Select": "#3E5C76"`). A match of a listed division
  carries a stripe of that colour down its left edge and a chip with the
  division's name on the schedule board, on screen and in print; a division the
  map lacks gets neither. A placeholder side takes its division from its slot
  (a slot naming a bracket, `QF-1A`, takes that bracket's teams' division; a
  slot starting with a division's initial, `SF-S1`, takes that division; on a
  day with one division, every side has it). Only `#RGB` and `#RRGGBB` values
  are used. Not to be confused with `display.divisions`, a standard event's
  division labels. `sage-tools-api` does not read it.
- `events.<event-key>.teamScoring` — optional, team events only: `"points"`
  (the default) or `"games"`. `"points"` decides a matchup on total points and
  ranks a bracket on points scored. `"games"` decides a matchup on matches won,
  then total points, and ranks a bracket on matches won, then, for two teams
  level, head-to-head wins and the head-to-head quotient, and for three or
  more, the overall quotient (two still level going to the two-team rules); a
  tie left after that reads **Tied** once the round robin is over. Any other value reads as
  `"points"`, with a console warning on the page. The Hub, board and Control
  Center (including its Awards podium) read it; `sage-tools-api` does not.
- `events.<event-key>.lineupReveal` — optional, team events only: `true` makes
  the public pages (the Hub and the schedule board) show a match's lineup only
  once its row in the workbook's `CSV` tab has `lineupShown` `TRUE` (the
  Millennium workbook fills it by formula from a **Show lineup** tick box per
  matchup in its `MatchUps` tab);
  until then it reads as a lineup not set. Control Center always shows every
  lineup, with **Lineup hidden** on a matchup card whose lineup isn't shown yet.
  The lineups are still in the published data, so this controls what the pages
  show, not who can read the data. Absent or anything but `true`, every lineup
  shows as soon as it is in.
- `events.<event-key>.lineupRules` — optional, team events only: the rules a
  lineup is checked against, as warnings in Control Center (never on the public
  pages, and never blocking anything). `pairs` gives each pair number a kind:
  `"mens-high"` (two men, at least one with a level in `advancedLevels`),
  `"mixed"` (a man and a woman), `"womens"` (two women) or `"open"` (no
  restriction). `advancedLevels` lists the roster levels that count as advanced,
  compared case-insensitively; empty, the level isn't checked.
  `captainNotMixed: true` keeps a team's captain, the **first player in its
  roster**, out of the mixed pair. `allowed` lets named players into a kind
  whatever its gender rule says: `{ "Gian": ["womens"] }` lets Gian, a man,
  play Women's (and nothing else changes for him). Whatever the kinds, a player plays once per
  round (matchup), a tiebreaker game not counting, and a full round leaves no rostered player out. Gender and
  level come from the `Teams` tab; a check that needs one the roster doesn't
  have is skipped. Example: `"lineupRules": { "pairs": { "1": "mens-high", "2": "mixed", "3": "womens", "4": "open" }, "advancedLevels": ["HA", "HI"], "captainNotMixed": true }`. Control Center reads it;
  `sage-tools-api` does not.
- `events.<event-key>.days.<day-key>` — one entry per tournament day.
  - `label` — required, shown in error messages and diagnostics.
  - `date` — optional (`YYYY-MM-DD`). Orders the event's days, and lets the
    console default to the current one. The Hub's `"auto"` go-live and the
    facility progress estimate need it, a desk link lasts to the end of it,
    and a scorer link can't be issued after 06:00 Manila the morning after it.
  - `isLive` — optional, one of `true`, `false`, or the literal string
    `"auto"`. Any other value fails validation the same as a structural
    error (whole file rejected, last-known-good config kept serving). Absent
    is treated the same as `"auto"`. This is Control Center's
    go-live override (`PUT /v3/days/{day}/visibility`, legacy
    `POST /sync/:day/live`; an operator's token only, never the sync
    secret): every sync
    stamps the day's current value into its published snapshot alongside
    `label`, and the override endpoint writes here first, then immediately
    republishes that snapshot — so a later real sync can never silently
    revert an operator's override, since it re-reads this file every time.
  - `walls` — optional: what Control Center's Standings TV and Schedule wall cards hold the crowd screens
    on (`PUT /v3/days/{day}/walls`, operator token only), each key optional and `"auto"` when absent:
    `standings` (`auto`, `round1`, `round2`, `playoffs`), `standingsSelect` (`auto`, `groups`, `playoffs`), `standingsPrime` (`auto`, `eliminations`, `playoffs`) and `schedule` (`auto`, or a slot's start time `HHMM` from `0900` to `2359`). Written by those cards, not by hand. The cards' write also republishes the day's snapshot
    with `walls` beside `isLive`, and every sync stamps it in again from here.
  - `facilities` — required array of `{ name, sheetId }`. A facility with an
    empty/missing `sheetId` is treated as "not set up yet" and skipped rather
    than fetched — useful for adding a day's entry before its spreadsheet
    exists.
  - Optionally override `matchesSheetName` and/or `standingsSheetName` for
    just this day, if its spreadsheet's tabs are literally named something
    other than `CSV`/`STANDINGSCSV`. A `"team"` event's day can likewise set
    `rosterSheetName` (default `Teams`), the tab whose roster is published as
    `rosterCsv`; it must be a non-empty string.

    > **There is deliberately no GID equivalent of these fields.** Both
    > `sage-tools-api` fetch paths address tabs by name, never by numeric
    > GID. A GID is assigned per-workbook, so a value correct for one
    > event's spreadsheet can point at a completely different tab in
    > another — this actually happened: `pnf-x-bup-dual-meet`'s workbook was
    > duplicated from the archived `ppa-x-club-2600-dual-meet` sheet and
    > inherited its old tabs' GIDs, so the shared default `standingsGid`
    > (back when that field existed) silently resolved to a leftover tab
    > from the old event instead of the real `STANDINGSCSV` tab — with no
    > error, just wrong data. A tab *name* doesn't carry that risk across
    > workbooks.
- A `"_comment"` string key is allowed anywhere in the tree (on the root
  object, an event, or a day) for notes that would otherwise have no home in
  JSON. It's ignored by validation and by `sage-tools-api`.

## Validation rules

Enforced by `sage-tools-api`'s `SyncConfigStore` on every load. A file that
fails any of these is **rejected wholesale** — the service keeps serving
whatever it last loaded successfully (or its bundled fallback seed, if
nothing has ever loaded successfully) rather than partially applying a
broken commit or crashing:

- `version` must equal the supported version.
- Every event key and every day key must match `^[a-z0-9][a-z0-9-]*$` — this
  is a hard requirement, not a style preference: both keys become path
  segments/filenames in this repo, so an invalid key is refused outright
  rather than sanitized.
- Day keys must be **globally unique across every event** in the file — two
  events can never declare the same day key, since that key is also the
  route (`POST /sync/:day` on Cloud Run) and the two would otherwise race to
  publish into each other's data.
- Each day needs a non-empty `label` and a `facilities` array (it can be
  empty, e.g. before spreadsheets exist for it — but the key must be
  present).
- A day's `isLive`, if present, must be `true`, `false`, or the literal
  string `"auto"` — anything else fails validation the same as a structural
  error.
- A day's `walls`, if present, must be an object with only the keys and values above.
- Facility names must be unique within a day.
- The file needs at least one event, and each event needs at least one day.

If you're unsure whether an edit is valid before committing it, check
Control Center's **Check connection** after your commit, or ask whoever's
driving `sage-tools-api` to check `GET /v3/diagnostics/sync` (with the
`X-Sync-Secret` header) — it reports which config
revision is actually live, including whether the service fell back to its
bundled seed because your commit failed validation.

## Sheet IDs are effectively public

This repo is public (GitHub Pages requires it on a free plan), so this file
publishes the list of every facility spreadsheet's ID. An ID alone opens
nothing: a facility workbook's **General access** is **Restricted**, shared by
name with its staff and with `sage-tools-api`'s service account, which is how
the API reads it. The published match/standings snapshots already contain
everything on the synced tabs. Two things follow:

- Set every registered workbook to Restricted. One left as *Anyone with the
  link* (an older event's) is open to anyone who reads its ID here.
- Don't keep private organizer notes in an extra tab of a workbook that is
  still link-shared — anyone who finds its ID can open the whole spreadsheet,
  not just the CSV/STANDINGSCSV tabs this file names.
