# AstroCompanion Web Forecast

A web-based astronomy observing conditions forecast tool — the same Weekly Hour Grid from the [AstroCompanion iOS app](https://github.com/adgibs14/AstroCompanion), available in any browser.

## Live Demo

👉 **https://adgibs14.github.io/astro-forecast/**

## Features

- **7-Night Outlook** — colour-coded bar chart of overall observing quality per night
- **Weekly Hour Grid** — interactive heatmap showing hourly conditions across 7 nights
- **Tonight Summary** — dark window times, cloud cover, seeing, wind, moon phase
- **Cell Detail** — tap any cell for a breakdown of cloud%, seeing, wind, temp, moon
- **Geolocation** — auto-detect your location or enter coordinates manually
- **Dark theme** matching the iOS app aesthetic

## Data Sources

| Source | Data | Range |
|--------|------|-------|
| [Open-Meteo](https://open-meteo.com) | Cloud, wind, humidity, temp, pressure levels, CAPE, visibility, precipitation | 16 days |
| [Open-Meteo Air Quality](https://open-meteo.com) | Aerosol optical depth (for transparency) | 7 days |
| [7Timer](http://www.7timer.info) | Astronomical seeing & transparency | 72 hours |

All APIs are free and require no API keys.

## Scoring Algorithm

Identical to the iOS app — 0-100 scale with 7 rating levels:

| Score | Rating | Colour |
|-------|--------|--------|
| 85-100 | 7 Exceptional | Bright green |
| 70-84 | 6 Excellent | Green |
| 55-69 | 5 Good | Teal |
| 40-54 | 4 Fair | Yellow |
| 25-39 | 3 Below Avg | Orange |
| 10-24 | 2 Poor | Red-orange |
| 0-9 | 1 Very Poor | Red |

Components: Cloud cover (40pts), Transparency (20pts), Seeing (15pts), Moon impact (10pts), Darkness (10pts), Wind (5pts). Heavy cloud and precipitation overrides apply.

## Astronomical Engine

Pure JavaScript implementation of Meeus' algorithms:
- Sun position (RA/Dec from ecliptic longitude)
- Moon position and illumination
- Twilight times via binary search for sun altitude crossings
- Julian Date, GMST, LST, equatorial-to-horizontal transforms

## Deploy Your Own

1. Fork this repo
2. Go to Settings → Pages → Source: Deploy from branch → `main` / `/ (root)`
3. Your site will be live at `https://yourusername.github.io/astro-forecast/`

## Tech

Single HTML file, no dependencies. Pure vanilla HTML/CSS/JavaScript.

## License

MIT
