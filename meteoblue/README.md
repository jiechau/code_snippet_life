# meteoblue

Links into [meteoblue](https://www.meteoblue.com/)'s own forecast pages for any
`lat,lon`. **Nothing is fetched and no key is needed**: the page builds three
URLs and you open them yourself.

**Live demo:** https://jiechau.github.io/code_snippet_life/meteoblue/

- [meteogram](https://jiechau.github.io/code_snippet_life/meteoblue/meteogram.html)
  — a location in (box, saved-spot buttons, 📍 使用目前位置, 🗺️ 在地圖上點選),
  three links out: **All-in-One meteogram**, **MultiModel** and **Astronomy Seeing**.

This folder holds **no script**: there is no call to make.

## Why links and not the API

meteoblue's [Weather API](https://content.meteoblue.com/en/business-solutions/weather-apis/free-weather-api)
needs a key. Non-commercial use is free, but access lasts a year and has to be
renewed. A static page can't hold a key (it would be public the moment it is
published), so this page would need the `cwa_opendata` pattern of a key typed
into the form. Their website takes the coordinate in the path and needs no key,
so a link gets the same picture without any of that.

## The URL

```
https://www.meteoblue.com/en/weather/forecast/meteogramweb/25.071N121.592E
https://www.meteoblue.com/en/weather/forecast/multimodel/25.071N121.592E
https://www.meteoblue.com/en/weather/outdoorsports/seeing/25.071N121.592E
```

- The coordinate is **signed degrees to 3 decimals, each followed by a fixed
  `N` and `E`**: Santiago is `-33.869N-70.209E`. The letters are not
  hemispheres: `33.869S70.209W` is not understood, and meteoblue silently
  shows the last place you looked at instead.
- meteoblue's own links add elevation and time zone
  (`24.14N121.27E3182_Asia%2FTaipei`). Both are optional; without the elevation
  meteoblue uses its own terrain height.
- The second line under the coordinate is the place name, from BigDataCloud's
  keyless reverse geocoder, as on every page with a location box.
