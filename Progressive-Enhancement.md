## Progressive Enhancement

De applicatie volgt de principes van progressieve verbetering door structuur, presentatie en gedrag van elkaar te scheiden. Semantische HTML vormt de basis, CSS verbetert het visuele ontwerp en JavaScript verbetert de gebruikerservaring door dynamische data-ophaling en interface-updates.

### HTML (Structure Layer)

De interface is opgebouwd met semantische HTML-elementen zoals:

- <form> for user input
- <label> for accessibility
- <input> for entering a city name
- <button> for submitting the search

### CSS (Presentation Layer)

CSS wordt gebruikt om het uiterlijk en de gebruiksvriendelijkheid van de applicatie te verbeteren. Het verandert niets aan de functionaliteit van de applicatie.

### JavaScript (Enhancement Layer)

JavaScript verbetert de gebruikerservaring door:

- Het verwerken van het formulier zonder de pagina te herladen
- Het ophalen van weersinformatie via de OpenWeather API
- Het dynamisch updaten van de interface
- Het tonen van laad- en foutmeldingen

Example

```
function handleSubmit(event) {
event.preventDefault();
getWeather(city); }

```

Wanneer het formulier wordt verzonden, voorkomt JavaScript dat de pagina opnieuw laadt en wordt de weather-functie aangeroepen. Hierdoor wordt de weersinformatie dynamisch weergegeven, wat zorgt voor een soepelere gebruikerservaring.

### Uitleg:

Dit project past progressieve verbetering toe in de context van een Single Page Application (SPA).

De applicatie:

- Gebruikt semantische HTML als base layer
- Verbetert interactie met JavaScript
- Houdt styling met CSS

In tegenstelling tot traditionele websites is deze Single Page Application afhankelijk van JavaScript voor dynamische functionaliteit zoals API-aanroepen en state management.

Daarom is JavaScript nodig voor volledige functionaliteit, maar blijft de structuur toegankelijk en betekenisvol.

## Single Page Application uitleggen:

Een SPA is een website die op één pagina blijft en alleen de inhoud verandert met JavaScript zonder te herladen.

### Hoe werkt het?

In een normale website met meer dan een pagina, je klikt op iets en de pagina laadt opnieuw.

In een SPA, de pagina laadt maar één keer, daarna verandert alleen de inhoud met JavaScript zonder volledige refresh.

### Mijn weather app:

- Ik typ een stad
- Ik klik op “Search”
- JavaScript haalt het weer op
- Alleen het weer op de pagina verandert
- De pagina herlaadt niet

### Bronnen:

https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement

https://www.w3.org/wiki/Progressive_enhancement

https://developer.mozilla.org/en-US/docs/Glossary/SPA

https://www.bloomreach.com/en/blog/what-is-a-single-page-application