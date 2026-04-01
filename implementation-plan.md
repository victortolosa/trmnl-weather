# TRMNL Weather Plugin — Implementation Plan

## Overview

| Property | Value |
|---|---|
| Strategy | Polling (single URL) |
| Data source | Open-Meteo API — free, no API key, no signup |
| Templating | Liquid + TRMNL framework CSS |
| Layout | Full screen (800×480) |

---

## Phase 1 — Plugin Setup in TRMNL

1. From the Plugins tab, search for and create a new **Private Plugin**
2. Name it `Weather Dashboard`
3. Set Strategy to **Polling**
4. Enable **Remove Bleed Margin** (the layout fills edge-to-edge)

---

## Phase 2 — Polling URL Construction

Open-Meteo returns everything in one call. Build the URL with your coordinates and the variables needed for all four display sections.

**Base URL:**
```
https://api.open-meteo.com/v1/forecast
```

**Required parameters:**
```
latitude=##{{lat}}
longitude=##{{lon}}
timezone=auto
temperature_unit=fahrenheit
wind_speed_unit=mph
current=temperature_2m,apparent_temperature,weather_code,wind_speed_10m,relative_humidity_2m,is_day
hourly=temperature_2m,precipitation_probability,weather_code
daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max,sunrise,sunset
forecast_days=7
```

**Full URL (paste into Polling URL field):**
```
https://api.open-meteo.com/v1/forecast?latitude=##{{lat}}&longitude=##{{lon}}&timezone=auto&temperature_unit=fahrenheit&wind_speed_unit=mph&current=temperature_2m,apparent_temperature,weather_code,wind_speed_10m,relative_humidity_2m,is_day&hourly=temperature_2m,precipitation_probability,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max,sunrise,sunset&forecast_days=7
```

The `##{{lat}}`, `##{{lon}}`, and `##{{city_name}}` references are populated from Form Fields (Phase 3).

---

## Phase 3 — Form Fields (YAML)

Add these fields so users can configure their location without editing the URL directly.

```yaml
- type: text
  label: Latitude
  name: lat
  default: "37.5630"
- type: text
  label: Longitude
  name: lon
  default: "-122.3255"
- type: text
  label: City Name
  name: city_name
  default: "San Mateo, CA"
```

---

## Phase 4 — Liquid Markup Layout

The screen is divided into four stacked sections.

### Section 1 — Current Weather (top, ~35% height)

- Display `##{{current.temperature_2m | round}}°F` as large type
- Display `##{{city_name}}` from form field
- Map `##{{current.weather_code}}` to a WMO condition label (via Liquid `case/when`) and a matching icon
- Show feels-like, humidity, and wind speed as supporting metadata

### Section 2 — Sunrise / Sunset (inline with current)

- Pull `##{{daily.sunrise[0]}}` and `##{{daily.sunset[0]}}` (index 0 = today)
- These return ISO datetime strings — format with Liquid's `| date: "%l:%M %p"` filter

### Section 3 — Hourly Forecast (middle strip)

- Use a Liquid `for` loop over `##{{hourly.time}}` with a limit of 8 entries
- Each cell shows: time label, condition icon (from `hourly.weather_code[i]`), temperature, rain probability
- See the note in Phase 6 about handling the current-hour offset

### Section 4 — 7-Day Forecast (bottom strip)

- Loop over `##{{daily.time}}` with limit 7
- Each day cell shows: short day name (`| date: "%a"`), condition icon, high temp, low temp, rain probability

### Title Bar (TRMNL standard)

```html
<div class="title_bar">
  <img class="image" src="https://trmnl.com/images/plugins/trmnl--render.svg" />
  <span class="title">Weather</span>
  <span class="instance">##{{city_name}}</span>
</div>
```

---

## Phase 5 — WMO Weather Code Mapping

Open-Meteo uses WMO weather interpretation codes (0–99). Build a Liquid `case/when` block to map these to labels and icons. Key mappings:

| Code(s) | Condition | Icon suggestion |
|---|---|---|
| 0 | Clear sky | ☀ |
| 1–3 | Partly cloudy | ⛅ |
| 45, 48 | Fog | 🌫 |
| 51–67 | Drizzle / Rain | 🌧 |
| 71–77 | Snow | ❄ |
| 80–82 | Rain showers | 🌦 |
| 95–99 | Thunderstorm | ⛈ |

Since TRMNL is e-ink (black and white 2-bit grayscale), use SVG inline icons or TRMNL's own icon library rather than emoji for reliable rendering. Build a reusable icon snippet in the **Shared** markup tab to keep layout tabs DRY.

---

## Phase 6 — Key Liquid Patterns

```liquid
{{- current.temperature_2m | round -}}°

{{- daily.sunrise[0] | date: "%l:%M %p" -}}
{{- daily.sunset[0] | date: "%l:%M %p" -}}

{% for i in (0..7) %}
  {{ hourly.time[i] | date: "%l%p" }}
  {{ hourly.temperature_2m[i] | round }}°
  {{ hourly.precipitation_probability[i] }}%
{% endfor %}

{% for i in (0..6) %}
  {{ daily.time[i] | date: "%a" }}
  {{ daily.temperature_2m_max[i] | round }}° / {{ daily.temperature_2m_min[i] | round }}°
  {{ daily.precipitation_probability_max[i] }}%
{% endfor %}
```

---

## Phase 7 — Testing & Iteration

1. Save the plugin, then click **Force Refresh** to pull live Open-Meteo data
2. Open **Edit Markup** and confirm merge variables appear under "Your Variables"
3. Build layout iteratively — start with just current weather, then add sections one at a time
4. Use TRMNL's live preview to check rendering before pushing to device
5. Tune font sizes — TRMNL's e-ink display renders Inter at small sizes well, but dense layouts benefit from tighter `line-height` values

---

## Notes

- **No API key needed** — Open-Meteo is free for personal/non-commercial use, no signup required
- **Polling interval** — TRMNL refreshes on your device's schedule; weather data is fresh enough at 15–30 min intervals
- **Hourly slice offset** — the trickiest part is displaying the *current* 8 hours rather than midnight-to-8am. The cleanest workaround is a `DOMContentLoaded` JS block that uses `##{{trmnl.user.utc_offset}}` to hide past hours and show only upcoming ones. For a server-side approach, pre-process the slice with a Cloudflare Worker before sending to TRMNL
- **Icons** — TRMNL's framework CSS includes utility icon classes; confirm available weather icons at `trmnl.com/framework` before committing to a rendering approach. Inline SVG paths are the most reliable fallback on e-ink
- **Dark mode** — TRMNL devices are always black and white, so no dark mode handling is needed in the markup