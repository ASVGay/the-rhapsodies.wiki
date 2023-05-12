### Links
* [Set up Supabase CLI](https://supabase.com/docs/guides/cli/managing-environments)   
  Note: You must have docker installed and running.
* [Auth helpers for Next.js 👍🏾 ](https://supabase.com/docs/guides/auth/auth-helpers/nextjs)

### Generating TypeScript types
* Run `supabase gen types typescript --local > src/types/database.types.ts`
* Change the file encoding from `UTF-16LE` to `UTF-8` (because of https://github.com/supabase/supabase/issues/9215)