# Live Weather Dashboard

A responsive real-time weather dashboard built with HTML, CSS, and vanilla JavaScript using the **Open-Meteo Geocoding & Forecast APIs** (no API key required).

## Features Implemented
1. **Geocoding Lookup (`findCity`)**: Queries `https://geocoding-api.open-meteo.com/v1/search` and extracts the first matching city (`name`, `latitude`, `longitude`).
2. **Real-Time & 5-Day Forecast (`getWeather`)**: Fetches current temperature (`temperature_2m`), `weather_code`, and 5-day `temperature_2m_max` / `temperature_2m_min`.
3. **WMO Weather Code Mapping**: Maps WMO numerical weather codes into clean, emoji-free labels (`Clear`, `Partly Cloudy`, `Cloudy`, `Fog`, `Drizzle`, `Rain`, `Snow`, `Thunderstorm`) and descriptions.
4. **Safe DOM Rendering**: Uses `document.createElement` and `textContent` along with `toLocaleDateString()` for readable dates.
5. **Complete State Handling**: Displays loading indicator (`Loading...`), disables the submit button during fetch requests, and handles empty input, `City not found`, and `Network problem` errors.
6. **Persistence & Responsive UI**: Saves the last searched city in `localStorage` and adapts across desktop, tablet, and mobile viewports.

## Project Structure
```text
live-weather-dashboard/
├── index.html
├── style.css
├── script.js
└── README.md
```

## How to Publish on GitHub Pages
1. Create a new repository on GitHub (e.g., `live-weather-dashboard`).
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the `main` branch.
3. Open **Settings → Pages** in your GitHub repository.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
