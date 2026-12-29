# 🌤 Weather App

WeatherApp Pro is a responsive weather application built with HTML, CSS, and JavaScript. It uses WeatherAPI to show live conditions, hourly updates, and a five-day forecast for any city. Users can check air quality, UV index, humidity, wind, sunrise, and sunset in one dashboard. It features temperature charts, animated weather backgrounds, dark and light themes, Celsius and Fahrenheit units, current location support, recent searches, city suggestions, weather alerts, and daily tips.

---

## 🔹 Features

1. **Mobile-Friendly Card Layout** – Optimized for mobile screens with responsive design.  
2. **Dark / Light Mode Toggle** – Easily switch between dark and light themes.  
3. **Dynamic Background** – Background gradient changes based on weather conditions (sunny, cloudy, rainy, snow).  
4. **Current Location Support** – Fetch weather using your device's GPS location.  
5. **Weather Details** – Displays Temperature, Humidity, Wind, Condition, and Weather Icon.  
6. **Search Functionality** – Search for any city worldwide.  

---

## 🚀 How to Use

1. Open `index.html` in your browser.  
2. Enter a city name in the input field and click **Search**, or click **Use Current Location**.  
3. The weather card will display:
   - Temperature
   - City and Country
   - Weather Condition
   - Humidity & Wind Speed  
4. Toggle Dark / Light mode using the button in the navbar.

---

## 📦 Tech Stack

- HTML5, CSS3, JavaScript  
- [WeatherAPI](https://www.weatherapi.com/) for real-time weather data  
- CSS variables for theming and dynamic background  

---

## ⚠ Security Notes

- API key is exposed in client-side JS in this version (suitable for learning/demo).  
- For production or public repositories, **use a backend proxy** to keep API key secure.  
- Always serve over **HTTPS** for geolocation support.  
- Validate user input to prevent injection attacks.

---

## 📌 Future Improvements

- 7-day forecast display  
- Animated weather backgrounds  
- Push notifications for weather alerts  
- Backend integration for secure API handling  
- Publish as installable PWA or native mobile app

---

## 📄 License

MIT License
