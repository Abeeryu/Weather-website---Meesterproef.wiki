In een webapp heb je niet altijd meteen data.

Daarom heb ik twee extra states toegevoegd:

- Loading state
- Empty state

Dit zorgt voor een betere user experience en voorkomt een “lege” of verwarrende UI.

## Loading State

De loading state wordt getoond terwijl de app wacht op data van de API.

**Wanneer gebeurt dit?**

- Wanneer de user een stad zoekt
- Tijdens het ophalen van OpenWeather data

### Implementatie

Ik gebruik een loading variable:

`let loading = $state(false);`

`loading = true;

try {
  const res = await fetch(API_URL);
  const data = await res.json();
  weather = data;
} finally {
  loading = false;
}`


### Bronnen:

https://medium.com/uxdworld/6-loading-state-patterns-that-feel-premium-716aa0fe63e8