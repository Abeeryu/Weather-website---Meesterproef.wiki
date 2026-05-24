## 1. Framework
The project was created using SvelteKit:

npm create svelte@latest weather-app

Selected:
- Minimal template
- JavaScript
- npm as package manager

---

## 2. Development server
npm install
npm run dev

# 🗄️ Supabase Setup

A Supabase project was created to handle the database.

Project includes:

- Table: favorite_cities
- Columns:
  - id (uuid)
  - city (text)
  - created_at (timestamp)

# 🔐 Security (RLS)

Row Level Security was enabled in Supabase.

Two policies were created:

## Read access
Allows all users to read data from the table.

## Insert access
Allows users to add new cities to the database.

This ensures controlled access while still allowing frontend interaction.

# 🔌 Supabase Integration

Supabase was connected to SvelteKit using the JavaScript client.

## Installation:
npm install @supabase/supabase-js

## Client file:
src/lib/supabaseClient.js

This file connects the frontend to Supabase using environment variables.

# 🌐 Environment Variables

A `.env` file was created to securely store API keys:

VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
VITE_WEATHER_API_KEY=...

The app uses these values to connect to Supabase and OpenWeather API.

# 🌦️ Weather API Integration

The OpenWeather API is used to fetch live weather data.

Users can:
- Enter a city name
- Get current temperature
- View weather conditions

Example API call:
api.openweathermap.org/data/2.5/weather?q=Amsterdam&appid=API_KEY&units=metric

# 🚀 Current Progress

✔ SvelteKit project setup complete  
✔ Supabase database created  
✔ RLS security configured  
✔ Supabase connected to frontend  
✔ Weather API key configured  
⏳ Weather UI functionality in progress  
⏳ Saving and loading cities in progress  

## Weather App Functionality

The main feature of the application is a real-time weather search system.

🔍 User Flow
User enters a city name in the input field
User submits the form
The app sends a request to OpenWeather API
Weather data is returned in JSON format
The UI updates automatically with the results

## Data Displayed

When the request is successful, the app shows:

🌍 City name
🌡️ Temperature (in Celsius)
☁️ Weather description
💨 Wind speed

## Error Handling

The application handles different error cases:

Empty input → shows “Please enter a city”
Invalid city → shows API error message
Failed request → prevents app crash

This ensures the UI always stays stable.

## State Management (SvelteKit)

The app uses Svelte’s reactive state system:

city → stores user input
weather → stores API response
error → stores error messages

Example:

let city = $state('');
let weather = $state(null);
let error = $state('');

Core Logic Overview

The main function responsible for fetching weather data:

async function getWeather(event) {
  event.preventDefault();

  error = '';

  if (!city.trim()) {
    error = 'Please enter a city';
    return;
  }

  const res = await fetch(
    `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=API_KEY&units=metric`
  );

  const data = await res.json();

  if (data.cod != 200) {
    error = data.message;
    weather = null;
    return;
  }

  weather = data;
}

# ⏭️ Next Steps

- Improve weather UI design
- Display saved cities from Supabase
- Allow clicking saved cities to reload weather
- Add loading and error states
- Improve overall user experience

## Project Setup

- Created SvelteKit project using npm create svelte@latest
- Selected minimal template
- Installed dependencies using npm
- Ran development server using npm run dev

## Supabase Setup

- Created Supabase project
- Created database table: favorite_cities

**Table structure:**
- id (uuid)
- city (text)
- created_at (timestamp)

## Security (RLS)

- Row Level Security was enabled.

- Policies created:

**Read access:**

- Allows users to read data from the table.

**Insert access:**

- Allows users to add new cities.

## Frontend Integration

- Installed Supabase client:

npm install @supabase/supabase-js

- Created Supabase connection file in SvelteKit:

src/lib/supabaseClient.js

- Connected environment variables using .env