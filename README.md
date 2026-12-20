# code_snippet_life

A collection of small, self-contained code snippets. Each snippet lives in its own folder with its own `README.md` describing what it does and how to run it.

**Live demo:** https://jiechau.github.io/code_snippet_life/index.html

## Snippets

| Snippet | Description |
| --- | --- |
| [google_news_url/](google_news_url/README.md) | Resolve a Google News redirect URL (e.g. from an RSS feed) to its real destination URL. Python and Node implementations. |
| [cwa_opendata/](cwa_opendata/README.md) | Query Taiwan CWA Open Data for daily sunrise/sunset (`cwa_sunrise.py`) and moonrise/moonset (`cwa_moonrise.py`) times per county. The only snippet needing an **API key** — free, and on the demo pages a box on the form. |
| [open_meteo/](open_meteo/README.md) | Open-Meteo weather API (no key needed): a raw one-call demo returning the exact JSON plus the request URL (`open-meteo.py`). |
| [astro_score/](astro_score/README.md) | Score how good each upcoming hour is for stargazing and Milky Way astrophotography at a GPS location (`milkyway.py`) — Open-Meteo cloud forecasts combined with locally computed sun, moon and galactic-core geometry. |
| [pure_math/](pure_math/README.md) | The astronomy behind `astro_score/`, one formula per page: galactic-core altitude, the same for M42, solar altitude, lunar altitude and phase. Demo pages only — no script and **no API call**, just numbers in and numbers out. |
| [light_pollution/](light_pollution/README.md) | How dark is the sky at a `lat,lon`? Decodes a tile of David Lorenz's World Atlas of Artificial Night Sky Brightness to SQM, Bortle (decimal and integer) and LP Zone, one point at a time or as a pannable map. Demo pages only — the tiles are static files, so there is no script and no key. |
| [osrm/](osrm/README.md) | Driving time and distance from one `lat,lon` to every `places.js` spot, in one call to OSRM's public `/table` service (no key needed; OpenStreetMap roads, no live traffic). Demo page only — the call is one keyless `GET`, so there is no script. |
| [meteoblue/](meteoblue/README.md) | Links into meteoblue's All-in-One meteogram, MultiModel and Astronomy Seeing pages for any `lat,lon`. Demo page only — it fetches nothing and needs no key; you open the links yourself. |
| [bigdatacloud/](bigdatacloud/README.md) | Reverse-geocode a `lat,lon` to place names with BigDataCloud (no key needed). Demo page only — the call is one keyless `GET`, so there is no script. |

## Demo pages

Some snippets have a browser demo. Pushing to `main` publishes the repo as a
static site to both hosts:

| Host | Config | URL |
| --- | --- | --- |
| GitHub Pages | [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) | https://jiechau.github.io/code_snippet_life/index.html |
| GitLab Pages | [`.gitlab-ci.yml`](.gitlab-ci.yml) | https://jiechau.gitlab.io/code_snippet_life/index.html |

The GitLab URL has Pages access control on, so it redirects to a GitLab login
rather than serving anonymously. `origin` also pushes to Bitbucket, which offers
no Pages hosting — it is a mirror only.

One file is shared by every demo page: [`places.js`](places.js) at the repo root
holds the saved stargazing spots (大崙頭山乘風堡, 大園黃金海岸, 後龍外埔漁港, 溫寮漁港沙灘, 王功漁港, 東石漁港, 漁光島, 魔幻咖啡, 龜吼漁港, 大武崙砲台, 大溪蜜月灣, 東澳灣, 新城鄉煙波, 壽豐鹽寮漁港, 豐濱石梯坪, 成功三仙台, 東河金樽, 台東市加路蘭, 台東大武, 龍磐公園, 內洞停車場, 拉拉山, 合歡山, 雲海大飯店, 上東埔停車場, 向陽山屋, 柚子湖, 山水沙灘, 南石滬公園) that fill
the location buttons,
plus the default coordinates taken from the first entry. Each page loads it as
`../places.js`, so adding or reordering a spot is a one-line change in one file
rather than the same edit made nine times. It is the only file shared across
snippet folders. The two `cwa_opendata/` pages are the exception that does not
load it: that API is addressed by **county**, not by `lat,lon`, so they offer the
22 county names instead.

That first entry is not a saved spot: **輸入** is wherever you are asking about
right now — what each page's location box writes back to, and what its
**使用目前位置 (use current position)** button points at the device's own GPS.
Keeping it in the shared list rather than in a page is what lets
[astro-score_daily.html](astro_score/astro-score_daily.html) join in: its rows *are*
the places, so 輸入 is a row and its box edits that one row rather than choosing the
place. Geolocation needs
a secure context, so it works on the published `https://` pages and on `localhost`
but not on `file://`; a refusal is printed beside the button and nothing is stored,
so a reload is back to the coordinate the file was written with.

All nine pages offer a third way to fill 輸入, beside typing and the GPS:
**🗺️ 在地圖上點選 (pick on the map)** opens an OpenStreetMap map over the page,
and whatever ends up under the crosshair is written into the box. It is
`pickOnMap()` in `places.js`, sitting beside `currentPosition()` — keyless, like
every other service in this repo, and with **no map library** behind it: a slippy
map is a Mercator formula, a grid of `<img>` tiles and a drag handler. Needing
neither a permission nor a secure context, it is the one of the two location
buttons that also works over `file://`.

Every page with that box also names the coordinate on a second line —
中華民國/臺北市/內湖區, from BigDataCloud's keyless `reverse-geocode-client` — which
matters most when you have just picked a point off the map and nobody typed it. The
map's tiles and that name are **helpers for the box, not data the page is about**:
they put no number, row or cell on screen, nothing computed reads them, and both
fail to nothing. That is why `pure_math/` is still "no API call" and the
`open_meteo/` pair still shows nothing but the API.

Pages are two levels of list: the root [`index.html`](index.html) links to one
`<snippet>/index.html` per snippet folder, and that folder list links to one page
per demo, each named after the script it ports.
Both `astro_score/astro-score_*.html` pages are an exception: they are re-scoped
forks of `open_meteo/open-meteo_readable.html` rather than ports of one script, so
they take the folder's name. `bigdatacloud/` and `pure_math/` hold no script at
all, so their pages are named after what they compute instead — the endpoint
called (`reverse-geocode-client` → `reverse-geocode.html`), or the quantity
produced (`galactic_center.html`, `orion_nebula_m42.html`).

| Page | Demo of |
| --- | --- |
| [open_meteo/open-meteo.html](open_meteo/open-meteo.html) | `open_meteo/open-meteo.py` — fill in the arguments, submit, see the request URL and the returned JSON. |
| [open_meteo/open-meteo_readable.html](open_meteo/open-meteo_readable.html) | The same request, drawn as an hour-by-hour forecast grid: a tab per model, a row per variable, colour-coded and scrollable. Both pages in this folder are deliberately **API-only** — every row is a series Open-Meteo returned, with no locally computed astronomy. |
| [astro_score/astro-score_readable.html](astro_score/astro-score_readable.html) | That grid cut down to what stargazing needs: the cloud decks plus 降雨/氣溫 (all four models fetched together, 雲量來源 tabs picking which one the grid is drawn from and 觀星 scored with, defaulting to `ecmwf_ifs025`), locally computed 太陽/月亮/月相/銀心 rows (the last being the Milky Way core's altitude, shown but not scored, with a 銀心 (max) row under it giving the fixed ceiling `90° − |緯度 + 29°|` that latitude allows), the same altitude-and-ceiling pair again for the **Orion Nebula** as M42 (°) / M42 (max) — the winter target to the core's summer one, on the same 25° airmass scale so the two read straight down a column — the site's light pollution as 光害 (SQM) / app Bortle (lightpollutionmap.app's decimal scale) / LP Bortle / LP Zone from [David Lorenz's World Atlas](https://djlorenz.github.io/astronomy/lp/) — the one keyless, CORS-enabled light-pollution source, read straight out of its gzipped binary tiles with `DecompressionStream`, the place the coordinates fall in (中華民國/宜蘭縣/南澳鄉/蘇澳鎮, via BigDataCloud's keyless reverse geocoder), and a 觀星 score per hour — `(100 − 雲量) × (100 − 月亮扣分) / 100`, zeroed while the sun is above −10°, where 月亮扣分 = MoonHeight × the moon's lit fraction, MoonHeight ramping 0 → 100 as the moon climbs 0° → 30°. An extra-params box prefilled `past_days=7` extends the grid backwards, visible once 從現在開始 is unticked. Loosely after `astro_score/milkyway.py`. |
| [astro_score/astro-score_daily.html](astro_score/astro-score_daily.html) | The same 觀星 score, one week at a glance: a row per place, a column per day, and each cell two block glyphs `▂▄▆█` — one per half-day (00–11, 12–23), sized by the **best** 觀星 hour in it (>90 `█`, >70 `▆`, >50 `▄`, >30 `▂`, at or below 30 blank) — each over a purple strip shaded by the block's best **MilkyScore**, `銀心 altitude° × 觀星/100` (>50, >40, >30, >20, blank at or below 20), which colours only when the sky is good *and* the galactic core is up, and an orange strip under that for the **OrionScore**, the identical product for M42 on the identical ladder. The two rarely paint together and that is the point: A* is a summer target and M42 a winter one, and even within one autumn night the core owns the evening while M42 owns the small hours — so the purple tends to fall under a day's right glyph and the orange under the next day's left one. A night straddles midnight, so it reads across two cells: one day's right glyph beside the next day's left one. The first row is 輸入, the `places.js` entry that is not a saved spot: a `lat,lon` box above Fetch, a 📍 使用目前位置 button and a 🗺️ 在地圖上點選 map picker move that one row, while the saved spots stay as the file has them; a second meta line names it (`輸入: 中華民國/新北市/烏來區`) from the same keyless BigDataCloud lookup the readable page uses. One request per place instead of one for a location box (pooled 4 at a time, since Open-Meteo 429s a burst), each returning all four forecast models; tabs pick which model the bars are scored from, defaulting to `ecmwf_ifs025` (`jma_seamless`, with its ~5 km nest over Taiwan, is one click away). An extra-params box prefilled `past_days=7` adds the week just gone as columns left of today, hidden until 從今天開始 (hide past days) is unticked — it starts ticked, so the page opens on today and the days ahead. It also fetches once on load rather than waiting for a first Fetch click. Under every bar, the sky's own calendar: **four rows per cell that the forecast cannot touch**: three digits giving how high a body got during that half-day's dark hours in tens of degrees — purple for **A\* (銀心)**, orange for **M42**, slate for the **moon** (`6` = reached the sixties, blank = never cleared 10°) — and the **moon phase** `🌑 🌒 🌓 🌔 🌕 🌖 🌗 🌘` once per cell. Dark is the page's own −10° sun threshold, the one AstroScore already zeroes the score above; 10° rather than the horizon because below that you are looking through five or more atmospheres of haze. Because none of the four reads a cloud model they stay true at the right-hand end of the grid where the bars have given out, so a digit under a blank bar (the subject was up, the sky was hopeless) or under a no-forecast `·` is the useful case: the page answers *when is the season* beside *which night is clear*. Tens only, never two digits and never `0`, so a blank is unambiguous and a row reads along as well as down — `3 3 3 … 2 2 2` is a target going out of season week by week, which a plain presence mark could not show. **The slate digit means the opposite of the two above it** — same rule, high is bad — read beside the phase glyph, since MoonPenalty scales the moon's height by how lit it is; paired with the bar it finds the moonless window inside a moonlit night, since the digit is the block's worst hour and the bar its best. The two target rows almost never both carry a digit in the same block — over a live 16-day response at 龍磐公園 all 32 blocks carried exactly one, M42 reading `6` in the small hours and A\* `3` then `2` in the evening — so the orange falls under a day's left glyph and the purple under its right, the same one-night-across-two-cells reading as the bars. The phase glyph is per **cell**, not per block: the elongation moves ~12° a day, under a third of the 45° each glyph covers, so there is nothing to say twice; it is drawn for the moon's culmination and tilted as seen facing south, as in an almanac, and with the slate digit beside it makes the pair *how bright* and *how high*. (`astro-score_daily_full.html`, its old name, now redirects here.) |
| [astro_score/astro-score_summary.html](astro_score/astro-score_summary.html) | `astro-score_daily` in sentences, Traditional Chinese: for tonight and the six nights after, first the **moon** sets the shooting window (after full: until moonrise; before full: after moonset; near new: all night; near full: none), then every `places.js` spot is ranked by average **ClearScore** (100 − Cloud) inside that window. Tonight is ranked over only your position plus the nine saved spots **quickest to drive to** (one keyless OSRM `/table` call, as on `osrm/osrm_travel_time.html`; straight-line distance if OSRM is down), and also gets a one-line ClearScore verdict and an overall one from the best-hour **AstroScore** (moon included); each night of the week is one line. Same time + `lat,lon` inputs as the map page, no place pills, no model tabs (cloud from `ecmwf_ifs025`), no status line once the text is up, no intro, notes or request URLs — just the form and the text; one 8-day request per place, pooled 4 at a time. No API key. |
| [astro_score/astro-score_map.html](astro_score/astro-score_map.html) | `astro-score_daily`'s cell, laid out on a map: a **time** and a `lat,lon` in (the inputs of `pure_math/galactic_center.html`), and every `places.js` spot drawn where it is, each carrying **only the time box's date** — the two night blocks, each cut down to its AstroScore bar and ClearScore strip (the Milky/Orion strips, altitude digits and moon phase are in the hover text). One `start_date=end_date` request per place (pooled 4 at a time, successes cached 10 minutes, so moving 輸入 refetches one card), all four models with 雲量來源 tabs. Cards that would overlap are nudged off their pin on a leader line. Esri light-gray basemap through the same hand-rolled slippy map as `places.js`. No API key. |
| [astro_score/astro-bookmark.html](astro_score/astro-bookmark.html) | Not a demo of anything here: a plain list of the outside pages worth a look before driving out — CWA 月相圖, two light-pollution maps ([lightpollutionmap.info](https://www.lightpollutionmap.info/), [lightpollutionmap.app](https://lightpollutionmap.app/zh-tw/)), ncdr 即時降雨 / ncdr 5days, and CWA 雷達回波圖, windy, CWA 一週 / 一週 town / 降水預報, and the meteoblue all-in-one meteogram at `places.js`'s 輸入 (copied by hand, so it does not follow the file), 船舶動態 and 路況管制查詢. No form, no request, no script; it shares none of the demo pages' machinery. |
| [pure_math/galactic_center.html](pure_math/galactic_center.html) | The `銀心` row of `astro-score_readable`, on its own: a local time and a `lat,lon` in, the Milky Way core's altitude and azimuth out, with Julian Day, GMST, local sidereal time and hour angle all printed on the way. Sagittarius A* is a fixed equatorial position, so this needs no ephemeris — and it shows the `銀心 (max)` ceiling `90° − |φ − δ|` beside the live value. **No API call.** |
| [pure_math/orion_nebula_m42.html](pure_math/orion_nebula_m42.html) | The `M42 (°)` and `M42 (max)` rows of `astro-score_readable` — and the altitude behind the daily grid's orange strip — on their own, the same way `galactic_center.html` shows the `銀心` pair. It **is** that page with one pair of constants changed (RA 05h35m17.3s, Dec −05°23′28″ in place of Sagittarius A*), which is most of the point: a fixed equatorial position needs no ephemeris, so swapping the pair is the whole port. At δ = −5° the winter target rides ~59°–63° over Taiwan where the core reaches only ~36°–39°. The one formula in this folder with **no `milkyway.py` counterpart** to check against. **No API call.** |
| [pure_math/sun_phase.html](pure_math/sun_phase.html) | The `太陽` row on its own — Meeus' two-term solar series from mean longitude through the centre correction to altitude and azimuth, ending in the `DARK_SUN_ALT` (−10°) verdict that zeroes an hour's 觀星 score. Names the conventional twilight bands for context. **No API call.** |
| [pure_math/moon_phase.html](pure_math/moon_phase.html) | The `月亮` and `月相` rows on their own — the five fundamental arguments, then 14 longitude / 8 latitude / 4 distance terms, then altitude, then the illuminated fraction from the moon–sun elongation, and the Chinese phase name (`moon_phase_name()` ported from `milkyway.py`). Ends with 月亮扣分 = MoonHeight (0→100 over 0°→30°, `MOON_FULL_ALT`) × the lit fraction. **No API call.** |
| [bigdatacloud/reverse-geocode.html](bigdatacloud/reverse-geocode.html) | BigDataCloud's keyless `reverse-geocode-client` endpoint — a `lat,lon` in, the raw JSON of place names out, plus `countryName/principalSubdivision/city/locality` joined into the one line `astro_score` keeps from it. Same page as `open-meteo.html` with the form cut to a single input. |
| [light_pollution/binary-tile.html](light_pollution/binary-tile.html) | One tile of [David Lorenz's World Atlas](https://djlorenz.github.io/astronomy/lp/), fetched and decoded in the browser: a `lat,lon` and an atlas year in; **SQM**, **app Bortle** (lightpollutionmap.app's decimal scale), **LP Bortle** and **LP Zone** out, with every intermediate and the raw bytes shown. The file holds neither SQM nor Bortle — just one quantised integer per 30-arcsec grid point, delta-encoded — so the page is mostly the decode. Year buttons re-read the same point from 2016–2025, which turns the atlas into a trend. Same code as the `光害` rows of `astro-score_readable.html`. |
| [light_pollution/light_pollution_map.html](light_pollution/light_pollution_map.html) | The same atlas as a **map**: Lorenz's sky-brightness layers (2016–2025, plus his 2013–2025 trend) or NASA GIBS' VIIRS night lights — the 2012 and 2016 Black Marble composites and a **nightly** NOAA-20 layer with a date box — over a choice of basemap, with an opacity slider and the atlas's 15-step colour key. **Click anywhere and it reads that point**: SQM / app Bortle / LP Bortle / LP Zone from the *binary* tile `binary-tile.html` decodes. Past zoom 8, where the rendered tiles run out, the page **paints the overlay itself from those same binary tiles**, so the colour and the number are the same numbers and a deep zoom shows the real 30-arcsec grid instead of a smear. Saved spots, 📍 使用目前位置 and a shareable `#lat=…&lon=…&z=…` link. No key and no map library: the slippy map is the Mercator pair and a grid of `<img>` tiles already in `places.js`. |
| [cwa_opendata/cwa_sunrise.html](cwa_opendata/cwa_sunrise.html) | `cwa_opendata/cwa_sunrise.py` — a county and a date in, Taiwan CWA's own sunrise / transit / sunset times and azimuths out, plus the length of the day, formatted exactly as the script prints it. **Needs a free API key**, which is a box on the form: a static page has no `CWA_API_KEY` and no `config.yml` to read, and nothing is stored, so it is typed per visit. |
| [cwa_opendata/cwa_moonrise.html](cwa_opendata/cwa_moonrise.html) | `cwa_opendata/cwa_moonrise.py` — the same, for the moon, which does not keep to a calendar day: it rises ~50 min later each time, so rise, transit and set are fetched over a **three-day** window and stitched into the one cycle that starts on the day you asked for, with borrowed times tagged 昨 or 明. The three records are laid out under the answer with the cells the stitching took highlighted, and a line names which of the six branches fired. Same API-key box. |
| [osrm/osrm_travel_time.html](osrm/osrm_travel_time.html) | OSRM's keyless `/table` service — a start `lat,lon` in (box, saved-spot pills, 📍 使用目前位置, 🗺️ 在地圖上點選), driving time, road distance, straight-line distance and detour ratio to **every** `places.js` spot out, from **one** request, sorted by time. Flags spots OSRM had to move to reach a road — 柚子湖 on 綠島 lands 35 km away on the Taiwan coast, so its time is not to the island. Free-flow speeds on OpenStreetMap roads: no live traffic, and mountain roads (拉拉山, 合歡山) come out optimistic. Same layout as `open-meteo.html`, with the raw JSON folded under the table. |
| [meteoblue/meteogram.html](meteoblue/meteogram.html) | No request at all: a `lat,lon` in (box, saved-spot pills, 📍 使用目前位置, 🗺️ 在地圖上點選), three links to meteoblue's own pages out — All-in-One meteogram, MultiModel, Astronomy Seeing — which you open yourself in a new tab. Their data API needs a key; their website takes the coordinate in the path (`25.071N121.592E`, signed, so Santiago is `-33.869N-70.209E`) and does not. Place name on the second line as everywhere. |
| [google_news_url/google_new_url.html](google_news_url/google_new_url.html) | `google_news_url/google_new_url.py` — search the Google News RSS feed for a keyword, sort by `<pubDate>`, and resolve the newest N redirect links to real article URLs. **Requires a CORS proxy of your own** (URL template + optional basic auth, typed into the page; it must forward POST). |

Pages hosting is **static**, so a demo page cannot run the Python; it re-implements
the snippet in JavaScript and calls the upstream API directly from the browser.
`pure_math/` sidesteps that entirely — it calls no API, so a static host is all it
ever needed.
That is straightforward for a keyless, CORS-enabled API like Open-Meteo or
BigDataCloud's `-client` endpoints. `cwa_opendata` needs a credential, which a
static page cannot hold — there is no environment variable to read, and a key in
the source would be public the moment it is published — so its two pages ask for
one in a **form field** instead: masked in the displayed URL, sent only to
`opendata.cwa.gov.tw`, and kept between visits in this browser's `localStorage`
only if you tick **記住金鑰**, which is off by default. (CWA's successful responses
send `Access-Control-Allow-Origin: *`; its 401 does not, so a wrong key reaches the
browser as a blocked request rather than a readable status, and both pages say so.)
`google_news_url` scrapes `news.google.com`, which sends no
`Access-Control-Allow-Origin` at all, so its page routes every request through a
CORS proxy **you supply** — its URL template plus optional basic auth are three
fields on the form, held for the request unless you tick 記住 proxy 設定, which
keeps all three in this browser's `localStorage` (off by default, deleted the
moment you untick it). It has to forward `POST` as well as `GET`: the resolve step
is a POST to `batchexecute`, which answers `405` to a GET. The free public proxies
the page used to offer are gone; none of them worked. Where a page and a script
are two implementations of the same snippet, changing one means mirroring the other.

Preview locally with any static server:

```bash
python3 -m http.server   # then open http://localhost:8000/
```
