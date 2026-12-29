# 🌤 WeatherApp Pro

A responsive weather app built with HTML, CSS and JavaScript, powered by [WeatherAPI](https://www.weatherapi.com/).

---

## 🔹 Features

- **Current weather:** temperature, feels like, condition, humidity, wind, UV index, visibility and pressure
- **Air quality:** AQI rating with PM2.5
- **Forecasts:** hourly (next 24 hours) and up to 5 days, depending on your WeatherAPI plan
- **Charts:** temperature and rain chance for the next 12 hours
- **Sunrise and sunset** times
- **Search:** any city, with city suggestions and recent searches
- **Current location** support
- **Weather alerts** (where available) and daily tips
- **Animated backgrounds:** rain, snow, clouds, sun and stars
- **Dark / light themes** and a °C / °F temperature toggle
- **Responsive layout** for mobile and desktop

---

## 🚀 Getting Started

1. Download or clone this repository.
2. Get your own API key from [WeatherAPI](https://www.weatherapi.com/).
3. In `index.html`, set your key:
   ```js
   const API_KEY = "YOUR_API_KEY";
   ```
4. Open `index.html` in your browser.
5. Search for a city, or click **My Location**.

---

## 📦 Tech Stack

- HTML5, CSS3, JavaScript
- [WeatherAPI](https://www.weatherapi.com/) for weather data
- [Chart.js](https://www.chartjs.org/) for charts
- Google Fonts

---

## ⚠ Security Notes

- The API key is used in client-side JavaScript, so anyone can see it on a deployed site.
- Never commit your real key. For production, use a backend proxy.
- Use HTTPS for location access.

---

## 📌 Future Improvements

- 7-day forecast
- Push notifications for weather alerts
- Backend proxy for the API key
- Offline support and a complete installable PWA (`manifest.json`, `sw.js`)
- Wind and visibility in miles when °F is selected

---

## 📄 License

MIT License
