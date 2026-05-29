## Wat is Supabase?

Supabase is gebruikt als database om favoriete steden op te slaan.

## Database structuur

Ik heb een tabel gemaakt: **favorite_cities**

**Kolom:** id  / **Type:** uuid

**Kolom:** city / **Type:** text

**Kolom:** created_at  / **type:** timestamp

Het tabel bewaart:

- id → unieke sleutel voor elke rij

- city → welke stad je hebt opgeslagen

- created_at → wanneer je het hebt toegevoegd

Ik heb het via SQL code gemaakt:

`create table favorite_cities (
  id uuid primary key default gen_random_uuid(),
  city text,
  created_at timestamp default now()
);`

## Security (RLS)

Row Level Security (RLS) is ingeschakeld.

Ik heb 2 policies gemaakt:

- Read access

Iedereen mag data lezen.

- Insert access

Iedereen mag steden toevoegen.

Dit zorgt ervoor dat de database veilig blijft, maar nog steeds bruikbaar is in de frontend.

## Supabase koppeling

**Installatie:**

`npm install @supabase/supabase-js`

**Client file:**

src/lib/supabaseClient.js

Deze file verbindt de app met Supabase via environment variables.

Ik gebruik dit om:

- data op te halen (READ)
- data toe te voegen (CREATE)
- updates te doen
- deletes te doen

Ik gebruik voornamelijk Create om steden toe te voegen en Read om de favorietenlijst op te halen. Daarnaast gebruik ik ook Delete om steden uit de favorietenlijst te verwijderen.

## Environment variables

Ik gebruik een **.env** file om gevoelige data te bewaren in plaats van ze direct in de code te zetten.

`VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
VITE_WEATHER_API_KEY=...`

### Bronnen:

https://supabase.com/docs/guides/getting-started/quickstarts/sveltekit

https://supabase.com/docs/guides/database/tables?queryGroups=database-method&database-method=sql

https://www.youtube.com/watch?v=JZRzP5QFXV8

https://supabase.com/docs/guides/database/secure-data

https://supabase.com/docs/guides/database/postgres/row-level-security

https://supabase.com/docs/reference/javascript/introduction

