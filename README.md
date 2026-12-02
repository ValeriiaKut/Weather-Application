# Mykolyna Pogoda

A weather web app for cities in Poland. It shows current conditions, a five-day forecast, and lets you save favorite cities.

The interface is in Polish. Data comes from [OpenWeatherMap](https://openweathermap.org/).

## Features

- Current weather for Warsaw, Kraków, Gdańsk, Wrocław, Katowice, and Łódź
- City search by name
- Detail card: temperature, conditions, wind, wind direction, and cloud cover
- Five-day forecast with animated icons
- Unit switcher: °C and °F
- Favorite cities

## Stack

- React 19 and Vite
- React Router
- Redux Toolkit
- Tailwind CSS
- Lottie (weather icons)

## Getting started

You need [Node.js](https://nodejs.org/) 18 or newer and a free [OpenWeatherMap](https://openweathermap.org/api) API key.
npm install
Create a .env file in the project root:
VITE_WEATHER_API_KEY=your_key
npm run dev
The app opens at the address Vite prints (usually http://localhost:5173).

## Scripts

| Command | What it does |
| --- | --- |
| npm run dev | Development server |
| npm run build | Production build |
| npm run preview | Preview the production build |
| npm run lint | Run ESLint |

## Pages

| Path | Page |
| --- | --- |
| / | City list and search |
| /miasto/:cityId | City details and forecast |
| /ulubione | Favorite cities |

## Project structure
src/
  api/            OpenWeatherMap requests
  components/     cards, details, unit switcher
  pages/          home, city details, favorites
  store/          Redux: temperature unit and favorites
  utils/          temperature conversion

## Views
<img width="1280" height="616" alt="telegram-cloud-photo-size-2-5226935325215629410-y" src="https://github.com/user-attachments/assets/c2114327-4992-44dd-b329-4a71adb59d7c" />

