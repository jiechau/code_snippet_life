# astro_score

Scoring the sky for stargazing and Milky Way astrophotography: given a `lat,lon`,
how good is each upcoming hour? Weather comes from the
[Open-Meteo](https://open-meteo.com/) API, the astronomy is computed locally.
**No API key required** — the free tier allows 10,000 calls/day, 5,000/hour and
600/minute for non-commercial use. Requests are billed fractionally: more than 10
weather variables counts as more than one call, so one `milkyway.py` run (10
variables × 4 models) bills as a few calls.

The plain, unscored API demo this folder grew out of lives next door in
[`open_meteo/`](../open_meteo/README.md).

The astronomy below — solar altitude, lunar altitude and phase, galactic-core
altitude — is also extracted one formula per page into
[`pure_math/`](../pure_math/README.md), which prints every intermediate instead of
folding it into a grid cell. That is the place to check a computed row. It is a
copy, not an import: change the series here and mirror it there.

**API reference: <https://open-meteo.com/en/docs>** — every variable name used in
`hourly=` / `daily=`, the model ids for `models=` and the units each field comes
back in. This folder's page fixes its own variables and model, so the docs matter
here mainly when changing those constants; the adjustable form is
[`open_meteo/`](../open_meteo/README.md)'s.

**Live demo:** https://jiechau.github.io/code_snippet_life/astro_score/

- [AstroScore readable](https://jiechau.github.io/code_snippet_life/astro_score/astro-score_readable.html)
  — an hour-by-hour grid with a 觀星 score per hour, plus 太陽/月亮/月相/銀心 rows,
  the fixed 銀心 (max) ceiling, the same altitude pair again for the Orion Nebula
  (M42 (°) / M42 (max)), and the site's 光害 (SQM) / app Bortle / LP Bortle / LP Zone; the
  雲量來源 tabs pick which of the four models it is drawn from.
- [AstroScore daily](https://jiechau.github.io/code_snippet_life/astro_score/astro-score_daily.html)
  — the same score folded into a week-at-a-glance grid: a row per place, a
  column per day, two block glyphs per cell, each over a purple MilkyScore strip
  and an orange OrionScore one.
  The first row is 輸入, which 使用目前位置 points at wherever you are standing
  and 在地圖上點選 at wherever you can find on a map.
  Under every bar sit three more rows, all of them geometry rather than
  forecast: three digits giving how high a body got during that half-day's dark
  hours, in tens of degrees (`6` = reached the sixties, blank = never cleared
  10°) — purple for 銀心 (A*), orange for M42, slate for the moon — and the moon
  phase (🌑 🌒 🌓 🌔 🌕 🌖 🌗 🌘) once per cell, with that date's moonrise and
  moonset hours above it (月出 in vermilion, 月落 plain, `--` for none). The slate digit is the one that
  means the opposite of the others: high is bad. Because none of the three reads
  the cloud model, they stay true at the right-hand end of the grid where the
  bars have given out — the page answers *when is the season* beside *which
  night is clear*. (`astro-score_daily_full.html`, its old name, now redirects
  here.)

- [AstroScore map](https://jiechau.github.io/code_snippet_life/astro_score/astro-score_map.html)
  — the daily grid's cell for **one date**, drawn on a map at every saved spot:
  pick a time (its date is the day shown) and the 輸入 location, and each place
  gets its two night blocks — AstroScore bar and ClearScore strip only, the rest
  in the hover text — where it actually is. *Where, tonight* beside the daily page's *which place, which night*.

- [AstroScore summary](https://jiechau.github.io/code_snippet_life/astro_score/astro-score_summary.html)
  — the daily grid said **in words** (Traditional Chinese), same time + 輸入
  inputs as the map page. Two steps per night, tonight and the six after it:
  first the **moon** decides *when* you can shoot (after full: shoot until
  moonrise, 「今天只能拍照到 晚上 11:05」; before full: wait for moonset,
  「今天必須等到 晚上 10:30 之後」; near new: all night; near full: not
  tonight), then every `places.js` spot is ranked by its average **ClearScore**
  (100 − Cloud) over exactly those moonless dark hours. Tonight reads ① the moon
  (「就您所在的位置（臺北市內湖區）來看，…」), ② the clear sky (>90 很適合,
  <80 雲太多, between 看運氣), ③ the overall verdict from the recommended
  spot's best-hour AstroScore (>90 非常適合, <70 不適合, between 看運氣); each
  later night is one line. One 8-day request per place (clamped to
  Open-Meteo's 16-day horizon); cloud from `ecmwf_ifs025`. The page is for
  reading, so it has no tabs, pills, status line, intro, folded notes or
  request URLs — just the form and the text.

- [Astro Bookmark](https://jiechau.github.io/code_snippet_life/astro_score/astro-bookmark.html)
  — outbound links only: CWA's 月相圖, two light-pollution maps,
  ncdr 即時降雨 / ncdr 5days, and CWA's 雷達回波圖, windy, CWA's 一週 / 一週 town / 降水預報, and meteoblue's all-in-one meteogram at `places.js`'s 輸入, 船舶動態 and 路況管制查詢. Nothing here computes or fetches anything; it is the
  list of other people's pages worth checking beside these two.

## The pages

`astro-score_readable.html` answers *which hour tonight*, for one place.
`astro-score_daily.html` answers *which place, which night* — and, with the
sky's own calendar under every bar, *when is the season*: three
forecast-independent rows per cell (A* visibility, M42 visibility, moon phase),
covered in their own section below.

`astro-score_daily.html` — it asks the same
question of every entry in [`places.js`](../places.js) at once (one request each)
and folds each day's 24 hourly scores into 2 half-day blocks:

| block | hours (local) | what it is |
| --- | --- | --- |
| 1st glyph (日出前) | 00–11 | the night before that date's sunrise |
| 2nd glyph (日落後) | 12–23 | the night after its sunset |

Only hours with the sun below −10° count, so each block is that place's own
night on that date — about 18–23 in a Taiwanese winter, 20–23 in its summer, none
at all in a high-latitude summer, where the cell is simply blank. Hover a cell
for the hours each block actually used (`日落後 18-23`).

**It fetches once on load**, so the page opens on the grid instead of on an empty
panel: every field already holds a usable default and there is no per-visit input
to collect first, unlike the readable page, where the location box *is* the
question. That first round is one request per saved place, pooled — the same
round the Fetch button sends.

**Cloud comes from one model at a time**, picked with the 雲量來源 tabs above the
grid. All four models are fetched in the same request, so switching is instant
and costs nothing extra — the same idiom as `astro-score_readable.html`'s tabs;
the default is `ecmwf_ifs025`, the first tab. `jma_seamless`
is the one to switch to for a spot in the Central Range — it is the only one of the
four with a ~5 km regional nest over Taiwan instead of an 11–25 km global grid. The
models disagree substantially — on a sample week `icon_global` scored almost
every night blank while `gfs_global` filled most of them — and that disagreement
is itself worth reading: where two independent models agree, the forecast is
worth something. Requests go out `FETCH_POOL` (4) at a time rather than all at
once, because Open-Meteo answers a burst of ten four-model requests with HTTP
429 `Too many concurrent requests`.

**The first row is 輸入**, the one `places.js` entry that is not a saved spot, and it
is the only row the form can move. A `lat,lon` box sits last, directly above Fetch,
with **📍 使用目前位置** and **🗺️ 在地圖上點選** beside it; any of the three changes
輸入 and refetches, and every other row stays exactly where the file put it. That is a different job from the box on
the other pages — there it chooses *the* place, here it names one row of ten — so
the parse is split out as `inputPlaceFromForm()` and applied with `setInputPlace()`
before the rows are read. There are no place buttons: the saved spots are the rows
already. Geolocation needs a secure context (`https://` or `localhost`, not `file://`)
and nothing is stored, so a reload is back to the coordinate in the file.

Every bar is the same green at every height: the height is the value, so
colouring it by that value as well only restated it — and the green-to-red scale
this first used turned a low bar brown, which looked like a different kind of
thing rather than less of the same one.

Column headers stack the date — `08` over `18` — so a header is two characters
wide like the two glyphs below it and every column is a 2-character column. Laid
out flat as `08/18` the header was wider than the bars and set the column width,
holding them apart.

Its checkbox is **從今天開始 (hide past days)** — the readable page's 從現在開始
moved up from hours to days, since a column here is a day. **It starts ticked**,
like the readable page's, so the page opens on today and the days ahead;
unticking it brings back the week `past_days=7` asks for — the forecast beside
what the sky actually did, split by the heavier today rule. It hides days before
today outright rather than blanking them, and it never shortens a day it does
show: today's column is always a full 24 hours, so a block does not shrink as the
afternoon wears on.

A block's value is the **maximum** 觀星 in it — its best single hour, on the
plain 0–100 scale — and that peak picks one of five heights:

| peak 觀星 | glyph |
| --- | --- |
| > 90 | `█` |
| > 70 | `▆` |
| > 50 | `▄` |
| > 30 | `▂` |
| ≤ 30 | blank |

Under each bar is a **purple strip: the MilkyScore**, the same block's best hour of
`銀心 altitude in degrees × 觀星 / 100` — the sky *and* the subject in one number.
觀星 knows the night is dark, moonless and clear but nothing about where **A\*** is;
the core's altitude knows the subject is up but nothing about the sky. Only both at
once colour the strip, so a full green bar with nothing under it is a fine night with
the core down:

| peak MilkyScore | strip |
| --- | --- |
| > 50 | deepest purple |
| > 40 | |
| > 30 | |
| > 20 | lightest purple |
| ≤ 20 | blank |

It is in **degrees**, so its ceiling is the core's own transit altitude,
`90 − |lat − dec|` — ~35.8° at 大武崙砲台 to ~39.1° at 龍磐公園. Over Taiwan the top two
shades are therefore unreachable and belong to lower latitudes; retune
`MILKY_BANDS` in the page if you want the range spread across the local ceiling.

Under *that* is a second strip in **orange: the OrionScore**, the identical product
for the **Orion Nebula (M42)** — `M42 altitude° × 觀星 / 100`, same four thresholds,
read the same way. It uses `MILKY_BANDS`' ladder deliberately, so the two strips are
directly comparable: whichever is deeper tonight is the target to point at.

**The two rarely paint together, which is why both are there.** Across the year they
are opposite seasons — A\* (RA 17h45m) is a summer object from Taiwan, M42
(RA 05h35m) a winter one — so for half the year the purple strip is blank on every
row and a clear night has nothing under it. Within a single autumn night they fall in
opposite *halves*: the core is up in the evening, M42 in the small hours. So the
purple tends to sit under a day's **right** glyph and the orange under the next day's
**left** one — the same one-night-across-two-cells reading as the bars, now saying
which target each half of the night belongs to.

The one place the ladder behaves differently: at Dec −5° rather than −29°, M42
transits ~59° (大武崙砲台) to ~63° (龍磐公園) over Taiwan, so unlike the purple ramp the
**deepest orange is reachable** from these spots. A saturated orange strip is a
genuinely excellent M42 night, not a scale running out.

Max rather than sum or average is the point: the grid answers *is there an hour
worth going out for*, and one excellent hour justifies the drive even when the
rest of the night clouds over. The cost is that a bar says nothing about how
**long** the window lasts — open the readable page for that.

**A night straddles midnight, so it reads across two cells:** the right glyph of
one day is that evening, the left glyph of the next is its small hours. One clear
night looks like `…█|█…` spanning a column rule, not `██` inside one cell. A cell
showing `██` is the tail of the night just gone beside the head of the one
coming.

Both pages carry an **extra params** box prefilled `past_days=7` (one `key=value`
per line; an empty value drops a parameter). It extends the series backwards, so
you can put a forecast next to what the sky actually did. On
`astro-score_readable.html` that is extra hours off the left of the grid,
invisible until 從現在開始 is unticked; on `astro-score_daily.html` it is extra
day columns to the left of today, likewise hidden until 從今天開始 is unticked —
fetched either way, so the line shows up in the response size before it shows up
in the grid.
`past_days` accepts 0–93, but the models only keep about 61 days of rolling
archive; past that the hours come back null.

The score, the Meeus astronomy and the request core are copies of
`astro-score_readable.html`'s — change one, change the other. What the daily page
drops is everything it has no row for: the galactic core altitude, lunar
illumination, 降雨/氣溫, and the place buttons (the rows *are* the places; only
輸入, the first row, has a box). The place-name lookup it keeps, but asks only
about 輸入 — every other row is a saved spot with a name already — and prints the
answer as a second meta line, `輸入: 中華民國/新北市/烏來區`. Deferred and never
awaited, like the readable page's; where that page appends the name to the line,
this one stores it and lets `setMeta()` redraw it, since a tab click here rewrites
that line. It asks for `cloud_cover` alone, but for all four models, so
each response is ~12.9 KB / 384 hours at the 16-day default — mostly timestamps —
and with the prefilled `past_days=7`, ~18.4 KB, making a round of the fifteen rows
**~276 KB**, fetched four at a time. The
readable page fetches ~34 KB for one place, six variables and four models. The
totals track `places.js`, so they move whenever a spot is added.

## The four models

`milkyway.py` queries all four models below and averages them; both demo pages
fetch all four and draw one at a time, chosen by their tabs. The same four-id
list is sent by everything in
[`open_meteo/`](../open_meteo/README.md), so keep it in step across both folders.
These are four
completely separate forecasting systems, each run by
a different national or intergovernmental weather agency, not four views of one
dataset:

| id | Agency | Country | Resolution over Taiwan | New run |
| --- | --- | --- | --- | --- |
| `ecmwf_ifs025` | ECMWF (European Centre for Medium-Range Weather Forecasts) | EU / intergovernmental | 0.25° ≈ 25 km | every 6 h |
| `gfs_global` | NOAA / NCEP — Global Forecast System | USA | 0.25° ≈ 25 km | every 1 h |
| `jma_seamless` | JMA — MSM where it reaches, GSM beyond | Japan | 0.05° ≈ **5 km** | every 3 h |
| `icon_global` | DWD (Deutscher Wetterdienst) | Germany | ~11 km | every 3 h |

Open-Meteo's docs list each model *family*, so its quoted resolution ranges fold
in high-resolution regional nests (HRRR for GFS, ICON-D2 for ICON) that only
cover the US and Europe. The `_global` variants are used here precisely because
those regional nests do not cover Taiwan.

**`jma_seamless` is the exception, and the reason it is in the list.** JMA's
regional nest — MSM, 0.05° ≈ 5 km, hourly native fields — *does* reach Taiwan,
and at 11× the grid resolution of the global models it is the only member that
can resolve the Central Range at all. Its domain stops around 22.4°N / 120°E,
though: ask for `jma_msm` at 墾丁 (21.95, 120.80) and the series is **absent from
the response entirely** — not null — which would trip `fetch_forecast()`'s shape
check. MSM also runs dry after ~3 days. `jma_seamless` is the safe way to get it:
it is byte-identical to `jma_msm` inside the domain and falls back to GSM
(0.5° ≈ 55 km, 6-hourly) outside it and beyond day 3, so the key always exists
and `forecast_days=7` comes back complete. It replaced a bare `jma_gsm`, whose
55 km cells spanned the whole Central Range.

**How independent are they?** Partially. They all assimilate largely the same
raw observations — satellite radiances, radiosondes, aircraft reports, buoys —
shared internationally over the WMO Global Telecommunication System. Where they
genuinely diverge is data assimilation and **physics parameterization**. That
second one is what matters here: clouds are mostly smaller than a grid cell, so
no global model resolves them; each estimates cloud fraction from humidity,
stability and convection with its own empirical scheme, and those schemes
disagree a lot. Cloud cover is among the least skillful fields in numerical
weather prediction, which is the whole reason for querying four models.

Rough reputations:

- **ECMWF** consistently verifies best in global headline scores — the model
  meteorologists reach for first.
- **ICON** has a good name specifically for cloud and boundary-layer detail.
- **JMA** has home-field advantage for East Asia and typhoons, and via
  `jma_seamless` the finest grid of the four over Taiwan.
- **GFS** is the freshest, updating hourly, and the most permissively open.

### Weighting (`milkyway.py`)

`sky_quality` is computed **separately for each of the four models** and then
averaged — the per-model scores are the bottom rows of the hourly grid. The
script averages all four with **equal weight**, treating them as peers.
Given ECMWF's track record, weighting it higher would arguably be more accurate;
equal weighting is kept because unequal weights are hard to justify without
verifying against actual outcomes. It is a one-line change in `score_hours()`.

Note this is a **multi-model** ensemble — four models, one run each — not a
single-model ensemble, where one model runs 30–50 times with perturbed initial
conditions. Open-Meteo exposes those separately via its Ensemble API
(`ensemble-api.open-meteo.com`), which would allow a true "X% of members show
clear sky" probability instead of the constructed score used here.

## `astro-score_readable.html`

The only demo page in this folder, listed as **AstroScore readable**. One
question: **which hours are worth going out for.** It is the
[`open_meteo/open-meteo_readable.html`](../open_meteo/README.md#open-meteo_readablehtml)
grid — same layout, same colouring, same 從現在開始 trim, same saved spots, same
collapsed raw JSON panel, same place name on the meta line
([The place name](#the-place-name)) — with a 觀星 score added and everything that
does not feed it removed.

- **The form is three fields and a location.** `hourly` and `models` are gone,
  fixed as constants in the page, because there is exactly one request worth
  making here. Only `forecast_days`, `timezone`, `extra params` and the place
  remain. `buildUrl()` / `fetchForecast()` / `paramsFromForm()` are still the
  byte-for-byte port of `open_meteo/open-meteo.py`; only the constants they are
  fed differ.
- **All four models, one drawn at a time.** The 雲量來源 tabs above the grid pick
  which one every row is drawn from — and which one 觀星 is scored with. They all
  arrive in the same request, so switching is a re-render, not a refetch, and
  disagreement between them is itself information. The default is
  `ecmwf_ifs025`, the first tab. Two or more models makes Open-Meteo **suffix** every series key
  (`cloud_cover_icon_global`), which `seriesKey()` resolves; clearing `models=`
  in the extra params drops back to bare keys and a single tab. `jma_seamless`
  publishes no `precipitation_probability`, so 降雨 is a row of dashes there.
- **Six variables, not ten.** The cloud decks plus 降雨 and 氣溫 —
  能見度/濕度/露點/風速 are dropped, along with the `daily=` and `past_days=`
  extras. 降雨 and 氣溫 are not score inputs (`astroScore()` reads `cloud_cover`
  alone); they are on screen to be read by eye when picking a night out. A 7-day
  response is about **18 KB / 168 hours** across the four models (~7.0 KB for one),
  versus ~64 KB / 336 hours on `open_meteo/open-meteo_readable.html`.
- **A row per variable**, labelled in Chinese with the unit and an abbreviated
  API name underneath. The label column is frozen while the hours scroll, so its
  width costs a column of forecast at every scroll position — keep new labels to
  two or three CJK characters. The unabbreviated name is on the cell's `title`.
- **Sun, moon and core rows** (`太陽`, `月亮`, `月相`, `銀心`) sit above the weather rows, set
  in italics because they are not fetched: Open-Meteo offers only sunrise/sunset
  and `daily=moon_phase`, neither of which is an hourly altitude. The Meeus
  low-precision series from `milkyway.py` are ported to JavaScript here and agree
  with the Python to four decimal places. **This is the only page that has them** —
  `open_meteo/open-meteo_readable.html` used to carry a copy and no longer does, so
  the JavaScript port and `milkyway.py` are now the only two implementations to keep
  in step. Solar altitude also decides day vs night for the 天氣 icons, which is why
  the glyphs flip to a moon exactly at sunset, and it is what the 觀星 score gates on.
  `銀心` needs no ephemeris at all — the core is a fixed point (J2000 RA 17h45m40.04s,
  Dec −29°00′28″, the same `GC_RA`/`GC_DEC` as `milkyway.py`), so only the sidereal
  time moves it.
- **從現在開始** drops the already-past hours — `forecast_days` starts the series
  at 00:00 local, the same trim `score_hours()` does in `milkyway.py`. Local "now"
  comes from `utc_offset_seconds`.
- **The 觀星 row** sits directly under 時間, above 天氣, its label in green. Cells
  are tinted on the usual scale, inverted — 100 is green.
- **The 銀心 row** sits between 觀星 and 天氣: the second thing to look at after the
  score, since it says whether the Milky Way core is even up. Altitude in degrees,
  tinted green from **+25°** — the top of `milkyway.py`'s `core_up` ramp, below which
  the core is shot through too much airmass to photograph. It is up for only part of
  the night, and is **not** a score input: 觀星 rates a dark, clear, moonless sky,
  which is worth going out for with or without the core.
- **The 光害 (SQM) / app Bortle / LP Bortle / LP Zone rows** sit under 銀心 (max) and are four views
  of one fetched number — how bright the sky itself is where you are standing, so
  like 銀心 (max) they are constant across the row and untinted. The source is
  [David Lorenz's World Atlas of Artificial Night Sky Brightness](https://djlorenz.github.io/astronomy/lp/),
  modelled from NOAA/VIIRS satellite data on a ~0.9 km grid — **modelled, not
  measured**. It is the only light-pollution source usable here: every other one
  wants an API key, and a key in page source is why `cwa_opendata` has no demo.
  The lookup is deferred and never awaited, so the rows read `…` until the ~65 KB
  tile lands and `–` if it never does; the forecast never waits on it.
  - **SQM** (mag/arcsec², bigger is darker) is the row that carries information —
    it is one formula of Lorenz's own away from what the atlas stores.
  - **LP Zone** is the atlas's own 15-step banding, `0` (darkest) to `7b`.
  - **app Bortle** is that SQM on [lightpollutionmap.app](https://lightpollutionmap.app/)'s
    decimal scale — their straight-line interpolation between the Bortle cut points
    (19.50 → 6.0, 18.94 → 7.0), read out of their client bundle and checked against
    25 spots on their own pages, 25/25. Their formula, not their data: the SQM is
    still Lorenz's, which over Taiwan sits within ~0.1 of theirs (Lorenz slightly
    darker on 20 of 25), so the row lands a tenth or two from their site. Their SQM
    itself comes from their own server, which answers only their own origin.
  - **LP Bortle** is the familiar 1–9 class, read off SQM by the conventional ladder.
    It is a rule of thumb the atlas's author
    [declines to publish](https://djlorenz.github.io/astronomy/lp/bortle.html),
    because Bortle judges the whole sky — horizon light domes included — which a
    zenith number cannot see. It is also coarse exactly where it matters: Bortle 4
    spans 21.69 down to 20.49, so 東澳灣, 豐濱石梯坪, 台東市加路蘭, 龍磐公園, 拉拉山, 合歡山 and
    柚子湖 all read "4" while LP Zone still separates 合歡山 (`3b`) from 柚子湖 (`3a`).
    Read the SQM; the labels are there because people speak them.
- **The 銀心 (max) row** sits directly under 銀心: the ceiling that altitude is measured
  against. A fixed point is highest crossing the meridian, so the peak is simply
  `90° − |緯度 − (−29°)|` — no ephemeris and no time, hence **the same number in every
  column**, and left untinted for exactly that reason (a constant painted across a row
  would read as data changing by the hour). Across the saved spots it runs 35.8° at
  大武崙砲台 to 39.1° at 龍磐公園 — the further south, the higher the core rides. It is a
  ceiling, not a forecast: the core reaches it once a day whether or not the sun is
  down, so a whole night can pass with 銀心 well short of it.
- **The M42 (°) and M42 (max) rows** are that same pair once more, for the **Orion
  Nebula** (J2000 RA 05h35m17.3s, Dec −05°23′28″), drawn directly under the 銀心 two
  and read exactly the same way — on the **same 25° scale**, because that ramp is an
  *airmass* argument rather than a Sagittarius one, which is what lets the two be
  compared straight down a column. They are there because the two targets are in
  opposite seasons: the months the core is up are the months Orion is not, so a night
  that is useless for one is often *the* night for the other. At Dec −5° instead of
  −29° M42 also rides far higher here — transiting about +59° at 大武崙砲台 to +63° at
  龍磐公園, against the core's +36° to +39° — which is why both **(max)** rows earn
  their place. Like 銀心, neither enters the score. Every step of this one is printed
  out on [`pure_math/orion_nebula_m42.html`](../pure_math/orion_nebula_m42.html).

It talks to Open-Meteo **straight from the browser**; Pages is static hosting and
cannot run the Python. That works only because Open-Meteo needs no API key (a key
would be visible in page source) and serves `access-control-allow-origin: *`.

### The place name

The page names the place the coordinates fall in, so a bare `24.5145,121.8277`
reads as somewhere. It goes on a **second line** under the request summary:

```
HTTP 200  application/json; charset=utf-8  5743 bytes  0.41s  — Asia/Taipei (GMT+8), 24.625°, 121.75°, 37 m
中華民國/宜蘭縣/南澳鄉/蘇澳鎮
```

It is a second API — [BigDataCloud](https://www.bigdatacloud.com/)'s
`reverse-geocode-client` endpoint — chosen for the same two reasons Open-Meteo
is usable here: **no key** and `access-control-allow-origin: *`, so it works
from static hosting. One request per fetch, `localityLanguage=zh`, and the four
fields `countryName` / `principalSubdivision` / `city` / `locality` joined with
`/`. Points at sea return a country-less answer (`0,0` is just 大西洋) and the
last two fields sometimes repeat each other (臺北市 as both), so empty and
duplicate parts are dropped.

Two things worth knowing:

- **The coordinates sent are the requested ones, not the response's.**
  Open-Meteo snaps to its model grid, and the gap matters at this zoom level:
  東澳灣 (24.5145, 121.8277) is 南澳鄉/蘇澳鎮, while the 24.625, 121.75 grid point
  the forecast came back on is 冬山鄉 — a different township ~6 km away. The
  meta line therefore prints the grid point as coordinates and the requested
  point as a name.
- **It is a label, never data.** The lookup is fired after the forecast is
  already on screen, and a failure, a timeout or an empty answer simply leaves
  the meta block at one line. It also never overwrites a line a newer fetch has
  since written, so clicking through saved spots cannot leave the wrong name
  attached.

Results are cached per coordinate for the life of the page. `reverseGeocode()` /
`appendPlaceName()` now live **only here** — neither `open_meteo/` page has them,
because those two deliberately show nothing Open-Meteo did not return. So this is
no longer a duplicated block to keep in step; it is this page's own.

### The location field

The location box sits **last in the form, directly above Fetch**, out of normal
parameter order on purpose: it is the only field normally touched, so it belongs
next to the button. A narrow `lat,lon` box with **📍 使用目前位置** and
**🗺️ 在地圖上點選** beside it and the saved spots wrapped onto a line of their own: 輸入, 大崙頭山乘風堡, 大園黃金海岸, 後龍外埔漁港, 溫寮漁港沙灘, 王功漁港, 東石漁港, 漁光島, 魔幻咖啡, 龜吼漁港, 大武崙砲台, 大溪蜜月灣, 東澳灣, 新城鄉煙波, 壽豐鹽寮漁港, 豐濱石梯坪, 成功三仙台, 東河金樽, 台東市加路蘭, 台東大武, 龍磐公園, 內洞停車場, 拉拉山, 合歡山, 雲海大飯店, 上東埔停車場, 向陽山屋, 柚子湖, 山水沙灘, 南石滬公園.
Clicking one fills the coordinates **and refetches** — leaving a stale grid under a new location would
misrepresent it. The pressed button shows which spot is displayed, and a
hand-typed coordinate presses none. They come from the `PLACES` array in
[`../places.js`](../places.js), shared by every demo page in the repo, whose first
entry is also the default location — so adding, removing or reordering a spot is a
one-line change **in that one file**, and it changes what all three pages open on.

**使用目前位置 (use current position)** fills the box from the device's own GPS and
writes the coordinates into **輸入** — `PLACES[0]`, the one entry that is not a
saved spot — so that pill lights up like any other, then refetches. Geolocation is
a secure-context API: it works on the published `https://` page and on `localhost`,
never on `file://`, and any refusal (no permission, no fix, timed out) is printed
beside the button instead of thrown. Nothing is stored, so a reload — or Reset
defaults — puts 輸入 back to the coordinate `places.js` was written with.

**在地圖上點選 (pick on the map)** answers the question the other two cannot: the
ridge two valleys over has a coordinate, but nobody knows it by heart and no saved
spot names it. It opens a real map over the page — drag it, or tap, until the
crosshair is on the spot — and 確定 writes what is under the crosshair into the box,
into 輸入, and refetches, exactly as the GPS button does. 取消, Escape or a click
outside leave the page untouched. Unlike geolocation it needs no permission and no
secure context, so it is the one of the two that also works over `file://`.

The map is [OpenStreetMap](https://www.openstreetmap.org/copyright)'s standard
tiles, for the same reason every other service these pages call was chosen: no key.
Google's maps want a billing-enabled API key, and a key baked into a published
static page is public the moment it ships. The picker lives in
[`../places.js`](../places.js) as `pickOnMap()` beside `currentPosition()` — about
120 lines of Mercator arithmetic, `<img>` tiles and a drag handler, with **no map
library**: pulling Leaflet off a CDN would be the first third-party script in the
repo, the same call `light_pollution/` makes when it unpacks gzip with
`DecompressionStream` rather than shipping pako. What you give up is rotation,
smooth (fractional) zoom — a pinch steps whole levels — and a search box, none of
which help you point at a hilltop.

`index.html` is just the list page for this folder, reached from the root hub.

Open it locally with any static server (`python3 -m http.server`, then
<http://localhost:8000/astro_score/>) or just open the file directly — it has no
build step and no dependencies.

### The score

Daylight is a hard cutoff, the moon is a ramp, and the rest is just clear sky.
The page states this formula on itself, above the form:

```
觀星     = 0                                        if 太陽 > −10°
月亮高度 = min(100, max(0, 月亮 / 30 × 100))        0 below the horizon, 100 from +30° up
月亮扣分 = 月亮高度 × 月相 / 100                    月相 = lit fraction, 0 new .. 100 full
觀星     = (100 − 雲量) × (100 − 月亮扣分) / 100    otherwise
```

Run on a 20%-cloud hour, the moon term is the whole story:

| 雲量 | 月亮 | 月相 | 計算 | 觀星 |
| --- | --- | --- | --- | --- |
| 20 | −5° | any | `(100−20) × (100−0)   / 100` | **80** — moon down, near enough a clear night |
| 20 | +6° | 100 | `(100−20) × (100−20)  / 100` | **64** — a low full moon costs a fifth, not the hour |
| 20 | +30° | 50 | `(100−20) × (100−50)  / 100` | **40** — a quarter moon high up costs half |
| 20 | +45° | 10 | `(100−20) × (100−10)  / 100` | **72** — a thin crescent barely matters |
| 20 | +30° | 100 | `(100−20) × (100−100) / 100` | **0** — a full moon high enough to write the hour off |

The penalty reads **both height and phase** (`MOON_FULL_ALT` = 30°,
`moonIllumination()`): a new moon costs nothing at any height.

Sun and moon altitudes come from the same Meeus series as the 太陽/月亮 rows,
computed in the page. Null cloud cover scores `-`, not 100. The result is
fractional and displayed rounded.

This is **deliberately not** a port of `sky_quality()` below — it is a simpler
rule of thumb kept on purpose, so the two are free to disagree. The astronomy
*is* shared, though: change the Meeus series here, in `milkyway.py` or in
`open_meteo/open-meteo_readable.html` and all three need re-checking.

## `astro-score_daily.html`: the rows under the strips

Three rows under every bar. The bars and the two strips mean exactly what the
section above says; what these add is that a cell says something the forecast
cannot take away.

| row | what it is |
| --- | --- |
| `▂▄▆█` | best 觀星 hour in the half-day (as on the daily page) |
| purple strip | best MilkyScore in it — sky × A* altitude |
| orange strip | best OrionScore in it — sky × M42 altitude |
| purple `1`–`9` | **tens of A\*'s best altitude while it was dark**, that half-day — blank below 10° |
| orange `1`–`9` | **the same for M42**, same gate |
| slate `1`–`9` | **the same for the moon** — same rule, opposite meaning: high is bad |
| vermilion `07` + `18` | **月出月落** — that date's moonrise then moonset hour, rounded; `--` for none — one per cell, the whole date, not the two halves |
| 🌑…🌘 | **moon phase** at that date's culmination, tilted as seen facing south — one per cell, not per block |

The four new rows are **geometry, with no weather in them**. The strips weigh
the sky and the subject together, so they go blank on a cloudy night; a digit
reports only how high the subject got in the dark, which is as certain at day 16
as at day 1. So a digit can stand under a blank bar — the subject was up, the sky
was hopeless — or under a no-forecast `·` at the far right of the grid. That is
the whole point of them: *when is the season* read separately from *which night
is clear*. Where a strip is coloured its digit is there too, so the cells worth
looking at are the ones with a digit and no strip.

**The mark is a digit rather than a presence mark**, and it costs nothing: the
altitude was already being measured to decide whether to draw anything at all, so
printing its leading digit says *how well* in the same character that used to say
only *yes*. It reads down a column as well as across one — a row sliding
`3 3 3 … 2 2 2` is a target going out of season week by week, which an asterisk
could not show — and it separates the two subjects at a glance, since over Taiwan
M42 marks in the 5s and 6s where A\* marks in the 2s and 3s. **Tens only, never
two digits**: the mark shares the one character the bar above it is wide, and 10°
of resolution is already finer than the question deserves — 61° against 68°
changes no decision, 61° against 21° changes which target you point at. The range
is **1–9 and never 0**, since a block earns a mark only once the body is past
10°, so a blank is unambiguous.

**The third digit is the moon, and it means the opposite of the two above it.**
Same rule, same tens, inverted reading: a high purple or orange digit is a reason
to drive out, a high slate one is the reason not to. Nothing in the code tells
them apart — deliberately, since they are the same measurement — so the colour is
what carries it, cool and dark where the two targets are warm. Its gate is
`MOON_UP_ALT` (10°), a constant of its own. It reports height only; the penalty
also scales by phase and ramps to 30°, so read the digit beside the phase glyph.

**The moon digit is the block's worst and the bar is its best**, and both are
true: a block can carry a slate `8` and still show a tall bar, when the good hour
was one the moon had not risen for. That pairing is the useful one — a moonless
window inside a moonlit night — and it is why the moon mark is *not* redundant
with the score that already penalises moon altitude. Read along a row it tells the
same story: over a live 16-day response at 龍磐公園 the slate row ran
`14 25 35 56 66 76 75 84 83 82 81 8· 7· 6· 4· 3·`, the moon climbing through full
and then vacating the evening half entirely as it began rising after midnight —
so the last five evenings were moonless while their small hours were washed out
at 60°–80°, with M42 reading `6` in every one of them.

The phase glyph and the slate digit are the two halves of one question: how
bright the moon is, and how high it got. A 🌕 over a blank slate row is the good
case, a 🌕 over a slate `8` the bad one.

**The 月出月落 row**, directly above the glyph, gives that date's moonrise and
moonset hours as four characters with no gap — rise in vermilion, set in plain
text, `--` where the date has none: `0718`, `1403` (set in the small hours, rose
that afternoon: left is the *rise*, not the earlier time), `--14`, `21--`. It
covers the **whole calendar date**, 00:00–24:00 local, and does not follow the
two block windows. Hours are rounded, half past going up, so `24` is 23:30 or
later — the end of the date. It is computed in the page (`moonRiseSet()`: a
10-minute sweep refined by bisection, crossing Meeus ch. 15's
`h0 = 0.7275·parallax − 0°34′`, i.e. upper limb on the horizon with refraction
and lunar parallax) and checked against CWA's `A-B0063-001` for 臺北市, 臺東縣,
連江縣 and 花蓮縣 over 180 days: all 1,440 events agree on whether there is one,
every time within ±2 minutes, and the hour digit differs only on the ~1% that
sit on a :29/:30 edge. (CWA's 澎湖縣 records for the same window are off by about
14 hours against every other county and were left out.) Hover for the HH:MM.

Two thresholds, both the page's own:

- **10°** (`TARGET_UP_ALT`) rather than the horizon — below that you are looking
  through more than five atmospheres of haze, and real horizons have a ridge or a
  tree line in them.
- **dark** is the page's existing `DARK_SUN_ALT` (−10°), the threshold
  AstroScore already zeroes the score above, so a digit and the bar over it agree
  about when the night starts.

The altitude a digit rounds down (hover a cell for the exact figure) is the
highest the subject reached *while it was dark*, which is **not** its transit
altitude: in late September A* transits around +39° at 龍磐公園 but does it in
twilight, so the marks there read `2` and `3` for +29° to +36°, rather than the
`3` the ceiling alone would give every night. A target whose whole passage falls
in daylight is correctly unmarked however high it climbs.

**The two marks rarely light in the same block**, for the same reason the two
strips rarely paint together, and the effect is sharper: across a live 16-day
response at 龍磐公園, all 32 blocks carried exactly one mark and none carried
both — M42 reading `6` in the small hours with A* below the horizon, A* reading
`3` (then `2`, as the season turns) in the evening with M42 at −9° to +5°. So the
orange digit falls under a day's **left** glyph and the purple under its
**right** one: the same one-night-across-two-cells reading as the bars.

**The moon glyph is per cell, not per block**, the one thing here that is not a
per-block value. The elongation moves about 12° in a day (14.3° at its fastest),
under a third of the 45° each glyph covers, so a date's two halves are the same
phase but for the odd boundary — and an emoji's advance is about twice a
monospace character's, so it could not sit in the 1ch a block column is wide
anyway. It is drawn for the moon's **culmination** that date — the moment it is
highest — and **tilted** the way it looks then, facing south (north below the
equator), so the lit side points at the sun as in an almanac; the working is
`pure_math/moon_phase.html`'s 月相圖示 card, whose four functions this page copies.
From Taiwan the tilt stays within about ±30°. The tooltip adds e.g.
`culmination 09:40，亮邊朝太陽 250° (面向南方)`. It is a
reminder, not an input: AstroScore docks the score for moon *altitude* and knows
nothing of the phase, so the glyph is what tells a bright bar under a 🌕 from one
under a 🌑. A full moon that has not risen costs nothing; the same moon 10° up
costs everything.

The phase comes from the **moon–sun elongation in ecliptic longitude**, which
both `sunPosition()` and `moonPosition()` already compute — so it costs nothing,
and the page still has no `moonIllumination()`. The glyph is the elongation's
45° octant, rounded rather than floored, so 🌕 means "within a day and a bit of
full" rather than "somewhere past full". The tooltip names the phase in
`milkyway.py`'s own vocabulary (新月/眉月/上弦/盈凸/滿月/虧凸/下弦/殘月); note that
`moon_phase_name()` reaches those names from the illuminated fraction plus a
waxing test rather than from the octant, so the two can differ by one step within
a degree or so of a boundary. Neither is more correct — a phase name is a label
on a continuum — and nothing computes from the answer. The glyphs are the
facing-south set (🌒 lit on the right); facing north below the equator is a
half-turn of the same rotation, which for these shapes is the mirror.

### Verification

There is no test command; this was checked the mechanical way the other pages in
this repo are. Slicing the inline `<script>` from `"use strict";` down to the
`* Presentation` banner gives the DOM-free half, and adding a ~40-line DOM stub
(`createElement`/`classList`/`appendChild`/`insertRow`) gets the rest under
`node`. **594 assertions**, against live Open-Meteo responses:

- **moon (19)** — octant boundaries at 22.5°/90°/180°/270°, wrap for negative and
  multi-turn angles, seven published new/full/quarter instants in 2026 landing in
  the right octant, one full synodic month advancing `0,1,2,3,4,5,6,7,0` in order
  with no skips, and a 400-day sweep putting the maximum 24-hour elongation drift
  at 14.32°.
- **visibility (266)** — every block's `dark`, `gcNight` and `m42Night` at
  龍磐公園 and 大武崙砲台 re-derived by brute force straight off the hour list; and the marks observed
  standing under blank bars (23 and 27 blocks) and under a no-forecast `·`.
- **rendering (144)** — every stack's rows in the order
  `bar,under,under,mark,mark,mark` with A* above M42 above the moon, exactly one
  phase glyph per cell
  and it the cell's last child, the marks taking their hue from CSS rather than
  an inline style, each mark agreeing with its block's data across the whole
  grid, and a whole table building with two stacks per cell and three marks per
  stack.
- **the digit (165)** — the tens mapping at the gate (`10.01` → `1`), at each
  boundary (`59.999` → `5`, `60` → `6`) and at the zenith (`90` → `9`); a sweep
  of every markable altitude in 0.01° steps confirming one character, always
  `1`–`9`, never `0`; across a live grid, every drawn digit equal to `upMark()` of
  its block's own maximum with nothing at all drawn below its own gate
  (`TARGET_UP_ALT` for the two targets, then `MOON_KILL_ALT` — now `MOON_UP_ALT` —
  for the moon); and every moon digit confirmed to have the old altitude-only
  `moonPenalty()` saturated at 100, which no longer holds. With the moon row
  in, the digits appearing at 龍磐公園 span `1` through `8`.

## `milkyway.py`

Answers "is this time suitable for Milky Way astrophotography?" for a GPS
location, scoring every hour of the next N days from 0–100%.

```bash
uv run milkyway.py                       # Taipei (default)
uv run milkyway.py 24.1375,121.2745      # 武嶺 / 合歡山, 7 days
uv run milkyway.py 24.1375,121.2745 3    # 3 days
```

Input is `lat,lon` as `argv[1]`; `argv[2]` is the number of forecast days
(default 7, max 16). The timezone is resolved from the coordinates by the API
(`timezone=auto`), so it works anywhere, not just Taiwan.

It scores each of the four models separately and averages them — see
[The four models](#the-four-models) above for what they are and
[Weighting](#weighting-milkywaypy) for why they are weighted equally.

### Output

First a summary row per night, showing that night's best hour:

```
各夜最佳時段
  夜晚        最佳   機率 信心 月相        銀心 雲量 總(低/中/高)    降雨
  08/18(二)   23:00   22% 低   眉月36%      20° 36 (22/5/7)           59%

最佳時刻 08/18(二) 23:00 機率 22% (信心 低) — 機會不大
```

Then a full **24-hour grid for every forecast day**, one column per hour, in the
layout stargazing apps use (abbreviated here — the real output is all 24 hours):

```
08/17(一) 逐時
時間      16   17   18   19   20   21   22   23
                              ·    ·    ·    ·
機率      0%   0%   0%   0%   9%  11%  13%  12%
信心       -    -    -    -   中   中   低   低
銀心     12°  22°  30°  35°  37°  35°  29°  21°
月亮     53°  47°  38°  27°  15°   3°   落   落
太陽     32°  18°   5°  -8° -21° -33° -43° -50°
雲量      54   54   42   33   35   40   48   54
高雲      17   14   12   11   10    9    9   11
中雲      12    7    8   10   20   24   26   26
低雲      44   48   38   31   29   28   31   30
降雨     43%  50%  59%  67%  69%  72%  69%  64%
露點差   2.4  2.3  2.2  2.1  2.2  2.2  2.2  2.2
ecmwf      0    0    0    0   14   15   14   10
gfs        0    0    0    0   17   23   34   30
jma        0    0    0    0    1    2    3    5
icon       0    0    0    0    4    2    3    4
```

Daylight hours are included so the weather series is continuous, but they score
0 — the astronomy gates shut them, which the `太陽` and `銀心` rows explain. A
`·` under the hour marks the hours that clear those gates, i.e. the only ones
where the score means anything. Today's grid starts at the current hour rather
than 00:00.

The `月亮` / `太陽` / `銀心` rows are altitude in degrees; `落` means the moon is
below the horizon and out of the way.

**`0` and `<1` mean different things.** A hard `0` is structural — the sun is
up, or the core is below the horizon, or a model is forecasting 100% low cloud,
and no arrangement of the other terms can lift it. `<1` is a dark hour with the
core up whose score is real but under 0.5%, typically a bright gibbous moon
multiplied by heavy overcast (`moon_free` ≈ 0.2 × `sky_quality` ≈ 0.01 ≈ 0.2%).
Both are hopeless in practice; only the first is impossible in principle.

The four bottom rows are each model's own score for that hour, and they are the
point of the multi-model query. On one of the nights above, `gfs` and `icon` saw
a usable 22:00–23:00 window (29–45) that `ecmwf` and `jma` flatly rejected
(2–7) — a four-way split on identical astronomy, which is exactly why those
hours read `信心 低` despite being the night's best. Averaged into one number,
that disagreement would have vanished.

Note the two views group differently on purpose: the summary is by **night**
(hours after midnight belong to the evening they started, so a 01:00 shot is
filed under the previous date), while the grid is by **calendar day**, since a
continuous 24-hour weather series is what makes it comparable to an app's
hourly table.

The 24-column grid is about 127 characters wide, so it wants a reasonably wide
terminal. Pass a smaller day count (`uv run milkyway.py <lat,lon> 2`) to keep
the output short.

### How the score works

```
score = darkness × core_up × moon_free × sky_quality
```

The first three are **astronomy gates** — any of them can zero the hour, and no
weather forecast can rescue it. They are computed locally (Meeus low-precision
solar/lunar series), because Open-Meteo has no astronomy beyond sunrise/sunset
and `daily=moon_phase`:

| Term | Basis |
| --- | --- |
| `darkness` | Sun altitude: 0 above −12°, ramping to 1 at −18° (astronomical night) |
| `core_up` | Galactic core altitude: 0 below the horizon, ramping to 1 by 25° — near the horizon the core is buried in airmass and ground light |
| `moon_free` | 0 impact when the moon is below −8°; otherwise scales with illuminated fraction and altitude, slightly relaxed when the moon is far from the core |

`sky_quality` is the **weather** term, from the forecast. Cloud layers are
treated as independent screens — low cloud blocks completely, mid cloud nearly
so, and high cirrus still robs the core of contrast, so it carries real weight
(0.70) rather than being shrugged off. Reported total cover acts only as a
discounted floor, so an optimistic layer breakdown cannot talk the score up.
Also folded in: precipitation probability, temperature–dew-point spread (a small
spread means fog, haze and dew on the front element — the classic ruined
session), relative humidity above 85%, visibility, and wind (strong wind shakes
a tripod through a long exposure; dead calm with saturated air is how valleys
fog in).

### Confidence

`信心` (高/中/低) is deliberately a **separate axis** from the score. It is
eroded by two things: the spread of the per-model scores, and forecast lead time
— a unanimous 90% six days out is still a guess.

### Notes and caveats

- Not every model publishes every variable: of the four models only
  `gfs_global` returns `visibility` (`icon_global`, `jma_seamless` and
  `ecmwf_ifs025` are all null), and `precipitation_probability` is null for
  `jma_seamless`. Missing values fall back to the ensemble mean, so one model's
  silence never makes it look artificially clear — though for `visibility` that
  mean is gfs on its own.
- **`MODELS` needs at least two entries.** Open-Meteo only suffixes variable
  names with the model (`cloud_cover_gfs_global`) when several models are
  requested; ask for one and the keys come back bare as `cloud_cover`. Left
  unchecked that degrades silently — every variable reads as `None`, every
  fallback is neutral, and the script reports a perfect sky at every hour — so
  `fetch_forecast()` validates the response shape and exits instead.
- Requesting `&models=…` snaps the coordinate to the model grid, so the echoed
  lat/lon and elevation may differ slightly from the input.
- The score says nothing about **light pollution** — it is a sky-conditions
  score, not a darkness-of-site score. Taipei and a 3,000 m ridge with identical
  weather score identically. Pick the site yourself.
- Galactic core coordinates are J2000 (RA 17h45m40.04s, Dec −29°00′28″).
  Precession since then is well under a degree — far below the accuracy of the
  low-precision moon series — so they are used as-is.
- Moon output was cross-checked against Open-Meteo's own `daily=moon_phase`
  field, which the script does not otherwise use.
