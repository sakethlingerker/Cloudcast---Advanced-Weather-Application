# Cloudcast - Advanced Weather Application

Cloudcast is a modern, responsive weather application that provides real-time weather updates and a 5-day forecast. Built with a focus on user experience, it features a stunning glassmorphism design, dynamic background themes that adapt to weather conditions, and seamless geolocation integration.

## ✨ Features

-   **Real-Time Weather Data**: Get instant access to current temperature, humidity, wind speed, "feels like" temperature, and atmospheric pressure.
-   **5-Day Forecast**: Plan ahead with a comprehensive 5-day weather outlook.
-   **Dynamic Backgrounds**: The application's background changes dynamically to reflect the current weather conditions (e.g., sunny, rainy, snowy), providing an immersive experience.
-   **Geolocation Support**: Automatically detects your location on startup to provide local weather updates instantly.
-   **Smart Search**: Search for weather in any city worldwide. The app remembers your last searched city for convenience.
-   **Glassmorphism UI**: A sleek, modern interface featuring frosted glass effects, smooth animations, and a responsive layout that looks great on all devices.
-   **Responsive Design**: Fully optimized for desktops, tablets, and mobile devices.

## 🛠️ Tech Stack

-   **Frontend**: HTML5, CSS3 (Flexbox, Grid, CSS Variables, Animations)
-   **Scripting**: JavaScript (ES6+, Async/Await, Fetch API)
-   **API**: OpenWeatherMap API
-   **Design**: Custom CSS with Glassmorphism aesthetic, FontAwesome icons, Google Fonts (Poppins)

## 🚀 Getting Started

### Prerequisites

You need a modern web browser and a free [OpenWeatherMap](https://openweathermap.org/) API key.

### Installation & Usage

1.  **Clone the repository** (or download the source code):
    ```bash
    git clone https://github.com/sakethlingerker/Cloudcast---Advanced-Weather-Application
    ```
2.  **Navigate to the project directory**:
    ```bash
    cd Cloudcast---Advanced-Weather-Application
    ```
3.  **Configure your OpenWeatherMap API key**:
    -   Copy `config.example.js` to `config.js` (which is gitignored):
        ```bash
        cp config.example.js config.js
        ```
    -   Replace `YOUR_OPENWEATHERMAP_API_KEY` in `config.js` with your API key.
    -   **Production Security Note**: Client-side JavaScript cannot keep API keys secret from visitors. For public production hosting, route weather requests through a backend or serverless proxy (e.g., Cloudflare Worker, Vercel Function, or Netlify Function) so your OpenWeatherMap key stays on the server.
4.  **Open the Application**:
    -   Open `index.html` in your preferred web browser, or serve it with a local static server (such as VS Code Live Server).

## 📱 How to Use

1.  **Allow Location Access**: When prompted, allow the browser to access your location for automatic local weather updates.
2.  **Search for a City**: Enter a city name in the search bar and press Enter or click the search button.
3.  **View Details**: See detailed weather metrics and the 5-day forecast below the current weather section.
4.  **Use Current Location**: Click the location icon button to reset the view to your current GPS location.

## 🔮 Future Improvements

-   Add hourly forecast details.
-   Implement unit conversion (Celsius/Fahrenheit).
-   Add an interactive map view.

---
*Powered by [OpenWeatherMap](https://openweathermap.org/)*