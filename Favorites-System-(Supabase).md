## Favorites System

**Wat is het favorites systeem?**

De app heeft een feature waarmee gebruikers hun favoriete steden kunnen opslaan.

Deze steden worden opgeslagen in Supabase en blijven bewaard in de database.

## Functionaliteit

De user kan:

- Stad opslaan als favoriet (Favorite button)
- Stad verwijderen (Delete button)
- Alle opgeslagen steden bekijken

## Hoe het werkt: Save (Favorite button)

Wanneer een gebruiker op “Save city” klikt:

- Check of er een weather object is
- Check of de stad al bestaat in favorites
- Als niet bestaat → insert in Supabase

`const exists = favorites.some(
  (f) => f.city.toLowerCase() === weather.name.toLowerCase()
);

if (exists) return;

await supabase
  .from("favorite_cities")
  .insert([{ city: weather.name }]);`

## Hoe werkt het: Delete (Remove button)

Elke city heeft een delete knop, wanneer je klikt:

- ID wordt doorgegeven
- Supabase verwijdert record
- Lijst wordt opnieuw geladen

`await supabase
  .from("favorite_cities")
  .delete()
  .eq("id", id);`

### Bronnen:

https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API