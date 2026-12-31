# Movie List Maintainer — Claude Context

## Project overview

This project maintains a Google Sheets movie list using OMDb data and exposes a
Telegram bot for on-the-go updates. One active entry point:

- **`bot.py`** — Telegram bot; runs as a systemd user service and handles all
  interactive commands including OMDb lookups, rank changes, and watch list management.

`main.py` was deleted after its functions (OMDb bulk-fill, column normalization,
deduplication, title casing, rank renumbering, star sorting) were superseded by
the bot workflow. The Google Apps Script `history_trigger.gs` logs manual rank
edits made directly in the sheet.

## Credentials & secrets

All secrets live in `.env` (git-ignored). Never commit `.env` or `credentials.json`.

| Variable | Purpose |
|---|---|
| `OMDB_API_KEY` | OMDb API key (free tier: 1,000 req/day) |
| `SHEET_NAME` | Exact name of the Google Sheet |
| `TELEGRAM_BOT_TOKEN` | From @BotFather |
| `TMDB_API_KEY` | Optional; v3 key or v4 token. Enables auto-tagging of new movies (also a repo secret for posters) |
| `ALLOWED_USER_ID` | Telegram user ID; bot ignores all other users. **Required** — the bot exits at startup if it is missing/0 (it used to default to 0, which fails closed but silently) |

`credentials.json` is a Google service-account key file. Both files are in `.gitignore`
and should be `chmod 600` (owner read/write only) — verified never committed to git
history (checked via `git log --all --full-history -- .env credentials.json`), but file
permissions on disk aren't a git concern and can drift back to world-readable after a
manual edit, e.g. some editors rewrite the file with default 644 permissions on save.

## Security

- **Auth model**: every `CommandHandler` in `main()` is registered with
  `filters=filters.User(user_id=ALLOWED_USER_ID)`, so only that one Telegram user ID
  can trigger any command — the bot silently ignores everyone else. If you add a new
  command handler, it must include this filter too, or it's reachable by anyone who
  finds the bot on Telegram.
- **httpx logging is silenced to WARNING** (`logging.getLogger("httpx").setLevel(logging.WARNING)`,
  set right after `logging.basicConfig`). Without this, httpx (used internally by
  python-telegram-bot) logs every Telegram API call at INFO level, including the full
  request URL — `https://api.telegram.org/bot<TOKEN>/getUpdates` — which puts the live
  bot token in plaintext in `journalctl --user -u movie-list-bot.service`, readable by
  anyone with journal access. This was caught by directly inspecting the logs during a
  manual QA session; don't reduce this back to INFO without re-adding a token redaction.
- **Google Sheets formula injection**: `/tag`, `/note`, `/newtag`, and `/watched`'s note
  field write raw user text straight into sheet cells with no check for a leading
  `=`/`+`/`-`/`@`. Deliberately left unguarded — the `ALLOWED_USER_ID` filter means the
  only person who can trigger this is the sheet owner themselves, so it's a self-inflicted
  risk at most (an accidental note that Sheets evaluates as a formula on open), not an
  externally exploitable one.
- **`tags.json` is public** (served by GitHub Pages at `radibadical.com/movies/tags.json`,
  fetched directly by `index.html` — see Web UI section). It's always been committed to
  this public repo; it holds no secrets, only tag names and hex colors, so this isn't new
  exposure, just now actually read by the page instead of sitting unused.
- **Public surface recap**: `index.html`, `tags.json`, and the Google Sheet itself
  (shared "Anyone with the link — Viewer") are intentionally public and read-only.
  `.env` and `credentials.json` (write access via the service account) are the only
  things that must never leave this machine.

### Security sweep (2026-11-21)
Full pass over the repo; nothing exploitable found. What was checked and what is still open:
- **Secrets:** `.env` and `credentials.json` are untracked, never in any commit (checked all
  history, including for the OMDb key value), and `chmod 600`. The repo is **public**.
- **Web page XSS:** every sheet/History/`tags.json` value goes through `esc()` (escapes
  `& < > "`; all attributes are double-quoted) before `innerHTML`. Poster URLs must start with
  `https://` and are escaped; tag colors must match `HEX_RE`; there are no dynamic `href`s;
  the only inline handlers are static (`setPage('<constant id>')`, `onerror=this.remove()`).
  `clearTrend()`/`localStorage` trend hiding was removed. Any new interpolation of data into
  HTML must use `esc()` or a helper that does.
- **Bot auth:** all `CommandHandler`s use `filters.User(user_id=ALLOWED_USER_ID)`
  (re-check when adding a command); no `subprocess`/`eval`/`exec`/`pickle`; httpx logging
  stays at WARNING so the token never reaches the journal.
- **Actions:** the poster workflow has only `contents: write` and uses the `OMDB_API_KEY`
  secret. Actions are pinned to major tags (`@v5`, `@v6`), not commit SHAs (low risk).
- **Open / by design:**
  - GitHub **secret scanning, push protection and Dependabot security updates are all
    disabled** on the repo (free for public repos; enable in Settings → Code security).
  - **No branch protection** on `main`; the poster workflow pushes straight to `main`, so
    turning it on would break that unless the workflow is changed.
  - **The whole spreadsheet is publicly readable** ("Anyone with the link"; the ID is in the
    page source), every tab: Watch List, TV, Weekend Queue and History. History now also
    stores **full previous reviews** (`Note Replaced`, see "Previous reviews are kept"), so a
    review you replace or clear is still public in History. To remove one, edit that History
    row by hand.
  - No Content-Security-Policy (GitHub Pages can't set headers; a `<meta>` CSP would need
    `'unsafe-inline'` for the current inline handlers/scripts, so little gain).
  - `requirements.txt` uses `>=` lower bounds, no lockfile.
  - Sheet formula injection via `/note` etc. is accepted (owner-only), see Security above.

### Security sweep (2026-12-31)
- Clean: `.env` values (incl. the new TMDB key) and the service-account key appear nowhere in git
  history or the bot's journal; all 21 `CommandHandler`s are owner-filtered; no `subprocess`/`eval`.
- Fixed: `pip-audit` reported flaws in 8 venv packages (incl. cryptography, urllib3, pip); upgraded,
  now clean. Previous versions: `~/movies-venv-freeze-20261231.txt`.
- Fixed: tag backups and Letterboxd files on disk are now `chmod 600`.
- Still open: GitHub secret scanning, push protection, Dependabot, branch protection (see above).
- The venv was created under the old folder name, so `.venv/bin/pip` has a dead shebang; use
  `.venv/bin/python -m pip`. Audit: install `pip-audit` in a throwaway venv and run it with
  `--path` on `.venv`'s site-packages.

## Google Sheet structure

One spreadsheet, multiple tabs managed by `WORKSHEET_NAMES` in `bot.py`.

**Main list tabs** (columns: Rank, Title, Year, Director, Country, Genre, Tags, IMDB Rating, Metascore, Last Watched, Notes):
- Movies, Weird Movies, Dudeist Movies, Documentaries, Horror/Halloween, TV, Christmas

**Rank column — two zones per sheet:**
- **Numbered ranks (1–200)**: stored inside a Google Sheets Table object. Inserting within this range via `insertDimension` automatically expands the table.
- **Star ratings**: regular rows below the table, separated by a blank row. Format: `★ ★ ★ ★ ✮` (full stars + optional `✮` half-star, space-separated). Valid values: 0 to 5 in half steps; zero is stored as `☆` (blank means unrated).
- Sort order: numbered ranks ascending first, then star ratings descending, then alphabetical within the same star value.
- Blank Rank cells (the separator row) are skipped during insertion scans — handled by `if r and _rank_sort_key(r) >= new_key`.

**Watch list tab** (columns: Watch Order, Title, Year, Director, Country, Genre, Tags, IMDB Rating, Metascore, Date Added, Notes):
- Watch List — unified watch list; Tags column used for per-movie labels
- Date Added: ISO date (YYYY-MM-DD) auto-filled by `/addwatch`

**TV watch list** (same columns as Watch List, no Tags routing):
- TV Watch List

**Weekend Queue tab** (columns: Order, Title, Year, Director, Genre, Date Added) — auto-created
by the first `/queue <title>`; not in WORKSHEET_NAMES. See "Weekend Queue" below.

**History log tab** (columns: Date, Type, Title, Detail):
- History — auto-created on first event; not in WORKSHEET_NAMES
- Type values: "Rank Changed" (from `/rank`, `/watched`, or the Apps Script trigger), "Watched" (from `/watched`), "Trend Reset" (from `/trend reset`), "Note Replaced" (the old review text, from `/note`, `/watched` or the Apps Script trigger; Detail = `<sheet>: <old note>`)

## Telegram bot

```bash
# Start / stop / status
systemctl --user start movie-list-bot.service
systemctl --user stop movie-list-bot.service
systemctl --user restart movie-list-bot.service
systemctl --user status movie-list-bot.service

# Live logs
journalctl --user -u movie-list-bot.service -f
```

Service file: `~/.config/systemd/user/movie-list-bot.service`
Runs: `.venv/bin/python bot.py` from the project directory.
Restart policy: `on-failure` with 10s delay.

**Always restart the bot after editing `bot.py`.**

### Telegram "/" menu button (added 2026-07-13)
`BOT_COMMANDS` (list of `BotCommand(name, description)`) + `_post_init(app)` +
`Application.builder().post_init(_post_init)` populate Telegram's native command
menu (the "/" button in the chat UI) — same pattern used in the meals bot. Previously
unregistered, so the menu was empty even though every command worked fine when typed
manually. **Keep `BOT_COMMANDS` in sync with the `CommandHandler` registrations in
`main()`** — they're verified to match 1:1 as of this writing; a command added to one
without the other means either a menu entry that does nothing, or a working command
that doesn't show up in the menu.

### Bot commands

| Command | Description |
|---|---|
| `/addwatch <title> [| note] [| tag]` | Add to Watch List (fetches OMDb data, records Date Added); use `tv` as tag to route to TV Watch List |
| `/watched <title> [| note [| rank [| tag]]]` | Remove from Watch List and add to Movies sheet; rank accepts same format as /rank; falls back to OMDb if not in watch list; stamps Last Watched |
| `/rank <title> | <rank>` | Set rank in Movies; plain number = numeric rank, `4stars`/`4.5stars` = star rating; falls back to OMDb and adds the movie fresh if not already in Movies |
| `/reorder` | Physically re-sort the Movies sheet by Rank; use after manual edits made directly in Google Sheets, which change history_trigger.gs logs but don't move the row |
| `/tag <title> | <tag>` | Append a tag to a movie's Tags field across all sheets where it appears |
| `/untag <title> | <tag>` | Remove a tag from a movie's Tags field across all sheets where it appears (case-insensitive match) |
| `/cleantags` | On every tab with a Tags column, respell tags to match `tags.json` (unregistered ones to their first spelling seen) and drop repeats in a cell |
| `/newtag <name>` | Register a new tag (persisted to `tags.json` as a `category` tag with a color picked from `TAG_PALETTE`; no type or hex to type, #64) |
| `/note <title> | <note text>` | Add/update Notes field; the previous note is saved to History first |
| `/notehistory <title>` | Show a movie's current note and every earlier version (newest replaced first) |
| `/rankhistory <title>` | Show a movie's current rank and every rank change from History, newest first |
| `/queue [title [| position] | clear]` | Weekend Queue: no args lists it; a title adds it (or moves it to `position` if already queued); `clear` empties it |
| `/unqueue <title>` | Remove a movie from the Weekend Queue |
| `/find <query>` | Search every tab and every column in the spreadsheet (not just Title) |
| `/omdb <title>` | OMDb lookup without touching any sheet |
| `/watchlist [tag]` | Show Watch List, optionally filtered by tag |
| `/random [genre [| tag]]` | Suggest a random movie from the Watch List; optional genre and tag filters |
| `/history [n]` | Show last n rank changes and watched events (default 10, max 50) |
| `/trend list` | Show active rank trends (last year) |
| `/trend reset <title>` | Clear the trend indicator for a movie |
| `/help` | Show help message |

### Tags (Genre/Vibe/Style system)

The **Genre** column (from OMDb) covers high-level genre. The **Tags** column covers
everything else, split into three types:

- **Vibe** — how the movie feels (e.g. Dark, Absurd, Surreal, Satirical). All
  Vibe tags render in one shared color (blue).
- **Style** — how it's made (e.g. Lynchian, atmospheric). All Style tags render in
  one shared color (pink). Empty until tags are added via `/newtag`.
- **Category** — everything that doesn't fit Vibe/Style: Christmas, Dudeist, Guilty
  Pleasure, Overrated, So Bad It's Good, WTF, Weird, Rewatch. Each Category tag has
  its own individual hex color (unlike Vibe/Style, which share one color per type).

There is still only **one Tags column** per sheet (comma-separated, same as before) —
no schema change. The type/color split is a lookup layer on top of the same free-text
field, not a change to how tags are stored per movie.

`tags.json` stores the vocabulary as `{"vibe": [...], "style": [...], "category": {tag:
hexcolor}}`, loaded into `TAGS` at bot startup. `VALID_TAGS` / `VALID_TAGS_LOWER` are
flattened views across all three types, rebuilt by `_rebuild_tag_lookup()` whenever
`/newtag` adds an entry — no restart needed.

`/addwatch` and `/watched` validate the tag against `VALID_TAGS_LOWER` (case-insensitive,
regardless of type) and reject unknown tags with an error listing valid options. `/tag`
canonicalizes to the registered tag's casing via `VALID_TAGS_LOWER.get(tag.lower(), tag)`
(fixes #24 — `weird` no longer creates a duplicate of the registered `Weird` tag) but
still accepts unknown strings as-is; the "already tagged" check on both `/tag` and
`/untag` compares case-insensitively so a differently-cased duplicate is never appended.
An untyped/unknown tag just renders with the default grey badge on the web UI instead of
a Vibe/Style/Category color.

**`index.html` fetches `tags.json` directly** (`fetchTags()`, alongside the Google Sheets
CSV export) and builds `TAG_LOOKUP` — a lowercase-tag-name → `{type, color}` map — at load
time. `renderTags()` reads that map: Vibe/Style tags get the shared `.tag-vibe`/`.tag-style`
CSS class, Category tags get an inline `color-mix(in srgb, <hex> 18%, #0d1117)` background
computed from their `tags.json` color, and anything not in the map falls back to
`.tag-default` (grey). The bot only writes the local `tags.json`, so a tag added with `/newtag` stays grey on the site until
that file is committed and pushed. Once pushed, it shows up
on the web UI on next page load, no `index.html` edit required. (This was a real bug once:
`/newtag Atmospheric | style` didn't show pink until a hardcoded JS set was hand-updated —
that's what led to switching to a live `tags.json` fetch instead of a duplicated map.)

### Auto-tagging new movies
When `/addwatch`, `/watched` or `/rank` adds a movie fetched from OMDb, `_auto_tags(imdbID)` reads
its TMDB keywords and adds the tags in `TMDB_TAG_KEYWORDS`. Keywords were chosen by scoring them
against the existing library (2026-12-31): TMDB's "absurd" keyword was too noisy, and Weird, WTF,
Dark, Dudeist and personal tags are deliberately manual. Failures add no tags and never block the
add. Don't log the exception text: it can contain the API key. `/watched` also carries a Watch
List row's Tags over to Movies (it used to drop them).

### Title matching
Every title comparison in `bot.py` goes through `_norm_title()`: curly quotes/dashes become
plain ones, accents and case are ignored, whitespace collapses. A phone keyboard turns `'`
into `’`, which used to make `/rank Jacob’s Ladder` miss the sheet's `Jacob's Ladder` and add
a duplicate row via the OMDb fallback. Use `_norm_title` for any new title comparison.

### `/find` behaviour
Searches every worksheet in the spreadsheet (including History) via `ss.worksheets()`,
not just `WORKSHEET_NAMES`. Matches any cell in each row, not just the Title column.
Non-standard columns (e.g. History's Date/Type/Detail) are displayed at the bottom of
each result block.

### `/random` behaviour
Draws only from the "Watch List" tab (not TV Watch List or other sheets). Genre argument
is a case-insensitive substring match against the Genre column (e.g. `horror` matches
"Horror, Thriller"). Optional tag filter via pipe: `/random horror | weird`. Tag filter
is canonicalized against `VALID_TAGS_LOWER` (same as `/addwatch`/`/watched`) so casing
in the command doesn't need to match the sheet exactly.

### `/watched` syntax
4-part pipe syntax: `title | note | rank | tag`. Sheet is always Movies — no sheet parameter.
Falls back to OMDb lookup if the title is not found in any Watch List. Tag is validated against `VALID_TAGS` and appended to existing Tags on update, or set on insert.

### `/rank` OMDb fallback (fixes #21)
If the title isn't found in Movies, `cmd_rank` now falls back to `_fetch_omdb_safe`
and inserts it as a brand-new row instead of just replying "not found" — mirrors
`/watched`'s new-movie path field-for-field (Title, Year, Director, Country, Genre,
IMDB Rating, Metascore from OMDb, plus the given Rank), including the same
sort-position scan (`_rank_sort_key`/`_rank_sort_key_with_title` depending on
whether the rank is an integer or a star rating) and `_insert_row_exact` call.
`_renumber_ranks`/`_enforce_200_limit` only run for integer ranks, same guard as
elsewhere. Logged as `"Rank Changed"` with detail `"Movies: (new) → <rank>"`
(vs. `"<old> → <new>"` for an existing movie) so History distinguishes the two.
Tags/Notes are not set by this path — same as `/rank`'s existing behavior for
already-present movies, since `/rank` never touches those fields.

### Weekend Queue (fixes #29)
A small ordered tab for lining movies up for the weekend, kept separate from Watch List's
`Watch Order` (which the user said they don't really use). Columns: `QUEUE_COLUMNS` =
Order, Title, Year, Director, Genre, Date Added. It is a plain tab (not a Sheets Table), so
the whole queue is simply rewritten on every change: `_write_queue(ws, rows)` renumbers
Order 1..n, `batch_clear`s the old range and `update`s from A2 — no `insertDimension` needed.
`_get_queue_ws(ss, create)` lazily creates the tab like History; read-only paths (`/queue`
with no args, `/unqueue`, `/queue clear`, the `/watched` hook) pass `create=False` so they
never create an empty tab.

- `/queue <title>` adds to the end. Details come from the Watch List row if there is one,
  else any other tab, else OMDb (`_fetch_omdb_safe`, which replies with its own error).
  Titles match case-insensitively, and again after canonicalizing, so a variant spelling
  can't be queued twice.
- `/queue <title> | <n>` inserts at position n (clamped to the end). On an already-queued
  title it **moves** it instead — that is the way to prioritize. Without a position, an
  already-queued title just reports its current spot.
- `/queue clear` is reserved; a movie literally titled "clear" can't be queued by that name.
- `/watched` removes the movie from the queue on success (`_remove_from_queue`, errors
  swallowed so it can never break `/watched`) and says so in its reply.
- The web UI doesn't show the queue.

### Previous reviews are kept (fixes #28)
`/note` and a rewatch via `/watched` used to overwrite the Notes cell, losing the old review.
Both now call `_save_old_note(ss, sheet, title, old, new)` first, which appends a
`"Note Replaced"` History row (Detail = `<sheet>: <old note>`). It does nothing if there was
no old note or it is unchanged. It writes with `_append_log(..., strict=True)`, which
re-raises on failure (unlike normal logging, which swallows errors): if the old note can't
be saved, the overwrite is aborted and the user is told, rather than losing the review
silently. `/notehistory <title>` reads them back with the current note. `/history` hides
`Note Replaced` rows (whole old reviews, possibly spoilers) and the web UI ignores the type,
since it only reads Watched, Rank Changed and Trend Reset. `history_trigger.gs` also logs
`Note Replaced` when a Notes cell is edited or cleared by hand in the Movies sheet — it must
be re-pasted into Extensions → Apps Script to take effect. The same review on several tabs
is saved once per `/note` call.

### `/history` filtering
Watch list rank changes (Watch Order updates) are excluded. Only "Rank Changed" events
where the sheet name does not contain `WATCH_LIST_KEYWORD` and the new rank is a plain
integer 1–200 are shown.

### `/addwatch` table insertion
Uses `insert_at = max(2, len(all_values))` to insert within the Google Sheets Table
range rather than one row past the end. Inserting within the table range triggers
`insertDimension`, which auto-expands the table boundary. Writes the row via
`_insert_row_exact` (see below), not gspread's `insert_row()`.

Tag is validated against `VALID_TAGS_LOWER` before the OMDb lookup is made. `tv` is a
special routing keyword (not a tag) that sends the movie to the TV Watch List tab instead
of Watch List; it is detected before tag validation.

**3-part pipe syntax** (`title | note | tag`, added 2026-07-13 — user-requested note
support): `text.split("|", 2)` → title, note, tag, in that position order — matches
`/watched`'s and `/note`'s existing "note right after title" convention. **Breaking
change from the prior 2-part `title | tag` syntax**, chosen deliberately over a
non-breaking `title | tag | note` ordering for cross-command consistency (user's
explicit choice). To add a tag with no note: `/addwatch <title> | | <tag>` (empty
middle segment). Note is written to the "Notes" column same as `_omdb_row`'s other
fields, only when non-empty.

## Key implementation details

### HTML parse mode (critical)

All `reply_text()` calls use `parse_mode="HTML"`. Dynamic content is always wrapped
in `html()`:

```python
def html(text: str) -> str:
    return text.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
```

**Never use Markdown parse mode** — movie titles with special characters
(`*`, `_`, `[`, etc.) will cause "Can't parse entities" errors.

### Exception variable naming

Use `except Exception as err:` throughout `bot.py`. Do NOT use `as e:` — `e` was
previously the name of the escape helper and shadowing it caused silent bugs.

### `html()` function name safety

The escape helper is named `html()` specifically because Python's `except X as e:`
pattern creates a local binding that shadows outer names. `html` cannot be shadowed
this way.

### Rank helpers (bot.py)

```python
VALID_STAR_VALS: frozenset[float] = frozenset(n / 2 for n in range(11))

def _stars_to_str(val: float) -> str:
    # "★ ★ ★ ★ ✮" for 4.5, etc.

def _rank_sort_key(s: str) -> tuple[int, float]:
    # (0, int_rank) for integers, (1, -star_val) for stars, (2, 0.0) otherwise
    # Used where title is not available (e.g. history filtering)

def _rank_sort_key_with_title(rank_val: str, title: str) -> tuple:
    # (0, int_rank, "") for integers; (1, -star_val, title_lower) for stars
    # Used by _reposition_by_rank and /watched insertion to sort alphabetically
    # within the same star group

def _parse_rank_input(s: str) -> tuple[str, str] | None:
    # "4" → ("4", "rank #4"); "4stars" → ("★ ★ ★ ★", "4 stars"); returns None on bad input
```

Input disambiguation: plain number = numeric rank; `Nstars` or `N.5stars` = star rating.

### Row repositioning after rank change

`_reposition_by_rank(ws, row_num, stored_rank, canonical_title) -> bool` (bot.py):
- Called by `/rank` and `/watched` for non-watch-list sheets after updating the rank cell.
- Re-reads all sheet values (capturing the already-updated rank and all other fields).
- Finds the first row (skipping current) whose sort key ≥ new key; deletes current
  row and re-inserts at that position (offset adjusted for the deletion) via
  `_insert_row_exact`.
- Sort key: `(0, int_rank, "")` for integers; `(1, -stars, title_lower)` for star ratings.
- Returns `False` (no-op) if the row is already in the correct position.

### `_insert_row_exact(ws, values, index)` (bot.py)

Inserts a row at an exact position without gspread's `insert_row()`/`insert_rows()`,
which write the values via the Sheets `values.append()` API. `values.append()`
auto-detects a "table" starting at the given cell and appends after its *last* row —
not necessarily the blank row just inserted — which could land data outside a Google
Sheets Table object near its boundary (e.g. bumping rank 200). `_insert_row_exact`
does it in two explicit steps instead: an `insertDimension` request to open a blank
row (this is what triggers Table auto-expansion) followed by an exact-range
`values.update()` write into that row. Used by `_reposition_by_rank`, `/addwatch`,
and the new-movie path of `/watched`.

### `/reorder`

`cmd_reorder` re-sorts the entire Movies sheet in place to fix drift from manual
edits made directly in Google Sheets (see `history_trigger.gs` — it logs the rank
change but never moves the row). Reads all rows, sorts them with
`_reorder_group_key` (integer ranks asc, then the blank separator row(s), then star
ratings desc + alpha — unlike `_rank_sort_key_with_title`, blanks sort between the
two groups instead of after everything), and overwrites `A2:<lastCol><lastRow>` with
the reordered values in a single `ws.update()`. Row count never changes, so this
never touches the Table's row boundaries. Finishes with `_renumber_ranks` to close
any gaps/duplicates left by manual edits.

The whole body after the initial sheet connection is wrapped in `try`/`except`, replying
`"Reorder failed: <err>"` on any failure (fixes #23 — previously an exception raised
after a successful write, e.g. during `_renumber_ranks` or logging, propagated unhandled
and python-telegram-bot swallowed it, so the sheet was correctly reordered but Telegram
showed no confirmation at all).

Bulk writes (`ws.update()`, `_renumber_ranks`'s `update_cells()`) never fire
`history_trigger.gs`'s `onEdit` — that trigger only runs for interactive single-cell
edits made by a human in the Sheets UI, not for gspread/API writes. So before sorting,
`cmd_reorder` snapshots each title's rank; after sorting + renumbering, it re-reads the
sheet and logs a `"Rank Changed"` entry (`"Movies: <old> → <new>"`) for every title whose
rank actually shifted, matching the same Detail format `/rank`/`/watched` use. Without
this, only the movie whose rank was manually retyped got a History entry (from
`onEdit`); every other movie whose rank shifted as a ripple effect of the reorder had no
History entry at all, so the web UI's trend arrows (driven entirely by `"Rank Changed"`
entries — see `fetchHistory()`) never showed for them (fixes #22).

**Star vs. integer insertion direction:** Integer rank moves insert AFTER the target row
(pushing it to a lower rank). Star rating moves insert BEFORE the target row (to maintain
alphabetical order within the same star level). The branch:

```python
if not stored_rank.strip().isdigit() and target_insert > row_num:
    adjusted = target_insert - 1
else:
    adjusted = target_insert
```

### 200-movie limit enforcement

`_enforce_200_limit(ss, ws) -> list[str]` (bot.py):
- Called after `_renumber_ranks` in BOTH the new-movie path and existing-movie path of
  `cmd_watched`, but only when the rank being assigned is an integer.
- Loops (up to 10 iterations) re-reading the sheet each time; if there are >200 integer-
  ranked rows, bumps `int_rows[-1]` (highest integer rank) to `★ ★ ★ ★ ★`, repositions
  it alphabetically in the star section, and logs the change.
- Returns list of bumped title strings (empty if no overflow).
- Bot reply for each overflow: a separate `msg_lines` entry —
  `"List full (200) — <b>{title}</b> moved to ★★★★★."` — not embedded in the update suffix.

### History log

`_append_log(ss, event_type, title, detail)` (bot.py):
- Lazy-creates the "History" tab with `LOG_COLUMNS = ["Date", "Type", "Title", "Detail"]`
  on first call. Silently swallows all errors so logging never breaks a command.
- Called by `/rank` ("Rank Changed") and `/watched` ("Watched" and "Rank Changed").

### Rank renumbering and star sorting (bot.py)

`_renumber_ranks(ws)`: reassigns integer Rank values (1, 2, 3…) sequentially
by current row order. Skips star-rated and blank Rank cells. Batch `update_cells`.

`sort_star_rated_rows` logic is handled inline during `_reposition_by_rank` and
`_enforce_200_limit` — there is no standalone sort function in bot.py.

## Testing and workflow notes

- **Workflow used:** branch off `main` → change → test → PR → squash-merge (the user has said
  PRs may be merged without asking, once tested) → `git checkout main && git pull`. GitHub
  Pages redeploys in ~40s; check with `gh run list --workflow pages-build-deployment` and by
  grepping the live page. **After any `bot.py` change:** `systemctl --user restart
  movie-list-bot.service`. **After any `history_trigger.gs` change:** the user must re-paste
  it into Extensions → Apps Script by hand (the sheet runs the saved copy, not the repo's).
- **Web UI tests:** Playwright for Python is in the user site-packages (`python3`, *not*
  `.venv/bin/python`, and don't use `-I`, which hides it). Serve a copy of the repo with
  `http.server`, load it with desktop (1280px) and phone (390px, `has_touch`, `is_mobile`)
  contexts. Google's sheet export is slow (often 30-120s per page load), so run browser tests
  as background tasks with a log file rather than in the foreground. To add test History rows,
  use `page.route(...)` with `route.fetch()` and append to the real response instead of
  downloading it separately with urllib (that hung and once returned HTTP 400).
- **Overflow check:** compare `document.documentElement.scrollWidth` to `clientWidth`,
  *not* `innerWidth` (it grows with the overflow and hides it). Wait for `.card-poster` on
  phone and `.poster` on desktop; the other layout's elements exist but are hidden.
- **Bot tests:** there is no test suite. Logic was checked with throwaway scripts that fake
  the spreadsheet (`get_spreadsheet`, `WS`/`SS` stand-ins with `get_all_values`,
  `update_cell`, `insert_row`, `update`, `batch_clear`, `row_count`) and fake `Update` objects
  (`reply_text`), then called the `cmd_*` coroutines directly. Never run commands against the
  live sheet to test.
- Don't `pkill -f <script name>` from the same shell command line: it matches itself and
  kills the shell. Kill by PID.

## Dependencies

```
gspread>=6.0.0
google-auth>=2.0.0
requests>=2.31.0
python-dotenv>=1.0.0
python-telegram-bot>=21.0
```

Install: `pip install -r requirements.txt` (inside `.venv`).

## .gitignore

Sensitive files already ignored: `.env`, `credentials.json`, `__pycache__/`,
`*.pyc`, `.venv/`, `*-context.txt`.

## Web UI

**Branch:** `main`
**File:** `index.html` (repo root)
**Live URL:** https://radibadical.com/movies/
**Local path:** `/home/jakedog/ghq/github.com/Radibadical/movies`

A single-file static page deployed via GitHub Pages. No backend — reads directly
from Google Sheets. The repo must be public for GitHub Pages to work on the free plan.

### How it works

Fetches the Movies sheet via the Google Sheets CSV export endpoint:
```
https://docs.google.com/spreadsheets/d/{ID}/export?format=csv&sheet=Movies
```

The `gviz/tq` JSON endpoint was tried first but does not work with Google Sheets
Table objects — it concatenates all cell values into the column label field and
truncates rows. The CSV export has no such issue.

The sheet must be shared as **"Anyone with the link — Viewer"** for the fetch to work.
This exposes the spreadsheet ID in the source but does not expose your email address
(the CSV endpoint returns data only, no owner metadata).

### Updating the page

Edit `index.html` on `main` and push. GitHub Pages redeploys automatically within ~1 minute.

```bash
git add index.html && git commit -m "..." && git push
```

### Page structure

Four tabs rendered from a single data fetch:

| Tab | URL hash | Content |
|---|---|---|
| 1–100 | `#top100` | Integer ranks 1–100 |
| 101–200 | `#top200` | Integer ranks 101–200 |
| ★ Rated | `#starred` | Rows with `★`/`✮` in Rank |
| Recently Watched | `#history` | Last 30 Watched events from History tab |

The hash is written to the URL on tab switch, so links like `/movies/#starred`
deep-link to a specific section. All data is fetched once and filtered client-side.

**Search** runs across all sections regardless of which tab is active. Matches
against every rendered column (`TABLE_COLS`) plus Notes and Tags — Tags isn't a
rendered column but is still searchable (`getFiltered` in index.html), so tag
names like "Weird" surface matching movies even though no Tags column is shown.
Clearing the search returns to the active tab's filtered view.

**Bottom nav** — each tab renders a nav row at the bottom (`buildBottomNav()`) with
buttons for all four sections, so you can switch without scrolling back to the top.

Both a desktop table and mobile card layout are rendered simultaneously;
CSS hides the appropriate one at a 700px breakpoint. No JS resize handling needed.

### Poster thumbnails (issue #26)

`index.html` fetches `movies-extra.json` (`fetchExtra()`) — `{lowercase title: {"poster": https-url}}`
— and shows a small poster beside each title (`posterImg()`, desktop table + mobile cards).
Titles with no entry just render without an image, and star-rated movies never show one, even
if the file still has their poster from when they were numbered. The file is **public**, holds only OMDb
poster URLs, and is generated by `fetch_posters.py` (top-200 integer-ranked Movies rows only;
reads the public CSV export so it needs only `OMDB_API_KEY`; skips titles already present,
`--refresh` re-fetches). Lookup order is title+year, title alone, then OMDb search; a match
with no poster counts as a miss and falls through to the next lookup, because a wrong sheet
year can match a different film with no poster (e.g. Snatch 2000 vs 2001). `.github/workflows/update-posters.yml` runs it daily (and via manual
"Run workflow") and commits `movies-extra.json` to `main` when it changes. Requires the
`OMDB_API_KEY` repo secret (Settings → Secrets and variables → Actions).
Each run also drops stored posters whose image link is dead (OMDb's older `_SX300.jpg`
links rot) and falls back to TMDB (`image.tmdb.org`, stable CDN) when OMDb has no working
poster. The fallback is optional: set the `TMDB_API_KEY` repo secret (a free v3 API key or
v4 read-access token from themoviedb.org account settings); without it, such titles just show
no poster and the log says so.

**Poster sizes and viewing:** desktop thumbnails are 64×96 (`.poster`), phone cards 72×108
(`.card-poster`). Devices that can hover (`@media (hover: hover)` via `matchMedia`) get a
420px floating zoom (`#poster-zoom`) that follows the cursor; touch devices (phones and
tablets using the table) tap a poster to open a lightbox (`#poster-lightbox`): the poster
is capped at 78vw × 68vh so dark backdrop shows around it, with a visible × button
(`.lb-close`) and a "Tap anywhere to close" hint; a tap anywhere or Escape also closes.
`.page-nav` and `.bottom-nav` use `overflow-x: auto` so a narrow phone scrolls the tab row
instead of widening the whole page — that overflow (414px page on a 390px phone) used to
shift fixed overlays off-center and clip the close button. When testing mobile layout,
check `documentElement.scrollWidth` against `clientWidth`, not `innerWidth` (which grows
with the overflow and hides it). The table's title block uses `.cell-title-text` — don't rename it
back to `.title-text`, which the site header already uses with `flex-shrink: 0` and
`text-align: center` (it stopped titles wrapping and made them overprint the Year column).
Main-table notes use `.poster-notes` to indent past the poster; the Recently Watched tab
has no posters and keeps the smaller `.col-notes` indent.

## Letterboxd export (issue #48)

Letterboxd has no public API and its login sits behind a Cloudflare bot check, so headless
browser automation (Playwright) cannot sign in. Do not retry that route. Instead
`export_letterboxd.py` builds CSVs for Letterboxd's official importer (letterboxd.com/import/);
the sheet stays the source of truth and you upload the files by hand.

- Run: `python export_letterboxd.py` (needs `credentials.json`; read-only, never writes the sheet;
  opens the sheet by ID because the read-only scope can't list Drive files by name).
- `letterboxd-import.csv` (columns Title, Year, Directors, Rating, WatchedDate, Review): Movies
  tab rows with an integer rank (all 5) or a star rating (`★ ★ ★ ✮` = 3.5, half stars kept).
  WatchedDate comes from Last Watched (YYYY-MM-DD; unparseable or blank cells are left empty and
  the unparsed ones are listed); Review is the Notes column.
- The Watch List is deliberately not exported (the user doesn't want it on Letterboxd). Note that
  `/import/` marks every film in a file as watched, so a watchlist file must never go there.
- **Incremental uploads (use these after the first full import):** `python export_letterboxd.py
  --changed` compares the sheet with `letterboxd-snapshot.json` and writes only new or changed movies
  to `letterboxd-changed.csv`; it also lists titles removed from the sheet, which an import can't delete. After uploading, run
  `--mark-uploaded` to record the current sheet as uploaded (the snapshot is local and git-ignored;
  `--changed` does not update it, so an upload you skip is not lost). Tested 2026-11-26: re-importing a
  film with no WatchedDate and a new rating (Near Dark 5 to 4.5) updated the rating. Not tested:
  films with a WatchedDate (existing diary entries match by film plus date, so a changed date
  probably adds a new entry) and edits made on Letterboxd itself (they get overwritten).
- The monthly steps are in README.md ("Letterboxd (monthly update)").
- All the CSVs and the snapshot are git-ignored (they hold full reviews). Letterboxd has no undo after an import is confirmed.
- Format checked against letterboxd.com/about/importing-data/ (columns, YYYY-MM-DD dates, ratings 0.5-5,
  1MB limit). Quotes inside text must be backslash-escaped, not doubled, so the writer uses
  `doublequote=False, escapechar="\\"`.

### Spoiler-safe reviews (fixes #27, #30)

The Notes column holds personal reviews, which can contain spoilers, so the site never
renders note text directly. `reviewBlock(note)` wraps it in a native
`<details class="review">` ("▸ Show review (may contain spoilers)"), collapsed by default,
`.review` is capped at `70ch` so long reviews stay readable on wide screens (#63). It is used in all four places notes appear: main table (`.col-notes.poster-notes`), phone
cards and the Recently Watched table and cards (`.card-review`). Any new place that shows a
note must go through `reviewBlock()`. Collapsed state isn't remembered across re-renders
(tab switch, search) — that's intentional, so spoilers stay buried. Search still matches
note text, but only the title row appears; the review stays closed.

**Earlier versions on the site:** `fetchHistory()` also collects the History tab's
`Note Replaced` rows into `noteVersions` (lowercase title → `[{date, text}]`, newest first;
Detail is `<sheet>: <old review>`, so the text after the first `": "` is used; identical
texts are collapsed). `reviewBlock(note, title)` shows them under the current review as
"Previous versions" and adds "· N earlier versions" to the summary. A saved version equal to
the current review (e.g. an edit that was undone) is hidden. They arrive with the History
fetch, so the list re-renders once it loads. The title passed in must be the row's own
title: `row[idx['Title']]` in `buildTable`, `title` in `buildCards`, and
`row[ci['Title']]` on the Recently Watched tab (a wrong variable here throws and blanks the
whole list). A review that was cleared entirely shows nothing, since the call sites only
render when a current note exists.

### Recently Watched tab

`buildHistoryContent` builds a `movieLookup` dict keyed by lowercase title from the
Movies CSV cache, then joins each History row to pull movie fields.

- Columns shown: Date Watched, Rank, Title, Year, Director, Country, Genre, IMDB Rating, Metascore. Notes appear as a sub-row (desktop) or inline (mobile cards).
- **Rewatch rank display:** if a Watched event has the string "rewatched" in its Detail
  field and a same-date Rank Changed entry exists for the same title, the Rank column
  shows `<old> → <new>` (old rank in grey, new in gold). Detected in `fetchHistory` via
  `pendingRankChange` tracking; stored in `rewatchChanges["titleKey|date"]`.
- "Type" and "Detail" columns from the History sheet are not shown in this view.

### Trend arrows

Integer-ranked movies show an up/down arrow next to their rank if a "Rank Changed"
event exists in the History tab within the last **year** (previously 30 days).

- Computed in `fetchHistory()` → `rankChanges` object, keyed by lowercase title.
- Arrows are **not clickable and can't be hidden from the page**. They used to be: clicking
  one wrote `localStorage['movieTrends']`, which hid it in that visitor's browser only (it
  never changed History or what anyone else saw). That was removed; `fetchHistory()` no
  longer reads `localStorage`, and a leftover `movieTrends` key in someone's browser is
  ignored. Every visitor sees the same arrows, derived purely from the History sheet. Hover
  text (`trendTip()`) shows e.g. "Rank #12 → #9 on 2026-10-03".
- The only way to clear an arrow is `/trend reset <title>` in the bot (owner-only via the
  `ALLOWED_USER_ID` filter), which appends a "Trend Reset" History entry; the arrow clears
  for everyone on next page load. Rank history itself is never deleted — a reset only
  stops the arrow until the next rank change.
- `/trend list` in the bot also uses a 1-year window.

### Rank history (every rank over time)
The arrow only shows the latest change within a year. For the full story, both the site and
the bot list **every** `Rank Changed` History row for the **Movies** tab (`Detail` starts
with `Movies:`), however old, including star ratings and new/unranked transitions:
- **Site:** `fetchHistory()` collects them into `rankHistory` (lowercase title →
  `[{date, from, to}]`, newest first); `rankHistoryBlock(title)` renders a collapsed
  "Rank history (N changes)" `<details>` next to the review toggle, in the main table's
  sub-row and on phone cards. It appears for any movie with at least one change, whether or
  not it has a review (the sub-row/card section is built from the review block plus this one).
  `fmtRank` shows `#12`, `new`, `unranked`, or the star string. The Recently Watched tab
  doesn't show it.
- **Bot:** `/rankhistory <title>` does the same from the History sheet via
  `_parse_rank_change(detail)` (keep it in step with the JS parsing in `fetchHistory()`),
  plus the current rank from the Movies tab.
- **Same-day churn is collapsed**: consecutive entries on the same date become one line
  (first `from` → last `to`, with "· N moves"), and a day that ended where it started is
  dropped. Real data had many same-day `#2 → #1` / `#1 → #2` flips (from `/reorder` and
  setup-day shuffling) that buried the real story. Done in `fetchHistory()` (JS) and
  `_collapse_rank_changes()` (bot); keep them in step. The History sheet itself is untouched.
- Entries are skipped when from == to, for non-Movies sheets (Watch List order changes) and
  for rows with no `→`. `/reorder` logs a `Rank Changed` for every title it shifts, so
  those ripples appear in the history too. `Trend Reset` does not hide any of this; it only
  stops the arrow.

### CSS style values (index.html)

Rank and title sizes are matched to avoid visual imbalance:

| Class | font-size | color |
|---|---|---|
| `.col-rank` | 1.125rem | `#a07820` (brand gold) |
| `.col-rank.stars` | 1.125rem | `#d4a017` |
| `.rewatch-old` | 0.85em | `#484f58` (grey, for old rank in rewatch display) |
| `.col-title` | 1.125rem | `#e6edf3` |
| `.card-rank` | 1.25rem | `#a07820` (brand gold) |
| `.card-rank.stars` | 1.25rem | `#d4a017` |
| `.card-title` | 1.25rem | `#e6edf3` |

Brand gold `#a07820` matches the "Radibadical" byline color in the header.

### Header and favicon

Title displays as "Radibadical / Top 200 Movies" with a "← radibadical" back link
and an inline gold "R" SVG mark (`<svg class="site-icon">`).

A Letterboxd icon (three coloured circles, inline SVG, `.lb-link`) sits at the right end of the
header and links to `https://letterboxd.com/radibadical/` in a new tab (`rel="noopener"`).
The phone media query shrinks the header gap, title size and icon so nothing overlaps or
overflows from 320px up; check `scrollWidth` against `clientWidth` if the header changes.

Favicon links point to root-relative paths (`/favicon.svg`, `/favicon.png`,
`/apple-touch-icon.png`) served from `Radibadical/radibadical.github.io`.

Star ratings use a CSS half-star technique: `✮` is replaced with
`<span class="half-star">★</span>` — a grey star with the left 50% overlaid
in gold via `::before`.

### Domain and hosting setup

Custom domain: `radibadical.com` — registered on Porkbun, DNS via Cloudflare.

| Repo | Serves at |
|---|---|
| `Radibadical/radibadical.github.io` | `radibadical.com` (root) |
| `Radibadical/movies` | `radibadical.com/movies/` |

The `radibadical.github.io` repo is a full landing page with cards linking to
each project. Future projects get their own repos and automatically appear at
`radibadical.com/<reponame>` with no extra DNS configuration.

DNS records on Porkbun:
- **ALIAS** `radibadical.com` → `radibadical.github.io`
- **CNAME** `www.radibadical.com` → `radibadical.github.io`
- MX and SPF records left in place for Porkbun email forwarding
