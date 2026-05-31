## App Functionality:

## Hoofdfunctie

De app is een weather search tool.

## Gebruiker flow:

Ik heb een eenvoudige user flow gemaakt.

- Gebruiker opent de applicatie
- Gebruiker voert een stad in
- Gebruiker klikt op "Search"
- De applicatie haalt data op van de OpenWeather API
- Het weer wordt getoond
- Gebruiker kan de stad opslaan als favoriet
- Favoriete steden worden opgeslagen in Supabase
- Gebruiker kan een opgeslagen stad weer verwijderen

De user flow hielp mij om de functionaliteiten stap voor stap uit te werken.

<img width="1710" height="1213" alt="Media (2)" src="https://github.com/user-attachments/assets/61bc2372-c64d-4459-a9c1-308e4fcc9e67" />

# ADD FOTO

## Data die getoond wordt
- Stad
- Temperatuur
- Weer beschrijving
- Windsnelheid

## States gebruiken

Ik gebruik Svelte 5 met het nieuwe runes systeem.
State wordt beheerd met $state():

- let city = $state("");
- let weather = $state(null);
- let error = $state("");

Dit zorgt ervoor dat variabelen automatisch reactive zijn en de UI direct update wanneer de waarde verandert.

### Bronnen:

https://svelte.dev/docs/svelte/v5-migration-guide

## Core function

1. De core functie van jouw app is om weerdata op te halen op basis van een stad en tonen in de UI. Dat gebeurt in deze functie:

`async function getWeather(event)`

2. Input check (validatie): Hier controleer ik of de gebruiker iets heeft ingevoerd

`if (!city.trim()) {
  error = "Please enter a city";
  return;
}`

3. Hier begin ik met data op te halen (API call) van OpenWeather API

`const res = await fetch(
        `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=712c664b4430d30580f2d2e27501801d&units=metric`
      );

      const data = await res.json();`

4. Met de error handling, controleer ik of de API succesvol was

`if (data.cod != 200) {
  error = data.message;
  weather = null;
  return;
}`

5. Data opslaan als laatste step

`weather = data;`


