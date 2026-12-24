# Weather and AI travel advice: frontend

Pick a place on the map, see its 5-day forecast and get AI-generated travel advice for it. The advice comes from the [backend](https://github.com/bekajorjikia/WEATHER-AI-BACK).

## Run locally

```bash
git clone https://github.com/bekajorjikia/Weather-Clothing--Front.git
cd Weather-Clothing--Front
npm install
```

Create a `.env` file:

```env
VITE_WEATHER_API_KEY=your_openweathermap_key
VITE_API_BASE_URL=http://localhost:3000
```

```bash
npm run dev
```

Run the backend on port 3000 for AI advice. The frontend only needs the OpenWeatherMap key to fetch a forecast.

## Stack

React 19, TypeScript, Leaflet, OpenWeatherMap API
