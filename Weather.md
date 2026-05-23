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