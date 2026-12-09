# Skycast 🌤️

A clean, responsive weather dashboard built with plain HTML, CSS, and JavaScript. Search for a city or use your current location to see current conditions, an hourly forecast, weather details, and the next five days.

## Run it

Open `index.html` in a browser, or serve this folder with any static web server. For example:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Features

- City search and current location
- Current temperature, conditions, and feels-like temperature
- Eight-hour forecast and five-day outlook
- Wind, humidity, UV index, sunrise, and sunset
- Responsive layout for mobile and desktop
- No API key or build step required

Weather and city data are provided by Open-Meteo (https://open-meteo.com/). Location access requires a secure context (HTTPS or localhost).

## Publish on GitHub Pages

Push this repository to GitHub, then open **Settings → Pages**. Choose **Deploy from a branch**, select your default branch and the root folder, and save. This static app needs no build workflow.