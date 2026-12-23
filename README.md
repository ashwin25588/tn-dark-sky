# TN Dark Sky

A retro pixel-art dark-sky observation dashboard for **25 cities, hill stations, and coastal sites across Tamil Nadu**. Powered by live, zero-key weather data from [Open-Meteo](https://open-meteo.com/) and client-side astronomy math.

## Features
- **Live Sky Telemetry:** Real-time cloud cover (low/mid/high layers), humidity, visibility, temperature, and wind speed via Open-Meteo (no API key required).
- **Custom Stargazing Score (0–100):** Combines cloud cover, humidity, moon illumination, and estimated Bortle dark-sky class.
- **Animated Pixel-Art Scene:** HTML5 canvas that dynamically reflects cloud cover and terrain type (hill station, coast, or plains).
- **Geolocation + Cookie Persistence:** Automatically matches the nearest Tamil Nadu observatory on load and remembers your selection for 30 days.
- **24-Hour Forecast Chart:** Interactive Chart.js graph for cloud cover and relative humidity.
- **Upcoming Celestial Events:** Filterable Tamil Nadu sky calendar (IST) with a live `HH:MM:SS` countdown for events starting within 24 hours.

## Tech Stack
- HTML5, CSS3, Vanilla JavaScript
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [Chart.js](https://www.chartjs.org/)
- [Open-Meteo API](https://open-meteo.com/)

## Live Demo
Deployed with **GitHub Pages**: `https://<your-username>.github.io/tn-dark-sky/`

## Local Run
No build step required. Just clone the repo and open `index.html` in any modern browser.