## Components

Ik gebruik 3 hoofdcomponents:


**Molecules**
**1. WeatherSearch**

Deze component is verantwoordelijk voor:

- input veld, city binding en submit action

De component krijgt data via props:

`let { city = $bindable(), getWeather } = $props();`

- city → two-way binding
- getWeather → API call functie

### Two-way binding

De input is gekoppeld aan state:

`bind:value={city}`

Hierdoor verandert de state automatisch als de user typt.

### Accessibility

Ik heb een screenreader label toegevoegd:

`<label for="city" class="sr-only">Enter city</label>`

### Responsive design

`@media (min-width: 600px) {`
  `flex-direction: row;`
`}`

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

https://svelte.dev/docs/svelte/bind#Function-bindings

## CSS nesting:

Ik heb mijn code overzichtelijk gemaakt door nesting te gebruiken.

### Voorbeelden in code:

`.weather-card {
  margin-top: 20px;
  padding: 18px;
  border-radius: 16px;
  background: white;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.06);
  border: 1px solid #f1f5f9;
  container-name: weather;
  container-type: inline-size;

  .temp {
    font-size: 2.5rem;
    font-weight: 700;
    color: #0f172a;
    margin: 10px 0;
  }`

`.favorite {
  display: grid;

  .favorite-city {
    display: flex;

    .delete-btn {
      border: 1px solid red;
    }
  }
}`

### Bronnen:

https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Nesting/Using

