### Links
* [Set up Supabase CLI](https://supabase.com/docs/guides/cli/managing-environments)   
  Note: You must have docker installed and running.
* [Auth helpers for Next.js](https://supabase.com/docs/guides/auth/auth-helpers/nextjs)

### Generating TypeScript types
* Run `supabase gen types typescript --local > src/types/database.types.ts`
* Change the file encoding from `UTF-16LE` to `UTF-8` (because of https://github.com/supabase/supabase/issues/9215)

### Supabase client
For [row level security](https://supabase.com/docs/learn/auth-deep-dive/auth-row-level-security) to work properly when fetching data client-side, you need to make sure to use the supabaseClient from the useSupabaseClient hook and only run your query once the user is defined client-side in the useUser() hook. [[source]](https://supabase.com/docs/guides/auth/auth-helpers/nextjs#browser-client)