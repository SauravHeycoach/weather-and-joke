# Joke Generator & Weather App

A simple, clean web page that fetches and displays random jokes and current weather information from public APIs.

## Features

### Jokes
- 🎭 Fetches random jokes from public APIs
- 🔄 Automatic fallback if one API fails

### Weather
- 🌤️ Get weather by city name
- 📍 Get weather using your current location (geolocation)
- 🌡️ Displays temperature, humidity, wind speed, and weather conditions
- 🎨 Beautiful weather icons and descriptions

### General
- ✨ Beautiful, modern UI with gradient design
- 📱 Responsive design that works on all devices
- ⚡ Fast and lightweight - no dependencies required
- 🔀 Easy tab switching between Jokes and Weather

## How to Use

### Option 1: Simple Local Server (Recommended)

1. Open a terminal in this directory
2. Run one of these commands:

**Python 3:**
```bash
python -m http.server 8000
```

**Node.js (if you have it installed):**
```bash
npx http-server -p 8000
```

3. Open your browser and visit: `http://localhost:8000`

### Option 2: Direct File Open

Simply double-click `index.html` to open it in your browser (some APIs may have CORS restrictions, so Option 1 is preferred).

### Using the App

**Jokes Tab:**
- Click the "Get Random Joke" button to fetch a new joke
- A joke automatically loads when you open the page

**Weather Tab:**
- **By City Name:** Enter a city name in the input field and press Enter or click "Get Weather"
- **By Location:** Click "Use My Location" to get weather for your current location (requires location permission)

## APIs Used

### Joke APIs
- **Primary:** [Official Joke API](https://github.com/15Dkatz/official_joke_api)
- **Fallback:** [JokeAPI](https://v2.jokeapi.dev/)

### Weather APIs
- **Weather Data:** [Open-Meteo API](https://open-meteo.com/) - Free weather forecast API
- **Geocoding:** [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) - For city name to coordinates conversion

All APIs are free and require no API keys.

## Tech Stack

- **HTML5** - Structure
- **CSS3** - Styling with gradients and animations
- **Vanilla JavaScript** - API calls and DOM manipulation
- **Fetch API** - For HTTP requests
- **Geolocation API** - For getting user's current location (weather feature)

## Project Structure

```
.
├── index.html    # Main HTML file with embedded CSS and JavaScript
└── README.md     # This file
```

## Customization

Feel free to modify:
- The API endpoints (change the `fetch` URLs in the JavaScript)
- The styling (CSS in the `<style>` tag)
- The layout and content
- Weather display format and information shown
- Tab navigation and UI elements

## License

Free to use and modify as needed!

