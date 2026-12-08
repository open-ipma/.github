<img src="https://open-ipma.github.io/icons/icon.svg" alt="" width="72" align="right">

# Open IPMA

A free, open-source weather app for Portugal, plus documentation for the public data it runs on. Everything comes from [IPMA](https://www.ipma.pt/), the Instituto Português do Mar e da Atmosfera.

**Try it: [open-ipma.github.io](https://open-ipma.github.io)**

## The app

- **Forecast:** today at a glance, a 48-hour strip with rain, wind, sunrise and sunset, and a 10-day outlook with temperature range bars.
- **Observations:** the latest readings from nearby IPMA weather stations, kept separate from the forecast.
- **Warnings:** active weather warnings for your district.
- **Map:** forecast temperatures across mainland Portugal for today and the next two days.
- **Installable:** add it to your home screen and it works like a native app, showing the last forecast when you're offline.

The app is plain HTML, CSS and JavaScript on GitHub Pages. Your browser fetches the data straight from `api.ipma.pt`: no server, no tracking, no build step.

## Repositories

| Repository | What it is |
|---|---|
| [open-ipma.github.io](https://github.com/open-ipma/open-ipma.github.io) | Source of the weather app |
| [docs](https://github.com/open-ipma/docs) | Notes on IPMA's JSON endpoints: forecasts, observations, warnings, fire risk, UV and code tables, including the routes IPMA's own website and app use |

## Data

All weather data is © [IPMA](https://www.ipma.pt/) and used under their [open data terms](https://api.ipma.pt/). Open IPMA is not affiliated with IPMA. If you build on the same data, please cache responses and don't poll more often than it changes.
