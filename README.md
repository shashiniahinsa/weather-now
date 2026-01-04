# Weather App 🌤️

A modern, responsive weather application built with React and Vite that provides real-time weather information and forecasts for cities worldwide.

![Weather App](https://img.shields.io/badge/React-19.2.0-blue)
![Vite](https://img.shields.io/badge/Vite-7.2.4-purple)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.1.18-cyan)

## ✨ Features

- **Real-time Weather Data**: Get current weather conditions for any city worldwide
- **5-Day Forecast**: View detailed weather forecasts for the upcoming days
- **Temperature Unit Toggle**: Switch between Celsius and Fahrenheit
- **Geolocation Support**: Automatically detect and display weather for your current location
- **Responsive Design**: Beautiful UI that works seamlessly on desktop and mobile devices
- **Weather Icons**: Visual representation of weather conditions using Lucide React icons
- **Error Handling**: Comprehensive error messages for better user experience
- **Loading States**: Smooth loading indicators during data fetching

## 🚀 Demo

![Weather App Screenshot](src/assets/Screenshot-myapp.png)

Search for any city to see current weather conditions and forecasts, or use your device's location for automatic weather updates.

## 🛠️ Built With

- **React 19.2.0** - A JavaScript library for building user interfaces
- **Vite 7.2.4** - Next generation frontend tooling
- **Tailwind CSS 4.1.18** - A utility-first CSS framework
- **Lucide React** - Beautiful & consistent icon toolkit
- **OpenWeather API** - Weather data provider

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (version 14 or higher)
- npm or yarn package manager
- An OpenWeather API key (free tier available)

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/shashiniahinsa/weather-now.git
   cd weather-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory and add your OpenWeather API key:
   ```env
   VITE_OPENWEATHER_API_KEY=your_api_key_here
   ```
   
   To get a free API key:
   - Visit [OpenWeather](https://openweathermap.org/api)
   - Sign up for a free account
   - Generate an API key from your account dashboard

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   
   Navigate to `http://localhost:5173` (or the port shown in your terminal)

## 📦 Build for Production

To create a production-ready build:

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

## 🏗️ Project Structure

```
weather-app/
├── public/              # Static assets
├── src/
│   ├── assets/         # Images and other assets
│   ├── components/     # React components
│   │   ├── ErrorMessage.jsx
│   │   ├── LoadingSpinner.jsx
│   │   ├── SearchBar.jsx
│   │   ├── TemperatureToggle.jsx
│   │   ├── WeatherCard.jsx
│   │   └── WeatherForecast.jsx
│   ├── hooks/          # Custom React hooks
│   │   └── useWeather.js
│   ├── services/       # API services
│   │   └── weatherApi.js
│   ├── utils/          # Utility functions
│   │   └── weatherutils.js
│   ├── App.jsx         # Main App component
│   ├── main.jsx        # Application entry point
│   └── index.css       # Global styles
├── .env                # Environment variables (create this)
├── index.html          # HTML template
├── package.json        # Project dependencies
└── vite.config.js      # Vite configuration
```

## 🎯 Key Components

- **SearchBar**: City search functionality with location detection
- **WeatherCard**: Displays current weather information
- **WeatherForecast**: Shows 5-day weather forecast
- **TemperatureToggle**: Switch between Celsius and Fahrenheit
- **LoadingSpinner**: Loading state indicator
- **ErrorMessage**: User-friendly error display

## 🔑 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint for code quality

## 🌐 API Integration

This app uses the [OpenWeather API](https://openweathermap.org/api) to fetch:
- Current weather data
- 5-day weather forecast
- Geocoding for city searches
- Reverse geocoding for coordinates

## 🎨 Styling

The application uses Tailwind CSS for styling with:
- Custom gradient backgrounds
- Responsive design patterns
- Modern glassmorphism effects
- Smooth animations and transitions

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

**Shashini Ahinsa**
- GitHub: [@shashiniahinsa](https://github.com/shashiniahinsa)

## 🙏 Acknowledgments

- Weather data provided by [OpenWeather](https://openweathermap.org/)
- Icons by [Lucide React](https://lucide.dev/)
- Built with [React](https://react.dev/) and [Vite](https://vitejs.dev/)

## 📧 Support

If you have any questions or need help, please open an issue in the GitHub repository.

---

Made with ❤️ using React and Vite
