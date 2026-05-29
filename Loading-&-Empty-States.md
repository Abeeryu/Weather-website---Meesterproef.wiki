In een webapp heb je niet altijd meteen data.

Daarom heb ik twee extra states toegevoegd:

- Loading state
- Empty state

Dit zorgt voor een betere user experience en voorkomt een “lege” of verwarrende UI.

## Loading State

De loading state wordt getoond terwijl de app wacht op data van de API.

**Wanneer gebeurt dit?**

Wanneer de user een stad zoekt en tijdens het ophalen van OpenWeather data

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

## Empty State

De empty state wordt getoond wanneer er geen data is.

**Waarom dit belangrijk is**

Zonder empty state zou de gebruiker zien: een lege pagina of een lege lijst zonder uitleg.

Dat is verwarrend.

### Implementatie

- Favorites list is leeg

Als er nog geen steden opgeslagen zijn:

`{#if favorites.length === 0}
  <p class="empty">
    You don’t have any saved cities yet
  </p>
{/if}`

### Bronnen:

https://medium.com/uxdworld/6-loading-state-patterns-that-feel-premium-716aa0fe63e8