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