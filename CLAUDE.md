# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A collection of small, **self-contained** code snippets. Each snippet lives in its own
top-level folder (e.g. `google_news_url/`) and is independent — there is no shared
library, build system, package manifest, or test suite at the repo root. The root
`README.md` is an index table; every snippet folder has its own `README.md` describing
what it does and how to run it.

## Conventions when adding or editing snippets

- **One folder per snippet.** Keep everything a snippet needs inside its folder. Do not
  introduce cross-snippet imports or a shared root package. **There is exactly one
  sanctioned exception:** root `places.js`, the saved stargazing spots shared by all
  twelve of the fourteen demo pages (see below). Do not widen it — nothing else moves to
  the root.
- **Each snippet folder gets its own `README.md`**, and the new snippet must be added as a
  row to the table in the root `README.md`.
- **Parallel implementations stay equivalent.** Some snippets ship the same logic in
  multiple runtimes (e.g. `google_new_url.py` and `google_new_url.mjs`). When you change
  the behavior of one, mirror it in the other so they produce identical output.
- **Python snippets use `uv` with inline PEP 723 dependencies** declared in a
  `# /// script` header — no `requirements.txt` or virtualenv setup. They run with
  `uv run <file>.py`, which installs declared deps automatically.
- **Node snippets target Node 18+** and prefer built-ins (`fetch`, `AbortSignal.timeout`)
  with no external packages / no `package.json`.
- Scripts take their input as `argv[1]` and fall back to a hard-coded default URL/value so
  they can be run with no arguments for a quick smoke test.

## Demo pages (GitLab / GitHub Pages)

The repo root is also published as a static site: `.gitlab-ci.yml` copies the HTML,
`favicon.svg`, `places.js`, `robots.txt` and each demo folder into `public/`, while
`.github/workflows/deploy.yml` uploads the whole tree — both on push to `main`/`master`.
Navigation is two levels of list page: root `index.html` links to one
`<snippet>/index.html` per snippet folder, and that folder list links to one page per
demo, **named after the script it ports** (`open_meteo/open-meteo.html` ports
`open_meteo/open-meteo.py`); an alternate view of the same script adds a `_suffix`
(`open-meteo_readable.html`). Nine pages have no script to be named after:
the two `astro_score/astro-score_*.html` pages are forks of
`open_meteo/open-meteo_readable.html` rather than ports of one script, so they take
their folder's name; `bigdatacloud/reverse-geocode.html` is named after the
endpoint it calls because `bigdatacloud/` holds no script at all, and
`light_pollution/binary-tile.html` the same way, after the
`binary_tile_<x>_<y>.dat.gz` file it fetches, with
`light_pollution/light_pollution_map.html` beside it named after **what it draws**,
the folder's subject as a map &mdash; the only page named that way; and the four
`pure_math/*.html` pages are named after the **quantity each computes**
(`galactic_center.html`, `orion_nebula_m42.html`, `sun_phase.html`,
`moon_phase.html`) for the same reason — that folder holds no script either, and
each page is one block lifted out of
`astro_score/astro-score_readable.html` rather than a port of anything. A tenth,
`osrm/osrm_travel_time.html`, is named after its folder plus **what it answers**
(the user's choice of name); `osrm/` holds no script either. List pages carry no logic — they are the same small card
markup, differing only in title and links.

**Adding a demo means: a `<snippet>/<script-name>.html` page, a link on that folder's
`index.html`, a row in the root `README.md` "Demo pages" table, and — if the snippet
folder is new to Pages — a link on the root `index.html` plus the folder added to the
`cp -r` line in `.gitlab-ci.yml`** (the GitHub workflow uploads the whole tree and needs
no change).

Pages hosting is static, so a demo page **cannot run the snippet's Python**. It is a
JavaScript re-implementation that calls the upstream API directly from the browser, which
makes it a parallel implementation under the rule above: change one, mirror the other.
This is effortless for keyless, CORS-enabled APIs (Open-Meteo, BigDataCloud's
`-client` endpoints). `cwa_opendata` needs an
API key, which a static page cannot hold — no environment variable, no `config.yml`,
and a key in the source would be public the moment it is published — so its two pages
**ask for one in a form field**: typed per visit, stored nowhere (no `localStorage`,
no cookie), masked in the displayed URL, and sent only to `opendata.cwa.gov.tw`. That
is what took it off the todo list in `index.html`. It is the only demo whose **upstream
API** needs a credential (`google_news_url` also has key-shaped fields, but they are basic
auth for the user's *own proxy*, optional, and never seen by an upstream), and the pattern
does not generalise: it works because the key is the *user's own*, and because CWA sends
`Access-Control-Allow-Origin: *` on a successful response. `google_news_url` is
cross-origin with no CORS headers at all and gets around it with a **CORS proxy the user
supplies** — a URL template plus optional basic auth, all three typed into the form; see
below. That is the only reason it has a page. `pure_math/` is the
one folder none of this constrains: it calls nothing, so a static host was always
sufficient for it.

**A UI helper is not the page's API.** Two calls appear on nearly every page here
and count towards none of the rules above: the OpenStreetMap tiles behind
**在地圖上點選**, and the BigDataCloud place-name label on the second meta line.
Neither puts a number, a row or a cell on screen; nothing computed reads them;
both are keyless, fired after the result is already up, never awaited, and fail to
nothing. They are chrome for the location box, in the same class as the
**使用目前位置** button beside them. So `pure_math/` is still **no API call** — the
arithmetic is what that folder is about — and `open_meteo/` still shows **nothing
but the API**. Judge those rules against the data a page is demonstrating, not
against every socket it opens.

## Running

```bash
# Python (deps auto-installed from the PEP 723 header)
uv run google_news_url/google_new_url.py [arg]

# Node (no install step)
node google_news_url/google_new_url.mjs [arg]
```

There is no lint or test command; verify a snippet by running it.

## cwa_opendata specifics

Queries Taiwan CWA Open Data REST datastore endpoints
(`https://opendata.cwa.gov.tw/api/v1/rest/datastore/<dataset-id>`) with an API key
(`Authorization` query param), `CountyName`, and a `timeFrom`/`timeTo` date window.
The key comes from the `CWA_API_KEY` env var or root `config.yml` (gitignored; see
`config_example.yml`) — never hard-code credentials in snippets. `cwa_sunrise.py` uses dataset `A-B0062-001` (a 1-day
window); `cwa_moonrise.py` uses `A-B0063-001` with a 3-day window (yesterday/today/
tomorrow) because moon rise/transit/set can be missing on a given date or fall on an
adjacent day — `pick_moon_events()` stitches the cycle together, labeling borrowed
times with 昨/明. Note: the site's TLS certificate lacks a Subject Key Identifier, so
both scripts relax `ssl.VERIFY_X509_STRICT` (Python 3.13 default) via a custom
`HTTPAdapter` while keeping normal certificate verification.

Each script now has a browser port — `cwa_sunrise.html` and `cwa_moonrise.html`,
named after the scripts under the normal rule — making this the **only demo whose
upstream API needs a credential** (`google_news_url`'s 帳號/密碼 fields are basic
auth for the user's own CORS proxy, not for anything upstream). The whole reason it
is possible: CWA sends
`Access-Control-Allow-Origin: *` on a **successful** response. It does **not** send
it on the 401, so a wrong key never reaches the page as a readable status — the
browser blocks it and `fetch()` rejects with a bare `TypeError`. Both pages'
`catch` therefore names the key rather than the network, and that message is the
single most load-bearing piece of text on either page. Don't "improve" it into a
generic network error.

The key is a **form field**, `type="password"`, with two checkboxes beside it.
**顯示金鑰** flips the field type *and* the URL display in one handler, redrawing the
URL box in place via `refreshUrlBox()` rather than refetching — `displayUrl()` keeps
the last `{url, key}` in `lastRequest` for exactly that. `maskUrl()` exists because
the key travels as the `Authorization` **query parameter** (CWA's own convention,
not a header), so the request URL *is* the credential: masked, the `.url` box is
plain text rather than a link, since the string on screen is not one that would
work.

**記住金鑰** puts the key in `localStorage` under `cwa_opendata_api_key`. It is
**opt-in and unticked by default** — a credential should not be squirrelled away
because a page was visited — and unticking deletes it immediately; editing the key
while ticked keeps the stored copy in step, so a reload restores the key last *used*
rather than the first one typed. The store is per-origin, so the two pages share one
entry while the published GitHub and GitLab copies remember separately. **Every
access is wrapped in `try`/`catch`**: Safari throws outright on `file://`, which the
READMEs offer as a way to run these pages, and a browser set to block site data
throws on read as well as write — so it degrades to "the box starts empty" and says
so in the `.geonote` beside the button. `resetDefaults()` deliberately leaves the
key alone while resetting county and date.

Three API behaviours the pages have to handle, all of them ordinary `HTTP 200`s:
**`timeTo` is exclusive** (one day is `D`→`D+1`, three days `D−1`→`D+2`; the same
date twice returns nothing), a window is **capped at 180 records**, coverage runs
about **2025-01-01 to 2027-12-31**, and an **unmatched county** empties
`locations.location` while an **out-of-range date** empties `time`. The pages
distinguish those two emptinesses and say which, because the commonest cause is 臺
vs 台 — hence the 22 county buttons. `todayInTaipei()` asks `Intl` for
`Asia/Taipei` rather than the browser's zone, mirroring the scripts'
`ZoneInfo("Asia/Taipei")`: the dataset is Taiwan's, so "today" means today there.

`cwa_moonrise.html` is the interesting one, and it adds two things the script has no
use for, both display: the **3-day window as a table** with the cells
`pickMoonEvents()` took highlighted and empty strings shown as `(empty)`, and a line
naming **which of the six branches fired**. Neither changes the summary line, which
stays byte-for-byte the script's.

`pick_moon_events()` used to fail on **27 of 3,738 target days**, and the two
causes needed opposite treatment — keep them apart when touching this:

- **An ordering bug, fixed in both.** A transit or set stamped exactly `"00:00"` is
  the rounding of 23:59:xx — the *end* of that date — but as a string it sorts
  before every other `"HH:MM"`, sending a branch off to borrow from a neighbour
  that had none. `_order_key()` / `orderKey()` reads it as `"24:00"` for the two
  order-sensitive comparisons only; the values stored in the returned triples stay
  as CWA sent them, so a `00:00` still *prints* as `00:00`. **Never apply it to the
  rise** — a rise at `00:00` really is just after midnight (six in three years),
  and normalising it misorders the cycle the other way.
- **Not a bug: CWA has no data.** It publishes an occasional **wholly blank
  record** — all three times empty, the angles still filled in — about once a
  synodic month at 澎湖縣 (12 in three years, each spoiling *two* target days, since
  the day before one borrows its set), and very rarely two consecutive days with no
  rise (連江縣, 2026-07-09). Nothing in a 3-day window recovers those, so they travel
  as `""` and print as `–` via `_format_event()` / `formatEvent()` and a `_moon_up()`
  / `moonUp()` that returns `–` instead of raising. 25 of 3,738 days.

Regression-checked: **3,711 of 3,738 windows are byte-identical to the old output**,
26 no longer raise, and exactly one changed — the mangled `中:明/`, now
`中:00:00/39S`. `incompleteCycle()` is **display-only**: the summary line already
says `–`, and it just names the missing events in the note so a dash reads as CWA's
gap rather than a fault here. `showTime()` is display-only too, spelling out the
`00:00 (read as 24:00, end of day)` reading so a branch note does not look
self-contradictory.

Both ports are **verified against the Python across 7,518 comparisons** (7 counties ×
three 180-day windows × both datasets): every sunrise line, and every moon branch
pick and summary, identical. There is no test command, so the way to re-run it is
the mechanical one `pure_math/` uses: `awk` the page's `<script>` from
`"use strict";` down to the `/** Read the form.` banner (everything above it is
DOM-free), append an `export {...}`, and `node` it against a `uv run` harness that
`sys.path`-inserts `cwa_opendata/` and imports the two modules. Re-run it when
touching either side.

Below that banner the script is DOM-bound, and it is checked a second way: a
**~60-line DOM stub** (`getElementById`/`createElement`/`classList`/
`addEventListener`, plus a `localStorage` that can be told to throw) is enough to
`new Function(...)` the whole inline script and drive it against the live API — 54
assertions per page covering the defaults, the 22 pills, the masked-then-revealed
URL, the 記住金鑰 round-trip including the blocked-storage path, both HTTP-200
emptinesses and a bad key. That is what catches a renamed element id, which slicing
the DOM-free prefix cannot.

## open_meteo specifics

Plain Open-Meteo API demo: `open-meteo.py` and its two browser ports,
`open-meteo.html` (raw JSON, listed as **open-meteo API**) and
`open-meteo_readable.html` (hour-by-hour grid). The stargazing scorer that used to
live here is now `astro_score/` — see below; the two folders are deliberately
independent copies, not a shared library, per the one-folder-per-snippet rule.

**Neither `open_meteo/` page shows any *data* Open-Meteo did not return.** The
`太陽`/`月亮`/`月相` rows are gone from `open-meteo_readable.html` and the Meeus
astronomy went with them; what the grid draws is API series and nothing else, and
the JSON pane is byte-for-byte the response. Do not reintroduce a second service's
data or a locally computed row here — `astro_score/astro-score_readable.html` is
where those belong, and it still has them.

The place name on the meta line is not that. It is the location box's own label,
the UI helper described above, shared with every page that has such a box: one
appended line, no row, no cell, nothing reading it, and the rest of that line is
still exactly what `open-meteo.py` prints to stderr.

That is why `is_day` is in `HOURLY_VARS`: the 天氣 glyphs need day from night, and
with no local solar altitude left, the API's own series is the only source. It is
the eleventh variable, one more than `open-meteo.py` asks for. If `is_day` is
dropped from the hourly box the glyphs fall back to the daytime set rather than
guessing from the hour.

`open-meteo.py` is the bare API demo: it builds the request URL itself with
`urlencode(params, safe=",")` and requests that exact string, so the `get_para` key it
adds to the response is the real URL rather than a reconstruction (`requests` would
percent-encode the commas in the `hourly`/`models` lists). It returns API errors instead
of raising, prints request metadata to stderr so stdout stays pipeable JSON, and exits 1
on a non-2xx. Note the filename is hyphenated, so it is a script only — not importable.

`open-meteo.html` reproduces the script's URL construction exactly —
`encodeURIComponent` with `%2C` mapped back to a literal comma and `%20` to `+`, matching
`urlencode(params, safe=",")` byte for byte — so `get_para` stays the real request URL.
Like the script, it displays an API error body instead of throwing.

`open-meteo_readable.html` issues the same request and renders the response as an
hour-by-hour grid: a tab per model, a row per `hourly` variable, colour-graded cells, a
sticky label column and horizontal scroll. It is the page that has to cope with the
suffixing rule at runtime, so `seriesKey()` accepts both `<var>_<model>` and bare `<var>`.
Two API quirks it handles and that any similar page will hit: a model that does not
publish a variable still returns a key — nulls all the way down, with the unit reported as
the **literal string `"undefined"`** (so with the default four models, three of the
`visibility` tabs are a row of dashes) — and `forecast_days` starts the series at 00:00
local, so past hours are trimmed using `utc_offset_seconds` (the 從現在開始 checkbox).

Row labels are deliberately terse (`LABELS`, `API_SHORT`, `UNIT_SHORT`): the label column
is `position: sticky`, so its width is subtracted from every scroll position — abbreviating
took it from 184px to 103px and bought two more hours on screen, which matters most on a
phone. The full API name lives on the `title` attribute, and an unlisted variable falls
back to its own (long, but never wrong) name. Keep new labels to two or three CJK
characters.

`DEFAULT_EXTRA` prefills two lines into the extra-params box — kept there, not in
`defaultParams()`, so the request core stays identical to the script:

- `daily=sunrise,sunset,moon_phase`. **Model suffixing applies to `daily` as well as
  `hourly`**, so four models return twelve daily series; they are pure astronomy, so every
  model's `moon_phase` is byte-identical and sunrise/sunset differ only by grid-point
  rounding. The readable grid renders `hourly` only, so this surfaces in the raw JSON panel
  alone — no `open_meteo/` page reads it, so clearing the line changes nothing on screen.
  It is pure cross-check material now that the grid has no sun/moon rows of its own; the
  extra-params hint on both pages says so.
- `past_days=7`, which takes the response from ~33 KB / 168 hours to ~64 KB / 336 hours
  (billing counts time range, not just variables). The API accepts `past_days` up to **93**,
  but the models keep only a rolling ~2-month archive (the JMA models shortest,
  `ecmwf_ifs025` longest), so **~61 is the practical maximum** — beyond it the extra hours are nulls. At 61
  the response is ~300 KB / 1632 hours and the 從現在開始 trim is what keeps the grid usable:
  unticked that is 68 day groups, ~24,500 cells. Anything iterating the whole series should
  assume that scale is reachable from the form.

Three of those defaults intentionally differ from `open-meteo.py`. The request *machinery*
(`buildUrl`, `fetchForecast`, `paramsFromForm`) is still a byte-for-byte port, and any
divergence there is a bug:

- `HOURLY_VARS` lists the cloud decks high → mid → low, because grid rows follow the order
  of the `hourly` parameter; the script lists them low → high.
- `DEFAULT_LAT`/`DEFAULT_LON` come from `PLACES[0]` (the saved stargazing spots), not from
  the Taipei coordinates the script defaults to.
- `DEFAULT_EXTRA` adds `daily=...`, which the script does not send.

The location field sits **last in the form, directly above Fetch**, out of normal
parameter order on purpose: it is the only field a user changes, so it belongs next to the
button rather than at the top above five fields nobody edits. Keep it there.

`PLACES` drives both the default location and the buttons under the location box, and it
lives in **root `places.js`**, not in the pages — each page loads it with
`<script src="../places.js"></script>` immediately before its own inline script, and
`DEFAULT_LAT`/`DEFAULT_LON` are destructured from `PLACES[0]` in that same file. Adding,
removing or reordering a spot is a one-line change there and nowhere else, and reordering
changes what every page opens on. It is a **classic script on purpose** — `type="module"`
would be fetched under CORS rules and break `file://`, which the READMEs offer as a way to
run the pages with no server; a top-level `const` in a classic script is visible to the
inline script that follows it. Because it sits outside the demo folders, `.gitlab-ci.yml`
needs its own `cp places.js public/` line (the GitHub workflow uploads the whole tree).
Clicking a button fills the box **and refetches** — leaving a stale result under a new
location would misrepresent it. The buttons only reflect the box, so a hand-typed
coordinate leaves all of them unpressed. Note a click while a fetch is in flight is a
silent no-op: `requestSubmit()` does nothing while the submit button is disabled.

**`PLACES[0]` is `輸入`, not a saved spot.** It is wherever the user is asking about
right now — the default coordinate, what a location box writes back to
(`setInputPlace()`, also in `places.js`), what **使用目前位置** overwrites with the
device's GPS position, and what **在地圖上點選** overwrites with a point taken off
a map (`pickOnMap()`, same file). Keeping it in the shared list rather than in a page is what lets
`astro-score_daily.html` take part at all: its rows *are* `PLACES`, so moving entry 0
moves a row, and one box there edits one row instead of choosing *the* place. The
mutation lasts one page load — nothing is stored, so
a reload, and `resetDefaults()`, put it back to what the file says (`DEFAULT_LAT`/
`DEFAULT_LON` are destructured at load time and therefore keep the file's value
whatever `setInputPlace()` does). Because a pill bakes its coordinates into
`dataset.coords`, every caller of `setInputPlace()` rebuilds the pills — which is why
`buildPlaces()` now starts with `box.replaceChildren()` and `resetDefaults()` calls
it, replacing the standalone load-time `buildPlaces()` those pages used to end with.

`pickOnMap()` (also `places.js`, ~230 lines with its injected stylesheet) is the
third way that box gets filled, offered by all 10 pages that have a location
box &mdash; not the `cwa_opendata/` two, addressed by county.
`light_pollution/light_pollution_map.html` has it too although a click on its own
map does much the same write: the button is there so its location row matches
every other page's. It
opens a **dialog over the page** — not another tab: a second window would need
either a map page of its own at the repo root, which the one-folder rule forbids,
or a document written into `about:blank`, and would then have to hand a coordinate
back across a popup blocker and a `file://` origin. It resolves `{lat, lon}`
(6 decimals, like `currentPosition()`) on 確定 and **`null`** on 取消, Escape or a
backdrop click; it never rejects, and the caller's job on `null` is to change
nothing. Three things not to undo: **OpenStreetMap raster tiles**, because Google's
map APIs want a billing-enabled key and a key in a published static page is public
(the `cwa_opendata` wall, without cwa's escape — the key would be *ours*), and OSM
serves them keyless and CORS-clean; **no map library**, since a slippy map is the
Mercator pair, a grid of `<img>` tiles and a drag handler, and a CDN Leaflet would
be the repo's first third-party script (the same call `light_pollution/` makes with
`DecompressionStream` over pako); and **the crosshair is fixed at the centre**
rather than a marker dropped where you tapped — at these zooms a fingertip covers
about a kilometre, so it would hide what you are aiming at. A tap still works: it
brings that point *to* the crosshair. Attribution is required by the tile licence
and is in the dialog. One trap, guarded in `pointerdown` and `dblclick`: the zoom
buttons and the attribution are *inside* the map element, so their pointer events
bubble to the pan handler — unguarded, pressing **+** is a press-and-release that
never moved, i.e. a tap, and the tap rule drags the top-right corner to the
crosshair before the click zooms, so +/− walk the coordinate away instead of
holding it (six out and six back in landed ~800 km off). `el.click()` in a test
will not catch it, since it sends the click alone. Costs about a dozen tiles a screen; the pinch steps whole
zoom levels because fractional zoom would mean scaling the tile layer.

`currentPosition()` (also `places.js`) wraps `navigator.geolocation` as a promise of
`{lat, lon, accuracy}`, rounded to 6 decimals. It is the **only thing in the repo that
cannot work over `file://`**, which the READMEs otherwise offer as a way to run these
pages: geolocation is a secure-context API, so it needs `https://` or `localhost`.
Every failure — no support, no permission, no fix, timeout — arrives as an ordinary
rejection carrying a `GEO_ERRORS` message, and every page prints it beside the button
rather than into the result area, leaving whatever is on screen alone.

## What is duplicated across the demo pages

There are **fourteen demo pages** (ignoring `google_news_url`, which shares nothing),
five of them built on one Open-Meteo request core, two that fetch a binary tile
from somewhere else, two that call a keyed API, four that issue no request at all,
and no shared file except
`places.js` — by the one-folder-per-snippet rule, keeping them in step is a manual
discipline. `astro_score/astro-bookmark.html` is **not one of them** and appears
in no row below: it is a static list of outbound links — no form, no request, no
`places.js`, none of the chrome — so nothing there has to be kept in step with
anything. They are `open_meteo/open-meteo.html`,
`open_meteo/open-meteo_readable.html`, `astro_score/astro-score_readable.html`,
`astro_score/astro-score_daily.html`,
`bigdatacloud/reverse-geocode.html`,
`light_pollution/binary-tile.html`, `light_pollution/light_pollution_map.html`, the four
`pure_math/{galactic_center,orion_nebula_m42,sun_phase,moon_phase}.html` and the two
`cwa_opendata/cwa_{sunrise,moonrise}.html`. The `pure_math/` four copy
the *page chrome* and the *astronomy* but none of the request machinery, so they
appear in some rows below and are pointedly absent from others; the `cwa_opendata/`
two copy the chrome and the request *shape* but are the only pages addressed by
**county rather than `lat,lon`**, so they are the only two that never load
`places.js`. Know which blocks are copies before editing any of them:

| Block | Copies |
| --- | --- |
| Request core (`buildUrl`, `fetchForecast`, `FORECAST_URL`) | the 5 Open-Meteo pages + `open_meteo/open-meteo.py`; `bigdatacloud/` and both `cwa_opendata/` pages have the same `buildUrl` shape against their own endpoint (the `cwa` copies add `maskUrl()`, which blanks the key out of the URL before it goes on screen — the credential travels in the query string, so the request URL *is* the credential). **No `pure_math/` page has one** — there is no URL to build |
| `paramsFromForm()` | the 3 pages with a location box **and** a single request to make, plus both `cwa_opendata/` pages — same name, same "throw on anything the API would silently answer with nothing" policy, but reading key/county/date instead of a coordinate. The two `astro-score_daily*.html` split it in two — `paramsFor(lat, lon)` for the fields (called once per row) and `inputPlaceFromForm()` for the box, which names one row rather than one request. The `pure_math/` pages split it the same way into `placeFromForm()` → `{lat, lon}`: same parse and same error text, but there are no request params to return |
| Page chrome (whole `<style>` block, `show()`, submit handler) | `open_meteo/open-meteo.html` + `bigdatacloud/reverse-geocode.html` + the 4 `pure_math/` pages + the 2 `cwa_opendata/` pages. The `cwa` two are `reverse-geocode.html` with the location field swapped for key/date/county, a `.keyrow` + 顯示金鑰 toggle added, and an `.out` block above the `.url` pane holding the two lines the script prints; `cwa_moonrise.html` adds a `.window` table under it. `reverse-geocode.html` is `open-meteo.html` with the form cut to one field; the `pure_math/` four are `reverse-geocode.html` with a time field added, `Fetch` renamed `Compute`, the `.url`/`<pre>` panes swapped for `.card`/step-table CSS, and `show()` taking `{cards, rows}` instead of `{url, json}`. The submit handler loses its `async`, its `try/finally` and the button disabling — nothing is in flight — but keeps the policy of *displaying* a bad input rather than throwing |
| `.locrow` CSS | all 14 pages, verbatim (2 lines) — on the `cwa_opendata/` two it wraps the **county** box, not a coordinate one. All three `astro-score_*.html` add a third for `.locname` — the `輸入:` label in front of the box, a second `<label for="location">` naming what the box writes to (`PLACES[0]`: the first pill on the readable page, the top grid row on the two daily ones). The other 8 pages do not have it |
| `.place`/`.places` CSS, `buildPlaces()` / `markActivePlace()` | 10 pages, verbatim (`light_pollution/light_pollution_map.html` is the tenth, where a pill flies the map there and reads it), plus the 2 `cwa_opendata/` pages, which take the **CSS verbatim** but rename the functions `buildCounties()` / `markActiveCounty()` and drive them from a local `COUNTIES` list rather than `PLACES` — 22 county names, ours in that order, not the API's. That is the point of the pills there: the API spells it 臺北市 and answers a typed 台北市 with an empty HTTP 200. Not on either `astro-score_daily*.html`: their rows *are* the saved spots, so pills repeating them would say it twice. Their location box therefore stands alone beside 使用目前位置, and nothing there is ever "pressed" |
| `useCurrentPosition()` + the 使用目前位置 button and its `.geonote` | 12 of the 14 — **not** the `cwa_opendata/` two, which have no coordinate to fill: fill the box, note the accuracy, resubmit. The 10 pill pages also `setInputPlace()` + `buildPlaces()` so the 輸入 pill follows; the two `astro-score_daily*.html` have no pills and let their submit handler do the `setInputPlace()`, so those copies are four lines shorter. `setInputPlace()`/`currentPosition()`/`GEO_ERRORS` are **not** duplicated: root `places.js` |
| `pickFromMap()` + the 在地圖上點選 button | all 12 of the 14 that have a location box, and always **beside** that button — the two travel together, since it is the **same write minus the accuracy**. **Byte-identical across the 9 pill pages** (box + `setInputPlace()` + `buildPlaces()` + `markActivePlace()` + resubmit), with `light_pollution/light_pollution_map.html` the tenth pill copy differing only in naming the note element `noteEl` — as its geo copy does, since `note()` is a function there — and the two `astro-score_daily*.html` the shorter copies, just the box, exactly as their geo copies are shorter. On the map page the resubmit flies the page's own map to the picked point and reads it. All 12 clear the `.geonote`, since a leftover `±12 m` would describe a coordinate the box no longer holds, and all 12 return silently on `null` (取消). The map itself — `pickOnMap()`, `mapStyle()`, the Mercator four — is **not** duplicated: root `places.js` |
| The slippy map (Web Mercator + a grid of `<img>` tiles) | **`places.js` holds the geometry, and it is imported, not copied**: `mapWorldX`/`mapWorldY`/`mapLatAt`/`mapLonAt`, `mapClamp`, `mapWrapLon` and the `MAP_*` constants are used as-is by `light_pollution/light_pollution_map.html`, which is the only page that draws a map of its own. What it does **not** share is the tile loop: `pickOnMap()` renders one 256px layer into a dialog, the map page's `TileGrid` class renders **two stacked layers** at a tile size of `256 · 2^(map zoom − tile zoom)`, which is what lets a 1024px atlas tile and a 256px basemap tile sit on one grid. The pan/pinch/wheel handlers are the same shape in both and are **not** byte-identical: the map page's tap moves the marker instead of recentring, since sliding the map out from under your finger would answer about a different pixel. Change the Mercator four and both follow; change a handler and check the other by eye |
| `PLACES` | **not duplicated** — root `places.js`, loaded by 12 of the 14 pages (not the `cwa_opendata/` two, which are addressed by county). `DEFAULT_LAT`/`DEFAULT_LON` are every page's empty-box fallback, both `astro-score_daily*.html` included |
| The `countryName/principalSubdivision/city/locality` join | all 12 pages with a location box: `reverseGeocode()` on 11 of them, `placeName()` on `bigdatacloud/reverse-geocode.html`, which demos the endpoint head-on |
| `reverseGeocode()` (the *deferred, never-awaited* lookup) | 11 pages — all 3 `astro_score/` demos, both `open_meteo/`, the 4 `pure_math/` and both `light_pollution/` — **byte-identical in code**, with only four doc comments reworded where a page has no forecast and no grid point to disclaim. `bigdatacloud/reverse-geocode.html` is the twelfth and the odd one: it awaits its own `placeName()` inline, because there the name *is* the result. Only the `cwa_opendata/` two have none, having no coordinate. Every copy is fired after the page's own result is on screen, given the **requested** coordinates, and guarded on the meta line not having changed. What differs is how the name reaches the screen: `astro-score_readable.html` appends it to the meta element (`appendPlaceName()`, guarded on the line not having changed), the two `astro-score_daily*.html` store it in `inputPlaceName` and let `setMeta()` redraw it (`loadInputPlaceName()`, guarded on `PLACES[0]` still being that coordinate) — because a tab click there rewrites the meta line, which would wipe an appended node |
| Light-pollution atlas (`lpRatio`, `lpSqm`, `lpBortle`, `lpAppBortle`/`APP_BORTLE_ANCHORS`, `lpZone`, `LP_ZONES`, `LP_BORTLE`, tile geometry, the `DecompressionStream` read) | `astro_score/astro-score_readable.html` + both `light_pollution/` pages — the only third-party binary format in the repo, and the one block copied three times. The *deferred, never-awaited* wrapper (`lightPollution()`, `loadLightPollution()`) is `astro_score`'s alone; `binary-tile.html` awaits its fetch, because there the tile **is** the result, and `light_pollution_map.html` awaits it per click, guarded by a `readToken` so a slow tile cannot overwrite the answer to a point clicked after it. `LP_ZONE_COLORS` — the atlas's 15 swatches, sampled out of Lorenz's published colour bar — is the **map page's alone**: it is the only page that draws the banding rather than naming one band |
| Meeus solar/lunar series | all 3 `astro_score/astro-score_*.html` pages + `astro_score/milkyway.py` + the 4 `pure_math/` pages — never in `open_meteo/`. Every copy carries **only what it draws**: neither `astro-score_daily*.html` has `moonIllumination()` (they have `GC_RA`/`GC_DEC` + `M42_RA`/`M42_DEC`, which their two strips need, and `astro-score_daily.html` adds `moonElong` to `astroAt()` — the moon-sun elongation in ecliptic longitude, which its phase glyph needs and which is **not** the illuminated fraction: see `moonOctant()` — plus the four bright-limb functions it shares with `pure_math/moon_phase.html`); `pure_math/galactic_center.html` has no `obliquity()`/`eclipticToEquatorial()` at all (A* is already equatorial), and `pure_math/orion_nebula_m42.html` is that same file with M42's RA/Dec — the two are the only pair in this row that are byte-identical apart from one pair of constants; `pure_math/sun_phase.html` has nothing lunar; `pure_math/moon_phase.html` carries `sunPosition()` too, because the illuminated fraction needs the moon–sun elongation |
| `GC_RA`/`GC_DEC` **and** `M42_RA`/`M42_DEC` (the two fixed equatorial targets) | all 3 `astro_score/astro-score_*.html` pages carry both pairs; `astro_score/milkyway.py` carries **only** the `GC_` pair (it has no M42 anything, and is not the place to add one — the score does not read either); `pure_math/galactic_center.html` carries only `GC_`, `pure_math/orion_nebula_m42.html` only `M42_`. `gcMaxAlt()` and `m42MaxAlt()` are deliberately **two functions, not one `maxAlt(lat, dec)`** — they are read as the pair of constants they are, and it keeps each `pure_math/` page line-for-line comparable with the block it was lifted from. Both targets are **display only everywhere**: `astroScore()` reads neither, so a subject below the horizon never lowers a score |
| `DARK_SUN_ALT`, `MOON_FULL_ALT`, `moonHeight()`, `moonPenalty()`, `astroScore()` | all 3 `astro_score/astro-score_*.html` pages, verbatim. `astro-score_daily.html` adds two thresholds beside them, `TARGET_UP_ALT` and `MOON_UP_ALT` (both 10°), which are its alone — nothing else in the repo draws a visibility mark. Split across `pure_math/`: `sun_phase.html` takes `DARK_SUN_ALT`, `moon_phase.html` takes `MOON_FULL_ALT` + `moonHeight()` + `moonPenalty()`. **`astroScore()` is in neither** — a pure-math page has no cloud figure to score |
| `LABELS`, `API_SHORT`, `UNIT_SHORT`, `tint()`, `SCALES`, hour-grid rendering | the 2 hour-by-hour grid pages only — the two `astro-score_daily*.html` draw days as bars, not variables as tinted cells, and have none of them; `open-meteo.html`/`reverse-geocode.html`/the `pure_math/` four draw no grid at all |
| `MODELS` (the four ids, in order) | all 5 Open-Meteo pages + `milkyway.py` + `open-meteo.py` — every one of them, in the same order, since it is the order rows and tabs appear in |
| `seriesKey(hourly, name, model, multi)`, `modelsFromParams()`, `renderTabs()`/`.tab` CSS | all 5 Open-Meteo pages, verbatim apart from what the tab click re-renders. The two `astro-score_daily*.html` tabs pick which model is *scored*, not merely shown; `astro-score_readable.html`'s do both, and deliberately leave the meta line alone (`appendPlaceName()` has already appended to it) |
| `HOURLY_VARS`, `DEFAULT_LAT`/`DEFAULT_LON` | `open-meteo*.html` only — all 3 `astro-score_*.html` pages deliberately override these |
| 記住 (the opt-in `localStorage` credential box): `note()`, the load/store pair, the `change` + `input` wiring, and the `.keyrow`/`.toggle`/`.geonote` CSS | both `cwa_opendata/` pages (`loadStoredKey`/`storeKey`, one API key as a bare string) + `google_news_url/google_new_url.html` (`loadStoredProxy`/`storeProxy`, three fields as one JSON entry, and no `.keyrow input` rule — its row holds only the checkbox). Same policy in all three: unticked by default, unticking deletes immediately, editing while ticked keeps the store in step, every access wrapped in `try`/`catch`. **No other page stores anything** |
| `<details class="explain">` (the folded notes above the form) | all 3 `astro_score/` demo pages + both `cwa_opendata/` pages, same CSS and same reason: worth reading once, in the way every time after. Only the `<summary>` and the `.rule` blocks differ |
| The extra-params box + its `key=value` parse loop | all 5 Open-Meteo pages, the loop verbatim; no `pure_math/` page has one, having no request to add params to. `DEFAULT_EXTRA` is **not** shared: `open-meteo*.html` prefill `daily=...` **and** `past_days=7`, the two `astro-score_daily*.html` prefill `past_days=7` alone and `astro-score_readable.html` `past_days=1` (nothing there reads `daily=`) |

**Edit one and you must edit the others in its row.**

The Meeus row is the strictest: the JavaScript is **verified to agree with `milkyway.py`
to four decimal places**, so changing the astronomy in any copy means re-checking all of
them. `julianDay()` uses the Unix epoch (JD 2440587.5) instead of the Python's
Gregorian calendar arithmetic; the two are exactly equivalent. Every function in that
row is **byte-identical** across the seven HTML copies, with three deliberate exceptions,
two in `pure_math/moon_phase.html` and both documented there: `moonPosition()` returns
five extra fields (`lp`/`d`/`m`/`mp`/`f` and `eclLat`) so the page can draw the
fundamental arguments — every computed term is unchanged — and `moonPhaseName()` /
`MOON_PHASE_NAMES` are ported from `milkyway.py`'s `moon_phase_name()`, which no other
page has, making those two the pair to keep in step. The third is
`astro-score_daily.html`'s `astroAt()`, which returns one extra field,
`moonElong` = `mod360(moon.eclLon - sun.eclLon)`, for its phase glyph. `astroAt()`
is page-level assembly rather than a Meeus series and every series function under
it is untouched, so the row's byte-identity claim still holds where it matters —
but note the page's `MOON_NAMES` reach `milkyway.py`'s eight names from the
elongation octant, not from `moon_phase_name()`'s illumination-plus-waxing test,
so the two can differ by one step within a degree of a boundary. Nothing computes
from either.

`astro-score_daily.html` asks the same question about **`輸入` alone** and prints
`輸入: 中華民國/新北市/烏來區` as a second meta line. Only that row: every other row is
a saved spot with a name of its own, so a lookup per row would spend all but one call
relabelling rows that are already labelled. It is fired from the submit handler with the
**requested** `PLACES[0]` coordinates, never awaited, and `inputPlaceName` is cleared
first so a moved `輸入` cannot show the old township while the new name is in flight.

`reverseGeocode()` puts `countryName/principalSubdivision/city/locality` (e.g.
中華民國/宜蘭縣/南澳鄉/蘇澳鎮) on a **second meta line** from BigDataCloud's keyless,
CORS-enabled `reverse-geocode-client`. Every page with a location box has it now:
picking a point off the map gives you a coordinate nobody typed, and a page that
will not name it is answering a question you did not ask. The break is a `<br>` node appended to the
element, not a `\n` in the text — `.meta` wraps normally, so a newline would render
as a space. It is sent the **requested** lat/lon, not the response's grid point — the two
can name different townships. The lookup is fired after the result renders and never
awaited, so it re-checks the meta text before appending and skips it if a newer fetch has
replaced the line; any failure resolves to an empty string and leaves the line alone. It
is a label, never data: nothing on screen depends on it. The `open_meteo/` pair's meta line is otherwise still exactly what `open-meteo.py`
prints to stderr, and the name is appended to it rather than folded into it.
`bigdatacloud/reverse-geocode.html` demos the same endpoint head-on, and its copy of the
four-field join is the one thing the two pages share.

## astro_score specifics

Stargazing and Milky Way scoring: `milkyway.py` and two demo pages,
`astro-score_readable.html` (listed as **AstroScore readable**),
`astro-score_daily.html` (**AstroScore daily**), plus `astro-score_daily_full.html`, now
only a redirect to `astro-score_daily.html` (the full page took over that name). The first was `milkyway_readable.html`
until the folder was renamed; two carried-over forks of the `open_meteo/` pages were
deleted at the same time. Both are named after the folder rather than a script because
they are forks of `open_meteo/open-meteo_readable.html`, not ports of one script. See the
duplication table above before editing either.

The locally computed astronomy on these pages is also extracted, one formula per
page, into `pure_math/` — same functions, every intermediate printed. That folder
is where to look when a computed row needs checking, and it is a **copy**, not an
import: see the duplication table above.

A third page, `astro-bookmark.html`, is a **bookmark list, not a demo**: the
outside pages worth a look before driving out (CWA's 月相圖, two light-pollution
maps, ncdr 即時降雨 / ncdr 5days, CWA's 雷達回波圖, windy, CWA's 一週 / 一週 town / 降水預報, meteoblue's all-in-one meteogram at 輸入, hard-coded, then 船舶動態 and 路況管制查詢), each opening in a
new tab. It copies
this folder's **`index.html`** chrome rather than the demo pages', because it has no
form, no request and no script; adding a link is one `<li>`, and the small host line
under each is what tells the two 光害地圖 entries apart. Nothing in the duplication
table applies to it.

They answer different questions and that is the whole reason each exists:
`astro-score_readable.html` is **which hour tonight, at one place**;
`astro-score_daily.html` is **which place, which night**, with **when is the season**
under it. Don't merge them, and don't
add hour detail to either daily page — the readable page is one click away and is where
hour detail belongs.

**Its user-facing vocabulary is 觀星 / AstroScore, not 銀河 / milky way** — the score row
is `觀星 (%)` with the API sub-label `AstroScore`, and the scoring function is
`astroScore()`. Only comments that point at the Python file still say `milkyway.py`, which
is correct: that file kept its name.

**Grid labels stay CJK; the prose around them names things in English with the CJK in
parentheses** — `AstroScore (觀星)`, `Cloud (雲量)`, `MoonPenalty (月亮扣分)`,
`Sgr A* (銀心)`, `SQM (光害)`, `cloud source (雲量來源)`. The rows themselves keep their
short CJK label plus the small `.api` sub-label, because the label column is sticky and
CJK is narrower; it is only the explanatory blocks that spell both out, on first use per
block. Both pages follow it. Formulas are the exception: a `<code>`/`.formula` line keeps
plain English tokens (`(100 − Cloud) × (100 − MoonPenalty) / 100`) and the CJK attaches in
the gloss or the sentence around it, since parentheticals inside a monospace formula are
unreadable. What is still CJK-only, deliberately: the widget labels themselves
(從現在開始 / 從今天開始 / 地點), which already carry an English gloss or would widen the
sticky column, and the JS/CSS source comments.

**Both pages fold their legends and notes into one collapsed `<details class="explain">`**
above the form — the same idiom as the raw-JSON panel under the grid, and for the same
reason: the explanation is worth reading once and is in the way every time after that, so
the form (and on a phone, the grid under it) is what the page opens on. Only the `<summary>`
differs. Keep new prose inside it; nothing there is needed to operate the page, and the
`.rule` blocks keep their own spacing when it is open (`details.explain .rule:last-child`
drops the trailing margin, since the `<details>` carries it).

`astro-score_readable.html`'s notes are **two black-bar (`.rule notes`) blocks, not one**:
what the page *computes* (太陽/月亮/月相, 銀心, 銀心 (max)) then what it *fetches*
(光害/Bortle/LP Zone), each ending with a memo saying which it is. That contrast is the
whole reason for the split, and each block links out to the folder that shows its working —
`pure_math/` for the astronomy, `light_pollution/` for the tile. Only the second block
carries the margin down to the form (`.rule.notes + .rule.notes`).

`astro-score_readable.html` is the `*_readable` grid stripped to what stargazing needs. It
fixes `hourly` (the four cloud decks, plus `precipitation_probability` and
`temperature_2m` — 降雨 and 氣溫, which `astroScore()` does not read but a human picking a
night does) and `models` (**all four**, `MODELS` in the shared order), removing those two
textareas from the form; `forecast_days`, **extra params** and the location
(now with **使用目前位置** beside it, writing the device's GPS into `輸入`, and
**在地圖上點選** beside that, writing a point off an OpenStreetMap map into the same
place) remain — `timezone` was dropped as a field too, since the API resolves it from the
coordinates, but `timezone=auto` is still **sent** as a constant in `defaultParams()`:
without it `hourly.time` comes back in GMT and every hour label, date break and
從現在開始 trim on the page reads local wall time. It fetched `icon_global` alone until the 雲量來源 tabs were added: the grid is
drawn from **one model at a time** and 觀星 is scored with that model, `DEFAULT_MODEL` is
`ecmwf_ifs025` (= `MODELS[0]`, so the view matches the first tab), and switching is a
**re-render, not a refetch** — all four came back together, exactly as on
`astro-score_daily.html`. Four models means **suffixed series keys**, which `seriesKey()`
resolves; clearing `models=` in the extra params drops back to bare keys and one tab. The
response is ~43 KB / 384 hours at the 16-day default, against ~19 KB / 168 for a week.
`DEFAULT_DAYS` is **16, Open-Meteo's maximum**, which puts the models' differing horizons
on screen: at that range `icon_global` stops after ~7.5 days (177 of 384 hours),
`jma_seamless` ~11 (266) and `ecmwf_ifs025` ~15 (359), and only `gfs_global` fills all 384.
Past its own horizon a model returns nulls, drawn as dashes, so the **default tab gives out
in the last day** — documented on the page so it is not read as a fault. **`jma_seamless` publishes no
`precipitation_probability`**, so 降雨 is a row of dashes on that tab — the same "key
present, nulls all the way down, unit the literal string `undefined`" quirk
`open-meteo_readable.html` documents for `visibility`. The tab click deliberately does
**not** rewrite the meta line: `appendPlaceName()` has appended to it by then, and the
line describes the response rather than the choice.

Its `DEFAULT_EXTRA` is **one line, `past_days=1`** — not the `open_meteo/` pair, since no
page here reads `daily=`. It is deliberately invisible in the default view: the 從現在開始
trim hides every past hour, so the grid looks the same until the box is unticked, and then
it shows the day just gone — last night's forecast next to what the sky actually did. It
costs the response ~43 KB / 384 hours → ~45 KB / 408 (it was `past_days=7`, ~60 KB / 552). Since `hourly` is fixed here, this is the only
free-form parameter box on the form — and the only way to override `models=` — which is why
it survived the strip.

**Row order is: 時間, 觀星, the API series, 天氣, then everything computed or fetched** —
太陽/月亮/月相, 銀心/銀心 (max), M42 (°)/M42 (max), and the three light-pollution rows last. What is forecast
reads first; what is fixed by where you are stands at the bottom. 觀星 keeps its place
directly under the clock, green label, tinted `[0, 100, false]` so 100 is green. 天氣 sits
under 氣溫 rather than above the API rows because it *illustrates* 雲量 rather than adding
to it, and carries an `icon` sub-label like every other row — upright, not italic, since
italic is `tr.calc`'s marker for a row computed in the page and this one draws a series the
API returned. `銀心` is galactic core altitude from the same `GC_RA`/`GC_DEC` as
`milkyway.py`, tinted `[0, 25, false]` after that file's `core_up` ramp, drawn by
`drawAstroRow()` like the rest and **display only**: `astroScore()` does not read it, so a
core below the horizon does not lower the score.

**`M42 (°)` and `M42 (max)` are that same pair again for the Orion Nebula**
(`M42_ROW`/`M42_MAX_ROW`, `M42_RA`/`M42_DEC` = 83.82208 / −5.39111), drawn directly
under the 銀心 two and through the same `drawAstroRow()`. They are there because the
two targets are in **opposite seasons** — A* (RA 17h45m) is a summer object from
Taiwan, M42 (RA 05h35m) a winter one — so for half the year the 銀心 row is negative
all night and the page had nothing to say about the other half. `M42 (°)` shares
`[0, 25, false]` with `GC_ROW` **deliberately**: the 25° ramp is an *airmass*
argument, not a Sagittarius one, so the shared scale is what makes the two rows
comparable straight down a column rather than two differently-stretched pictures.
`M42 (max)` is untinted for exactly the reason `銀心 (max)` is. Both are display
only, like the 銀心 pair. Note the ceilings are very different — at δ = −5° rather
than −29°, M42 transits ~59° (大武崙砲台) to ~63° (龍磐公園) over Taiwan against the
core's ~36°–39° — which is why both `(max)` rows are worth keeping.

Directly under it sits **`銀心 (max)` (`A* max`, `GC_MAX_ROW`)** — the ceiling that row is
measured against. A fixed point is highest at transit, where the hour angle is 0 and
`altAz()`'s `sinAlt` collapses to `cos(lat - dec)`, so `gcMaxAlt(lat)` is just
`90 - |lat - GC_DEC|`: no ephemeris, no time argument, **the same number in every column**.
Verified against a brute-force 10-minute sweep over 400 days at every saved spot —
agreement to 1.6e-7°. Taiwan runs ~35.8° (大武崙砲台) to ~39.1° (龍磐公園); the further
south, the higher the core rides.

It is the one computed row with **no `scale`**, deliberately: `tint(v, undefined)` returns
null, so `drawAstroRow()` leaves it untinted, and a constant repeated across a row would
otherwise paint a solid band of one colour that reads as data varying by the hour. The
constant is stuffed into every hour of `astroAt()`'s return rather than special-cased in
the renderer — one subtraction an hour, and `drawAstroRow()` stays uniform. It has **no
`milkyway.py` counterpart**; it is a display affordance of this page, not part of the
shared astronomy.

### Light pollution — the four rows under 銀心 (max)

`光害 (SQM)`, `app Bortle`, `LP Bortle` and `LP Zone` are four views of **one fetched number**, and like
`銀心 (max)` they are constants for the location, so the same value fills every column and
all three are **untinted** (a constant painted across a row is a solid band that reads as
data changing by the hour).

The source is **David Lorenz's World Atlas of Artificial Night Sky Brightness**
(`djlorenz.github.io/astronomy/lp`), a recomputation of Cinzano's atlas from NOAA/VIIRS
data. It is the **only** light-pollution source that works here: `lightpollutionmap.info`
sends CORS `*` but answers `"Invalid or missing authentication. Please request a key"`, and
a key in page source is exactly why the `cwa_opendata` pages ask for the user's own
key in a form field rather than shipping one. Lorenz's tiles are on
GitHub Pages, which serves `access-control-allow-origin: *`. Credit is owed and is on the
page; it is a **courtesy dependency on one person's static host**, so every failure path
resolves to null.

**What the tile actually contains — neither SQM nor Bortle.** One logarithmically quantised
integer per grid point, delta-encoded: `bytes[0..1]` is the lower-left corner as a 2-byte
absolute (`128*b0 + b1`), every byte after is a **signed 1-byte change** from its neighbour.
Walk up the left edge, then across the row, summing. 600×600 points per 5° tile at 1/120°
(30 arcsec, ~0.9 km); 360,001 bytes raw, ~65 KB gzipped. `lpRatio()` expands the integer
into the one physical quantity stored: **artificial zenith glow ÷ natural night sky**.

Three derivations, with very different standing — do not blur them:

- **SQM** is `lpSqm()` = `22 − 2.5·log₁₀(1 + ratio)`, **Lorenz's own line**, lifted from his
  viewer. `22.0` is the assumed natural sky brightness; the rest is a linear-to-magnitude
  conversion. No judgement in it — this row is the one carrying information.
- **LP Zone** is `LP_ZONES`, **the atlas's own** 15-step banding (`0`…`7b`) in brightness
  ratio.
- **Bortle** is `LP_BORTLE`, **ours** — and the atlas author
  [argues against it](https://djlorenz.github.io/astronomy/lp/bortle.html): Bortle judges the
  whole sky, horizon light domes included, which a zenith figure cannot see. Its cut points
  are not arbitrary, though: **seven of the eight fall exactly on `LP_ZONES` boundaries**,
  because both ladders descend from the same round ratio steps. That also locates the loss —
  **Bortle 4 swallows zones 3a, 3b, 4a and 4b whole** (21.69 → 20.49), the entire dark-site
  range, which is why most decent sites in Taiwan read "4" while LP Zone still separates them
  (合歡山 `3b` vs 柚子湖 `3a`). Keep Bortle *under* SQM, never instead of it.
- **app Bortle** (`lpAppBortle()`, `APP_BORTLE_ANCHORS`, byte-identical in all three
  copies of the atlas block; the integer class beside it is labelled **LP Bortle**
  everywhere) is
  **lightpollutionmap.app's** decimal scale: the same cut points used as anchors (19.50
  *is* 6.0) with a straight line between them, lifted from their client bundle and
  matched 25/25 against their own pages at the `places.js` spots. **Their formula on
  our SQM** — their SQM comes from `api.lightpollutionmap.app`, which answers only its
  own origin (403 bare, 500 cross-origin, no CORS), so it is not a source and must
  not become one. Lorenz runs ~0.08 mag from theirs over Taiwan, so the row sits a
  tenth or two off their site; that is expected, not a bug. `places.js`'s fourth
  column is their site's own figure, copied by hand.

**The tiles are gzip files, not gzip-encoded responses**, so the browser will not unwrap
them — Lorenz's own viewer pulls in `pako` for this. We use **`DecompressionStream("gzip")`**,
a built-in Web API (Chrome 80, Safari 16.4, Firefox 113), which keeps the page
dependency-free. A browser without it is a `null`, not a crash.

Loading is **deferred and never awaited**, exactly like `appendPlaceName()`: the forecast
must not wait on a ~65 KB third-party tile. `loadLightPollution()` fires from the submit
handler; the rows draw `…` until it lands, then it calls `renderGrid()` — **guarded on the
location still being the one on screen**, so a slow lookup for an abandoned place cannot
repaint the grid under a newer one. `lpTileCache` caches **successes only** (a timeout on a
phone deserves a retry, not a permanent "no data"), and `lpPointCache` stores `null` on
failure so the row shows `–` while a later Fetch still retries. Verified: deferred `…` →
values; and `–` for outage, 404, out-of-atlas latitude, and missing `DecompressionStream`,
with the forecast intact in every case.

It is given the **requested** lat/lon, not the response's grid point — same reason as
`reverseGeocode()`, and more so: Open-Meteo's cell can be ~6 km away and light pollution
changes far faster over that distance than cloud cover does. Its score is
`(100 − 雲量) × (100 − moonPenalty) / 100`, zeroed outright when the sun is above −10°,
where `moonPenalty(alt, illum)` = `moonHeight(alt) × illum / 100`: `moonHeight` ramps
0→100 as moon altitude goes 0°→30° (`MOON_FULL_ALT`) and is 0 below the horizon, and
`illum` is `moonIllumination()` in percent, 0 new to 100 full. So a new moon costs
nothing at any height and a full moon at 30° or higher zeroes the hour. It used to be
altitude only with a 10° ramp (`MOON_KILL_ALT`), and before that a hard `> 0° → 0`
cutoff; the ramp exists because the cutoff threw away the best hour of nights when a low
moon was setting, so **don't "simplify" it back**. All three copies, plus
`pure_math/moon_phase.html`, pass the illuminated fraction in. The score
is **deliberately not** a port of `sky_quality()` — a rule of thumb the user is still
revising, so the two are free to disagree. The astronomy underneath it is the shared part,
and is not.

### astro-score_daily.html

A week for every place at once: **a row per `PLACES` entry, a column per day**, and
each cell **two** block glyphs — `▂ ▄ ▆ █`, blank, or a faint `·` — one per half of the date, split at local noon
(日出前 = the night before sunrise, 日落後 = the night after sunset; see below). A block's value is the **maximum** 觀星 in it, i.e. its best
single hour on the plain 0–100 scale, and that peak picks a height: `>90` `█`, `>70` `▆`,
`>50` `▄`, `>30` `▂`, at or below 30 blank. Thresholds are **strictly greater** — a peak
of exactly 90 draws `▆`.

**Blank and `·` are different answers.** Blank is a scored block that came out hopeless;
`·` (`NO_DATA_GLYPH`, `.bar.nodata`) is a block where *nothing was scored* — past a model's
horizon Open-Meteo returns nulls, `blocksByDate()` declines to score them, and the block
keeps `peak 0`. Without the dot a missing forecast drew exactly the blank a washed-out sky
draws, which at the 16-day default is the last column of the `ecmwf_ifs025` grid and most
of the right half of the `icon_global` one. The cell title still reports the `(0/12 hr)`
count behind it (`0/12`). Don't collapse the two back.

Max rather than sum or average is the point: the grid answers "is there an hour worth
going out for", and one excellent hour justifies the drive even when the rest of the night
clouds over. The cost is that a bar says nothing about how *long* the window lasts —
that is what the readable page is for, and the daily page should not grow a second
encoding to say it.

**The blocks are the two halves of the date, split at `NOON_HR` (12)**, and
**the sun, not the clock, decides which hours are night**: `astroScore()` is 0 above
`DARK_SUN_ALT`, and the blue strip and the three marks count dark hours only. So each
block is that place's own night on that date — about 18–23 in a Taiwanese winter, 20–23
in its summer, **none at all in a high-latitude summer** — and the cell title prints the
hours a block actually used (`darkSpan()`, from `darkFrom`/`darkTo`: `日落後 18-23`).
`BLOCK_LABELS` are **names, not hours** (`日出前`/`日落後`), and they feed the corner
cell, the titles and every `.blockwin`. **A date with no dark hour is deliberately not
a special case** (the user's call): every block value keeps its starting default
(`peak`/`clear`/`milky`/`orion` 0, `dark` 0), so the cell simply draws blank — no
"no night" glyph. `·` still means only "no cloud figure". History, so nobody reverts
it: this was a noon split, then fixed windows `00–05`/`19–23` (`DAY_*_HR`/`NIGHT_*_HR`,
commit `2c34c65`), which fit Taiwan only and dropped a winter evening's dark 18:00; the
dark gate already did what the windows were for, so it is a noon split again, now
documented as such. No hour inputs on the form, also the user's call — add them only as
an optional *clip* on top of the dark gate, never instead of it.
`astro-score_map.html` carries the identical block (it is in its verbatim copy); change
both. **A night therefore straddles two cells**: the right glyph of one day is
that evening, the left glyph of the next is its small hours. One clear night reads `…█|█…`
across a column rule, *not* as `██` inside a single cell — a cell showing `██` is the tail
of one night beside the head of the next. Any prose added here must keep that straight; it
is the one thing about this grid a reader gets wrong.

Under each bar sit **two strips: the purple MilkyScore** (`milkyScore()`,
`MILKY_BANDS`, `milkyColor()`) — the block's best hour of `gcAlt° × 觀星/100`, with a
below-horizon core clamped to 0 — **and an orange OrionScore** under it
(`orionScore()`, `ORION_BANDS`, `orionColor()`), the identical product for
`m42Alt`. They are the only values on this page that pick a
**colour** rather than a height, and the reason the page now carries `GC_RA`/`GC_DEC`
and `M42_RA`/`M42_DEC`
(verified: `astroAt().gcAlt` peaks at exactly `90 − |lat − GC_DEC|`, matching
`astro-score_readable.html`'s `gcMaxAlt`). Bands are `>50 / >40 / >30 / >20`, deepest
first, blank at or below 20. Three things to keep straight before retuning either:
**they are in degrees, not a percentage**, so each ceiling is that target's own transit
altitude — ~35.8° (大武崙砲台) to ~39.1° (龍磐公園) over Taiwan for the core, which makes
the top two **purple** shades unreachable here and reserved for lower latitudes, while
M42 at δ = −5° transits ~59°–63° and so **does** reach the deepest orange from these
spots (a saturated orange strip is a real night, not a clipped scale); **`ORION_BANDS`
shares `MILKY_BANDS`' thresholds on purpose**, since a shared ladder is what makes "the
orange is deeper tonight" mean "M42 is the better target" rather than "two differently
stretched pictures"; and each is the **max of the product**, not the product of the
maxima, because the best sky and the highest subject can fall in different hours.

`orionScore()` is deliberately a **second function**, not a declination threaded
through `milkyScore()`: the two are separate answers, and keeping them apart is what
lets either ramp be retuned without touching the other. The strips are **two `.under`
spans appended whatever the value** — empty and unpainted below the lowest band —
and every row carries a fixed `height`, because an empty block box generates no
line box and would shorten that one stack, pulling its neighbours' floor out of line.
`vertical-align: top` on `.stack` is what keeps the bars and both strips on one line
unconditionally. **A strip is a painted `background-color`, `height: 0.5em` of the
bar's 1.5rem — not a glyph.** It was `▀` (UPPER HALF BLOCK) in a 1em row, and the
empty lower half of that row showed as a gap between purple and orange while purple
sat flush on the green; a glyph's ink is wherever the font's ascent/descent put it, so
no line-height made both edges meet on every machine. A box is exactly its CSS
height, so bar, purple and orange now stack seamlessly. Don't put the glyph back. Purple stays **above**
orange: moving it would silently re-read every grid anyone has already looked at.

**The green bar is a painted box too**, for the same reason: `BAR_FILL` maps each
glyph to a fraction of the 1em box (`█` 1, `▆` 0.75, `▄` 0.5, `▂` 0.25) and a
bottom-anchored `.fill` span is drawn at that height. As a glyph, `█`'s ink ran to the
font's descent and overlapped the strip under it. The glyphs are still the legend's
vocabulary, `barFor()`'s return value and the bar's `aria-label`; only the no-forecast
`·` is still text.

**A blue ClearScore strip sits above both** (`clearScore()`, `CLEAR_BANDS`,
`clearColor()`): the block's best **dark-hour** `100 − cloud_cover` — the same Cloud
`astroScore()` reads, with the moon left out — banded `>90 / >80 / >70 / >60`,
deepest first, blank at or below 60. It is a percentage, not degrees, so it has its own
ladder rather than `MILKY_BANDS`'. Its use is the pairing with the bar: deep blue under
a short bar is a clear night lost to moonlight. Daylight hours are excluded so a clear
afternoon cannot paint the blue under a night that clouded in. A stack is therefore
**seven** rows (`bar,under,under,under,mark,mark,mark`).

**The two strips rarely paint together, and that is the point.** Across the year
they are opposite seasons; within a single autumn night they fall in opposite
*halves*, so the purple tends to sit under a day's **right** glyph (the core, up in
the evening) and the orange under the next day's **left** one (M42, up in the small
hours) — the same one-night-across-two-cells reading as the bars. Verified against a
live 16-day response at 龍磐公園: every evening block scored `milky` up to 31.6 with
`orion` 0.0, and every small-hours block `orion` up to 54.9 with `milky` 0.0.

It requests **all four models** and scores **one at a time**, picked by the 雲量來源 tabs
above the grid (`renderTabs()`, the same idiom as `open-meteo_readable.html`). Switching is
a re-render, not a refetch — every model came back in the same response, which is the whole
reason all four are asked for. `DEFAULT_MODEL` is **`ecmwf_ifs025`, i.e. `MODELS[0]`**, so the opening view matches the
tab order. `jma_seamless` is the one to switch to over the Central Range — the only member
with a regional nest over Taiwan (MSM, 0.05° ≈ 5 km, against 11–25 km for the globals), and
south of MSM's ~22.4°N/120°E domain edge — which `柚子湖` at 22.67°N sits near — it falls
back to GSM rather than dropping the key, so the series is always complete. Verified: all four models return 168/168 non-null `cloud_cover`
at every saved spot — including `龍磐公園` at 21.92°N, which is **outside** MSM's domain and
where a raw `models=jma_msm` request answers with the key *absent* and "No data is
available for this location". That is the failure `jma_seamless` exists to avoid, and
`places.js` now contains a spot that demonstrates it.

Two or more models means Open-Meteo **suffixes** every series key
(`cloud_cover_jma_seamless`), so `seriesKey(hourly, name, model, multi)` is back to the
four-argument form the other pages use, and `modelsFromParams()` reads the list off the
request rather than off `MODELS` — the extra-params box can override `models=`, and
clearing it drops back to bare keys and a single `default` tab.

**The models disagree a lot, and that is the point of showing them.** On a sample week
`icon_global` scored almost every night blank while `gfs_global` filled most of them; where
two independent models agree the forecast is worth something, where they do not it is not.
A future formula averaging them, or reading their spread as confidence the way
`milkyway.py`'s 信心 column does, has the data already in hand.

Its form is `forecast_days` (default **16**, Open-Meteo's maximum, matching
`astro-score_readable.html`), an **extra params** box prefilled
`past_days=7`, applied to every request alike — so a typo there costs one call per saved
place,
and `paramsFor()` is therefore called for every place *before* the button is disabled, so
a malformed line reports itself with nothing sent — and, last and directly above Fetch,
a **location** box. `past_days` on a day grid means extra
columns to the **left** of today, fetched but not drawn until 從今天開始 is unticked,
since it starts ticked here. Each past day is
~770 bytes per place across four models, taking a fifteen-row round from ~194 KB to ~276 KB.
`timezone` is not a field here either — every row carries its own coordinates — but
`timezone=auto` is still sent, and the extra-params box overriding it is what moves the
today column (see `localToday()`).

It **fetches once on load** — the script ends with a `requestSubmit()` after
`resetDefaults()` — so the page opens on the grid rather than on an empty panel: every
field holds a usable default and there is no per-visit input to collect first. The cost
is one full round, one request per `PLACES` entry, on every page load.
`astro-score_readable.html` fetches once on load too — on the `#lat=…&lon=…` a link
gave it (`applyHash()` only fills 輸入 and the box, and presses the 輸入 pill alone even
when a saved spot shares the coordinate), otherwise on `places.js`'s 輸入. Every row
name here, 輸入 included, links there that way; this page reads the same hash
(`applyHash()` into the box only — the submit handler writes `PLACES[0]`), and
`astro-score_summary.html`'s two closing links carry its 輸入 to both.

It issues **one request per spot**, `FETCH_POOL` (4) in flight at a time via
`settledPool()` — allSettled's shape with a concurrency cap, so one failure still costs
exactly one row, which shows the API's own reason in place of its glyphs. **The pool is
load-bearing, not tidiness:** Open-Meteo answers a burst with HTTP 429 `Too many concurrent
requests`, and a dozen places × four models fired at once trips it on a warm limiter (a
second Fetch click, a few reloads) while passing on a cold one — an intermittent failure
that looks like flaky rows. Twelve rows take ~1.4s pooled against ~0.4s unbounded. Don't
"simplify" it back to `Promise.allSettled`.

It asks for `cloud_cover` alone — `astroScore()` reads nothing else and the page displays
no number a human reads directly, so the 降雨/氣溫 that `astro-score_readable.html` carries
for exactly that reason would be one response of undrawn data per place. At the 16-day
default each response is ~9.0 KB / 384 hours for a single model and ~12.9 KB for all four;
with the prefilled `past_days=7` that is ~18.4 KB a place, so at the fifteen rows
`places.js` currently holds a round is **~276 KB**.
**The count follows `places.js`** — it was seven when this page was written, so treat any
figure here as "per place × however many rows the file holds".

**That location box edits exactly one row: `輸入`, `PLACES[0]`, the entry that is not a
saved spot** — and nothing else on the page. It is not the other pages' box: there it
chooses *the* place, here the places are the rows and this names one of them. So the
parse is split — `inputPlaceFromForm()` returns coordinates (same parse, same
`Bad location "…"` message) and the submit handler runs `setInputPlace(...)` **inside the
same `try` and before `PLACES.map()`**, since a row cannot be built from a coordinate that
has not landed in the list yet, and a malformed one must report itself with nothing sent.
**使用目前位置** sits beside that box and only fills it, leaving the write to `輸入` to
the submit handler — one path for typed and located alike, and four lines shorter than
the pill pages' copy, which has pills to rebuild. **在地圖上點選** sits beside *that*
and does the same thing from `pickOnMap()`, so the three routes into that one row
stay one write.

The box brings `.locrow` (2 lines) but **not** `.place`/`.places`, `buildPlaces()` or
`markActivePlace()`: pills would repeat the rows the grid already draws. `DEFAULT_LAT`/
`DEFAULT_LON` are the box's empty-value fallback, as everywhere else. `paramsFromForm()`
is still absent — one form makes a request per row, so the fields and the location are
read by separate functions. The row label stacks **three** lines — name, then
latitude and longitude one per line, a `.api` span each — because the label column is
`position: sticky` and its width comes off every scroll position, so one long `lat, lon`
line was setting it; three short lines buy the grid two more days on a phone. It now carries
`moonIllumination()` (and `angularSeparation()`, verbatim from the readable page) because
`moonPenalty()` reads the lit fraction; `astroAt()` returns it as `moonIllum`. The phase
glyph still comes from `moonElong`, not from it. The block
glyphs are **fixed-width `<span class="bar">` elements, not a monospace string** — a blank
block is an empty span, and an empty character in a proportional run would collapse and
shift the rest of the cell. They sit on the baseline so the four grow out of a common
floor and read as a bar chart. They are packed **tight**: `.bar` is `width: 1ch`, which in a
monospace face is exactly one character advance, so the block glyphs tile with no seam
(the earlier `0.62em` was a guess and left a hairline gap). `td.blocks` has **zero
horizontal padding**, and `th, td` carries **no `min-width`** — a floor wider than the
content would reintroduce as dead space exactly the gap the tight packing removes.

The column header is the other half of that: the date is **stacked, `08` over `18`, not
`08/18`** (`dateLines()`, two `display: block` spans, monospace), so it is two characters
wide like the two glyphs beneath it and every column in the grid is a 2-character column.
Flat `MM/DD` was the widest thing in the column and it, not the bars, set the width. At
`0.8rem` the header now sits centred *inside* the ~29px the bars occupy; raising it to
`1.5rem` would make the digits span the bars exactly, at the cost of a heavy header row.
`formatDate()` still returns flat `08/18` — the cell tooltip has room for a slash. Across a row the only thing between one day's
bars and the next day's is the 1px column rule. **Every bar is one green** (`var(--ok)`, the 觀星 green) at
every height, and this page has **no `tint()`** — that lives in the two hour-grid pages,
which draw tinted number cells; here a bar's height is already its value. Grading the colour by the same number stated it twice and stated it
worse: the green-to-red sweep turned a short bar brown, which read as a different *kind* of
thing rather than as less of the same one. Don't reintroduce a per-cell colour scale here.

Its checkbox is **從今天開始 (hide past days)**, and it is the sibling page's 從現在開始
moved up from hours to days, because a column here is a day. **It starts ticked**, like
the readable page's, so the page opens on today and the days ahead; untick it and the
`past_days=7` the extra-params box prefills appears as a week of forecast beside the week
that actually happened, with the today rule between them — the line is fetched either way,
so it shows up in the response size before it shows up in the grid. It **drops whole past
columns**; it never shortens a column it shows, so today is always a full 24 hours and a
block does not shrink as the afternoon wears on. Hiding rather than zeroing is the point:
zeroed past days drew as blank glyphs and pushed today off the right of a phone screen.
`blocksByDate()` therefore takes no "now" argument at all — it scores every hour it is
given, and `visibleDates()` alone decides what is drawn. Each cell's `title` reports every
block's sum and, when fewer than six hours were scored (a null cloud figure, a short
response), how many were counted.

"Today" comes from the response's `utc_offset_seconds` (`localToday()`), **not** the
browser clock, so a hand-typed `timezone=` in the extra params moves the today column with
it. Column headers carry no weekday — just the stacked date (see the packing note above).

Grid lines are two weights, and the distinction is deliberate. Every column gets a hairline
`--grid` (`#eef1f4`, lighter than `--line`) so four glyphs in open space do not bleed into
the next day; **today** gets a 2px rule down the full height — the same `.daybreak` idiom
`astro-score_readable.html` uses at date boundaries — dividing what happened from what is
forecast. That heavier rule is only applied when a past column actually precedes today,
i.e. when 從今天開始 is unticked; as the first column it would just double the label
column's own border.

### astro-score_daily.html: the rows under the strips

**Four more rows under every bar**, and everything the
daily section above says still applies — same request per place, same `FETCH_POOL`,
same tabs, same 從今天開始, same one-night-across-two-cells reading. A stack is now
**six** fixed-height rows (the 1em bar, the two half-em strips, then the altitude marks
for A*, M42 and the moon) rather than three, and the cell carries **one more child after
both stacks**: the phase glyph, class `.phase` — **not** `.moon`, which would be
out-specified by `td.blocks .phase`'s ancestor selector and lose `.mark`'s font-size; a
cell holds two moon things now, so `phase` is the truer name anyway. The four rows are
this page's alone.

**Weekend columns are shaded**, header included: `weekendClass()` tags a date
`sat` or `sun` and `markBreak()` adds it to every cell of that column, Saturday a
shade under the grid's `#fbfcfd`, Sunday a step deeper; today's accent header wins.

**The three are geometry, with no weather in them, and that is the whole point.** The
strips weigh the sky and the subject together and so go blank on a cloudy night; a mark
reports only how high the subject got while the sun was below `DARK_SUN_ALT`, which is
as certain at day 16 as at day 1. So `blocksByDate()` takes the
visibility maxima **before** the `score === null` guard, deliberately — a mark standing
under a no-forecast `·` at the far right of the grid is the correct answer, not a bug:
the forecast ran out, the sky did not. The cells worth looking at are the ones with a
mark and no strip. Don't "fix" this by moving the two `Math.max` calls below the guard.

**The mark is a digit: `upMark()` = the tens of that dark-hour maximum**, so `6` means
"reached the sixties" and a blank means "never cleared the gate". It was a bare
`*` at first and the digit costs nothing, since the altitude was already being measured
to decide whether to draw anything — printing its leading digit says *how well* in the
character that used to say only *yes*. Three things to keep straight before changing it:
the range is **1–9 and never 0**, because the gate is 10° and 90° floors to 9, which is
what makes a blank unambiguous; **tens only, never two digits**, because the mark shares
the one character the bar above it is wide and 10° of resolution is already finer than
the question deserves (61° vs 68° changes no decision, 61° vs 21° changes the target);
and the point of it is that a row now **reads along as well as down** — `3 3 3 … 2 2 2`
is a target going out of season week by week, which a presence mark could not show. The
exact altitudes stay in the cell's `title`.

**The third mark is the moon, and it means the opposite of the two above it.** Same
`upMark()`, same measurement, inverted reading: a high purple or orange digit is a reason
to drive out, a high slate one is the reason not to. Nothing in the code tells them apart
— deliberate, since they are the same measurement — so `--moon` (#41607d, cool and dark
against the two warm band hues, 6.1:1 on white so it survives 0.65rem) is what carries
it. Three things not to undo:

- Its gate is **`MOON_UP_ALT`, not `TARGET_UP_ALT`** — the same 10° today, but its own
  constant. `blocksCell()`'s `marks` array carries a gate per row for exactly this. It
  used to be `MOON_KILL_ALT`, where the old altitude-only penalty saturated, so a slate
  digit meant "an hour scored zero on moonlight"; that reading is **gone** now that the
  penalty ramps to 30° and scales by phase. The digit is height only — read it beside
  the phase glyph.
- **The digit is the block's worst hour and the bar is its best**, and both are true: a
  block can carry a slate `8` and a tall bar at once, when the good hour was one the moon
  had not risen for. That pairing is the whole value of the row — a moonless window inside
  a moonlit night — and it is why this is not redundant with a score that already
  penalises moon altitude. Don't "simplify" it away on that argument. Read along a row it
  tells the same story: at 龍磐公園 the slate row ran
  `14 25 35 56 66 76 75 84 83 82 81 8· 7· 6· 4· 3·`, the moon climbing through full and
  then vacating the evening half as it began rising after midnight.

The phase glyph and the slate digit are the two halves of one question — how bright, and
how high — which is why they sit adjacent and why neither replaces the other. `.mark`'s font-size is **`th.label .api`'s
0.65rem**, matching the coordinate lines in the 地點 column on purpose: both are
secondary data read off the side of what they annotate, and at the bar's own 1.5rem the
digits competed with the glyphs they sit under instead of qualifying them.

- **`TARGET_UP_ALT` (10°)** is a threshold beside `DARK_SUN_ALT` and `MOON_FULL_ALT`:
  where a subject becomes worth pointing at. Retune it without touching the others. It has no counterpart on `astro-score_readable.html` or in `milkyway.py`.
- The altitude a digit rounds down is the block's max **while dark**, not the transit
  ceiling `gcMaxAlt()` reports: in late September A* transits ~+39° at 龍磐公園 but does
  it in twilight, so the marks there read `2` and `3` (+29° to +36°) rather than the `3`
  the ceiling alone would give every night. A target whose whole passage falls in
  daylight is correctly unmarked however high it climbs.
- **The two marks almost never light in the same block**, which is the strips' seasonal
  argument again and sharper: over a live 16-day response at 龍磐公園 all 32 blocks
  carried exactly one mark and none carried both — M42 reading `6` in the small hours
  with A* below the horizon, A* reading `3` then `2` in the evening with M42 at −9° to
  +5°. Orange under a day's **left** glyph, purple under its **right**. The digits also
  separate the two subjects at a glance: over Taiwan M42 marks in the 5s and 6s where A*
  marks in the 2s and 3s.

**The moon glyph is per cell, not per block** — the only thing a cell draws that is not a
per-block value, which is why `blocksByDate()` now returns a **day record**
`{blocks, moon, offset}` rather than a bare array, and why `blocksCell()` takes that record.
Two reasons, the layout one weaker: an emoji's advance is about twice a monospace
character's, so it cannot sit in the `1ch` a `.stack` is wide without overlapping its
neighbour, while the cell it spans is `2ch` and holds it. The real reason is that there
is nothing to say twice — the elongation moves ~12.2°/day on average and at most 14.3°
near perigee (swept over 400 days), under a third of the 45° each glyph covers. It is
drawn for the moon's **culmination** that date and **tilted** the way it looks then —
`moonFace()`, built from `brightLimbPA()`/`limbAsSeen()`/`moonHighest()`/
`glyphRotation()` copied **verbatim** from `pure_math/moon_phase.html`, whose 月相圖示
card is the same glyph with its working; keep the four in step. From Taiwan the tilt
stays within about ±30°: it is the season's slant of the moon's path on the meridian,
not the steep tilt of a crescent at the horizon, so a small wobble down a row is the
whole effect. The tooltip adds `culmination 09:40，亮邊朝太陽 250° (面向南方)`. Checked by
slicing both pages: 180 cells (Taipei, 龍磐公園, Sydney × 60 days) give the same glyph,
rotation and text as the card for that date. The glyph itself is display only, but phase is now an input to the
score too: `moonPenalty()` scales the moon's height by `moonIllum`.

The phase comes from `astroAt()`'s `moonElong` at that culmination — `mod360(moon.eclLon - sun.eclLon)`,
free because both longitudes were already computed — and **not** from
`moonIllumination()`, which the page now has for the score only. `moonOctant()` rounds rather
than floors, so each glyph is centred on its phase and covers ±22.5°: 🌕 means "within a
day and a bit of full", not "somewhere past full". `MOON_NAMES` is `milkyway.py`'s own
eight-name vocabulary, but reached from the octant rather than from
`moon_phase_name()`'s illumination-plus-waxing test, so the two can disagree by one step
within a degree of a boundary — expected, and nothing computes from either. The glyphs
are the facing-south set (🌒 lit on the right) and the rotation does the rest: facing
north below the equator is a half-turn, which for these shapes is the mirror, so there
is no second set.

**The 月出月落 row (`.riseset`) sits between the marks and the phase glyph**, per
cell like the glyph: that date's moonrise then moonset hour, four characters with
no gap — rise in `--rise` (#cf4b1e, vermilion: redder than `--orion`, more
orange than `--err`), set and every `--` in plain `--fg`. It covers the **whole
local date, 00:00–24:00, not the two block windows** — the one-night-across-two-
cells reading does not apply to it, and a waning moon legitimately reads `1403`
(left is the *rise*, not the earlier time). `moonRiseSet()` sweeps the date at
10 minutes and bisects each sign change of altitude − `moonRiseSetAlt()`, which
is Meeus ch. 15's `0.7275·parallax − 0°34′` (≈ +0.125°: upper limb, refraction,
lunar parallax) — the **only** place on the page that corrects for either;
`altAz()` stays geocentric. A date has at most one of each; a crossing at
exactly 24:00 belongs to the next date. `riseSetHour()` **rounds** (half past
up) rather than floors, matching the on-the-hour series, so **23:30+ prints
`24`**, deliberately — `00` would read as the date's small hours. Checked against
CWA `A-B0063-001` for 4 counties × 180 days: presence identical on all 1,440
events, times within ±2 min, hour digits differing only on :29/:30 edges.
**CWA's 澎湖縣 records were ~14 h off every other county** in that window
(2026-12-16 rise 01:57 vs ~11:15 elsewhere) — a CWA data fault, not ours; don't
"fix" the page towards it.

The marks take their hue from CSS (`.mark.gc` → `--milky`, `.mark.m42` → `--orion`),
never an inline style — unlike the strips, whose colour *is* their value. Colour here
identifies the **subject** and the digit carries the **number**: two channels doing one
job each, rather than hue doing both badly.
`.mark` and `.moon` both carry a fixed height for the same reason `.bar` and `.under` do:
an unmarked block is an empty span, and an empty block box generates no line box, which
would shorten one stack and pull its neighbours' floor out of line.

There is no test command, so this was checked the mechanical way: slice the inline
`<script>` from `"use strict";` to the `* Presentation` banner for the DOM-free half,
add a ~40-line DOM stub (`createElement`/`classList`/`appendChild`/`insertRow`) to reach
`blocksCell()`/`buildTable()`, and `node` both against live Open-Meteo responses.
**594 assertions**: octant boundaries and wrap, seven published 2026 new/full/quarter
instants landing in the right octant, one synodic month advancing `0..7` with no skips,
the 14.32° drift figure above; every block's `dark`/`gcNight`/`m42Night` at 龍磐公園 and
大武崙砲台 re-derived by brute force off the hour list, and marks observed under blank bars and under a `·`; and
each stack's rows in the order `bar,under,under,mark,mark,mark` with A* above M42 above
the moon, exactly one phase glyph per cell as the cell's last child, and three marks per
stack across a whole built table; and `upMark()`'s tens mapping at the gate, at each
boundary and at the zenith, a 0.01° sweep confirming one character always in `1`–`9` and
never `0`, every drawn digit equal to `upMark()` of its own block's maximum with nothing
drawn below its own gate, and (under the old altitude-only penalty, no longer true)
every moon digit carrying a saturated `moonPenalty()`.
Re-run it when touching either page.

### astro-score_map.html

**`astro-score_daily.html`'s cell, one date, on a map.** It is a fifteenth demo page and
is **not yet counted** in the duplication table's "N of the 14" figures — read it as
follows when editing a row there:

- **Copied verbatim from `astro-score_daily.html`**: the whole block from the
  `* Astronomy` banner through `modelsFromParams()` (astronomy, score, bands,
  `blocksByDate()`, `seriesKey()`), spliced in unchanged, comments and all — so it is in
  the Meeus, `GC_`/`M42_`, `astroScore()` and block-folding rows exactly as the daily page
  is. `blocksCell()` is the daily copy building a `<div class="blocks">` instead of a
  `<td>`, **cut down to the green bar and the blue ClearScore strip** — the Milky/Orion
  strips, the three altitude digits and the phase glyph made every card twice as tall
  and the island unreadable, so they live only in the cell's `title` here. The cell
  CSS is the daily `td.blocks` CSS with the `td` dropped and the `.mark`/`.phase`
  rules gone. Change the bar or the blue strip on one page, change it on the other;
  don't put the dropped rows back on the map.
- **From `pure_math/galactic_center.html`**: the time + location form —
  `zoneOffsetHours()`/`nowValue()`/`utcFromForm()`/`placeFromForm()`/`offsetFromForm()`,
  the `.timerow`, the **now** button. The time box's **date** is the day every card shows;
  the time of day only labels it.
- **Request**: `buildUrl`/`fetchForecast`/`settledPool`/`reverseGeocode` verbatim, but
  `defaultParams(lat, lon, date)` sends **`start_date=end_date`** instead of
  `forecast_days`/`past_days` — one day, ~1 KB a place. Open-Meteo allows ~92 days back
  to 16 ahead and answers outside that with an HTTP 400 whose `reason` the cards and the
  meta line show as-is. `cachedForecast()` keeps **successes only** for 10 minutes keyed by
  URL, which is what makes a pill click free: it puts 輸入 on a saved spot's exact
  coordinates, whose URL is already cached.
- **Copied verbatim from `astro-score_readable.html`**: the light-pollution atlas block,
  from its `Light pollution` banner through `lpKey` — a fourth copy for the atlas row of
  the duplication table. It is there for one number: the **輸入 card's bortle**, which is
  computed (`loadInputBortle()`, `lpAppBortle()` of Lorenz's SQM — the readable page's
  app Bortle) because 輸入 is wherever the user just pointed; every saved spot's card
  shows the figure typed into `places.js`. Deferred and never awaited like the place
  name, guarded on `PLACES[0]` still being that coordinate, and patched into the card in
  place (re-measured, not rebuilt) so the layout does not reshuffle when it lands. Its
  hover text carries SQM / LP Zone / LP Bortle. Lorenz's credit is in the card key.
- **Location box = 輸入 (`PLACES[0]`)**, as on the daily page: the submit handler does
  `setInputPlace()`, geo/map-pick only fill the box (the daily page's short copies plus
  `markActivePlace()`). It **does** have pills, but for `PLACES.slice(1)` only — a 輸入
  pill would always be pressed. When 輸入 moves the map re-centres on it; a date change
  leaves the view alone.
- **The map** uses `places.js`'s Mercator four and `MAP_*` constants (imported, not
  copied) over **Esri `Canvas/World_Light_Gray_Base`** (keyless, max z16) — not OSM, for
  `light_pollution_map.html`'s reason, and light rather than dark because the cards are
  white. Handlers are the `pickOnMap()` shape with two differences: a tap **raises a card**
  and moves nothing, and **pointer capture waits until the press is a drag**, because a
  captured press delivers its click to the map and a tap on a card's name would never
  open the link; a click after a drag is swallowed instead.
- **`layoutCards()`** runs once per zoom level in world pixels (a pan only translates, so
  cards cannot shuffle under the finger): 輸入 first, then pins in order of how few
  neighbours they have, each card taking the free spot needing the **shortest leader
  line** while covering no other card and no other pin. At the fit-all zoom over Taiwan
  most cards go out on lines — 22 cards of ~75×150 px over a 330 px island — and that is
  expected; zoom in to untangle.

### astro-score_summary.html

**`astro-score_daily.html` in words**, Traditional Chinese, for tonight and the
six nights after it — a sixteenth demo page, also **not yet counted** in the
duplication table. Its inputs are `astro-score_map.html`'s **minus the pills** (time box + 輸入
location, geo, map pick), and it has **no 雲量來源 tabs and no meta line** —
the page is for reading, so cloud is fixed to `DEFAULT_MODEL` and `#meta`
shows only while fetching or on failure (`setStatus()`). **On load it tries 使用目前位置
first** and opens on the device's position; on any failure, or after `GEO_WAIT_MS` (15 s —
the geolocation timeout does not run while the permission prompt is open), it fetches
`places.js`'s 輸入 instead. The other pages still open on `places.js`. 輸入's reverse-geocoded
name goes into the ① sentence (就您所在的位置（臺北市內湖區）來看) instead,
redrawn by `loadInputPlaceName()` when it lands. Its form/request functions are
the map page's copies; the astronomy and score block is the daily
page's, verbatim, plus `MOON_NAMES`/`moonOctant()`/`moonGlyph()` and
`clearScore()`. Change those on the daily page, change them here.

Two steps per night, in that order, and the order is the point:

- **The moon sets the window** (`nightSky()`, a 5-minute sweep from local noon
  to noon at 輸入): dark is `DARK_SUN_ALT`, a window is dark **and** moon below
  the horizon, and under `MOON_IGNORE_ILLUM` (15%) lit the moon is ignored.
  `moonSentence()` has the user's two sentences — waning: 「因為是滿月後的日子
  ……今天只能拍照到 X（月出）」; waxing: 「因為慢慢接近滿月……必須等到 X（月落）
  之後」 — plus near-new (all night), up-all-night (no window) and a generic
  list of spans. Sentence times are computed at 輸入 only; across Taiwan they
  differ by minutes.
- **ClearScore ranks the spots** (`clearByNight()`): per spot, the mean of
  `100 − cloud_cover` over the hours that are shootable *at that spot*; ties by
  best hour, then `places.js` bortle. A night with no moonless dark hour at
  all falls back to every dark hour and says so (`moonlit`) — counted from
  geometry before the null-cloud guard, so a night past the model horizon is
  not mislabelled moonlit. 輸入 is dropped from the ranking when it sits on a
  saved spot's exact coordinates.
- **Tonight is three numbered lines**: ① the moon sentence, ② `clearVerdict()`
  of the top spot's mean ClearScore (>90 雲很少, <80 雲太多, else 看運氣), ③
  `astroVerdict()` of that spot's **mean AstroScore** over the same hours ② averages (`astro` in
  `clearByNight()`, moon penalty included; >90 非常適合, <80 不適合 — ②'s floor, so 雲太多 always reads 不適合 — else 看運氣).
  Tonight's ② ranks **only 輸入 + the 9 saved spots quickest to drive to**
  (`nearestSpots()`, `NEAR_SPOTS` = 10; when 輸入 sits on a saved spot, that
  spot stands in for it at 0 s), worded
  「依照您目前的位置，依照行車距離最快的 N 個地點，最好的選擇是 …」 (the user's
  wording), each line giving its 車程. The drive times are **one OSRM `/table`
  call** from 輸入 to every `PLACES` row (`driveTimes()`, `driveUrl()` —
  `osrm/osrm_travel_time.html`'s request, `lon,lat`), awaited beside the
  forecast pool and cached by URL like it. A spot with no route or snapped more
  than `SNAP_BAD_M` (5 km) away — 柚子湖 on 綠島, from anywhere on the main
  island — sorts last. **If OSRM fails, ② falls back to haversine
  `distanceKm()`** and says 「直線距離最近」 with 距離約 N 公里 per line, which is
  how it worked before; a dead demo server must not cost the page its ②. From
  內湖 the two orders picked the same first five; from 合歡山 they differ completely
  (drive: 新城 → 大安 → 王功 → 壽豐 → 後龍; straight line: the east coast across
  the Central Range). The week lines still rank every spot.
  Thresholds are the user's; keep them. Each later night is **one line**
  (top three spots + `verdict()`), with no moon sentence. There is no
  week's-pick section, no `.sub` intro, no `<details class="explain">` and no
  request-URLs panel — all removed at the user's request; the page is the form
  and the text. The form itself sits in a `<details class="settings">`
  (時間與地點設定), **closed by default**, so the page opens on the text.

"Tonight" is the time box's date, or the day before **before 06:00**
(`TONIGHT_FROM_HR`) — a morning visit plans the coming evening. The request is
`start_date` → `start_date + NIGHTS` (noon-to-noon nights need the next day's
small hours), clamped to today + 15 (`FORECAST_MAX_DAYS`), past which
Open-Meteo answers HTTP 400; nights beyond it still get their moon sentence and
say they are outside the forecast. Checked by driving the whole inline script
under a small DOM stub against the live API, and by sweeping `moonSentence()`
across a full lunation.

`milkyway.py` scores each upcoming hour for Milky Way astrophotography at a `lat,lon`.
No API key — Open-Meteo's free tier is keyless (10,000 calls/day), so there is nothing to
read from `config.yml`. It queries `hourly=` cloud/moisture variables with
`&models=ecmwf_ifs025,gfs_global,jma_seamless,icon_global`, which suffixes every series with
its model name (`cloud_cover_gfs_global`) — and not every model publishes every variable
(of the four, **only gfs returns `visibility`**; `precipitation_probability` is null for
jma), so `_hour_vars()` fills gaps from the ensemble mean, which for `visibility` means
gfs on its own. The model list is shared with `open_meteo/open-meteo.py`, both
`open_meteo/open-meteo*.html` pages and both `astro_score/astro-score_*.html` pages, and
its order is the order rows/tabs appear in, so keep the four in step across both folders. `jma_seamless` rather
than `jma_msm` is deliberate: MSM is 0.05° ≈ 5 km over Taiwan but its domain stops near
22.4°N/120°E and it runs dry after ~3 days, and outside either bound the key is **missing
from the response entirely**, which `fetch_forecast()` would reject; `jma_seamless` is
identical to MSM where MSM reaches and falls back to GSM elsewhere, so the key always
exists. Suffixing only happens with two or
more models; a single-model `MODELS` returns bare keys and would silently score every
hour as a perfect sky, so `fetch_forecast()` validates the response shape. `sky_quality()` is scored per model and
averaged; the spread across models plus forecast lead time drives the 信心 column, which
is intentionally a separate axis from the score. Astronomy (sun altitude, moon
altitude/illumination, galactic core altitude) is computed locally with Meeus
low-precision series rather than fetched — Open-Meteo offers only sunrise/sunset and
`daily=moon_phase`. Because `forecast_days` starts the series at 00:00 local, `score_hours()`
drops hours before the current one. When tuning the formula, sanity-check both ends:
Taiwan in monsoon season should score near zero, and a pristine site (e.g. Atacama
`-24.6,-70.4`) should reach ~100%.

## light_pollution specifics

Two pages, `binary-tile.html` (listed as **binary tile**) and `light_pollution_map.html`
(**light pollution map**), and **no script** — the second folder after `bigdatacloud/`
with nothing to run. The call is one `GET` for a static file plus about twenty lines of
arithmetic, so a Python version would demonstrate nothing.

The two answer different questions, which is why both exist: `binary-tile.html` is
**one point, all the working**; `light_pollution_map.html` is **where, at a glance** —
the same atlas as a picture you can pan. Don't merge them, and don't grow a step table
on the map page: the decode is one click away and that is where it belongs.

It is the light-pollution block of `astro_score/astro-score_readable.html` on its own, and
the two are **parallel implementations — change one, mirror the other**. What differs is
purpose: that page wants three constants and hides the working; this one *is* the working,
printing the tile address, the grid point, the raw bytes and each derivation as its own
row. See the astro_score section above for the byte format, the SQM/Bortle/LP-Zone
provenance and why Bortle sits under SQM rather than replacing it; it is documented there
because that is where the code has to keep working, not here.

Two things this page has that `astro-score_readable.html` does not:

- **Year buttons** (`LP_YEARS`, newest first, default `LP_YEARS[0]`). The atlas is
  published annually and old years stay put, so the same point can be read from 2016
  through 2025 — a snapshot becomes a trend. 合歡山 goes SQM 21.51 → 21.37 and
  artificial glow 0.57× → 0.78× natural over that span, crossing LP Zone 3a → 3b while
  **Bortle reads "4" for every single year** — the clearest demonstration in the repo of
  why the Bortle row is drawn under the SQM one.
- **A latitude guard**, rejecting anything outside 65°S–75°N *before* fetching, because
  there is no tile row to ask for. `astro-score_readable.html` returns null there instead;
  this page has to explain itself, since the tile lookup is the whole subject.

The tile cache is keyed by **URL, not by tile id**, so switching year refetches while
switching location within one 5° square does not. `astro_score`'s cache is keyed by tile id
because it only ever reads `LP_YEAR`.

### light_pollution_map.html

**Two files from the same atlas, doing two jobs.** The picture is Lorenz's *rendered*
tiles, `image_tiles/tiles<year>/tile_{z}_{x}_{y}.png`; the number beside the marker is the
*binary* tile this folder already decodes. A rendered pixel can only be read back to the
band it came from, so the reading never comes off the picture — which is also why the
colour under the marker and the SQM in the card cannot disagree.

**Why not lightpollutionmap.info**, which is the obvious map to copy. Its overlays are
GeoServer WMS tiles (`LAYERS=PostGIS:SB_2025`, EPSG:3857) on its own server, and its help
FAQ #20, headed *"We want to use your WMS/WMTS service"*, answers with "download the
GeoTIFFs, or contact me" rather than a URL. Its `/tiles/wms` path 403s from any other
origin; `/geoserver/wms` does answer, with `Access-Control-Allow-Origin: *`, so it *would*
work — and is not ours to spend. The science under it is public (NASA Black Marble,
Falchi/Cinzano), his rendering is not, so this page goes to the public sources instead.
**Do not "fix" a slow tile by pointing it at lightpollutionmap.**

Tile sources, all keyless and CORS-clean, so the page works off `file://`:

- **`LP_IMAGE_URL`** — the atlas, one layer per `LP_YEARS` entry plus `LP_TREND_URL`
  (his 2013–2025 trend: red rising, blue falling, white not significant). Two quirks
  taken from the Leaflet options on his own viewer and reproduced by `TileGrid`: the
  images are **1024 px**, i.e. tile z is map zoom **minus 2** (`offset: 2`), and the
  deepest z published is **6** — map zoom 8, ~600 m/px. Past that the page stops
  fetching pictures and paints the atlas itself (next paragraph). A **missing tile is
  ordinary**, not an error: outside the covered latitudes the file is simply absent, so
  each layer names a filler (`black.png`, `white.png` for the trend) the way his viewer
  does. Anything else leaves holes in the sea.
- **NASA GIBS** — the official keyless imagery service, for the raw radiance the atlas is
  modelled *from*. Path order is **`{z}/{y}/{x}`**, not `{z}/{x}/{y}`, and the projection
  caps at **zoom 8** (a z9 tile is a 400, not a blank). Two products, because that is what
  is public: `VIIRS_Black_Marble`, the cloud-free annual composite, which GIBS publishes
  for **2012 and 2016 only** — hence two entries and no 2025, unlike lightpollutionmap's
  own dropdown, which renders NASA's annual composites itself — and
  `VIIRS_NOAA20_GapFilled_BRDF_Corrected_DayNightBand_Radiance`, **one night at a time**
  from 2018 on, which is the only current data going. That last one is the only layer with
  a date, so `#viirsdate` is shown only for it (`overlay.dated`), its date is part of the
  tile key (or changing it would leave yesterday's tiles up), it defaults to
  `utcDate(GIBS_LAG_DAYS)` because GIBS runs a night or two behind, and a date outside
  2018‑01‑05…today is refused rather than left to 404 silently.
- **Basemaps**: Esri's `Canvas/World_Dark_Gray_Base` (the default), `World_Topo_Map` and
  `World_Imagery`, plus OpenStreetMap and none. **The default is deliberately not OSM.**
  Its tiles are volunteer-run for map users, and a pannable map off `file://` sends no
  Referer — a few minutes at z13 earns the *"Access blocked — app is not following the
  tile usage policy"* tile in place of a map, which is exactly what happened here.
  `pickOnMap()` stays on OSM because it asks for one screen once; this page pans, so it
  opens on Esri's dark canvas, which is also the better ground for an overlay. **CARTO
  was tried and rejected**: its keyless tiles still answer `HTTP 200`, but every one is
  stamped "API KEY REQUIRED" — a 200 is not a working tile, and only looking at the map
  caught it. Each basemap carries **its own attribution string**; do not hard-code one.

**Past zoom 8 the overlay is drawn here, not fetched** (`AtlasLayer`, `LP_PNG_MAX_ZOOM`).
Upscaling a z6 PNG by 32 is a smear, and the data is not that coarse: the binary tile
holds a value every 30 arcsec, which at zoom 13 is ~25 screen pixels a cell. So the canvas
is painted from the same bytes the marker is read from — the picture and the number can
then not disagree even in principle, and the info line says `(30″ grid)` rather than
`(upscaled)`. Four things in that painter are load-bearing:

- **`decodeGrid()`** sums the whole tile's deltas once (up column 0, then across each row)
  into an `Int32Array`, because `decodePoint()`'s per-point walk is `O(ix+iy)` and a
  screenful of it would be minutes. The two **must** agree — the test suite checks 400
  random points — since one draws and the other reports.
- **Bilinear, not nearest**, and what is interpolated is the **compressed value**, i.e.
  log brightness: the quantisation is logarithmic, so a linear blend there is the even
  one. Nearest-neighbour is the honest-looking wrong answer — it draws a modelled
  continuous field as a mosaic of 0.9 km squares, which no published view of this atlas
  shows. The palette stays **banded**, so what appears is smooth contours, the atlas's own
  colour key. The marker is unaffected: a reading is still the nearest grid point.
- **`sample()` takes global grid indices**, not tile-local ones, so the four neighbours of
  a pixel may sit in different 5° tiles and it just works at a tile seam.
- Drawing is **synchronous against `gridCache`** and missing tiles are fetched in the
  background, then `render()` again; a failed tile is cached as `null` and left
  transparent. A pan must never block on a 65 KB download.

`LP_ZONE_COLORS` is sampled out of Lorenz's published `colorbar.png`, so a legend swatch
is the colour on the tile rather than an approximation — and it is the same palette the
canvas paints with, which is why crossing zoom 8 does not change the colours.
`markLegend()` lights up the band the marker landed in — the one thing a legend beside a
number can do that a printed key cannot.

The layers each carry a `year`, and **switching layer re-reads the marker** with it: pick
2016 and the number follows the picture. The three layers with no year of their own
(trend, VIIRS, none) read `LP_YEARS[0]` and the legend note says so.

Everything else is the repo's usual furniture: the location box, 📍 使用目前位置,
🗺️ 在地圖上點選 and the saved-spot pills are the standard copies (see the duplication
table). The picker overlaps a click on the page's own map, and is kept anyway so the
location row is the same on every page. Three things not to undo: the map **box stops where the phone sheet starts** (`inset: 0 0 62vh 0`), because
the view centres on the middle of the map element and a full-height box would centre on a
point hidden behind the sheet; a **tap moves the marker** rather than recentring, unlike
`pickOnMap()`'s fixed crosshair, since sliding the map out from under your finger answers
about a different pixel; and the in-map controls carry a `z-index` because the tile layers
are appended by script and would otherwise paint over them.

The `#lat=…&lon=…&z=…&layer=…&base=…&o=…&mlat=…&mlon=…` hash is written with
`replaceState` (one history entry per pan would make Back useless) and read **once**, at
load, before the first draw — a `hashchange` listener would fight the pan that wrote it.

There is no test command, so the way this was checked is the mechanical one the
`cwa_opendata` pages use: a ~90-line DOM stub (`getElementById` validated against the
ids actually in the markup, plus `createElement`/`classList`/`Image` and enough of a
`<canvas>` to read the painted pixels back) is enough to `new Function(...)` `places.js`
and the whole inline script together and drive them against the live tiles — **56
assertions**: the opening tile requests (the centre atlas tile is `tile_6_53_27`; the
basemap comes at the map zoom and is not OSM), 合歡山 reading **SQM 21.37 / 3b / Bortle 4
/ 0.78×** in 2025 and **21.51** in 2016 — the numbers this folder's README publishes —
the year switch, every basemap carrying its own attribution, the VIIRS years and the
nightly date box (including a refused out-of-range date), `decodeGrid()` against
`decodePoint()` at 400 random points, `sample()`'s indexing, that zooming past 8 fetches
**no** further PNGs and paints the marker's own zone colour under the marker, a malformed
box, a latitude off the atlas, and the hash. Re-run it when touching either page.

## pure_math specifics

The astronomy of `astro_score/` pulled out one formula per page, and the **only
folder with neither a script nor an API call**: `galactic_center.html`,
`orion_nebula_m42.html`, `sun_phase.html` and `moon_phase.html` are numbers in,
numbers out. Each is one block lifted out of
`astro_score/astro-score_readable.html` — the 銀心/銀心 (max) rows, the
M42 (°)/M42 (max) rows, the 太陽 row, the 月亮/月相 rows respectively — shown with
**every intermediate printed** instead of folded into a grid cell. They exist so the
readable page's computed rows can be checked: when it draws 太陽 −6.6° for an hour,
this is where the eight lines that produced the number are visible.

**`orion_nebula_m42.html` is `galactic_center.html` with one pair of constants
changed** — `M42_RA`/`M42_DEC` (83.82208, −5.39111 — J2000 05h35m17.3s,
−05°23′28″) in place of `GC_RA`/`GC_DEC`, `gcMaxAlt()` renamed `m42MaxAlt()`, and
the 銀心 labels renamed M42. **Every line of arithmetic is byte-identical**, so the
two are parallel implementations and a change to one belongs in the other. That is
most of what it demonstrates: a fixed equatorial position needs no ephemeris, so
the coordinate pair is the entire difference between one catalogue object and the
next. Being at δ = −5° rather than −29° it also makes the `(max)` row worth reading
twice — M42 transits at ~59° (大武崙砲台) to ~63° (龍磐公園) over Taiwan where the
core reaches only ~36° to ~39°.

It is, though, **the one formula in this folder with no `milkyway.py`
counterpart**: the Python has no M42 and is not the place to add one, since
`sky_quality()` scores neither target. So the folder's standing verification
recipe does not reach it — it is checked instead against `milkyway.py`'s own
`alt_az()`/`local_sidereal_time()` fed the M42 pair by hand, and against the two
`astro_score/` pages, which must agree with it exactly (300 random
(instant, place) pairs, identical to 1e-12). Don't add a third object: the point is
made, and a further copy of the same eight lines would be maintenance with nothing
new on screen.

The place-name line and the map picker's tiles are not a counter-example to that:
they are UI helpers for the location box, not the page's subject — see the rule in
the demo-pages section. With no network at all these pages print every number
exactly as before and simply omit the name.

Pages are named after the **quantity computed**, not a script (there is none) and
not the folder (there are four of them) — the third naming case in this repo,
after `astro_score/`'s folder-named forks and `bigdatacloud/`'s endpoint-named
page. See the duplication table above before editing any of them.

Each page is `bigdatacloud/reverse-geocode.html` with a **time field added above
the location row** and the output panes swapped: `.card` headline values and a
step `<table>` in place of `.url` and `<pre>`. The order is deliberate and matches
the Open-Meteo pages' rule for the location box — time, then location, then
Compute, so the two fields anyone actually edits sit next to the button.

**The time box is local wall time at the location, and the offset is computed from
the longitude, not looked up.** `zoneOffsetHours(lon)` is `round(lon / 15)` — the
sun crosses 15° an hour — which puts every `places.js` spot on **UTC+8**,
Taiwan's real offset. `<input type="datetime-local">` carries no zone of its own,
so `utcFromForm(offsetHours)` parses the value as if UTC and then subtracts the
offset; **the browser's zone is never consulted**, so a coordinate plus a reading
means the same instant on any machine. The `#zone` span beside the field shows what
was assumed and the meta line prints both readings (`12:36 UTC+8 (= 04:36 UTC)`).

Ordering is therefore load-bearing: **the location must be parsed before the
time**, since its longitude is what decides which instant the reading names. The
submit handler and `resetDefaults()` both do location first, and `offsetFromForm()`
exists so the `now` button can still fill the box sensibly when the location is
malformed (the submit handler is what reports that). Changing the location keeps
the reading and moves the instant — "22:00 at whichever spot" is the intent, not
"the same instant relabelled".

This was UTC at first and it read badly: a picker showing a time that is not your
wall clock is friction on a page meant to be poked at. **It is the solar zone, not
the legal one**, and the limit is contained — real zones are legislated, so
geometry disagrees wherever a country spans many meridians (western China), keeps a
neighbour's clock (Spain) or sits far from its own (Iceland at −22° gets `UTC−1`
here, but runs `UTC+0`), and there is no DST. Since the offset only *labels the
input* and everything downstream runs off the UTC instant, a wrong zone shifts the
wall-clock reading by an hour or two and **leaves every angle exact**. Don't "fix"
it with a table of zone boundaries — that is a dataset, and this folder computes
rather than looks up. `astro-score_readable.html` faces the same problem from the
other side: Open-Meteo hands it local wall time plus `utc_offset_seconds`.

The submit button is a formality and the pages say so: `change` on either field
recomputes (`input` is deliberately *not* wired — it would flash a parse error
after every keystroke of a half-typed coordinate), a place button recomputes, and
the initial `requestSubmit()` at the end of the script means a page shows an answer
the moment it opens. There is nothing in flight, so unlike the API pages the
handler is not `async`, disables nothing and needs no `try/finally`.

`working(utcMs, lat, lon)` is the shape all three share: it returns
`{cards, rows}` — the answer, then the arithmetic — and `rows` is a flat list where
`{stage}` starts a group and `{label, sym, val, note}` is one quantity. The `note`
column holds the formula and is `display: none` under 640px, which is why nothing
load-bearing may go in it. Values are ASCII-minus and copy-pasteable; the
typographic `−` belongs to the formula column and the prose.

Two things the pages compute that no `astro_score/` file does, both display-only:
`degToHms()`/`degToDms()` (RA as `17h45m40.0s`, Dec as `−29°00′28″` — the form an
atlas quotes, shown beside the decimal degrees) and `COMPASS`/`compass()`, which
turns an azimuth into 朝西南 because nobody reads a bearing at a glance. Neither has
a Python counterpart and neither feeds a number.

`sun_phase.html` adds `twilightBand()` — the conventional 0/−6/−12/−18 boundaries —
as **context only**. Nothing scores against it: `astro-score_readable.html` reduces
the whole question to `DARK_SUN_ALT` (−10°), and `milkyway.py` ramps its darkness
term over −18°..−12° instead. Showing the standard bands next to the page's own
threshold is the point; do not make the threshold *be* one of them.

`moon_phase.html` also draws a **月相圖示** card: the nearest of the eight
`MOON_GLYPHS` (`moonOctant()`, copied from `astro-score_daily.html`, which
now also copies this page's `brightLimbPA()`/`limbAsSeen()`/`moonHighest()`/
`glyphRotation()` to tilt its own glyph — keep all of them in step), always the facing-south set, CSS-rotated by
`glyphRotation()` so the lit side points along `limbAsSeen()`. It is drawn the
way an almanac prints it, **not** as the sky looks at the instant: phase and
angle are taken when **the moon is highest on the time box's date**
(`moonHighest()`, 10-minute sweep refined to 1 minute, same solar-zone offset as
the rest of the page) — one picture all day, and the moon on the meridian, which
is what makes "facing south" true; on the ~monthly day with no transit it lands
on 00:00/24:00, deliberately, and the angle is
the bright limb's position angle (`brightLimbPA()`, Meeus 48.5 — place- and
hour-independent) read **facing the meridian**: south north of the equator
(`360° − χ`, west on the right), north south of it (`180° − χ`, east on the
right), clockwise from up. The card reads `culmination 14:56，亮邊朝太陽 250° (面向南方)`.
It used to be the moon→sun direction seen facing the moon at the instant, which
swung with the hour and could not be compared with a printed calendar — don't
put that back. A half-turn of these shapes is a mirror, so that one rotation
also covers the southern hemisphere — don't add a flipped set. Display only,
like the page's other extras.

`moon_phase.html` is the largest of the three because the phase needs the sun:
`sunPosition()` is there for `moonIllumination()`'s elongation, not for anything on
the horizon. It also prints 黃經修正 — the 14 periodic terms summed, up to about
±7° — which is the number that explains why the lunar series needs fourteen terms
where the solar one needs two.

Accuracy is the series' and no more: sun ~0.01°, moon ~0.3° in longitude, **no
refraction and no lunar parallax**, so a horizon altitude can be a degree out.
That is well inside "is it dark" and "is the moon up", which is all `astroScore()`
asks. The READMEs say so; these are not an ephemeris.

Verified against `milkyway.py` across 24 (instant, place) combinations — Taiwan,
Atacama, Reykjavík, 1970 to 2099 — every angle agreeing to within 1e-13° and every
phase name matching exactly, plus a no-NaN sweep at both poles and the equator.
`orion_nebula_m42.html` has no Python counterpart to compare against, so it is
checked the same way with `milkyway.py`'s own `alt_az()`/`local_sidereal_time()`
fed M42's pair by hand — JD, LST, altitude, azimuth and the ceiling identical to
nine decimals at four (instant, place) combinations.
Re-run that comparison when touching the astronomy in any copy. There is no test
command, so the way to do it is mechanical: slice each page's `<script>` from after
`places.js` down to the `* Formatting` banner (everything above it is DOM-free),
append an `export {...}`, and `node` it against a `uv run` harness that
`sys.path`-inserts `astro_score/` and imports `milkyway` — that catches a drifted
term, which eyeballing two 14-term series does not. Slicing at `* The form` instead
gives you `working()` for a NaN sweep.

## osrm specifics

Driving time from one start to every `places.js` spot: `osrm_travel_time.html`
(listed as **osrm travel time**), **no script** — like `bigdatacloud/`, the call
is one keyless `GET`. It is a seventeenth demo page and, like the two newest
`astro_score/` pages, **not yet counted** in the duplication table's figures.
Read it as `open_meteo/open-meteo.html` with the request swapped:

- **Copied verbatim from `open-meteo.html`**: the whole `<style>` block (plus a
  `table.times` block of its own), `.locrow`/`.place`/`.places`,
  `markActivePlace()`/`buildPlaces()`/`useCurrentPosition()`/`pickFromMap()`
  (the 9-pill-page byte-identical copies), `show()`'s URL-box half,
  `reverseGeocode()`/`appendPlaceName()` (one doc comment reworded: no grid
  point, a snapped start instead), and the submit handler's shape. It is in
  those rows of the duplication table as an extra copy.
- **Its own**: `buildUrl(origin, dests)` / `fetchTable()` — the request-core
  shape against `router.project-osrm.org/table/v1/driving/`, returning errors
  rather than throwing (OSRM sends CORS on its HTTP 400 too, so the
  `{"code","message"}` body is readable). `ok` is `resp.ok && code === "Ok"`.
  `originFromForm()` is `paramsFromForm()`'s location half, same error text.
- **Origin is the box (= 輸入, `PLACES[0]`); destinations are
  `PLACES.slice(1)`**, all in **one** request (`sources=0`). Pressing a saved
  spot's pill makes it the start, so its own row reads `0h00m`.
- **`lon,lat`**: OSRM's coordinate order is the reverse of every box and of
  `places.js`. `buildUrl()` is the only place that swaps; don't swap elsewhere.
- **`destinations[i].distance` is the snap**, how far OSRM moved a point to
  reach a road. `SNAP_WARN_M` (300 m) flags "the last stretch isn't counted";
  `SNAP_BAD_M` (5 km) flags "not the same place". 柚子湖 (綠島) is the case for the
  second: OSRM won't snap to small disconnected road networks, so it lands
  ~35 km away on the Taiwan coast. 依時間排序 sinks those rows and null
  (no route) rows to the bottom. It re-sorts `lastRows`; it does not refetch.
- **Fetches once on load**, like `astro-score_daily.html`. The demo server is
  fair use (~1 req/s, no key, no quota published, blocks abusers), so one
  request per Fetch is the rule; don't pool or split it per destination. A
  browser can't set `User-Agent`, which the policy asks scripts to.
- The demo server runs `driving` only and rejects every `exclude=` with
  `InvalidValue`, which is why there is no extra-params box.
- Free-flow OSM speeds, no traffic; mountain roads (拉拉山, 合歡山) read short.

Checked in the browser pane over `http://localhost` against the live server:
23 rows on load matching a Python run of the same URL, pill click, sort
toggle, a malformed box, an HTTP 400, and the phone layout (the table
scrolls inside `.tablewrap`; the page does not).

## meteoblue specifics

`meteogram.html` (listed as **meteogram**), **no script and no request**: the
user's choice, after weighing meteoblue's keyed API. Fetch only rebuilds three
`<a target="_blank">` links to meteoblue's own pages — `forecast/meteogramweb/`
(the All-in-One meteogram), `forecast/multimodel/`, `outdoorsports/seeing/` —
and the user opens them. It is an eighteenth demo page, **not yet counted** in
the duplication table, and reads as `osrm/osrm_travel_time.html` with the request
and table removed: the `<style>` block down to `.url`, the pill-page copies of
`markActivePlace()`/`useCurrentPosition()`/`pickFromMap()`/`buildPlaces()`, and
`reverseGeocode()`/`appendPlaceName()` (doc comments reworded) are verbatim. The
submit handler is the `pure_math/` kind: not async, disables nothing.

**The coordinate segment is signed, with fixed `N`/`E` letters** —
`locationSegment()` → `25.071N121.592E`, Santiago `-33.869N-70.209E`. Checked
in a browser: the hemisphere-letter form `33.869S70.209W` is not parsed and
meteoblue silently redirects to the last place viewed (it rewrites the S/W form
to the signed one only when elevation and zone are appended). Elevation and
zone are left off on purpose, so meteoblue uses its own terrain height. Don't
"fix" it to S/W. The data API (`my.meteoblue.com`) needs a key and is not used;
adding it would be the `cwa_opendata` key-in-a-form pattern, a second keyed page.

## bigdatacloud specifics

Reverse geocoding with BigDataCloud, and the only snippet folder with **no script** —
just `reverse-geocode.html` (listed as **reverse-geocode API**) and the folder
`index.html`. The call is one keyless `GET` to
`https://api.bigdatacloud.net/data/reverse-geocode-client` with
`latitude`/`longitude`/`localityLanguage`, so a Python version would demonstrate
nothing the page does not; the page is named after the endpoint rather than a script.

The page is `open_meteo/open-meteo.html` with the form cut to its single input — same
`<style>` block, same `buildUrl`/`show()`/submit-handler shape, same policy of
*displaying* an API error body rather than throwing. `localityLanguage` is a **constant
in the page, not a field**: the user asked for location as the only input, so changing
the language means editing `LOCALITY_LANGUAGE`. Unlike `open-meteo.html` there is **no
`get_para`** added to the body — that key exists because `open-meteo.py` adds it, and
there is no script here — so the JSON pane is byte-for-byte the response and the URL
lives only in its own box.

The one derived thing on screen is the second meta line,
`countryName/principalSubdivision/city/locality` joined with blanks and duplicates
dropped: a copy of `reverseGeocode()` in `astro_score/astro-score_readable.html`, kept
because it is the payoff of the call (four fields out of a ~2.8 KB response, shown
beside the response). It runs inline in `show()` rather than as the deferred,
never-awaited lookup `astro_score` needs — there the forecast is already on screen and
the name must not block it; here the name *is* the result. Change the join in either
page and change the other.

Response quirks the page and README both note: `postcode` is empty for Taiwan; `city`
repeats `principalSubdivision` in directly administered municipalities (臺北市/臺北市,
which is why the join dedupes); `localityInfo.administrative` is most of the bytes and
carries the PRC's naming for Taiwan (`中国台湾`, `CN-TW`) alongside
`countryName: 中華民國`; and a bad coordinate answers **HTTP 400** with a body whose own
`"status"` says **401**, so the meta line reports `resp.status` and not the body's.

## google_news_url specifics

Resolves a Google News redirect link (from the search RSS feed) to the real article URL by
mimicking the browser: (1) `GET` the article page to scrape the `data-n-a-sg` (signature),
`data-n-a-ts` (timestamp), and `data-n-a-id` attributes, then (2) `POST` those to the
`batchexecute` RPC (`rpcids=Fbv4je`) and parse the real URL out of the `wrb.fr` row. This
depends on Google's page structure and RPC payload shape — if Google changes either, the
attribute scraping or response parsing is what breaks.

`google_new_url.html` is the browser port (see "Demo pages"): it fetches the search RSS feed
for a keyword, sorts items by `<pubDate>` newest-first, takes the first N (default 20), and
resolves each `<link>`. It is a third parallel implementation of the resolve logic — change
it and the `.py`/`.mjs` together — with two deliberate divergences, both forced by the
browser:

- **Batched RPC.** The scripts do one POST per link; the page collects all signatures first
  and sends them in one `batchexecute` POST (chunked at 20, `RPC_CHUNK`). Response rows come
  back **out of order**, tagged with the request id in `row[6]` — match on that id.
  Positional matching looks fine and silently pairs the wrong URL with the wrong row.
- **CORS proxy, supplied by the user.** `news.google.com` sends no
  `Access-Control-Allow-Origin`, so *every* request (feed, article pages, RPC POST) is
  routed through a proxy the user types in: a **URL template** (`{url}` encoded, `{raw}`
  verbatim, neither = append encoded) plus **帳號/密碼** for HTTP basic auth, sent as an
  `Authorization` header and left blank for an open proxy. The dropdown of free public
  services this page shipped with is **gone and should not come back** — every entry was
  dead, rate-limited or dropped POST bodies. `btoa()` throws outside Latin-1, so
  `authHeader()` UTF-8-encodes first — a non-ASCII password is otherwise an unexplained
  crash before any fetch.

  **記住 proxy 設定** is `cwa_opendata`'s 記住金鑰 idiom, second copy in the repo (see the
  row in the duplication table): opt-in and unticked by default, unticking deletes at once,
  editing a field while ticked keeps the stored copy in step, and every access is wrapped
  for Safari-on-`file://` and blocked site data. The one difference is that it stores **the
  three fields as a unit** under one `google_news_url_proxy` entry, JSON-encoded — a proxy
  URL without its credentials is no more use than the credentials without it — so
  `loadStoredProxy()` also tolerates a corrupt entry, which the single-string `cwa` copy
  cannot hit. It is the only place in the repo that remembers a **password**; the warn
  paragraph says so, since the `.warn` is this page's equivalent of the cwa pages'
  `<details class="explain">`.

  **The proxy must forward POST, not just GET**, and that is the single commonest reason
  this demo fails. `batchexecute` is POST-only — Google itself answers `405` to a GET on
  that endpoint, verified — so a GET-only proxy passes step 1 and fails every row at step
  2; `resolveBatch()` special-cases that status to say so rather than printing a bare
  `HTTP 405`. Because basic auth makes every request preflighted, the proxy must also
  answer `OPTIONS` **without** auth (browsers preflight anonymously) and list `POST` in
  `Access-Control-Allow-Methods` with `Authorization` in `Access-Control-Allow-Headers` —
  miss that and the request never leaves the browser, so it arrives as a bare `TypeError`
  and not as a status. Failures are surfaced per row rather than aborting the run. Do not
  "fix" a failing demo by rewriting the logic — check the proxy first.

Two details that are load-bearing: article URLs are requested with
`&hl=en-US&gl=US&ceid=US:en` appended, because the bare URL answers `302` to exactly that
URL and not every proxy follows redirects; and each article page is ~570 KB (the signature
is scraped from it), so the default 20 links move ~12 MB through the proxy — hence the
worker pool and the 中止 button. `data-n-a-ts` is page-render time, not per-article, but
`data-n-a-sg` is signed per article, so the per-article GET cannot be skipped.
