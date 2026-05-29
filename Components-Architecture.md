## Components

Ik gebruik 3 hoofdcomponents:


**Molecules**
**1. WeatherSearch**


**Organisms**

**2. WeatherCard**

De WeatherCard toont de weerdata van de API op een overzichtelijke manier.

De component krijgt data via props:

`let { weather, saveCity } = $props();`

- weather → API data
- saveCity → functie om stad op te slaan

### Container Query

Ik gebruik container queries om de layout te veranderen afhankelijk van de component breedte:

`@container weather (min-width: 400px) {
  display: flex;
  justify-content: space-between;
  align-items: center;
}`

### Dark mode support

De component ondersteunt dark mode via:

`@media (prefers-color-scheme: dark) {
    background: #111827;
    border: 1px solid #1f2937;
  }`


**3. FavoritesList**

Deze component toont alle opgeslagen steden uit Supabase.

De component krijgt data via props:

`let { favorites, deleteCity } = $props();`

- favorites → lijst uit database
- deleteCity → functie om item te verwijderen

Lijst tonen: Alle steden worden dynamisch getoond met:

`{#each favorites as fav}`

Delete button: Elke stad heeft een remove knop:

`onclick={() => deleteCity(fav.id)}`

### Bronnen:

https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@container