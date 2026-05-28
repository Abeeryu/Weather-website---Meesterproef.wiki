## Weather API 

Wat doet de API?

De OpenWeather API geeft live weerdata op basis van een stad.

### request voorbeeld:

api.openweathermap.org/data/2.5/weather?q=Amsterdam&appid=API_KEY&units=metric

Dit zorgt ervoor dat de app altijd real-time weersinformatie kan tonen.

## Functionaliteit

De gebruiker kan:

- Stad ingeven
- Huidig weer zien
- Temperatuur bekijken
- Wind en beschrijving zien

## Hoe het werkt (flow)

- User typt stad in, daarna klikt op search. API request wordt gestuurd, daarna JSON data komt terug. UI update automatisch.

## Error handling

De app toont fouten zoals:

- Geen input → “Please enter a city”
- Verkeerde stad → API error
- Netwerk fout → “Something went wrong”

### Bronnen:

https://openweathermap.org/api

https://openweathermap.org/api/one-call-4?collection=one_call_api#current

